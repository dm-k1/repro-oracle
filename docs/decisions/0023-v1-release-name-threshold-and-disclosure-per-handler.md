# 0023. v1 release: name, disclosure threshold, disclosure per handler

Date: 2026-11-25 · Status: accepted

## Context

- Build step 7 releases v1 (plan §13). Plan §15 still listed two open decisions that a release
  fixes in place: the package name and the default disclosure threshold.
- Plan §7 asks for a disclosure check that flags small cells, groups and clusters. Each handler has
  two layers:
  - the general minimum n of ADR 0006, n ≥ 2 × threshold, which every handler gets;
  - a handler's own `disclosure` hook, which only `t_independent`, `anova_oneway` and
    `anova_factorial` have.
- The remaining handlers differ in what their summaries expose:
  - **χ² independence and goodness of fit** store the counts themselves. A cell or category with
    a count of 1 to 4 can identify people, which is the classic small-cell risk. The general
    minimum n does not see it.
  - **lm_multiple, lm_moderation and the general lm** can have factor predictors. A factor level
    with very few rows makes that level's mean and SD close to the raw rows, which is the same
    risk as a small ANOVA group.
  - **One-sample t, paired t, Pearson, lm_simple and mediation_simple** have no groups or cells.
    They store n, means, SDs and correlations, and no minimum, maximum or individual value. The
    general minimum n is the whole risk.

## Decision

**In one line:** v1 is tagged as `reprokit` 0.1.0 with the default threshold 5. Every handler
states what its disclosure check covers. χ² flags small counts and lm flags small factor levels.

1. **The name is `reprokit`.** v1 is version 0.1.0, with lifecycle "experimental". Plan §15 closes
   the name question.
2. **The default threshold is 5**, as plan §7 says. It applies to groups, cells, counts and factor
   levels (n < 5 is flagged), and the general minimum n stays 2 × threshold. `threshold` remains
   an argument. Plan §15 closes the threshold question.
3. **χ²:** both handlers flag any count c with 0 < c < threshold:
   - `chisq_independence` checks the cells of the contingency table;
   - `chisq_gof` checks the observed categories.
   - Zero counts are not flagged in v1. A zero can reveal an attribute of a whole group, but
     flagging it would class most sparse tables as needs-raw-data. This stays open.
   - Small *expected* counts remain a "lost" item about test validity (ADR 0016). They are not a
     disclosure issue.
4. **lm with factors:** `lm_multiple`, `lm_moderation` and the general `lm` flag every factor level
   with fewer than `threshold` rows in the fit. Rows are counted unweighted, as in ADR 0007.
5. **Handlers without groups get an explicit hook** that adds no problems but states what was
   checked, for example "sample size only (no groups or cells; no individual values stored)". This
   way the appendix's disclosure block always says what the check covered.
6. **The consequence is unchanged.** A flag drops the triage verdict to `needs_raw_data` with the
   existing reason ("the summaries would be close to the raw data ..."). The check is described as
   risk reduction, never as a guarantee (plan §7).

## Consequences

- Each new hook gets tests and a NEWS bullet. `check-designs.R` and `roundtrip-simulation.R`
  must not draw designs that the new flags would refuse. Where they would, the draw is fixed, not
  the flag.
- Plan §15 drops the name and the threshold from its open decisions, and §7 points here.
- **Open:** zero counts in χ² tables (point 3).
