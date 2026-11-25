# 0025. A labelled default SS type on the share side

Date: 2026-11-25 · Status: accepted

## Context

- ADR 0017 makes the SS type a declared, falsifying choice for factorial ANOVA, and the code says it
  is "never inferred". The appendix therefore showed "not declared" when the author left it blank.
- Many authors do not know or state their SS type. Most published factorial ANOVAs use type III
  (SPSS's default), and a blank answer gives readers less than a stated, labelled assumption.
- When checking a paper, an unreported SS type is already handled without a default: `check_F()`
  tries types III, II and I and reports which fit.

## Decision

1. **Share side:** when the author does not declare an SS type, reprokit uses type III. The
   appendix states it as "type III (reprokit default, not stated by the author)", never as the
   author's answer. Declaring a type replaces the default and drops the label.
2. **Check side:** unchanged. An unreported SS type is never assumed, and all three types are tried.
3. `conventions()` marks III as the default for `ss_type` (ADR 0024). The app preselects it and
   shows that it is the default.

## Consequences

- Amends ADR 0017 for the share side only. "Never inferred" still holds for checking.
- The default only matters in unbalanced designs; in a balanced design the types agree and the
  handler drops the variant.
