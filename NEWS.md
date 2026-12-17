# envirolipids (development version)

## Bug fixes

* `npp_miami()` and `npp_thornthwaite()`: negative precipitation is now an error
* clearer errors for data without rows, and for invalid `threshold` and
  `n_neighbors` in `npp_brgdgt_applicable()`
* `temp_brgdgt()`: fix `"raberg2021_eq10"`, which gave temperatures about 15
  degrees C too high
