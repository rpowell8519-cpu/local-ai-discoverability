# AGENTS.md

## Project purpose

This repository powers a Streamlit application for auditing and improving local-business AI discoverability.

The core workflow is:

AI Discovery / AI Visibility
→ identify businesses AI recommends
→ resolve business entities
→ compare target vs relevant AI leaders / competitors
→ collect website and review evidence
→ synthesize observable differences
→ generate client-controllable recommendations
→ rerun later to measure change

Treat this as a working product. Preserve existing functionality unless the user explicitly asks to change it.

## Core architecture

- UI entry point: `app/streamlit_app.py` is the client report console. It lists saved
  report projects, splits them into work in progress and reports ready to generate, and
  hands off to `app/pages/10_AI_Report_Generator.py`.
- UI pages: `app/pages/`
- Domain/workflow logic: `src/`
- Database: PostgreSQL / Supabase via SQLAlchemy + psycopg
- Durable results: PostgreSQL
- Cross-page temporary workflow state: `st.session_state`

The Streamlit app has no backend service of its own. Two things outside it share the database:

- The free-check worker (`src/free_check_worker.py`, deployed by `render.yaml`) runs customer free checks
  submitted on the website. See "Customer free check" below.
- The website (`found-brighton`, foundinbrighton.ai) reads published client-account copies and the owner's
  own free check through Supabase row level security. Its docs: `docs/free-visibility-check.md` and
  `docs/client-accounts.md` in that repo.

## Owner-services report (v4)

The accessible owner report is a read-only projection of saved evidence. It is a
conversation tool for small-business owners, not a technical audit.

- `src/owner_services_report.py` builds the report (`build_owner_report`). All counts
  come from saved answers, never narrative copy: one appearance is one resolved business
  in one valid completed answer's recommendation list. Unknown names stay in the market
  but are never upgraded to verified entities. Raw slots and answers are not modified.
- `src/owner_services_pdf.py` is the flowing PDF layout shared by client and synthetic
  reports. `src/poc_audit_pdf.py` dispatches to it for the v4 format.
- `src/owner_services_synthetic.py` holds fictional demonstration evidence. Never use it
  as client research.
- `src/owner_services_export.py` is an offline export
  (`python -m src.owner_services_export --udr-payload <evidence.json>`). It makes no
  database access, benchmark calls or snapshot writes.
- `src/report_competitors.py` selects comparison businesses. The reviewer sets the
  catchment; the default radius is 3 miles for walk-in businesses (salons, cafes, pubs
  and close peers) and 15 miles for everything else. These are provisional defaults.
- `app/pages/10_AI_Report_Generator.py` is the operator UI for all of the above.

### Final Beta: explainer page, earlier-test switch, review comparison (added 12 October 2026)

- Page 2 is "What AI visibility means", written from the run's own questions, priorities and counts (`final_beta_pdf._understanding`).
  Later pages are numbered 03 to 08 and Reference / 09.
- The earlier-test comparison is off unless the operator ticks "Compare with the earlier test" beside the Final Beta
  button (`assemble_final_beta(compare_with_earlier=)`). A first meeting shows only where the business stands now.
- Once ticked, "Earlier tests to compare with" (added 19 November 2026) lets the operator choose the earlier test(s),
  such as a re-test's baselines (`compare_run_ids=`; `final_beta_repository.list_earlier_runs` offers this business's
  completed core tests from an earlier day that share a question, `load_previous_runs` loads the chosen ones). Left
  empty, the most recent such test is used, as before, which can be a later internal check: the page names it.
  `final_beta_report.choose_earlier_runs` refuses tests from different days (the report shows one earlier date) and a
  question asked in two chosen tests (its earlier count would double).
- The reviews page sets the client's review themes beside those of up to five verified businesses the AI recommended
  most, and lists each one's Google total (`final_beta_report.compare_reviews`, `final_beta_repository.load_comparison_reviews`).
  Shares need 10 client reviews and 20 between the others; totals show whenever they are known.
- Two findings are offered in step 5 for the reviewer to approve, and appear under "What we observed" once approved:
  `website:no-gap` (the website comparison ran against two or more leaders and produced no website action) and
  `reviews:volume-compares` (the client's Google total is at or above the leaders' median). Neither claims a cause.

### Final Beta: Word download (added 12 October 2026)

Generating Final Beta also produces an editable .docx, offered as a second download. `final_beta_pdf._render(d, total, make)`
writes the report through layout calls; `final_beta_docx._WordDoc` answers the same calls with Word paragraphs and tables,
so the two can never differ in content. Word paginates for itself (each section starts a new page). The layout has not been
checked in Word itself from this machine, which has no copy of it: structure and text are tested, appearance is not.

### Client accounts (beta; applied 16 October 2026)

`app/pages/17_Client_Accounts.py` publishes a frozen, client-safe copy of a test (`src/client_account.py`: counts per
prompt and tool, competitors after grouping, cited websites; never answer text) to the website's signed-in `/account`
area, which reads only those copies through RLS. A recommended name that looks like the client must be confirmed or
rejected before publishing; decisions are saved with the test and carried forward. Rob explicitly approved
`sql/20261016120000_client_accounts.sql` on 16 October; it is **APPLIED** as live version `20261016195724`, name
`client_accounts`. Do not reapply it. WRAP is the first client account. Undecided at that date: the 9 Oct nursery
names "WRAP Brighton", "WRAP Play & Nursery", "WRAP Play, Brighton" and the 24 Sept "WRAP Play Space".

### Client account action plans (applied 19 October 2026)

`client_account_plans` holds published action plans for the website's `/account/plan` page: a frozen copy per
service and title, republished (not edited) when a status changes, from the "Action plans" tab of
`17_Client_Accounts.py` (`client_account.clean_plan_actions`, `client_account_repository.publish_plan`). Per-prompt
"read with care" notes travel in a published test's payload (`decisions["prompt_notes"]`). Rob explicitly approved
`sql/20261019120000_client_account_plans.sql` on 19 October; it is **APPLIED** as live version `20261019091324`,
name `client_account_plans`, and also made `guard_client_account_publication` table-agnostic. Do not reapply it.
Client plan wording is kept out of this public repository.

### Cited sources page (added 2 November 2026)

`app/pages/18_Cited_Sources.py` shows which websites the AI tools cite, filtered by kind of test, business type,
area, AI tool and date (`src/citation_sources.py`, loader `src/citation_sources_repository.py`, read-only). The same
helpers (`cited_host`, `cited_page`, `site_owner`) now serve Final Beta and client accounts, so all three read
citations identically. Rules:
- The unit is the answer: a website counts once per answer, however many links to it the answer holds (Gemini often
  gives several). Answers without saved citations (before about 6 October 2026) are left out, never counted as zero.
- A business is its Google Place ID. A test run under a `discovery:` placeholder shows as "(listing not confirmed)"
  unless `src/citation_listing_matches.csv` links it; add a line there only after a person has checked the listing
  (an identity decision). The saved test itself is never changed.
- Kind of website comes from, in order: the tested business's own site; the reviewed list
  `src/citation_source_types.csv`; public-body endings; a directory business or a business the same test recommended;
  otherwise "Not yet classified". Nothing defaults to "business".
- "Share, each business equal" averages each business's own share, because raw counts mostly reflect which clients we
  tested most. A selection resting on fewer than three businesses says so by name.
- Gemini citations are Google redirect links that expire after a few weeks. `ai_visibility_runner` now follows each
  one when the answer is saved and stores `resolved_url` beside it (best effort; Location header only, Google's own
  redirect host only). Older ones keep only the link title, and a title of "uk.com" names no site.

### Customer free check (live since October 2026)

A website visitor's three questions run once each on OpenAI, Claude and Gemini. `src/free_check_worker.py`
leases a job from `visibility_jobs` (`free_check_jobs.py`: 10-minute lease, 3 attempts, daily cap
`FREE_CHECK_DAILY_CAP`), runs it through the AI Discovery Scan's run, call and name-resolution code, and
saves a counts-only summary on `customer_checks` (`free_check_projection.py`). Runs are recorded with the
`free_check` panel kind, which `core_run_filter` keeps out of reports, benchmarks and research lists. A
results-ready email is optional (`free_check_email.py`). `app/pages/16_Free_Check_Metrics.py` counts
sign-ups and outcomes read-only. Run modes, required settings and `--reproject` are in the worker's
docstring; the website side is in found-brighton's `docs/free-visibility-check.md`.

Migrations (do not reapply; their DRAFT headers are historical): `20261003120000_revoke_legacy_client_grants`
(live `20261003203318`), `20261003120100_customer_free_checks` (`20261003203343`) and
`20261006100000_free_check_business_match` (`20261006092236`). `20261007090000_free_check_three_questions` is
in effect (the questions constraint allows 3 or 5) but is not in the migration history; checked read-only
on 30 October 2026.

### Report runner (command line; added 19 November 2026)

`python -m src.run_report` does the report generator's steps 1 to 3 without the screens: check and save
the owner brief from a TOML file, show the paid test with an approval code, run it and attach it
(`src/report_runner.py`, `src/run_report.py`, `docs/report-runner.md`; the Claude Code skill is
`.claude/skills/run-found-report/SKILL.md`). It shares the page's functions rather than copying them:
`prompt_records`, `build_call_plan`, `DEFAULT_MODELS` and `MAX_RUN_QUESTIONS` now live in
`src/report_runner.py`, and the business list query in `src/report_business_records.py`; the page
imports them. Gates are enforced in code: a brief only replaces an attached test or saved review
decisions with `--replace-current`; `run` needs the approval code that `plan` printed (a fingerprint of
revision, questions, repeats, tools, models and location) and `--again` to pay for a second completed
test; it refuses when `REQUIRED_SEARCH_VERSION` differs from its `EXPECTED_SEARCH_VERSION`, so bump both
with the page guards. `--like <test-id>` makes a re-test: the baseline tests' exact questions, location and repeats
(`Baseline`, `baseline_from_runs`), with what is no longer like-for-like listed before approval (models,
repeats, place-less questions before the Claude location fix). In Final Beta the baselines are chosen under
"Earlier tests to compare with"; the runner's plan and outcome name them. Each question's label, intent and ratings are saved in
`owner_context["question_details"]` and used in the run; an approval code works once, because saving or
attaching makes a new revision. Its writes carry `created_by = "report_runner:<operator>"`: Rob or Luis
(`OPERATORS`), from `--operator` or `FOUND_OPERATOR`, required for `brief --save` and `run` (Rob, 29 November
2026: Luis may approve spend, on the same keys and payment methods). Steps 4 to 6 stay in the page
until step 5's checks live in `src/`. Brief files hold client details and stay outside this repo.

### Repeats per question: 1, 3 or 5 (added 29 November 2026)

Rob, 29 November 2026: a test asks each question 1 time (quick check), 3 times (standard, the default) or 5 times
(a closer look) on each AI tool. The choices are `REPEAT_OPTIONS` / `DEFAULT_REPEATS` in `src/report_runner.py`;
the report generator's dropdown and `run_report --repeats` both read them, and the run-found-report skill asks Rob
which before `plan`. Change the choices there and nowhere else. A re-test may keep an older baseline's repeats (e.g. 2).
Comparing tests with different repeats is directional, which Rob accepted: it is allowed and annotated, not blocked.
- Final Beta compares an earlier test with different repeats when both are complete in proportion
  (`final_beta_report.comparable`; same repeats still need equal answer counts), scales "changed since" by answers
  (`change_since`), and says the repeats differed beside every earlier figure (`final_beta_pdf.repeats_note`). The
  earlier repeats come from `ai_visibility_runs.repeat_count`, read with the earlier answers.
- Client accounts publish `repeats` per prompt (and for the test when all agree; summed when a test day joins two
  runs that asked a prompt). No schema change: the payload is jsonb and the field is optional. The website
  (found-brighton `lib/account/series.ts`) reads it, falls back to the most answers any tool gave for older tests,
  labels each test's runs on the progress chart and prompt table when they differ, dashes the line between such
  tests, and adds a plain note.

### Question limit per test (changed 11 October 2026)

One AI Visibility run from the report generator may hold up to 20 questions (`MAX_RUN_QUESTIONS` in
`app/pages/10_AI_Report_Generator.py`; data limit `client_summary.model.MAX_QUESTIONS`). The list is never
filled up to the limit: only the ticked rows run. Final Beta lays out any number of questions. The client
summary (LS) and full evidence report (RP) are still laid out for at most eight and refuse a larger test with
a message naming Final Beta (`client_summary.pdf.LAYOUT_QUESTIONS`, `build_client_summary_report(max_questions=)`).

### Final Beta report (added 9 October 2026)

A third reviewer-gated report type, "Final Beta", for beta client meetings: `src/final_beta_report.py`
(data), `src/final_beta_repository.py` (read-only loading) and `src/final_beta_pdf.py` (layout), offered
in the report generator beside RP and LS. It is built on the client summary of the reviewed revision, so
recommendation counts, question labels, competitor lists and approved actions are the reviewed ones. It
adds: answers that name the business anywhere, counted from the saved answers with the reviewer's
confirmed names (not the scan-time flags, which miss name variants); the same questions in the most
recent earlier completed core run; cited sources from `report_metadata.citations`, split into the
client's site, other businesses' sites and independent sources; whether the client appears on the
independent pages cited, read at generation time through the website scan's `safe_get` (unreadable
means "To check", never "no"); and the client's own reviews by theme. Eight sections; pages continue
automatically, so there is no fixed question limit in the layout. Runs saved before about 6 October 2026
have no citations and render "Not available for this test". The summary lines and "To investigate" items
are written from the figures by rule, not by a reviewer; "Actions the evidence supports" lists only
reviewer-approved recommendations. It is worded for the client: keep operator notes out of it.

### Suggestions from cited sources and reviews (added 10 October 2026)

`src/visibility_candidates.py` adds four reviewer-gated candidates to step 5, beside the website and
review-text comparison, so a business the AI never names still gets a place to start: the client's
own site never cited while other businesses' sites were (`sources:own-site`); an independent page
the answers cited that names at least two recommended businesses but not the client
(`sources:listing:<domain>`, at most four); far fewer published Google reviews than the leaders
(`reviews:volume`); and what the leaders' customers mention most (`reviews:leader-themes`, a
finding). Each states its evidence and that it shows no cause. Absence is reported only for a page
that was read; an unreadable page gives no candidate. These are not the retired
`reviews:platform-` presence actions, which inferred absence from uncollected review text. They read
the cited pages at step 5 (cached for an hour), so an existing completed review gains undecided
candidates and must be re-reviewed before its report is generated. In the full report an approved
action from these layers cites "Cited sources and published reviews", not the website comparison.

### Two report types from one evidence layer

Step 6 of the report generator offers the **full evidence report (RP)** and the **client
summary (LS)**. Both read the same assembled payload, so their counts cannot disagree. Do not
give the summary its own counting or its own evidence.

- `src/client_summary/model.py` and `pdf.py` are the summary's validator and renderer (nine pages, plus
  review pages; see below),
  vendored from the colleague's `streamlit-client-report` package. The layout was then rebuilt
  to match the approved Garden Bar draft (palette, stat tiles, callouts, bar scaling), measured
  from that PDF's own geometry, and its wording is the draft's, parameterised. Every sentence
  has a variant that stays true for all-zero, all-equal and tied results; keep that when
  editing. They refuse to export rather than clip text or guess (incomplete tests, unbalanced
  runs, layout overflow).
- `src/client_summary/adapter.py` maps the saved answers onto that contract, labels each
  question with the owner priority it tests, and picks the comparison businesses to show.
- `src/client_summary/actions.py` chooses exactly three actions from the measured results.
  Topic actions are `suggested_check`: a low count alone never shows a page is missing
  something. Business types only change which details and platforms are named. A
  `verified_gap` action needs an observation and a source, and comes first.
- `src/site_checks.py` produces those observations. Today it has one check: whether the
  site's robots.txt blocks the AI search crawlers (OAI-SearchBot, Claude-SearchBot,
  PerplexityBot, Googlebot, Bingbot; training crawlers are a business choice and are not
  flagged). It reads only robots.txt through the audit's public-address-only fetcher. A file
  that cannot be read is "unknown" and becomes a stated limitation, never a gap. It cannot
  see firewall or CDN rules, so it says what robots.txt says and no more.
  The second check compares the Google listing's phone number and postcode with the pages the
  website audit already saved (no network request). It only reports a difference when the site
  shows a different number and the listing's number appears on no page, and a page that reached
  the 8,000-character save cap never supports a difference, because the number could sit in the
  cut-off part. No data on either side means no finding. Gaps come first and findings are
  numbered E1-E3.

### The full report's content for a generated business

A generated report sets `auto_findings` in its owner report, and `src/owner_report_findings.py`
then builds the RP's sources, strengths, gaps and actions from the same findings the summary
uses (`collect_findings` is the one shared function). Reports without that flag, such as the
hand-built UDR, Cisco and Wild Flor ones, are never touched.

- Every claim cites a source. Findings add three kinds: `site_check` (the robots.txt read),
  `listing` (the saved Google record) and a normal `website` source for the contact check, whose
  quoted text must appear in the saved page or the report refuses to build. New references never
  reuse ones already in the report.
- A verified finding becomes a gap and an action. The weakest topics become **one**
  "Investigate" action, never a claimed defect, because a low appearance count does not show a
  page is missing something. The full report stays stricter than the summary: it does not list
  the summary's "suggested checks".
- Effort is always "Not yet estimated". Do not add hour or cost figures without a real basis.
- The page reads robots.txt once per generate and gives the finding to both report types.
- The summary needs every planned answer, at least two questions and at most eight. When it
  cannot be produced the message says what to fix; the full report can still be produced.

Process and open QA items live in `docs/beta-report-process.md` (owner conversation,
question sets, what may be claimed) and `docs/udr-report-qa-required-changes.md`. Read
both before changing report wording, layout or counting rules.

### Name matching and unmatched names (changed 10 November 2026)

Found in Authentic Stone's report (a tile shop): "The House Restaurant" was credited with 13 answers that named
House of Tiles, a hotel called "Topps" with Topps Tiles, a hotel called "Brighton" with "Brighton Tiling & Mosaics",
and Natural Angle (31 answers, the most recommended business) was missing. Four rules now hold:

- **Short-name matching needs a distinctive short name on both sides** (`_distinctive_prefix` in
  `ai_recommendation_intelligence.py`): the shorter of the two names must have two words besides "the". Before, only
  the AI's name was checked, so a listing's one-word stem ("house" from "The House Restaurant" once "Restaurant" is
  dropped; "Topps") claimed every longer name starting with it.
- **A name rejected in step 5 is never credited to that business by the automatic matcher**
  (`rejected_links_from_decisions` + `without_rejected_links`, applied in `load_report_candidates` and the
  assembler). The unresolved list that step 5 plans its questions from is left as before rejections, so the page and
  the generator still plan the same questions.
- **A confirmed name counts wherever its business sits** (`_all_confirmed_names` in `poc_audit_generic.py`), not
  only for businesses step 5 asked about. Before, a name confirmed for a business outside the comparison set was
  counted in step 5 but left unmatched in the report.
- **Highly recommended names no listing matches are shown, not dropped** (rob, 10 November 2026: "If we cannot match
  to a business in the database please include it as it is found in the answers"). `business_key` groups an unmatched
  name's variants (`unmatched_key`: trailing brackets, short tails after a comma or spaced dash unless they end like
  a company name, the test's own place words at the end, case, spacing, "&", a leading "The"), shows the form the
  answers used most, and counts it once per answer. They take their place in the "most recommended" list
  (`visible_ids`), are listed in `unmatched_ids`, carry a "*" and a note in the Final Beta, a sentence in the LS, and
  a limitation line naming them. They are never in the comparison set (no listing, so no website or review evidence)
  and are left out of the review comparison. A reviewer-named group (an owner competitor not in the database) keeps
  its own `unresolved:` key, so unconfirmed look-alikes are never merged into it.

Still open: an automatic fuzzy match (score at least 0.90) is credited without a person seeing it; only names the
matcher could not place go to step 5.

**Scan-time tags follow the same idea (18 November 2026).** `ai_visibility_analysis.analyse_visibility_response`
(the `mentioned_*`/`target_*` columns saved with each answer, and the AI Visibility page's re-analysis) matched every
known business's name anywhere in the text, against all ~10,000 listings. WRAP's November test credited a hotel
called "Brighton" with 27 of 27 answers, and "Here", "The Space", "Sussex", "Village", "POD" (from "glass pod") and
"STRONG Brighton" (from "a strong Brighton feel") with most others. `find_valid_name_position` now requires:
- a name of two or more words (besides "the") to be written with capitals, as a name;
- a one-word name to be presented as a name in the answer (a list item, bold text or a heading, also after the
  test's place words are dropped from its end: "Honeycroft Hove"), or spelt unlike an ordinary word as the listing
  writes it ("WRAP", "POD" exactly; a name with a digit, "PLATF9RM", in any case). A one-word name that is one of the
  run's own place words never counts from text alone. A one-word name inside a longer one ("Hove Village Day
  Nursery") does not count for "Village"; this also drops some genuine one-word chains written with a branch
  ("Funplex Bevendean"), which the report side's reviewer step handles;
- "The X" gets the alias "X" only when "X" still has two words.
The target keeps plain matching for a one-word listing name (with a capital). Its short forms ("WRAP" for "WRAP-
Coworking, Meeting Rooms & Offices") are still **not** added here: whether an answer name is the client is the
reviewer's decision in step 5, so WRAP Coworking's saved `target_mentioned` stays false and the Final Beta and
client accounts count it from confirmed names. Saved tags change only for new answers; the AI Visibility page
re-analyses on display. On 351 saved answers from seven businesses no target flag changed and no tag was gained.

### Chains: one business with several listings (added 10 November 2026)

Most answers name a chain without a branch ("Topps Tiles", "Mastertiles"), and some businesses have two listings
(Natural Angle's Showroom and Show house). Before, the answers split between branches or the bare brand stayed
unmatched (Authentic Stone: Mastertiles 12 for Hollingbury plus 38 unmatched; it is really named in 50 of 54 answers).
`src/chains.py` holds the rule; chains are saved in `reviewer_decisions["chains"]` (no schema change) as
`{"name", "place_ids", "aliases", "evidence_place_id"}`:

- Every answer naming one of the chain's listings, or the chain itself however written (`unmatched_key`, so case,
  spacing, "&" and the test's place words do not matter; `aliases` for other spellings), counts **once** for the chain.
- The chain is credited to its **evidence listing** (the one whose website and reviews represent it, by default the
  first) and shown under the chain's name, so step 5's leaders, the comparison set, recommendations and every report
  treat it as one business. The branch an answer named is kept as `chain_branch_place_id`.
- Applied in `load_report_candidates` (both the counted and the planned lists, so page and generator agree) and in
  the assembler after the reviewer's confirmations. `clean_chains` refuses a chain without listings, one containing
  the client, a listing in two chains or one written name shared by two chains.
- **There is no editor on the step-5 page yet**: the page lists saved chains in a caption and keeps them when the
  review is saved. Chains are written by an operator (or Claude, with rob's yes) into the review decisions.

### Frequent AI names that are really a listed business outside the report

`plan_subjects(..., records=...)` also offers each still-unmatched AI name used at least
`EXTRA_MIN_ANSWERS` times against the database businesses it resembles (same look-alike test as
the target's), as `outside_set` subjects. They are decided exactly like other name matches (saved
in `name_links`, gate the review, credited by place ID); the page and the generator must pass the
same database list or the two would disagree. A confirmed business can be added to the
comparison after saving.

The same AI name can genuinely resemble two different real businesses ("WERKS" → Pier Werks and
Werks Central) and is deliberately offered against both, so a person decides rather than a
first-match guess hiding the right one. A reviewer confirming "yes" to more than one used to only
fail much later and unhelpfully, when the report was assembled (`name_adjudications` raises
`ConflictingNameLinksError`). `conflicting_confirmations(subjects, decisions)` checks the same
thing at the point the reviewer saves, and the page blocks "Complete report review" with a plain
message naming the name and every business it is confirmed for, so the fix is immediate: confirm
at most one, reject the rest.

### Wording for a business type with none of its own (AI-drafted, reviewer-approved)

`src/type_wording.py`. Built-in wording exists only for the groups in `client_summary/actions.py`
(`has_builtin_profile`). For any other type the review step can draft wording (booking phrase, price
name, customer questions, listing details, review themes) with one short Claude request, only when
someone presses the button. The draft is validated (no numbers, prices, links or claims are ever
allowed; an over-long value is shortened at a word boundary, never rejected for length alone) and
used only after the reviewer edits/saves it (`reviewer_decisions["type_wording"]`, no
schema change; saving asks for the review to be completed again). It shapes how actions are phrased
and adds review themes; it never changes measurements. The report discloses it. Tests inject the
AI call, so none pay. Platforms/directories are deliberately not drafted (a model could invent them).
Website topics for the type (`site_checks`: label, page phrases, URL words) are checked over the
page text already saved for the client and its leaders (`to_audit_checks` → `get_audit_profile(extra_checks=)`),
so nothing is re-crawled; a topic that is one of the owner's priorities is left to the proposition layer.
Crawl-time behaviour (which pages are fetched first, when the crawl stops early: `GROUP_PRIORITY_TERMS`,
`COVERAGE_TARGETS` in `website_audit.py`) is still generic for unknown types; only change it if a real
run shows key pages were not fetched. Saved text is capped at 8000 characters a page.

### Evidence is collected only for the client and the most visible businesses

Recommendations compare the client with the few businesses the AI recommended most (`select_leaders`,
`MIN_LEADERS`..`MAX_LEADERS` = 3..5, chosen by the reviewer, saved as `leader_count`), ranked over the
whole verified market, not just the comparison set. Website pages and reviews are collected for those
only: little is learned from businesses the AI hardly recommends, and each costs time and money. Who
the most visible are depends on the reviewer's name matches, so in step 5 the evidence panel, the
recommendations and the required-evidence waivers appear only once names and owner competitors are
decided and saved; a first "Complete" with names still open saves a draft and says what comes next.
Other comparison businesses appear in counts only and need no pages or reviews.

Checking an Outscraper request distinguishes a finished request from one still running by its
`status` (`get_request_result`, matched case-insensitively to `"success"`): still running says so
and stays checkable; finished with nothing to import (e.g. a business whose only Google review has
a star rating and no text — reviews without text are never imported) says so plainly and clears the
pending request, rather than repeating "not ready yet" forever. Real Outscraper jobs keep running
after a page reload, but the app's own in-progress-request id lives only in `st.session_state` and
is lost on reload; a lost id cannot be recovered, and resubmitting pays again.

### Client summary (LS): nine pages, two on competitors

Nine pages (`TOTAL_PAGES`); the summary appends three review pages (10-12) when saved review sets exist.
`client_summary/reviews.py` measures text-sample size, rating and keyword mentions from the
frozen records. Cleaning reports use six service themes. Related question counts come from
the same owner report; mentions are not sentiment or causal ranking evidence. The renderer
shows sample dates, missing evidence and unequal-sample caveats. The base aggregate contract,
without review pages, remains supported when no review analysis is supplied.

Every displayed competitor gets a provider breakdown when built from response records.
`from_records` counts each business once per answer, including per-provider cells, and the
validator checks cells against totals. Do not infer provider cells for aggregate-only inputs.

Pages 4 and 5 tell one story: "you told us your competitors were X" (page 4: the owner's named
competitors as the reviewer matched them to the database, with the client) and "the AI assistants
think your competitors are Y" (page 5: the nine verified businesses recommended most, plus the
client, with which were also named). Data: `named_ids`, `unverified_ids` (named, not in the database;
their count includes only reviewer-matched AI names) and `visible_ids` on the contract, both drawn from
`build_owner_report` (`owners`, `market`). Page 6 holds providers and "what we checked"; it says the
actions draw on competitors' websites/reviews only when approved evidence recommendations exist
(`evidence_layers`). Actions are page 7, delivery page 8.

### Website and review evidence are required for every report

They power the recommendations even where a report does not print them. In step 5 each missing layer
(`website`, `reviews`) must be added in step 4 or explicitly waived by the reviewer
(`reviewer_decisions["evidence_waivers"]`, with the reason); completing the review, and generating,
are blocked otherwise. Waivers are disclosed in the report's methodology.

### Recommendations from the evidence (reviewer-approved)

Recommendations are grounded in what was saved for the client and for the businesses the AI actually
recommended ("leaders", `src/evidence_analysis.py`, at most `MAX_LEADERS`), never written per business.

- Layers: website (13 baseline checks on saved audit pages), propositions (the owner's priorities,
  covered or not on saved pages), reviews (keyword themes; observations only, never client actions).
  A layer that cannot run is reported as such; unreadable = unknown, never a gap.
- Reviews and website text never change AI-visibility counts and are not shown at that stage.
- Every candidate carries evidence (business, page, read date), confidence, prevalence (n of N leaders)
  and a `hygiene` flag; schema is housekeeping ("no evidence that it changes AI answers").
- The reviewer must include or leave out every candidate before "Complete report review" succeeds;
  wording of an action can be edited (numbers and evidence cannot). Decisions are saved in
  `reviewer_decisions` (`recommendation_decisions`, `approved_recommendations`, `recommendation_basis`),
  so no schema change.
- LS: verified findings first, then approved actions (with a "Why" line), then topic checks, then the
  generic consistency check. RP: approved actions get all 10 fields, cite `A1` (website comparison, lists
  every business, date and URL) and `INVENTORY`; review observations become gaps citing `A2`.
- With nothing approved both reports are unchanged.
- Known limits: audit and review profiles are generic across business types (coworking review themes are
  hospitality-derived); review themes are keyword heuristics; competitor review text needs a paid scrape.

## Operator workflow state

`report_audit_revisions` is the durable, append-only record of a report project. It holds
the owner brief (`known_for`, `desired_searches`), the attached benchmark run, evidence
states and reviewer decisions.

`st.session_state` is browser-session-only. It does not survive a reopened tab, an app
restart or a session timeout.

Do not source a report-critical input from `st.session_state` alone. Always reload it from
the latest durable revision and treat session state as a cache.

This rule exists because AI Visibility previously read the owner's priority questions only
from session state. A new browser session silently fell back to generic generated prompts
and still allowed a paid benchmark to start, producing a report that measured the wrong
questions. See `load_durable_owner_brief` in `app/pages/8_AI_Visibility.py`.

Specifically:
- A paid run must not start when a saved brief exists but none of its questions are selected.
  Offer to reload the owner's questions, or require an explicit opt-out.
- `ACTIVE_REPORT_PROJECT_KEY` is a navigation convenience for handoffs between pages. It is
  not a source of truth, and must not gate a correctness guard.
- Derive report status from `report_journey()` in `src/report_generator_readiness.py` rather
  than reimplementing readiness rules per page.

### Cache invalidation is scoped, not global

`st.cache_data.clear()` with no arguments clears every `@st.cache_data` function on every page of
the whole app, not just the one that called it. This page used to call it after every single save
(owner brief, name matches, type wording, evidence collection, review review-completion — about
16 call sites), which on every one of them re-fetched the entire business list (a `lateral` join)
and every other business's cached evidence, for changes that touched neither. Use
`clear_revision_caches()` after any save that appends a new `report_audit_revisions` row, and
`clear_evidence_caches()` after saving website pages or review text; `load_businesses.clear()`
only after a business is actually imported. Add a new site by asking which specific loaders the
save could actually make stale, not by reaching for the global clear.

`analyse_evidence` (the website/proposition/review comparison) is real computation over several
businesses' saved pages and reviews, not a lookup — it used to run uncached, so it reran on nearly
every widget interaction (Streamlit reruns the whole script on almost any click). It's called
through `load_analysed_evidence`, `@st.cache_data`-wrapped on its actual inputs; correctness holds
because those inputs (audits/pages/reviews from `load_evidence_frames`, `existing_decisions` from
an uncached `get_latest_report_audit`) are themselves always fresh or properly invalidated, so a
genuine change naturally produces a different cache key rather than needing its own explicit clear.

### Switching between two saved configurations for one business

`get_latest_report_audit` always returns the single latest revision, and `save_owner_brief_revision`
resets `benchmark_run_id` and `reviewer_decisions` on every save — so a business that genuinely needs
two independent tracks (for example WRAP's coworking audit and a later nursery-audience audit) cannot
just have its brief edited in place without losing the other track's saved review decisions from view.
Nothing is destroyed (revisions are append-only), but there was no way back to an earlier one.

`list_report_audit_revisions` / `restore_report_audit_revision` (`report_audit_repository.py`) fix
this: restoring copies an earlier revision's fields into a new one exactly as they were, including its
`reviewer_decisions`, so switching between two configurations never requires redoing step 5's review
work. The page offers this in step 1 only when a business has more than one saved revision.

### A completed AI Visibility run can be reused without paying again

`finalise_run_from_results` gives a run `status` of `completed`, `partial` (some calls missing, failed
or truncated) or `failed`. The report generator's own step 3 only calls `attach_benchmark_revision`
after a fresh run reaches `completed`; if it finishes `partial` it raises before ever attaching, and
points the reviewer at the specialist AI Visibility page's "Resume/retry N incomplete call(s)" (cheap:
only the missing calls, not the whole run). That resume finishes the run but still never attaches it —
there was no way back to the report generator without starting over and paying for everything again.

Step 2 now offers "Use an already-completed AI Visibility run instead" whenever this business has a
`status = 'completed'` run that isn't the one currently attached (`evidence["completed_runs"]`, already
loaded for the readiness table). Picking one and attaching it calls `attach_benchmark_revision` with no
new paid calls. This also covers any other completed run for the business that was never attached in
the first place.

### Adding a named competitor mid-review does not reset the review

`save_owner_brief_revision` deliberately resets `benchmark_run_id` and `reviewer_decisions` on every
save, because any change to `known_for`/`desired_searches` could invalidate what was already measured
or matched. A client naming one more competitor after the review is under way is a normal, common
request (a client can feel their input was ignored if their named competitor is never shown), but it
was going through that same reset — losing every name match, approved recommendation and evidence
waiver already done, for a change that does not actually affect what was measured.

`save_owner_competitors_revision` is a separate, narrow save: it replaces only `owner_competitors`,
keeps `benchmark_run_id` and `reviewer_decisions` exactly as they were, and clears only
`reviewer_decisions_complete` (the new name needs its own match). Offered at the top of step 5, so a
newly named competitor is immediately available for the name-matching below it in the same page load.
An owner-named competitor already gets a guaranteed place in the comparison set even at zero AI
recommendations (`select_comparison_set`'s owner share) — this is what actually forces a client's
named competitor to appear; the caption near it saying names "do not determine which businesses
appear" was stale and has been removed.

## Business taxonomy groups

`business_features.primary_group` is set directly from `classify_groups` (`feature_extraction.py`)
at import time — its keys (`bars_pubs`, `coffee_cafes`, `hair_services`, `beauty_wellness`,
`restaurants`, `nightlife_entertainment`, `workspaces`, `cleaning_services`, `childcare_nurseries`,
`building_trades`, `saunas`, `other`) are the *real* values stored for a business, defined in `src/taxonomy.py`
(`GROUP_LABELS`/`GROUP_RULES`).

**Wording and catchment follow the stored groups (fixed 7 October 2026).** `client_summary/actions.py._GROUPS`
(built-in wording) and `report_competitors.LOCAL_WALK_IN_GROUPS` (the tight 3-mile catchment) once used
only informal names (`"coworking"`, `"salon"`, `"hair_beauty"`, ...) that no stored business has, so
nearly every report silently got the general wording and the wide catchment. Both now list the real
`primary_group` keys first and keep the informal names for saved briefs and fixtures.
`tests/test_real_group_wording_and_catchment.py` names every stored group with its wording and
catchment, and fails when a group is added to the taxonomy without that decision. Deliberately left on
the general wording and wide catchment: `nightlife_entertainment`, `saunas`, `other` (and
`childcare_nurseries` for wording). A saved report keeps its reviewer-chosen radius and any
reviewer-approved drafted wording; a report re-rendered without drafted wording picks up the built-in
wording for its group.

A listing that hides its address (a service-area business) arrives from Outscraper with no city or
address and placeholder coordinates far from the UK. `classify_location` treats such a position as
unknown rather than reporting every competitor as hundreds of miles away; the owner's stated service
areas then decide who is local.

A business already imported before a new group like `childcare_nurseries` existed keeps its old
`primary_group` (import-time classification is not retroactive); Data Admin's "Rebuild business
features" reprocesses every stored raw record through the current rules and fixes this.

## Business identity rules

Google Place ID is the canonical local-business identifier across the application.

Do not introduce name-based identity where a Place ID exists.

Unmatched AI Discovery targets are the established exception: they use a synthetic identity in the form `discovery:<run UUID>` until they can be resolved to a canonical Google Place ID.

`raw_outscraper_locations` preserves historical raw import snapshots.

`business_features` is the derived/current entity layer and should contain one current feature record per Place ID.

When reading current raw business attributes such as website, category, type, subtype, ratings, or raw metadata, use the latest raw row for that Place ID, normally ordered by:

`created_at DESC, id DESC`

Do not assume there is only one raw row per Place ID.

### The report target under a shorter name

AI answers often use a shorter brand name than the Google listing ("WRAP" for
"WRAP- Coworking, Meeting Rooms & Offices"). The directory only matches variants of the
full listing name, so those answers stay unresolved and the target is credited with
nothing, which can produce a false "did not appear" headline.

Do not fix this by automatically upgrading unresolved names. `src/report_identity.py`
finds look-alike unresolved names. The reviewer confirms or rejects each one in step 5 of
the report generator, and the decision is stored in `reviewer_decisions`
(`confirmed_target_names`, `rejected_target_names`), so no schema change is needed.
Confirmed names are credited through `slot_adjudications` and disclosed in the report's
methodology. Generation refuses to run while a look-alike name is undecided.

The client itself gets two wider tests that no other business gets (`client=True` in
`find_possible_target_names`, set by `plan_subjects` for the target only): a name starting with
the same non-generic first word as the listing, however short, and a name that matches the
client's own website address once its spaces are removed. They exist because the listing "UDR
Properties" (website udrcleaning.co.uk) was recommended as "UDR Cleaning" in 6 of 72 answers on
12 October 2026 and reported as "0 of 72": "UDR" is under the four-letter minimum of the general
tests, so the reviewer was never asked, and the name was offered only against "Pure Cleaning".
Both tests only add a question for the reviewer. The first-word test also applies to the
competitors the owner named (the same report showed "Seb-services Ltd" at 0 of 72 while
"Seb-Services Cleaning Ltd" sat unmatched in 7 answers); the website test is the client's only.
Keep them off the other comparison businesses: there they would flood step 5 in a market where
many names share a first word.

### Finding the business, or being told it is not there

The report generator opens on a search box (`src/business_lookup.py`). It matches the name,
then the town or address, and a pasted Google Place ID matches exactly. If nothing matches, the
page says so plainly, suggests near misses ("did you mean"), explains how to add the business,
and stops. Suggestions are never treated as a match. Reports need a verified Google Place ID,
so a business must be imported first.

- Adding a business is Data Admin's **1. Import business data** (an Outscraper `.csv`/`.xlsx`
  with `place_id` and `name`). That import builds the business's features itself and clears the
  page cache, so the full "Rebuild business features" in section 2 is not needed for a normal
  import.
- The full rebuild **is** the right tool for one specific case: retroactively reclassifying
  businesses imported *before* a taxonomy rule existed for their type (see "Business taxonomy
  groups" above — this is how `childcare_nurseries` was backfilled onto nurseries imported
  earlier). Used for exactly that in this project with no observed problem. It is still the step
  with a suspected-but-unconfirmed defect noted under "Known code-quality observations"
  (possible stale-snapshot ordering across repeated imports of the same business), so do not
  reach for it casually — but it is not off-limits, and reclassification is what it is for.
- The search is kept in `REPORT_SEARCH_KEY` while the operator is in Data Admin, which shows a
  way back to the report generator when a search is waiting. The console clears it when a report
  is started or opened, so a stale search cannot hide the project being opened.
- Not built: fetching a business directly from Outscraper by name. It costs money per record
  and writes to the database, so it needs explicit approval, the £7.50 ceiling and a
  confirmation step. Keep the manual import as the fallback if it is added.

### Location of a run

The AI platforms search as if the customer is in a stated place. `resolve_run_location`
(`src/report_competitors.py`) uses the owner's service areas, then the business's own city,
and there is deliberately no default: an empty result blocks the run. A wrong location
silently skews every result, and the page once defaulted to "Brighton and Hove" for every
business. Do not reintroduce a default. `src/llm_providers/` still contains that fallback for
callers that pass no location; the report generator never does.

### Comparison set, name matching and reviews

- **Eight businesses in all**: the client plus up to `MAX_COMPARISON_BUSINESSES` (7) others. This is
  the RP's comparison/cohort set (also what step 4's evidence collection and the RP's market table
  use), mixing the owner-named competitors (up to four, first) with the most visible businesses in
  the AI answers (`select_comparison_set`). An owner-named business the AI never recommended is
  still offered and scores zero; do not filter it out. This is a separate list from the LS's own
  page 4 (`MAX_NAMED` = 8, named competitors) and page 5 (`MAX_VISIBLE` = 9, most visible) described
  under "Client summary (LS): nine pages, two on competitors" above — same underlying data, sized
  independently, so "page 4" means different things in the RP and the LS.
- **Names must be matched by a person** (`src/business_matching.py`). The owner's words ("PLATF9RM"),
  Google's listing name and the AI's short forms are three names for one business, so a competitor is
  under-counted and shown as an unverified stranger. Step 5 asks, for each owner-named competitor,
  which database business it is (or "not in the database"), and asks about every AI name that may be
  the same business as the client, an owner competitor or a comparison business. Suggestions are
  labelled; nothing is credited until decided; one name can never be claimed by two businesses.
  Decisions live in `reviewer_decisions` (`owner_competitor_places`, `name_links`, plus the earlier
  target keys). A competitor with no database record is counted as one named, unverified group.
  Generation refuses while anything is undecided. Missing a match is the harmful error, so
  similarity errs towards flagging (`find_possible_target_names` also flags names that share most
  of their words); an extra flag costs a click.
- **Reviews do not drive the AI counts.** The AI platforms answer without reading reviews. Saved
  review text is supporting evidence only: the counts in Appendix D and any quotations chosen.
  The page and Appendix D show "Google reports N reviews" (from the saved listing's `reviews` and
  `rating`) beside what was saved and analysed, for every business in the report, so a sample is
  never mistaken for the total. Unreadable listing values become "Not recorded", never an error.

### Lessons from the first real WRAP run

The first live run failed and showed three things that stub-data tests had hidden. Keep them true.

- **The summary condenses before it refuses.** `render_pdf` tries four levels: single-line names
  (the target keeps its short name), tighter spacing, inline sources, and dropping one optional
  explanatory paragraph. Type is never made smaller and nothing is clipped; it stops only if every
  level fails. Real data is wordier than demonstration data, so `tests/wrap_fixture.py` holds that
  run's numbers and `tests/test_client_summary_fit.py` checks every business type against every
  finding combination with long labels. Tile and label fitting must be measured, never estimated.
- **A suggested link must be conservative.** `suggest_priority` scores each owner priority on the
  words no other priority uses, treats "co working" as "coworking", and returns nothing unless one
  priority clearly wins. A word shared between priorities ("working", "space") once linked two of
  WRAP's questions to the wrong priority, which hid a 9-of-9 result from Coworking in a client
  report. Suggestions are labelled as suggestions on the page. Wrong links are worse than none.
- **Every question is shown on its own.** Grouping by priority is a summary, never a replacement:
  the full report has an "Each question on its own" table, and the summary shows one bar per
  question, using the question's own wording unless a priority is tested by exactly one question.
  Wording must not overstate: a tie is "level with", never "the most".

### Reviews completed before these checks existed

A review saved before names and priorities were confirmed is flagged at the top of step 5 with
exactly what is missing, and Generate in step 6 is paused with the same list, so nobody clicks
into an error. The reviewer makes the choices in the form and completes the review again; only
then can either report be generated. The assembler still refuses undecided look-alike names as a
backstop, and the page turns that refusal into a plain message. Do not remove either guard, and do
not auto-confirm names to skip the step: whether an answer name is the client is a human decision.

### Question-to-priority links and comparison evidence

The owner's priority services and the tested questions are written separately, so
`src/report_priorities.py` links them. Step 5 of the report generator suggests a link from
shared wording, and the reviewer confirms each one. Links are stored in `reviewer_decisions`
(`question_priority_map`) and turned into the report's service groups. A priority with no
question is "Not tested", never a zero. Do not remove the completion gate: without links the
report shows "coverage not mapped" for every priority.

Step 4 collects website and review evidence for the target only, because the comparison set
is chosen afterwards. Step 5 therefore shows the comparison businesses' evidence and can
crawl their websites. Reviews for them go through the review tools, which apply the cost ceiling.

## Multi-platform review ingestion (Yelp, TripAdvisor)

`app/pages/7_Review_Insights.py` has a "Which review platforms would you like to get reviews
from?" checkbox selector (Google on by default, Yelp/TripAdvisor off) gating three independent
"get reviews" sections. Google's section is the original code, unchanged, just now conditional -
if you're touching it, the reindent that made it conditional was mechanical (a script added one
indent level to the whole block; the logic is byte-identical to before Sprint 1).

Yelp and TripAdvisor are pulled by page URL, not Google Place ID - neither platform's Outscraper
response carries one. `business_platform_links` (a small table, `google_place_id, platform,
external_url`) holds the confirmed URL for a business on a platform. Nothing matches this
automatically: a person finds the business on Yelp/TripAdvisor themselves and pastes the URL in,
the same manual-confirmation spirit as `competitor_relationship_reviews`. A review result that
can't be matched back to a saved URL is dropped, not guessed at (`_match_query_url` in
`outscraper_reviews.py`). `load_platform_links` is `@st.cache_data(ttl=60)` (a real bug shipped
briefly without this decorator - `.clear()` on a plain function raised `AttributeError` the first
time "Save links" was clicked, fixed 2026-09-28); after a save, only `load_platform_links.clear()`
is called, not a blanket `st.cache_data.clear()`, per the scoped-invalidation convention above.

**This exact mistake shipped twice** - a second, redundant `get_review_counts.clear()` (that
function was never `@st.cache_data`-decorated at all) crashed the post-import cleanup step with
the same `AttributeError`, immediately after `import_reviews` had already committed - so the
crash looked like the import failed when it had actually already succeeded. Fixed by deleting the
call rather than decorating the function (a `st.cache_data.clear()` blanket clear already runs
the very next line, making the scoped call pure dead weight). Lesson for next time touching this
file: before shipping any new `<name>.clear()` call, grep the target function's own definition for
`@st.cache_data` first - don't assume it's cached by analogy with a similarly-named function
elsewhere in the page.

Both platforms' Outscraper endpoints were confirmed against Outscraper's own Python client source
(github.com/outscraper/outscraper-python), not guessed: Yelp is `/yelp/reviews`, TripAdvisor is
`/tripadvisor-reviews` - note the URL shapes differ. Outscraper does not publish response field
names for either, so the first shipped version of `flatten_yelp_reviews_response` /
`flatten_tripadvisor_reviews_response` guessed a Google-Maps-style shape (a per-business wrapper
holding a `reviews_data` list) - wrong, and it silently matched nothing rather than erroring, so
the first real Yelp pull (2026-09-28, Ciscos Karma) came back "successful, 0 reviews imported."

**Confirmed real Yelp shape** (via the page's debug expander, not guessed): a flat
`[[review, review, ...]]` - no business wrapper at all. Each review dict carries its own
`query` (the submitted URL) and `business_name` directly, plus `review_rating`, `review_text`,
`timestamp` (unix), `review_id` (Outscraper's own stable id), `author_title`, `author_id`,
`author_reviews_count`, and `owner_reply`/`owner_reply_timestamp` (not `owner_answer` - easy to
get wrong by analogy with Google's naming). No per-review permalink field exists; only
`author_link` (the reviewer's profile, not the review). Fixed by replacing the Google-style
`_iter_places` traversal with `_iter_review_dicts`, a shape-agnostic walker that recurses through
whatever nesting is there and picks out any dict with review-shaped fields (`review_text`, or
`text` + `rating` together) - so it doesn't assume a wrapper exists OR doesn't exist. Matching a
review back to a business is now per-review (`_match_query_url`, checking `query` first) rather
than per-wrapper, since `query` lives on every review row, not once per business.

**Confirmed real TripAdvisor shape** too (2026-09-28, same debug expander): also a flat
`[[review, review, ...]]`, same convention as Yelp, but with real differences that were worth
catching before assuming Yelp's field names carried over:
- **No business name field at all.** `flatten_tripadvisor_reviews_response` requires
  `place_id_to_name` (the name the caller already knows, threaded from `7_Review_Insights.py`'s
  `candidate_names` through `current_request["place_id_to_name"]`) - without it every row's `name`
  is empty and `normalise_review_frame` drops all of them, reproducing the original "0 imported"
  bug for a different reason. Covered by
  `test_without_place_id_to_name_every_row_is_invalid_not_silently_empty`.
- `rating` is the **business's overall rating**, not this review's own - `review_rating` is the
  one to use. Easy to get backwards; both are present on every row.
- The owner reply lives under `owner_response`/`owner_response_date`, not `owner_reply`/
  `owner_answer` (Yelp's naming, which doesn't carry over).
- TripAdvisor DOES give a genuine per-review permalink (`review_link`) - Yelp does not.
- No sub-ratings field was present in the real sample (no Food/Service/Value breakdown) - the
  `sub_ratings` fallbacks stay in the code for a response that does include them, and are simply
  None otherwise; harmless, not a guess that needs revisiting.

Yelp's `place_id_to_name` fallback is defensive only (its real payload does carry `business_name`
already) - both flatten functions take the parameter now for a uniform call site, even though only
TripAdvisor actually needs it.

`business_reviews.review_rating` stays a plain 1-5 int for both new sources (Google, Yelp and
TripAdvisor are all native 5-star scales) - no rating normalisation was needed this sprint.
`sub_ratings` (jsonb) carries TripAdvisor's Food/Service/Value sub-scores, when a response has
them; `platform_rating_scale` / `platform_rating_raw` exist on the table for a future non-5-star
source but are unused so far.

Checkatrade was scoped and explicitly parked (2026-09-27): it runs an active Cloudflare bot
challenge (`cf-mitigated: challenge`), not just client-side rendering, so a self-built Playwright
scraper would mean deliberately engineering around their anti-bot defences - not something to
build. If it's revisited, the options are a paid scraping vendor that already handles
Cloudflare-protected sites (shifts the ToS risk the same way Outscraper already does for
Google/Yelp/TripAdvisor), or manual lookup per client as needed for now.

Read-only inspection on 2026-10-01 confirmed the live database already has the review-source
fields from sql/005 and `business_platform_links` from sql/006. Do not reapply migrations on
the basis of the older local note. Schema changes still require explicit user approval.

### Review platform collection coverage

Missing stored review text never establishes platform absence. `src/review_coverage.py`
separates linked profile identity from collection completion: `not_checked` has an unknown
found count; `checked` records N usable sampled text reviews, including an explicit zero.
Confirmed `business_platform_links` supply identity URLs, not collection completion.
Operators can record a dated, explained empty check in the report generator. It is saved in
the existing append-only reviewer revision JSON as `review_platform_checks`; calculated
per-business/source coverage is captured in `recommendation_basis.review_platform_coverage`.
Checks of replaced profile URLs do not establish coverage for the replacement.

`evidence_analysis._platform_presence_candidates` now emits collection **findings**, never
listing-building actions or optimization scores. Existing `reviews:platform-*` approvals
need re-review before generating a new generic report; issued snapshots and legacy fixtures
remain unchanged. See `docs/proposition-evidence-implementation-plan.md` for the broader plan.

### The evidence pages are shelved (7 October 2026)

Rob shelved the evidence layer's operator pages until a client pays for a progress check: they were
ahead of the business and confusing in the app. Client Evidence, Evidence Foundations, Evidence
Review, Positioning, Focused Monitoring and Evidence Research now live in `app/shelved_pages/`, which
Streamlit does not show. Their code in `src/`, their stores and their saved data are untouched and
their tests still run. To bring one back, `git mv` it into `app/pages/` and restore its link on the
home page. Do not extend this layer (vocabulary, name confirmation, Increment F) without Rob asking.
The sections below describe it as built.

### Evidence foundations (Increment A schema applied; merged PR #15)

`src/proposition_catalog.py` resolves existing `ai_visibility_runs.target_propositions`
and confirmed question mappings; it never invents historical intent. `review_profile_metrics.py`
separates published metrics from sampled text. `measurement_panels.py` fingerprints exact
configuration; optional `ai_measurement_waves` stores new run/panel/series metadata in the
creation transaction. Different core/focused panels and unknown served versions cannot be
silently compared. The read-only Evidence Foundations page exposes missing provenance.
Rob explicitly approved application on 1 October 2026. The four stores from
`sql/20261001124625_evidence_foundations.sql` are **applied** to Supabase. Verification found
inherited service-role ALL grants; `sql/20261001160431_evidence_foundation_service_permissions.sql`
was applied to enforce the same approved SELECT/INSERT-only design. Do not reapply either file.
See `docs/evidence-foundations-increment-a.md` for live migration versions and validation.
No legacy backfill or profile-history writes happen automatically. Rob approved committing/pushing
the feature branch and opening a PR; do not confuse that approval with merging or further DDL.

### Public evidence matrix (Increment B preview)

`src/public_evidence_repository.py` reads existing source records in a repeatable-read,
read-only transaction; `public_evidence_matrix.py` creates versioned projections with source
IDs, dates and hashes. The Evidence Foundations page separates collection, fact comparison
and unapproved proposition candidates. Exact phrase matches/polarity hints are `REVIEW_REQUIRED`,
never approved support; whole-review stars are ignored. Candidate source counts are not
substantive breadth. Google is a comparison source, not canonical truth. Capped text cannot
prove a missing/conflicting contact value, and MISSING is scoped to saved readable text.
The hashes do not make mutable existing source records an immutable archive. The durable B layer
below preserves copies and reviewed decisions; the preview alone must not freeze new report/research
evidence. See `docs/public-evidence-matrix-increment-b.md`.

### Durable evidence (Increment B schema applied; merged PR #16)

`public_evidence_archive.py` preserves saved-source payloads/catalogue/projections and validates
content hashes. Archive time is not retrieval time. `public_evidence_archive_repository.py`
has explicit writers only: atomic capture/observations, serialized append-only review revisions,
and actual completed collection outcomes. Support needs confirmed identity/origin and a reviewer
explanation; wholly uncertain evidence keeps unknown breadth. Syndicated claims do not add breadth.
The new Evidence Review page stops before write controls when its migration is missing; loading
either page never writes. QA must mock every write/control or remain read-only. The four-table
`sql/20261001174111_public_evidence_archive.sql` is **applied**, following Rob's explicit approval
on 1 October 2026 (live version `20261001204207`, name `public_evidence_archive`). Do not reapply
the local artifact or automatically archive historic data. Live read-only QA confirmed empty B
stores, unchanged legacy counts/tested intents, RLS and SELECT/INSERT-only service grants.
No archive, review decision or attempt was written during deployment. B merged as PR #16
(`c28c1af`). Rob separately authorised the Cisco/Wild Flor pilot on 1 October and resumed it on
2 October: two exact saved-source captures and 112 observations are now archived; decisions and
attempts remain empty. Provisional Codex assessments are not human approvals. See
`docs/durable-public-evidence-increment-b.md` and `docs/evidence-pilot-2026-10-02.md`.

### Positioning and actions (Increment C applied; merged PR #17)

`positioning_triangulation.py` reads immutable B evidence/latest decisions, saved owner priority
labels and A's confirmed question links. Unknown owner intent/test coverage/review evidence stays
unknown. The versioned adjustable rules count distinct customer source records, never repeated
excerpts, owner/syndicated copy, stars or independent people. Suggestions are provisional and
not demand, ranking factors or causes. Unresolved labels are not fuzzy-mapped or auto-added.
The new Positioning page loads read-only. `interventions.py` validates downloadable action drafts;
`intervention_repository.py` appends revisions explicitly with stale-edit protection. Unknown
effort/baseline series and actual implementation dates/completion evidence remain separate.
Existing approved report actions are links, not copied approvals; reports/golden snapshots are
unchanged. Rob merged PR #17 (`006af7c`) and explicitly approved the named C migration on
2 October. `sql/20261002085635_positioning_interventions.sql` is **APPLIED** as live version
`20261002093735`, name `positioning_interventions`. Its historical DRAFT header is retained;
do not reapply it. Read-only verification confirmed RLS/SELECT-INSERT-only service grants,
both guards and enabled save controls for Cisco/Wild Flor. The action table remains empty;
no human excerpt approval or action was invented for QA. This approval does not cover further DDL. See
`docs/positioning-triangulation-increment-c.md`.

### Focused monitoring (Increment D; merged PR #18)

`focused_monitoring.py` projects exact linked recommendations onto a frozen family/provider/cohort
grid; unknown identities/models and incomplete answer plans cannot supply a strict comparison.
The existing A wave settings store the independent cohort/family mapping. `14_Focused_Monitoring.py`
loads read-only and separates prepare/export from explicit owner-agreed paid execution/retry.
No new schema, scheduler or snapshot freeze is involved. `core_run_filter` keeps focused waves out
of main Visibility/report benchmark selectors, while historical exact run loading stays available.
Provider metadata now preserves observed search markers separately from configured mode/citations;
absence remains unknown. Contextual change is target delta minus median eligible comparator delta,
never causal. Selected saved-source dates, bundles/overlap and unknown implementation dates stay
visible. See `docs/focused-monitoring-increment-d.md`. Human pilot approvals/owner facts are not
invented by QA, and no paid wave has been run as validation.
Rob separately supplied five Wild Flor owner search goals on 2 October; they were explicitly
recorded verbatim as owner-brief revision 1 (`ddf8a676-17df-47a8-824a-a11915d1a957`), with no benchmark
attached or reviewer approval. The previous wine/private-dining run context is not substituted for
those goals. New priority labels remain unresolved by the starter catalogue. See the pilot record.

### Internal research (Increment E)

`research_evidence.py` projects saved focused cohorts with dated profile/sample/support features.
Late archives or review decisions cannot become historical exposure; missing/stale/uncertain values
are excluded from associations, not imputed as zeros. Legacy raw profile records remain mutable
and are disclosed as such. `research_evidence_repository.py` batches bounded reads in a read-only
repeatable-read transaction. `15_Evidence_Research.py` provides distributions, scatterplots and
Spearman associations within compatible strata, with business-cluster intervals only when coverage
permits. Counts reuse D, including independent zero-appearance businesses. No paid calls, writes,
schema changes or client ranking-factor claims. See `docs/research-evidence-increment-e.md`.

### Which review platforms were checked, and why, is now visible in the LS (page 9)

Before 2026-09-29, Yelp/TripAdvisor reviews were already silently pooled into the LS's "Customer
review evidence" page (`source` has always been selected by the query in
`poc_audit_assembler.py`'s `_freeze_reviews`, and carried through `freeze_review_set` -
`REVIEW_EVIDENCE_FIELDS` already included it) - but nothing on the page said so. A reader had no
way to know more than Google had been checked. Per rob (2026-09-28): the story is not "as many
reviews from as many sources as possible," it's that each platform is checked for a specific,
named reason tied to how AI assistants actually ground answers, and that coverage is expected to
grow over time as new sources become relevant.

- `src/client_summary/reviews.py`'s `build_review_summary` now tallies each business's reviews by
  `source_counts` (a dict), and returns `target_platforms` - the sources the **target** business
  itself has saved reviews on, ordered by `PLATFORM_RATIONALE` (Google always first, regardless of
  which source happens to have more reviews for that business). Comparison businesses' own mixes
  aren't used to decide which platforms to explain - the callout is about what was checked *for
  the client*.
- `PLATFORM_RATIONALE` (same module) is the reviewed wording per platform - deliberately generic
  ("Yelp review data also informs other AI assistants, including ChatGPT") rather than citing
  specific unverified partnership claims or stats, since this reaches an actual client and hasn't
  been independently fact-checked beyond rob's own steer.
- `src/client_summary/pdf.py`'s `render_reviews` adds a `page.callout('WHERE THIS EVIDENCE COMES
  FROM', ...)` box (same visual pattern as page 1's recommended-action callout) whenever the
  target has any saved reviews at all - including the single-platform case, so a Google-only
  report still gets the "deliberate audit" framing, not just multi-platform ones. The "Text
  reviews" table cell shows a plain count when only one source is present (unchanged from before),
  and adds a per-platform breakdown - `"69 (Google 63, Yelp 3, TripAdvisor 3)"` - only once a
  business genuinely has more than one.
- A review record with no `source` field at all defaults to Google rather than being dropped or
  miscounted - defensive, since in practice every `business_reviews` row has always had one.

## Mentioned vs. recommended (LS page 9, always present)

"Recommended" (in a numbered list) and "mentioned" (named anywhere in the answer) are genuinely
different signals - a business can be named repeatedly without ever being one of the AI's active
picks. Every existing count in this codebase (`appearances`, `recommendations`, `select_leaders`,
market share, "leaders" for the website/review comparison cohort) has always meant recommended
only. This feature is **additive**: mentions surface alongside those numbers, nothing about what
they've always meant changes. Per rob (2026-09-29): "leaders" stays recommendation-based - a
mention alone is too weak a signal to build a comparison cohort on.

**The data was already there, unused.** `ai_visibility_analysis.analyse_visibility_response`
(scan time) already computes `target_mentioned`/`target_recommended` independently per response -
`find_name_position` checks the raw text for the business's name anywhere, `find_recommendation_position`
separately checks for a numbered-list appearance. These are real `ai_visibility_results` columns,
already selected via `select r.*` everywhere `build_recommendation_records` is called, and already
carried into every frozen response's `parser_reconciliation` block (`persisted_target_mentioned`/
`persisted_target_recommended`) via `freeze_ai_response` - which the RP's own consistency checks
already reference. `src/ai_recommendation_intelligence.py:target_mention_summary` reads
`parser_reconciliation` directly rather than re-deriving validity or the booleans a second time,
so it can never quietly disagree with the RP's own reconciliation.

**Deliberately target-only, not a per-competitor mention table.** `mentioned_known_businesses`
(the richer, per-answer breakdown covering every business, not just the target) is only reliable
for whichever competitor cohort was already selected *before* the scan ran - it is NOT a complete
picture for a business added to the database afterwards. `target_mentioned`/`target_recommended`
have no such gap (the target is always entry #1 in `known_businesses`, unconditionally, regardless
of cohort). A full per-competitor mention breakdown is real, flagged, follow-up work - it would
need a fresh `find_name_position` pass against the full business directory at report-generation
time (the same directory `build_recommendation_records` already resolves against), not a read of
the narrower scan-time snapshot.

**Wiring, all additive, no existing function's behaviour changed:**
`owner_services_report.build_owner_report` calls `target_mention_summary(responses)` and adds
`report["target_mention_summary"]` - nothing else in that function changed.
`client_summary/adapter.py` reads it into `metadata["mention_analysis"]`, alongside (not replacing)
the existing recommendation-based `questions`/`measured`. `client_summary/pdf.py`'s
`render_mentions` is **unconditional** (unlike the review pages) - every report has this data, so
`TOTAL_PAGES` moved from 8 to 9 and the review pages shifted from 9-11 to 10-12. Page 1 gets one
added sentence, shown only when `mentioned > appearances` (i.e. there's an actual gap worth
pointing at), pointing to page 9.

**RP finding, not yet fixed:** `poc_audit_pdf.py`'s own headline already computes
`max(visibility["mentions"], visibility["recommendations"])` and labels it just "appeared in X of Y
AI responses" - silently using whichever number is larger without saying which one it is. The RP
already has both figures validated and available (`_validate_cross_evidence` cross-checks
`visibility["mentions"]` against frozen evidence already); it just isn't shown split out the way
the LS's new page 9 does. Flagged to rob, not built - `poc_audit_pdf.py` uses absolute-position
reportlab canvas drawing (`_card`/`_label`/`_paragraph`), a different and more manual rendering
style than `client_summary/pdf.py`'s cursor-based `Page` class, and deserves its own care rather
than folding into this pass.

## Database safety

Do not apply changes to the Supabase/PostgreSQL schema without the user's explicit approval.

If a requested feature requires a schema change, explain why it is required and ask for approval before applying it.

Do not invent or silently apply SQL migrations.

Before changing persistence logic:
1. inspect existing repository/query behaviour;
2. preserve historical raw-data semantics;
3. preserve existing table relationships and keys.

If a required schema detail is unknown, first investigate it through safe read-only sources such as existing repository queries, `information_schema`, PostgreSQL catalog metadata, or available Supabase metadata. If it remains unknown, stop and ask for the schema rather than guessing.

Do not delete or truncate production data during QA.

## Secrets and external services

Never print, expose, commit, or rewrite secrets.

Local secrets may be supplied through ignored `.streamlit/secrets.toml` files or environment configuration such as an ignored `.env` file. They must remain ignored by Git.

External services include:
- OpenAI
- Anthropic
- Gemini
- Outscraper
- Supabase/PostgreSQL

Do not trigger paid API calls during QA unless the user explicitly authorises them.

Preserve the default application-side Outscraper cost ceiling of £7.50 unless the user explicitly asks to change it.

Preserve manual CSV/XLSX import fallbacks when adding direct API integrations.

## AI measurement semantics

Current AI Visibility / Discovery testing is primarily a model-memory benchmark unless explicitly implemented otherwise.

Do not describe observed website/review differences as proven AI ranking factors.

Use language such as:
- observable difference
- evidence-backed opportunity
- client-controllable action
- correlation / comparison

Do not claim causality unless directly supported.

Share of Recommendation and related metrics should only use valid completed responses according to existing logic.

### How each AI tool is told the customer's location (fixed 10 November 2026)

In live-search runs the location (the owner's service areas, else the business's city) reaches each tool differently:
ChatGPT through its search tool's `user_location`; Gemini as "Customer location: …" in the request text; Claude
through its search tool's `user_location` **and**, since 10 November 2026, "Customer location: …" appended to the
system instruction. The search-tool setting alone only steers Claude's searches: Authentic Stone's 8 November runs
asked place-less questions ("Recommend a place to buy marble tiles") and Claude recommended Home Depot and Lowe's in
34 of 36 answers. Every earlier business named its town in the questions, which hid the gap. Claude results from runs
before this fix whose questions name no place should not be used in a UK report. Any change to how location is
passed must bump `REQUIRED_SEARCH_VERSION` in `anthropic_provider.py` and the matching guards in the three paid-run
pages (and `EXPECTED_SEARCH_VERSION` in `src/report_runner.py`), so a running app reloads the provider instead of keeping the old one.

## Recommendation logic

Recommendation synthesis should remain evidence-driven and explainable.

Do not use an LLM to invent client recommendations where deterministic evidence logic already exists.

A competitor difference should not automatically become a recommendation.

Respect:
- business relevance
- evidence strength
- AI-leader prevalence
- client proposition relevance
- client controllability
- confidence

Preserve strengths and suppressed/non-priority observations where relevant.

## Change discipline

Make the smallest safe change that solves the requested problem.

Do not wholesale-rewrite working Streamlit pages to fix isolated bugs.

Before editing:
1. inspect the relevant files and data flow;
2. identify the likely root cause;
3. describe the intended minimal change.

Prefer modifying existing modules over duplicating logic.

Do not refactor unrelated code as part of a feature or bug fix unless the user explicitly asks for refactoring.

Preserve existing UI workflows unless the requested change requires altering them.

## Git workflow

Assume `main` is production-sensitive.

Before making code changes:
- run `git status`;
- ensure the worktree state is understood.

A colleague of the user (GitHub user `luissorela-web`) also has push access to this public repo
and merges PRs directly to `main` independently of this session — confirmed legitimate by the
user (2026-09-23), and their work has so far been competent and complementary (a stale-module
reload fix, requiring Claude to actually perform live search). Always `git fetch origin` and
compare against `origin/main` before pushing, even right after an earlier push in the same
session; do not assume `main` is where this session last left it. If it has moved, merge (not
rebase) the new commits in, rerun the full suite from a clean worktree, and only then push.

Do not push directly to `main` unless the user explicitly asks.

Prefer a feature/fix branch for substantive authorised code changes. Do not create or switch branches for read-only work unless the user explicitly asks.

Do not rewrite Git history.

Do not commit secrets or local environment files.

## Validation

For any Python code change, run at minimum:

`python -m compileall -q app src`

Also run:

`python -m pip check`

Where practical, run a local Streamlit smoke launch:

`streamlit run app/streamlit_app.py --server.headless true`

A single page can be executed headlessly, without a browser, using Streamlit's own
harness. This runs the real script against the configured database and reports any
exception:

`AppTest.from_file("app/pages/8_AI_Visibility.py", default_timeout=180).run()`
(from `streamlit.testing.v1`)

Keep this read-only: it renders the page, it must not be used to click import, rebuild,
save, delete, audit-run, review-pull or AI-run controls.

Do not trigger paid APIs as part of smoke testing.

The configured local database may be a production database. QA and smoke testing must remain read-only unless the user explicitly authorises mutations. Do not use import, rebuild, save, delete, audit-run, review-pull, or AI-run controls during routine smoke testing against an unconfirmed database.

For a targeted change, also run the narrowest relevant validation available.

If validation cannot be completed, state exactly what was and was not verified.

## Completion report

After making substantive changes, report:

1. root cause / rationale;
2. files changed;
3. behaviour changed;
4. validation performed;
5. anything not verified;
6. any manual deployment or SQL step required.

Do not claim success merely because code compiles.

For trivial documentation or similarly low-risk changes, keep the completion report proportional: summarise the files changed, the effective change, and any relevant validation or unverified items without forcing every heading above.

## Known architectural cautions

Be especially careful around:

- historical raw business imports;
- browser-session-only diagnostic cohorts;
- synchronous long-running AI/crawl work;
- fuzzy entity resolution;
- website crawling of JS-heavy sites;
- heuristic review sentiment/themes;
- hard-coded AI model identifiers;
- direct SQL embedded in Streamlit pages.

Do not address these opportunistically unless they directly affect the requested task.

## Known code-quality observations

Codex previously identified:
- `requests` is used directly but may only be installed transitively;
- `vertical_profiles.py` appears to contain two definitions of `get_profile_for_business`;
- `get_engine()` may create a new SQLAlchemy engine on every call;
- automated tests now exist under `tests/` and are run with pytest, so this earlier
  observation is resolved; run them with
  `env PYTHONPATH=<repo root> .venv/bin/pytest -q`;
- later migrations are stored in `sql/` (from `001_create_poc_audit_snapshots.sql`), but the original
  schema bootstrap is not;
- Data Admin's full feature rebuild reads all historical raw rows ordered by `source_row_number` and repeatedly upserts `business_features`; with multiple imports, this may not leave the latest `created_at DESC, id DESC` snapshot as the current feature record and should be investigated as a separate potential defect.

Treat these as backlog items, not automatic refactoring instructions.
