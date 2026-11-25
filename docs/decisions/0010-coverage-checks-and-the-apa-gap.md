# 0010. Checks report coverage; the appendix reports the gap beyond APA

Date: 2026-11-23 · Status: accepted

## Context

Plan §6 described the check direction the way statcheck works: recompute p from the reported
statistic and df. That makes p the only number under test. Every other reported number (M, SD, n,
CI, effect size) is an input or ignored. A reader with a full descriptives table learns no more than
a reader with only "t(29) = 2.85, p = .008".

Two things follow from how papers actually report results.

1. **What can be checked depends on which numbers are present.** A paper that reports M, SD and n
   per condition allows the statistic itself to be recomputed, not only p. A paper that reports only
   the statistic allows internal coherence only. The check must say which of the two it did, per
   reported number, instead of returning one verdict.
2. **APA states the obligation and declines to make it concrete.** Checked against the Publication
   Manual (7th ed.), §3.7 and §6.43. APA does not give per-test reporting sets. It gives one
   obligation plus one generic list, and says explicitly that the general case cannot be specified:

   > "it is impossible to specify what constitutes a 'sufficient set of statistics' in general
   > terms. However, such a set usually includes at least the following: per-cell sample sizes,
   > observed cell means (or frequencies of cases in each category for a categorical variable), and
   > cell standard deviations or pooled within-cell variance." (§3.7)

   > "The data supplied […] should allow readers to confirm the basic reported analyses (e.g., cell
   > means, standard deviations, sample sizes, correlations) […] What constitutes sufficient
   > information depends on the analytic approach reported." (§6.43)

   So the project is not working against APA or beyond it. It is doing the thing APA says is
   impossible in general terms and necessary in each particular case: fixing, per analysis, what a
   sufficient set is, and checking whether a paper's numbers meet it. APA already owns the
   vocabulary (`sufficient_stats()` is APA's own phrase), already demands that readers be able to
   "confirm the basic reported analyses" (the check direction), and already names the deliverable:

   > "At times, the amount of information that constitutes a sufficient set of statistics is
   > extensive; when this is the case, the information could be supplied in a supplementary data set
   > or an appendix." (§3.7)

   The gap is therefore between APA's *generic* list and what each test actually needs. Paired t is
   the sharpest case: APA's "usually includes at least" list is per-cell n, M and SD, and from those
   three a paired t cannot be recomputed — the correlation between conditions is missing, and the
   manual addresses it nowhere (no occurrence of "correlation between"; Table 3.1 and §6.43 omit
   it). For RM ANOVA, regression and SEM the gap is larger still, and §3.7 is explicit that there a
   variance-covariance or correlation matrix is what suffices.

The share and check directions need the same vocabulary for this (ADR 0009). What was missing is the
structure that links the numbers to each other.

## Decision

1. **Relation graph per handler.** Each handler declares, in the registry, three new fields over one
   shared vocabulary of quantity names (`n`, `m`, `sd`, `r`, `t`, `f`, `chisq`, `df`, `p`,
   `ci_lower`, `ci_upper`, `d`):
   - `apa`: APA's generic baseline applied to this test — the test statistic, its df, the exact p,
     the effect size with its CI, and per-cell n and M with SD (or frequencies, for a categorical
     variable). It is derived from one rule for every handler, not curated per test, because APA
     has no per-test sets to curate (see Context 2). A handler may not add to it on a hunch: an
     item belongs in `apa` only if §3.7, §6.43 or JARS Table 3.1 puts it there. This is enforced
     structurally, not by discipline: `apa` is **constructed** by one function from a small
     declaration per handler (which quantity is the test statistic, which is the effect size — `d`
     for the t tests, `r` for a correlation, where the effect size *is* the statistic — and whether
     the design has per-cell descriptives). A handler cannot hand-write its own `apa`. Review of the
     first draft found exactly the drift this prevents: one handler's `apa` listed the CI and the
     other's did not, and neither listed the effect size.
   - `reproducible`: the quantities that determine every reported result (the sufficient set, the
     same numbers `summarise` stores);
   - `relations`: the equations between quantities, each with inputs, one output and a function.
2. **Checks report coverage, not one verdict.** `check_reported()` evaluates every relation whose
   inputs are present and returns:
   - a status per reported number:
     - *verified* — the number is the **output** of a holding relation whose inputs were all
       reported and include at least one descriptive. Being an *input* to such a relation is not
       enough: n agreeing with df is mutual agreement, not recomputation, and claiming otherwise
       overstates what was done.
     - *coherent* — it fits, but as an input, or only via derived numbers (p from t and df).
     - *unconfirmed* — it feeds a relation that could not be evaluated because another input is
       missing. The reader is told which: `t_from_descriptives (needs r)`. This is the difference
       between "we cannot check this" and "we cannot check this *yet*", and it is what tells an
       author which single number to add.
     - *inconsistent* — it appears in a relation that fails under every variant. It attaches to
       every input and the output, because the method cannot say which number is at fault.
     - *not checkable* — no relation reaches it at all.
   - a coverage level: 0 nothing checkable, 1 internal coherence of statistic/df/p/CI,
     2 the statistic recomputed from the descriptives while `reproducible` is not fully reported,
     3 the reported set contains `reproducible`.
     Level 2 is unreachable for the v1 t and correlation handlers, because for those tests
     recomputing the statistic from the descriptives *is* having the reproducible set. It is kept,
     and a test records its unreachability, because RM ANOVA separates the two: uncorrected F
     follows from per-condition means and the average covariance, while Greenhouse-Geisser needs
     all pairwise correlations.
   - which missing numbers would raise the level.
   The **headline verdict is driven by whether any relation was evaluated, not by the level.** The
   level measures coverage; the verdict measures agreement. With nothing evaluated the output says
   no check was possible, even at level 3 — level 3 then means "reproducible from what is reported",
   which is a statement about sufficiency, not a pass.
   `check_t()`, `check_F()` and `check_r()` stay as thin wrappers (plan §5.5).
3. **Rounding intervals are domain-aware, and a non-finite range is never evidence.** A reported
   number carries the domain of the quantity, and its rounding interval is intersected with it:
   r in [−1, 1], SD ≥ 0, n ≥ 1 and integral, p in [0, 1], df ≥ 0. Without this, r = "1.00" becomes
   [0.995, 1.005], `sqrt(1 − r²)` and `atanh(r)` return NaN, and a correctly reported paper is
   called inconsistent — found in review at 69 of 3600 Pearson checks, plus 13 crashes, on an
   ordinary strongly-correlated pre/post design. Clamping alone is not sufficient, because the
   clamped box still contains r = 1 where `atanh` is infinite, so independently of it: **a relation
   whose computed range is not finite is treated as not evaluable**, exactly as if an input were
   missing. It yields no verdict and never an *inconsistent*. The rule is general, not a special
   case for r, and a test asserts that a non-finite range cannot produce *inconsistent*. This
   follows from the project's asymmetry: failing to check a correct paper is a limitation, while
   flagging a correct paper is a false accusation, so every ambiguity resolves towards silence.
4. **Missing quantities are solved for, not skipped.** When a relation's output is reported and one
   input is missing, the check reports the range of that input consistent with the rest
   ("t is consistent only if r between conditions lies in [.41, .58]"). It is inconsistent only when
   no admissible value works. All intervals come from the reported decimals (rounding ranges, plan
   §6), not from a fixed tolerance.
5. **The appendix is APA plus the gap.** It opens by citing §3.7 and §6.43, so an author can see the
   requirement it discharges rather than take the package's word for it. `appendix()` prints the APA set, then
   `reproducible` minus `apa` with a one-line reason per added number. The same two fields generate a
   **reporting-gap table** for the README, next to the coverage table.
6. **Pearson keeps M and SD, as `apa` only.** r is not recomputable from means and SDs, so M and SD
   are not part of `reproducible` for Pearson: n and r are. They are stored because the APA
   descriptives table reports them and the check side reads them. The plan §4 row is split into what
   is needed and what is reported anyway. This refines ADR 0009 item 1; the rest of ADR 0009 stands.

## Consequences

- A handler cannot claim reproducibility from numbers it does not keep: `reproducible` must be a
  subset of the names `summarise` stores. This is enforced by a package test that runs every
  handler's own `example()` through `sufficient_stats()` and compares the names, not by a check
  inside `register_handler()` — the names `summarise` returns depend on the data it is given, so a
  static check at registration time would be a guess about them.
- Every new handler is built with its relations, so the check side and the share side can no longer
  drift apart. This is also why `check_*()` comes before the remaining handlers (ADR 0009 item 3).
- The check direction needs its own validation, separate from the round trip: known-answer cases
  rounded from real `t.test()` / `cor.test()` output must never be flagged, planted errors must be,
  and the detection rate is reported per relation (plan §8).
- Interval evaluation over the corners of the rounding box alone is **not** exact: two v1 relations
  are non-monotone inside realistic boxes (t from descriptives, where ∂sd_diff²/∂SD₁ vanishes at
  SD₁ = r·SD₂; and two-sided p from t, whose maximum sits at t = 0 when the interval straddles it).
  A relation therefore also declares its interior stationary points, and the range is the extreme
  over corners *and* those points — exact for smooth functions. The claim is verified by sampling
  the box densely and asserting no sampled value falls outside the computed range, not by assuming
  monotonicity. Solving for a missing input is a grid scan over its admissible range, because the
  answer wanted is the feasible set, not an extremum.
- "What is needed" in the coverage table and "what APA gives" are now two different columns. Rows
  where they coincide (one-sample t, Pearson) are the honest ✅; rows where they do not (paired t,
  RM ANOVA, lm, SEM) carry the project's message.

## Sources

Publication Manual of the American Psychological Association, 7th ed., read directly (the copy
consulted is reflowed and carries no printed page numbers, so sections are cited, not pages):

- **§3.7, Reporting Results of Inferential Statistical Tests** — the "sufficient set of statistics"
  passage quoted in Context 2; the generic per-cell list; variance-covariance or correlation
  matrices as the sufficient set for multivariable systems; "the information could be supplied in a
  supplementary data set or an appendix"; "enough statistical information to allow its inclusion in
  future meta-analyses"; statistic + df + exact p + size and direction of the effect; a point
  estimate always with a named measure of variability.
- **§6.43, Statistics in Text** — data supplied "should allow readers to confirm the basic reported
  analyses (e.g., cell means, standard deviations, sample sizes, correlations)"; "What constitutes
  sufficient information depends on the analytic approach reported."
- **§6.44** — confidence-interval format, and that the level of confidence must be stated.
- **JARS–Quant Table 3.1** (the only JARS table printed in the manual; others are on the APA
  website) — exact p values; "the minimally sufficient set of statistics […] needed to construct the
  tests"; effect sizes and CIs "when possible". It has no per-test rows.
- **§1.14, Data Sharing** — "Authors must make their data available after publication", and the
  Ethics Code (Standard 8.14) prohibits withholding data from qualified requesters for verification
  through reanalysis. This is the basis for the project's fixed line that sharing the raw data
  remains the standard: it is APA policy, not this project's opinion.

What the manual does **not** address, checked by searching the text: the correlation (or covariance,
or SD of differences) for a paired t; Student versus Welch by name ("Welch" does not occur, though
Table 7.8's note does say "assuming unequal variance", so the variant distinction is present in the
manual's examples even though it is never required or named); sphericity,
epsilon or corrected df for RM ANOVA ("sphericity" does not occur); which d variant or Hedges' g,
and whether the effect-size convention must be declared ("Hedges" does not occur); an effect size
for chi-square. Two consequences:

1. The project's rule that an effect size is reported only with a declared convention goes beyond
   APA deliberately. It is our choice, and the appendix must say so rather than imply APA requires
   it.
2. For these items the evidence is absence, not prohibition. The honest wording in outputs is "APA
   does not require this", never "APA forbids" or "contrary to APA".

Superseded: the sample statistical tables (Tables 7.8–7.18) were images in the copy consulted and
unread at the time of writing. They were read afterwards — see "Evidence from APA's own sample
tables" below — and Table 7.8 was re-read at 400 dpi after a digit in its note was misread at low
resolution.

## Review record

The first implementation of the check engine was reviewed by a reader who had not written it, which
is why the following are decisions above and not discoveries later:

- Corner-only interval evaluation was **not** exact. Two v1 relations are non-monotone inside
  realistic rounding boxes: t from descriptives, where ∂SD_diff²/∂SD₁ vanishes at SD₁ = r·SD₂
  (corner-only gave a maximum t of 15.762 where the truth is 15.851), and two-sided p from t, whose
  maximum sits at t = 0 when the interval straddles it (corner-only gave 0.996 where the truth is
  1). Both would have produced false *inconsistent* verdicts. Relations therefore declare interior
  stationary points, and exactness is verified by dense sampling rather than assumed.
- Rounding boxes were not clamped to quantity domains, which produced the false positives recorded
  in Decision 3.
- *verified* was being applied to a relation's inputs as well as its output, so n "agreeing with"
  df was reported as verified. Tightened in Decision 2.
- Interval arithmetic over rounded inputs is the whole method, so its exactness and its domain
  handling are not implementation details: every new relation is tested for both, and every new
  handler's round trip runs at the numerical edge of its formula (ADR 0009 consequence), not only on
  typical data.

## Evidence from APA's own sample tables

Chapter 7 of the manual prints sample statistical tables: the manual's own model of how results
should look. They are style examples, not a stated required set, but they are the closest thing to a
per-test reporting set the manual contains — and they are evidence for every row of the gap table.
Read directly from the page (Tables 7.8–7.18).

| Sample table | What it shows | What is missing for reproduction |
|---|---|---|
| 7.8, t tests | M and SD per group, `t(40)` with df in the header, exact p, Cohen's d | n (only in the note), no CI |
| 7.9, post hoc comparisons | cell means, F, exact p, η² | no SD, no n, no df |
| 7.10, correlations, one sample | **n, M and SD as columns beside the matrix**, lower triangle | p only as asterisks, no CI, and n is per variable, so the n behind any single r is ambiguous |
| 7.11, correlations, two samples | the matrix only | no M, no SD, one n per sample in the note |
| 7.12, ANOVA option 1 | cell M and SD, `F(1, 294)`, η² | **no cell n**, no exact p, no CI |
| 7.13, two-way ANOVA | cell M and SD, F, df, η², for a mixed design | no per-cell n, no exact p, and **no covariance among the repeated measures, no sphericity or correction** |
| 7.15–7.18, regression | B, β, SE, R², ΔR², and in 7.16–7.18 the CI and exact p | **no M, no SD, no predictor intercorrelations, no residual SD** — t = B/SE is recoverable, the fit is not |

Three conclusions:

1. **The regression gap is real and large.** No sample regression table carries the predictor
   descriptives or their intercorrelations, so APA's own model of a regression table does not make
   the fit reproducible — even though §3.7 names a variance-covariance or correlation matrix as the
   sufficient set for exactly this case. The prose and the examples disagree, and the examples are
   what authors copy.
2. **Table 7.10 is the project's best precedent.** Putting n, M and SD beside a correlation matrix
   is already APA's own layout for one sample. The appendix for a correlation should look like
   Table 7.10, not like something new.
3. **The sample tables mostly use asterisks, not exact p**, contradicting §3.7's requirement of
   exact p. A threshold ("p < .05") widens the rounding interval enormously, which is precisely the
   case the interval machinery has to handle, and it is the manual's own most common example.

### Table 7.8: a retracted claim, and what the table actually shows

**Retracted.** Earlier versions of this section claimed that Table 7.8 is internally inconsistent,
because it reports `t(40)` while its note gives n = 24 and n = 16, for which no test yields df = 40.
The note gives **n = 18**, not 16. It was misread from a low-resolution render. With n = 24 and
n = 18, Student df = 24 + 18 − 2 = 40 and the heading is correct. The table is not inconsistent, the
"statcheck would pass it" argument was built on the misreading, and both are withdrawn. A re-read of
the page at 400 dpi confirms every other cell of the previous transcription.

The process lesson is recorded in plan §8: a fixture taken from an external source is verified at
source resolution **before** a claim is built on it. Interval arithmetic over rounded numbers cannot
protect against a misread input, and no amount of careful arithmetic downstream recovers from one.

What the table does show, recomputed from its own descriptives with n = 24 and n = 18, over the
rounding box of every reported number (M and SD to the unit):

| reported | recomputed range | verdict |
|---|---|---|
| t = 2.877 | Student 2.855 – 2.983 | consistent |
| p = .006 (at t = 2.877, df = 40) | .00641 → .006 | consistent |
| Cohen's d = 0.840 | pooled 0.890 – 0.930 | **outside** |
| "assuming unequal variance" (the note) | Welch would give t ≈ 3.20, df ≈ 34.95 | **the numbers fit Student, not Welch** |

So two smaller findings survive, and both are findings this design is built to make:

1. **The stated variant does not match the numbers.** The note says the t tests assume unequal
   variance, but the reported t and df both fit Student and neither fits Welch. This is exactly the
   variant-reporting case in plan §6: the check tries Student and Welch, reports which one fits, and
   can therefore say that the fitting variant is not the one the paper claims to have used.
2. **The effect size is the one number that cannot be checked.** d = 0.840 lies outside the pooled-SD
   range implied by the table's own descriptives, and no standard convention tried here (pooled,
   Hedges' g, average SD, Glass's delta, or d derived from Welch t) reproduces it. Since the manual
   addresses neither which d variant to use nor whether the convention must be declared, the value
   is unfalsifiable rather than wrong. That is the evidence for the project's own rule that an
   effect size is reported only with a declared convention, and the appendix must say that this rule
   is ours and not APA's.

Its best use is therefore the opposite of what was planned: Table 7.8 is a **correctly reported
table that must never be flagged inconsistent** on its statistic, df or p — a positive fixture for
the false-positive gate, which matters more to this project than another planted error.

Uses: a positive known-answer fixture (plan §8) asserting that its t, df and p are never flagged;
the variant-mismatch and undeclared-convention cases in the validation vignette; and a class
scenario (plan §9) about a real table whose numbers are right while its stated method does not
match them.

## Amendment (2026-11-25, API)

The public functions named here are superseded by `0027-one-share-verb-one-check-verb.md`, `0029-reproduce-is-internal.md` and `0030-reprokit-states-what-is-lost.md`: `triage()`, `reproduce()` and the `check_*()` wrappers are internal; authors use `sufficient_stats()` and `appendix()`, readers use `check_reported()`. The decisions above stand.
