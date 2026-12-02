# 0034. Appendix extras only where they are conventional

Date: 2026-12-02 · Status: accepted (amends 0031, point 3)

## Context
- ADR 0031 offered every member of the cross-complete set that applies to a test and that the
  summaries determine. "Determined by the summaries" turned out to be the wrong test for what
  the appendix should *offer*: the app showed η², R² and ω² for a paired t test.
- For a paired or one-sample t test, t²/(t² + df) is computable but misleading: in the paired
  case the between-person variance is already removed, so it is a partial η² that looks much
  larger than a between-groups η² for the same raw difference, and "R²" names no model that was
  fitted. The conventional effect size there is in the d family, which the APA set already prints.
- Some offers duplicated a number under a less fitting label: R² next to η² for the independent
  t test, R² rather than η² for one-way ANOVA, and adjusted R² (a regression quantity) for a
  Pearson correlation.

## Decision
1. An appendix extra is offered only when it is a statistic that papers conventionally report
   for that test, besides being applicable and determined by the summaries (0031 point 3).
2. The extras per test become:
   - paired t, one-sample t: none;
   - independent t: η², ω²;
   - one-way ANOVA: η² (was labelled R²), ω²;
   - factorial ANOVA: partial η², partial ω² (unchanged);
   - Pearson r: r²;
   - simple mediation: R², F (unchanged); lm family: standardized β (unchanged).
3. Asking `appendix(extra = )` for a name not offered stays the usage error listing the valid
   extras. `coverage_table()`'s `extras` column follows the registry.
4. Checking is unchanged (0031 point 2): `check_reported()` still accepts and checks every
   applicable member of the cross-complete set, because papers do print, say, η² for a paired
   t test, and a reader must be able to check it. Offering is narrower than checking.

## Consequences
- + The appendix and the app's "Further numbers" no longer suggest statistics a reviewer would
  question; the box disappears for paired and one-sample t tests.
- − `appendix(extra = "eta2")` for a paired t test, accepted before, is now a usage error.
  Nothing has been released.
- − "What can be printed" and "what can be checked" differ per test, which the help page states.
