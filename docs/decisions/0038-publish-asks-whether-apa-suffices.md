# 0038. Publish data asks whether APA reporting suffices; "needs_raw_data" becomes "summaries_insufficient"

Date: 2026-12-03 · Status: accepted

## Context
- `sufficient_stats()` gives one of three verdicts, which already form a ladder: the APA numbers
  suffice, the APA numbers plus a few more suffice, or the raw data are needed.
- The app does not frame the Publish data side around that ladder: the section is "For authors
  who cannot share their data" and the button is "Check this dataset". The ladder only appears once
  a verdict is shown.
- "Needs the raw data" says more than reprokit decides. reprokit only judges whether summaries can
  stand in for the data. What the author shares instead (raw data, controlled access, synthetic
  data) is their choice, and synthetic data is not something reprokit makes or checks (0032).
- The third verdict covers two cases: summaries cannot reproduce the analysis, and summaries
  would reproduce it but are so close to the raw data (a small sample) that they protect no one.

## Decision
1. **Rename the third verdict** `needs_raw_data` to `summaries_insufficient` everywhere: the
   package (`verdicts()`, handlers, engine, print, appendix), tests, validation scripts, docs and
   the app. Nothing has been released, so no alias is kept.
2. **Wording.** The three verdicts read "The APA numbers suffice", "The APA numbers plus a few more
   suffice" and "No summary suffices". The explanation under the third names which case applies:
   summaries cannot reproduce the analysis, or the sample is too small to summarise safely. The
   alternatives (share the raw data, controlled access, synthetic data outside reprokit) stay under
   "What you can do instead".
3. **Framing.** The Publish data side asks the question up front: its heading, help steps and
   button ask whether APA reporting is enough for this dataset, and say that the answer is one of
   the three steps. The verdict is shown as a step on that three-step ladder, with the step reached
   highlighted.
4. Check paper is unchanged.

## Consequences
- + The question the tool answers is visible before the answer: report APA, report APA plus a few
  numbers, or summaries cannot do it.
- + The third verdict no longer implies that reprokit requires raw data; it states what reprokit
  found.
- − An exported value changes name; every test, document and practice file that names it changes.
