# Reproducibility oracle — workspace

## Open the app

- **In the browser, nothing to install:** <https://dm-k1.github.io/reprokit/app/>
  (starting takes about 1–2 minutes; the local version starts in seconds).
- **Locally:** `remotes::install_github("dm-k1/reprokit")`, then `reprokit::run_app()`.

Package documentation: <https://dm-k1.github.io/reprokit/>

## What is here

Umbrella for the `reprokit` repository:

| Folder | Repository | Job |
|---|---|---|
| `reprokit/` | R package | all statistics: verdicts, sufficient statistics, appendices, consistency checks |
| `reprokit/inst/app/` | Shiny app inside the package | the oracle UI, started with `reprokit::run_app()`; contains **no statistics**, only calls exported `reprokit` functions |

This workspace repo holds what belongs to neither: the project plan and the design decisions.

- [`docs/project-plan.md`](docs/project-plan.md) — the full plan
- [`docs/decisions/`](docs/decisions/) — one short record per decision (ADR format)

The app used to live in its own repository, `reprokit-app`; since ADR 0033 it ships in the
package. That repository is kept as it was and is no longer part of this workspace.

## Getting it

`reprokit/` is a **git submodule**: its own repository with its own history, CI and
releases, and this repo pins one commit of it.

```bash
git clone --recurse-submodules https://github.com/dm-k1/repro-oracle.git
# already cloned without it:
git submodule update --init
```

## Working on it

```bash
Rscript -e 'devtools::check("reprokit")'
Rscript -e 'devtools::load_all("reprokit"); run_app()'
```

A push to `reprokit` `main` redeploys the pkgdown site and the browser app
(`reprokit/.github/workflows/deploy-app.yaml`).

## Submodule workflow

A change inside the submodule is committed **in the submodule**, then the new pointer is
committed here:

```bash
git -C reprokit switch main      # then edit, and:
git -C reprokit commit -am "..." && git -C reprokit push
git add reprokit && git commit -m "Bump reprokit" && git push
```

- `git status` here shows `modified: reprokit (new commits)` when the pin is behind.
- `git submodule update --remote` moves the pin to the latest `main`.
- Submodules check out a detached commit; `git switch main` before you start editing.
