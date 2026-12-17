# envirolipids (development version)

## Bug fixes

* `npp_miami()` and `npp_thornthwaite()`: negative precipitation is now an error
* clearer errors for data without rows and for invalid `n_neighbors` in
  `npp_brgdgt_applicable()`, whose `threshold` must now be a single value
  above 0
* `temp_brgdgt()`: fix `"raberg2021_eq10"`, which gave temperatures 15
  degrees C or more too high in most samples
* `temp_brgdgt()`: fix the RMSE reported for `"russell2018_mbt"` (2.44, not 2.14)
