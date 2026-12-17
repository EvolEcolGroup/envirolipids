# Code review, December 2026

## Summary

Whole-package review of `cleanup_v2` (base `c611910`), on the branch
`codereview`: 13 commits before this report. The 8 findings under
"Findings not fixed" need a decision or a check.

## Verification

| Check | Result |
|---|---|
| `R CMD check --as-cran` | 0 errors, 0 warnings, 2 notes (clock; no versioned NEWS heading) |
| Tests | 223 pass, coverage 94.6% |
| `lintr::lint_package()` | no lints (31 before) |
| Examples, vignette, pkgdown site | build without errors |
| Outputs against `c611910` | identical, except the two temperature fixes |

Every commit with a new test was checked: the test fails on the old code and
passes on the fix. The others change documentation, style or infrastructure.
The workflows have not yet run on GitHub.

## How the review was done

All R code, tests and data were read and run on laptopX1gen14 (R 4.5.2). One
agent compared the temperature equations with the papers; another checked
every commit against the base. The NPP model's training data match
`reference_data.rds` and `Dataset_.xlsx` exactly (2,234 samples).

## Changes in behaviour to check before merging

- `raberg2021_eq10` estimates drop: the median for the training lake
  sediments goes from 31.6 to 11.9 degrees C. Samples with no 5-methyl or
  tetramethylated compounds in a ring group now give `NA`.
- Negative precipitation, data without rows, `threshold = 0`, a vector
  `threshold` and `n_neighbors < 1` are errors.

## Fixes by area

### Temperature

- [ ] `eeeb8d9` · `temp_brgdgt()` — 6-methyl isomers were wrongly included in the groups of Raberg et al. (2021) Eq. 10 *[wrong results]*
- [ ] `fdf5851` · `temp_brgdgt_methods()` — Russell et al. (2018) RMSE is 2.44, not 2.14 *[wrong metadata]*
- [ ] `51be3ef` · `utils_brgdgt.R` — two unused duplicates of the index functions *[clean-up]*
- [ ] `66a1653` · temperature files — lints *[style]*

### NPP

- [ ] `411720b` · `npp_miami()`, `npp_thornthwaite()` — negative precipitation gave negative NPP or AET *[invalid input]*
- [ ] `e8ea413`, `0bf6e7e` · `npp_brgdgt_applicable()` — obscure errors *[usability]*

### Documentation and infrastructure

- [ ] `6acef1b` · `NEWS.md` added, stray `vignettes/results.csv` removed
- [ ] `e92fe49` · README installed the old package
- [ ] `a66f6b2` · examples run, so that they are checked and shown on the website
- [ ] `dc97e7f` · workflows, as in the other packages
- [ ] `82ba0d7` · pkgdown website
- [ ] `a16f439` · version 0.1.0.9001

## Findings not fixed

### To check in the papers

- Zhu et al. (2025): RMSEs (2.65, 2.33, 2.87, 3.62), calibration numbers and
  lake types were not verified. The abstract gives test RMSEs of about
  2.0-2.6, so check 3.62 first. The coefficients match the GaDGeT code.
- De Jonge et al. (2014): equations and RMSEs were checked only through later
  papers. The RMSEs are the corrected ones (corrigendum,
  doi:10.1016/j.gca.2016.03.038), which could be cited.

### Decision needed

- `environment_match` in the output of `temp_brgdgt()` is always `TRUE`, so it
  suggests a check that is not made. Remove it?
- `sample_type` takes "Soil" or "Lacustrine Sediment" in `npp_brgdgt()`, one
  per sample if needed, but "soils" or "lake_sediments", one per call, in
  `temp_brgdgt()`. Use the same names in both?
- `inst/extdata` makes the package 19 MB (the model alone is 18 MB), above
  CRAN's usual 5 MB limit. `Dataset_.xlsx` is used only by `data-raw/`.
- 41 site names in `Dataset_.xlsx` have corrupted accented characters, which
  appear in the `site` column of the neighbours.

### Documentation

- The README and the vignette do not cover `temp_brgdgt()`, and the vignette
  no longer covers the climate models.
- `Title` and `Description` in DESCRIPTION do not mention temperature.
