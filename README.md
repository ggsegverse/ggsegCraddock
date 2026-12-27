

<!-- README.md is generated from README.qmd. Please edit that file -->

# ggsegCraddock <img src="man/figures/logo.png" align="right" height="138.5" />

<!-- badges: start -->

[![R-CMD-check](https://github.com/ggsegverse/ggsegCraddock/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/ggsegverse/ggsegCraddock/actions/workflows/R-CMD-check.yaml)
[![r-universe](https://ggsegverse.r-universe.dev/badges/ggsegCraddock.png)](https://ggsegverse.r-universe.dev/ggsegCraddock)
<!-- badges: end -->

Craddock and ADHD-200 spatially constrained spectral clustering
parcellations for the ggsegverse.

Craddock RC, James GA, Holtzheimer PE, Hu XP, & Mayberg HS (2012). A
whole brain fMRI atlas generated via spatially constrained spectral
clustering. *Human Brain Mapping*, 33(8), 1914-1928.

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r
options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegCraddock")
```

You can install this package from [GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("ggsegverse/ggsegCraddock")
```

## Craddock 200 cortical

``` r
library(ggseg)
library(ggseg.formats)
library(ggsegCraddock)
plot(craddock200_cortical())
```

<img src="man/figures/README-craddock200-cortical-1.png"
style="width:100.0%" />

## Craddock 200 subcortical

``` r
plot(craddock200_subcortical())
```

<img src="man/figures/README-craddock200-subcortical-1.png"
style="width:100.0%" />

## Craddock 200 cerebellar

``` r
plot(craddock200_cerebellar())
```

<img src="man/figures/README-craddock200-cerebellar-1.png"
style="width:100.0%" />

## ADHD-200 200 cortical

``` r
plot(adhd200_200_cortical())
```

<img src="man/figures/README-adhd200-200-cortical-1.png"
style="width:100.0%" />

## ADHD-200 200 subcortical

``` r
plot(adhd200_200_subcortical())
```

<img src="man/figures/README-adhd200-200-subcortical-1.png"
style="width:100.0%" />

## ADHD-200 200 cerebellar

``` r
plot(adhd200_200_cerebellar())
```

<img src="man/figures/README-adhd200-200-cerebellar-1.png"
style="width:100.0%" />

## ADHD-200 400 cortical

``` r
plot(adhd200_400_cortical())
```

<img src="man/figures/README-adhd200-400-cortical-1.png"
style="width:100.0%" />

## ADHD-200 400 subcortical

``` r
plot(adhd200_400_subcortical())
```

<img src="man/figures/README-adhd200-400-subcortical-1.png"
style="width:100.0%" />

## ADHD-200 400 cerebellar

``` r
plot(adhd200_400_cerebellar())
```

<img src="man/figures/README-adhd200-400-cerebellar-1.png"
style="width:100.0%" />

## Data source

Craddock RC, James GA, Holtzheimer PE, Hu XP, & Mayberg HS (2012). A
whole brain fMRI atlas generated via spatially constrained spectral
clustering. *Human Brain Mapping*, 33(8), 1914-1928.
[doi:10.1002/hbm.21333](https://doi.org/10.1002/hbm.21333)
