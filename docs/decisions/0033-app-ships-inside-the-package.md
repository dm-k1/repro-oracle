# 0033. The app ships inside the package

Date: 2026-12-02 · Status: accepted (supersedes 0001; amends 0002)

## Context
- ADR 0001 split the package and the app into two repositories. Its costs have shown up:
  a package change the app needs takes two pull requests in order, submodule pointers are
  bumped by hand (and once pointed at an app commit that existed only on one laptop), and
  the app has to install `reprokit` from a remote, which for webR means r-universe, while
  the package is not to be published there.
- Users want one install: install the package and start the oracle from it.
- The app on `reprokit-app` `main` (cfac5cb, Rayane's merged interface) already uses only
  the exported v1 API (`sufficient_stats()`, `appendix()`, `check_reported()`,
  `conventions()`, `coverage_table()`, `verdicts()`, `handlers()`, `quantity_names()`), so it
  can move without a port.
- What ADR 0001 bought must survive: the package stays usable, testable and citable without
  Shiny (plan §5), its Imports stay base R + stats/utils (ADR 0002), and the app contains no
  statistics.

## Decision
1. **Location.** The app's `app/` folder moves to `reprokit/inst/app/` unchanged in
   structure (`R/`, `text/`, `practice/`, `www/`, `app.R`).
2. **Launcher.** `reprokit` exports `run_app(...)`, which runs
   `shiny::runApp(system.file("app", package = "reprokit"), ...)`.
3. **Dependencies.** shiny, bslib, commonmark, fontawesome, htmltools and yaml go in **Imports**, so
   installing `reprokit` installs everything the app needs. This amends ADR 0002's "Imports
   stay base R + stats": the statistics code in `R/` still calls only base R, stats and
   utils; only `run_app()` and the app use the rest. `test-dependencies.R` enforces both.
4. **No statistics in the app.** The boundary used to enforce this; now tests do. The app's
   `test-no-statistics.R` moves along, plus a test that nothing in `inst/app/` uses `:::` or
   `getFromNamespace()` and every `reprokit::` call names an exported function.
5. **Tests.** The app's tests move to `reprokit/tests/testthat/` as `test-app-*.R` and run
   in R CMD check.
6. **Credit.** The app is copied in, not history-rewritten: the commit that adds it names
   the `reprokit-app` commit it was copied from and carries a `Co-authored-by:` line for
   each author of that app.
7. **The old repository is left alone.** Nothing is committed, archived or renamed in
   `reprokit-app`; its branches stay as they are. The workspace drops its submodule once the
   app runs from the package. Later app work happens in `reprokit`.
8. **Hosting.** The browser version on GitHub Pages stays (ADR 0002). Its deploy workflow
   moves to `reprokit` and exports `inst/app/` with shinylive. webR gets `reprokit`
   without r-universe: the `deploy-app` workflow builds a CRAN-like WebAssembly repository
   of the package (`r-wasm/actions/build-rwasm`, webR image pinned to the version the
   shinylive assets use) and publishes it to `/wasm/` on the gh-pages branch, next to the
   app in `/app/` and the pkgdown site at the root; each deploy replaces only its own
   folder. The browser build prepends a short bootstrap to `app.R` that installs
   `reprokit` from `/wasm/` (dependencies from repo.r-wasm.org); `inst/app/` is unchanged It tests for the package with
   `system.file()`, because in shinylive webR replaces `requireNamespace()` with a shim
   that installs from repo.r-wasm.org only.

## Consequences
- + One install, one command: `run_app()`. Package and app versions can no longer drift.
- − Installing `reprokit` pulls in Shiny and its dependencies, even for users who only
  want the functions; the package is no longer dependency-light at install time.
- + A package change and the app change that uses it are one pull request.
- + No submodule pointer for the app; `reprokit-app` no longer needs `Remotes:`.
- − The no-statistics rule is a test, not a wall: an internal helper is one `:::` away, and
  only the test stops it.
- − App changes now land in the package repository and its R CMD check, so app
  contributors work under the package's rules (`reprokit/CLAUDE.md`, lint, NEWS).
- − R CMD check gains the app tests.
- − The webR image tag and the shinylive version must be bumped together (point 8).
