# Summary

## envirolipids

The package was reviewed on `codereview` (PR #1 into `dev`, which was created
from `cleanup_v2`). Checks and tests pass. The review fixed
temperatures 15 degrees C or more too high in `raberg2021_eq10`.

CI and a pkgdown website are ready on the same branch. `main` still holds the
old package, brGDGTNPP.

**Next steps**

- [ ] **P1** [review] Review and merge PR #1: fixes a 15 degrees C error in `raberg2021_eq10`
- [ ] **P2** [collab] Check the Zhu et al. (2025) RMSEs in the paper, 3.62 first
- [ ] **P2** [claude] Turn on GitHub Pages (branch `gh-pages`) after the first deploy from `dev`
- [ ] **P2** [andrea] Add `CODECOV_TOKEN` to the repository secrets: coverage is not uploaded without it
- [ ] **P2** [decide] Settle the four design questions in `code_review_2026-12.md`
- [ ] **P3** [claude] Add temperature to the README, vignette and DESCRIPTION
