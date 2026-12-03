# 0040. The appendix is checked at its printed precision before it is handed out

Date: 2026-12-03 · Status: accepted (builds on 0036, 0038, 0039)

## Context
- `appendix()` prints the APA numbers (block A) at `digits` (default 2, p always 3), the added
  numbers (block B) at `digits_added` (default 4), and the complementary statistics (0039).
- Nothing runs the finished appendix back through `check_reported()`. The "Does APA suffice?"
  step (0038) answers a different question: whether rounded summaries can be enough at all, not
  whether these printed numbers pass the check a reader will run.
- A reader of the appendix will type the printed numbers into `check_reported()` or the app. If
  that check failed, or found less than the author was told, the appendix would promise more than
  it delivers.
- The registry tests (0039 point 7) check that every quantity is reachable in principle; they do
  not check the real printed output of a real dataset.
- The same check runs at three scales. The package tests run it across many datasets, where the
  truth is known. The share side runs it on one report: the author's. The check side runs it on a
  paper, where the truth is unknown and the numbers may simply be wrong.

## Decision
1. **Round trip on the printed numbers.** After the appendix is built, its numbers are passed to
   `check_reported()` exactly as printed, as text, so that their precision is carried: block A at
   `digits`, block B at `digits_added`, the complementary statistics at theirs. The values come
   from the same formatting function that writes the appendix, not from the unrounded numbers.
2. **Result kept with the appendix.** The `check_reported()` result is stored on the appendix
   object and summarised per number: verified, coherent, not checkable (with the handler's
   declared reason, such as mediation's bootstrap interval or Pearson's means and SDs; 0039).
3. **Block on failure.** If any number is *inconsistent* or *not reproducible*, the appendix is
   not handed out: `appendix()` aborts with class `reprokit_error_roundtrip`, naming the numbers
   and the relation that failed, and the app shows that message in place of the download. An
   appendix that fails its own check would mislead its readers; withholding it is the lesser harm.
   The message states that something does not add up and points to the input first: numbers the
   author supplied (a fitted model, values carried over from the paper) that do not belong
   together, or too few printed digits. It does not suggest a reprokit fault: the false-positive
   gate finds none across a wide range of datasets. It ends with an optional line: if the author
   thinks it is a bug, they can report it.
4. **Visible step in the app.** The publish flow shows the round trip as a completed step after
   the verdict: "Checked with reprokit at the printed precision", with the counts per status and
   the reasons for any number that is not checkable.
5. **Stated in the appendix.** The appendix gets a short line saying it passed this check at its
   printed precision, followed by the `check_reported()` call that repeats it, so a reader can
   re-run it.
6. **Package tests.** The package tests are the same round trip across datasets: for every test
   type, on its practice dataset and on simulated data, at the default digits and at the lowest
   digits `appendix()` allows, expecting no failure and exactly the declared not-checkable
   quantities. The share side repeats it on the one report being shared.
7. **Same tone on both sides.** On the check side the truth is unknown, so a failing number is a
   signal that something is wrong in the reported set, never proof of an error or of who made it.
   The share side uses the same neutral wording.

## Consequences
- + The publish side proves, per dataset, that the checking side recovers what it prints: the tool
  that made the appendix can also read it back.
- + A gap between what the appendix promises and what a reader can verify shows up before
  publication, not after.
- − Building an appendix costs one `check_reported()` call more; for the regression family with
  many predictors this is noticeable but bounded.
- − A wrong input or a reprokit bug now blocks the download instead of passing silently. That is
  intended, but the message must make the next step clear.
- Built after 0039 part 2 is merged: it needs the per-test complementary statistics and the
  not-checkable declarations, and it changes the publish screen that 0038 also changes.
