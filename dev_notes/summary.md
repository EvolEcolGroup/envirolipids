# Summary

## envirolipids

The package was reviewed on the local branch `codereview`, based on
`cleanup_v2`; nothing is pushed. Checks and tests pass. The review fixed
temperatures 15 degrees C or more too high in `raberg2021_eq10`.

CI and a pkgdown website are ready on the same branch. `main` still holds the
old package, brGDGTNPP.

**Next steps**

- [ ] **P1** [decide] Push `codereview`, create `dev` from `cleanup_v2` and open the PR? Recommended: CI and the website run only from `dev` and `main`
- [ ] **P1** [review] Review and merge `codereview`: fixes a 15 degrees C error in `raberg2021_eq10`
- [ ] **P2** [collab] Check the Zhu et al. (2025) RMSEs in the paper, 3.62 first
- [ ] **P2** [claude] Turn on GitHub Pages (branch `gh-pages`) after the first deploy from `dev`
- [ ] **P2** [andrea] Add `CODECOV_TOKEN` to the repository secrets: coverage is not uploaded without it
- [ ] **P2** [decide] Settle the four design questions in `code_review_2026-12.md`
- [ ] **P3** [claude] Add temperature to the README, vignette and DESCRIPTION
