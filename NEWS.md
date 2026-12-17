# envirolipids (development version)

## Bug fixes

* `npp_miami()` and `npp_thornthwaite()`: negative precipitation is now an error
* clearer errors for data without rows, and for invalid `threshold` and
  `n_neighbors` in `npp_brgdgt_applicable()`
* `temp_brgdgt()`: fix `"raberg2021_eq10"`, which gave temperatures about 15
  degrees C too high
* `temp_brgdgt()`: fix the RMSE reported for `"russell2018_mbt"` (2.44, not 2.14)
