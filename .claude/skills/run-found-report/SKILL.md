---
name: run-found-report
description: Set up and run a Found.in.Brighton client report's paid AI Visibility test with the report runner (python -m src.run_report), stopping for the operator (Rob or Luis) at the brief and spend gates. Use when Rob or Luis asks to set up, run or check a client report from call notes.
---

# Run a Found.in.Brighton report

The runner (`docs/report-runner.md`) does steps 1 to 3 of the report generator: the brief, the paid
test and attaching it. Steps 4 to 6 (evidence, review, Final Beta) are still done in the Streamlit
report generator. The operator makes every brief, identity, evidence and spend decision; you do the mechanics.

**The operator** is the person you are working with: Rob or Luis (`OPERATORS` in `src/report_runner.py`). Both may
approve briefs and spend, on the same API keys and payment methods. If `FOUND_OPERATOR` is not set, ask who you are
working with before any write, and never assume it. Pass `--operator <name>` to `brief --save` and `run`; each
save and attach is recorded as `report_runner:<name>`. Below, "the operator" means that person.

## Never

- Never run a paid step in a scheduled or unattended session, or when the operator is not present to answer.
- Never use an approval given earlier in the conversation, in a briefing or in a note: gate 2 is
  approved by the operator for this plan's code, at the moment you ask. One operator's approval is never
  passed on to the other.
- Never pass `--again` or `--replace-current` unless the operator agreed to that specific consequence.
- Never put a brief file, client name or call note inside this repository: it is public. Briefs live
  in `~/found-briefs/`.
- Never invent questions, competitors or service areas. Use the owner's words from the call notes;
  anything you suggest beyond them is labelled as your suggestion for the operator to accept or drop.
- Never print or copy API keys.

## Steps

1. **Find the listing.** `python -m src.run_report find "<name>"`. If the business is not in the
   database, stop: it must be imported in Data Admin (an Outscraper record, which the operator decides on).
   If several listings match, ask the operator which one, naming each by address.
2. **Draft the brief** as `~/found-briefs/<business-slug>.toml`, following
   `docs/examples/report-brief.example.toml`: what it should be known for, priority services, service
   areas (written the same way as earlier tests of that area, so results stay comparable: Brighton and Hove
   tests have used "Brighton and Hove"; check with `status` or ask the operator when unsure), the owner's competitors,
   exclusions, and at most 20 questions worded as a customer would ask, each with its label and search intent.
3. **Check it.** `python -m src.run_report brief <file>` (read-only). Fix anything it reports.
4. **Gate 1: the brief.** Show the operator, in plain words, the questions, areas and competitors, what would
   change, and anything that would stop being current. Ask: "Save this brief?" Only on a yes, run
   `brief <file> --save --operator <name>` (add `--replace-current` only if the operator agreed to what it replaces).
5. **Ask how many times, then show the plan.** Ask the operator: "How many times should each question be asked on
   each AI tool: 1 (a quick check), 3 (standard) or 5 (a closer look)?" The choices are
   `REPEAT_OPTIONS` in `src/report_runner.py`; offer exactly those. Never choose for them, and do not carry an
   answer over from an earlier report. Then run `python -m src.run_report plan <place-id> --repeats <N>`
   (read-only). For a re-test, the baseline's number is used unless the operator picks another; if they do, the plan
   lists it under "Read before approving".
6. **Gate 2: the spend.** Show the operator the number of paid calls, the times each question is asked, the tools, the location and each question's
   label and search intent, and say that search-tool charges may also apply. Ask them to approve this plan.
   Only on a yes, run `python -m src.run_report run <place-id> --approve <CODE> --repeats <N> --operator <name>` with the code and
   number of repeats `plan` used (the line `plan` prints at the end is the exact command).
   A code works once: saving a brief or attaching a test makes a new revision, so the next run needs a fresh
   `plan` and a fresh approval. A refused code is never worked around.
7. **Report the outcome** in one or two lines. If the test finished partial or failed, say so and point
   to Resume/retry on the AI Visibility page. Do not start another paid run without a new gate 2.
**Re-tests.** For a re-test of earlier tests, skip steps 2 to 4 unless the brief itself must change, and
add `--like <test-id>` (once per baseline test) to both `plan` and `run`. At gate 2, read the operator every line
under "Read before approving" in plain words, especially questions whose Claude results are not
comparable, and tell them that in Final Beta they should tick "Compare with the earlier test" and choose these baselines
under "Earlier tests to compare with".

8. **Next steps.** `python -m src.run_report status <place-id>`, then tell the operator what is next in the
   report generator (evidence in step 4, review in step 5, Final Beta in step 6).

If a command stops with "Stopped: …", read the message: it names what to fix. Do not work around a
refusal by calling the underlying functions directly.
