# 0041. A deterministic grid replaces most of the simulation

Date: 2026-12-03 · Status: proposed (amends the validation approach of 0010, 0015–0017, 0020, 0036)

## Context
- The numerical claims are backed by scripts in `inst/validation/`. The false-positive gate
  (`check-false-positives.R`) and the planted-errors run (`check-planted-errors.R`) draw random
  designs and data: thousands of simulated papers per test type, rounded as a paper prints them.
  The gate takes 30–40 minutes on an idle machine and took almost 5 hours on a shared one.
- The test suite takes more than 15 minutes. Much of it repeats the same calculations in several
  files.
- What is under test is mathematics. Correctness does not need random draws; it needs every
  relevant combination to be visited once. Random draws visit the same easy region many times and
  reach the hard corners only by chance, and a failure is reproduced by seed, not by name.
- The engine computes ranges, partly by numerical optimisation. Its worst cases sit at interior
  points and at rounding edges (a value ending in exactly 5 at the last printed digit), not only
  at the ends of the design space. A coarse grid would miss them.
- The code review estimated that about 64% of the gate's time goes to `optimize()` in the Student
  and Welch CI ranges. The profile (point 1; GitHub run 47179345869, one core per shard, under
  Rprof) does not support that: `optimize()` takes 3% of the gate. Two thirds (66%) goes to the
  search for the smallest set of missing numbers (`missing_numbers()` -> `smallest_joint_set()` ->
  `coverage_level()`), almost half of that in `%in%` alone; the multiple-regression and moderation
  families take 70% of the gate. The same search takes 40% of the test suite, and one file,
  `test-engine-ranges.R`, takes 46% of it (suite 416 s under Rprof, target 120 s). The app runs
  this search on every check, so making it faster helps users too.

## Decision
0. **Principle: as decisive as needed, as lean as possible.** A test exists to make a claim
   certain; one that adds no certainty another test does not already give is removed. Checking
   that the mathematics works must be fast. Targets on an idle machine: `tests/testthat` under
   2 minutes; the grid validation of all test types under 5 minutes; the release-only random run
   under 15 minutes. The profile in point 1 sets the starting point; a target that the profile
   shows to be unreachable without weakening a claim is revised here, with the reason.
1. **Profile first.** Before anything changes, measure where the test suite's and the gate's time
   goes (per test file, per function), and record it in `inst/validation/results/`.
2. **A deterministic grid per test type.** For each test type the gate's simulation is replaced by
   a fixed grid over the factors that matter: design (groups, cells, predictors), sample sizes
   (balanced and unbalanced, the smallest allowed), effect sizes (zero, small, large, near the
   bounds), printed digits, conventions and tails, and the reported subsets. Every case is named,
   so a failure states its case.
3. **The hard cases are in the grid on purpose.** It includes values placed exactly on rounding
   edges, the extremes that once broke the engine (|r| near 1, n of 3 to 6, SDs printed with zero
   decimals, negative omega squared, Cohen's w above 1), and the corners named by the code review
   (the uncapped one-way ANOVA bound).
4. **The grid must catch at least what the simulation caught.** Before the simulation shrinks,
   every false positive the gate ever found (from the git history and the ADRs) and every planted
   error the planted-errors run detects must be reproduced by the grid. If one is not, the grid
   grows until it is.
5. **A small random run stays, at release only.** A fixed-seed random sample, much smaller than
   today, stays as a safety net for regions nobody thought of. It runs before a release and when
   statistics change, not on every change.
6. **Lean code-path tests.** `tests/testthat` keeps one test per branch, error and message, and a
   table-driven test over the grid's small core. Tests that repeat the same calculation elsewhere
   are removed. The grid itself runs as a validation script, with its results recorded like the
   others.
7. **The engine is made faster where profiling points.** The smallest-missing-set search
   (`smallest_joint_set()` and `coverage_level()`) comes first; the CI ranges are not a bottleneck.
   Any change to a range computation passes the grid, the known answers and the range-exactness
   check before and after, with identical results within numerical tolerance.

## Consequences
- + Validation is reproducible case by case and much faster, so it can run on every change that
  touches statistics.
- + A failure names its design, digits and subset, instead of a seed and an index.
- + Faster ranges make the app quicker too.
- − Building the grid and proving point 4 is real work, and a grid only covers what its factors
  name: the small random run in point 5 is kept for that reason.
- − The recorded validation numbers change form (cases instead of draws); README and vignettes
  that quote them are updated.
- Built after 0039 part 2 and 0040 are merged, together with the code-review refactors: they all
  touch the validation scripts and the engine. The profiling in point 1 can run now, read-only.
