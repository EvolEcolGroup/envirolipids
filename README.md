# envirolipids

<!-- badges: start -->
[![R-CMD-check](https://github.com/EvolEcolGroup/envirolipids/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/EvolEcolGroup/envirolipids/actions/workflows/R-CMD-check.yaml)
[![codecov](https://codecov.io/gh/EvolEcolGroup/envirolipids/branch/main/graph/badge.svg)](https://app.codecov.io/gh/EvolEcolGroup/envirolipids)
<!-- badges: end -->


**Environmental reconstruction and ecosystem productivity estimation
using brGDGTs**

`envirolipids` is an R package for reconstructing thermal conditions
and terrestrial net primary productivity (NPP) from branched glycerol
dialkyl glycerol tetraethers (brGDGTs).

The package integrates published temperature calibrations,
machine learning approaches and climate-based productivity models
within a common framework for modern environmental studies,
palaeoclimatology and palaeoecology.

## Main features

### Thermal reconstruction

The package implements 18 published calibration methods for
reconstructing thermal conditions from soils and lake sediments.

- Mean annual temperature (MAT).
- Mean temperature of months above freezing (MAF).
- Growing degree days above 0°C (GDD0).

Available calibrations include those developed by Peterse et al.
(2012), De Jonge et al. (2014), Naafs et al. (2017),
Russell et al. (2018), Raberg et al. (2021) and Zhu et al. (2025).

### Net primary productivity

- Random forest estimation of NPP from brGDGT distributions.
- Climate-based NPP estimation using the Miami model.
- Climate-based NPP estimation using the Thornthwaite model.

### Model applicability

- Assessment of the applicability domain of the brGDGT-based
  NPP model.
- Mahalanobis distances relative to the training dataset.
- Identification of modern analogues.
- Principal component analysis (PCA).

## Installation

```r
install.packages("devtools")
devtools::install_github("EvolEcolGroup/envirolipids",
                         build_vignettes = TRUE,
                         dependencies = TRUE)
```

## Usage

```r
library(envirolipids)
data(example_data)

# Do the samples fall within the training data?
check <- npp_brgdgt_applicable(example_data)
check
autoplot(check, type = "pca")    # also "mahalanobis", "ternary", "map"

# NPP from brGDGTs
npp <- npp_brgdgt(example_data, sample_type = "Lacustrine Sediment")
autoplot(npp, x = example_data$Age)

# Potential NPP from climate (gC m-2 yr-1; units = "dry_matter" for g m-2 yr-1)
climate <- npp_miami(mat = my_mat, map = my_map)   # or npp_thornthwaite()
autoplot(climate, x = example_data$Age)
```

See `vignette("envirolipids")` for the full workflow.
