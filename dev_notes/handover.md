# Handover

## Branches

- `codereview` (pushed): review fixes, CI and website; PR #1 into `dev`.
- `dev` (pushed): created from `cleanup_v2`; new work should start here.
- `cleanup_v2`, `cleanup` (pushed): contained in `dev`.
- `main` (pushed): the old brGDGTNPP, with one README commit that is not in
  `cleanup_v2` and can be dropped.

## Next tasks

In the order of `summary.md`. Details:

- **Website:** `development: mode: auto` sends a development version to
  `/dev/`. The root of the site is a 404 until `main` has a release version.
- **GitHub Pages:** after the first deploy creates `gh-pages`, set Pages to
  that branch, folder `/`. Done when `/dev/` opens.
- **Design questions:** see "Decision needed" in `code_review_2026-12.md`.

To check: `devtools::test()`, `lintr::lint_package()`, `devtools::check()`.
Needs randomForest.
