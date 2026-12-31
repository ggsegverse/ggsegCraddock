# Craddock 200 Subcortical Parcellation

Subcortical regions from the Craddock 200-parcel spatially constrained
spectral clustering parcellation (Craddock et al., 2012). Contains 2D
polygon geometry and 3D meshes.

## Usage

``` r
craddock200_subcortical()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (subcortical).

## References

Craddock RC et al. (2012). A whole brain fMRI atlas generated via
spatially constrained spectral clustering.
[doi:10.1002/hbm.21333](https://doi.org/10.1002/hbm.21333)

## See also

Other ggseg_atlases:
[`adhd200_200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cerebellar.md),
[`adhd200_200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cortical.md),
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md),
[`adhd200_400_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cortical.md),
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md)

Other subcortical_atlases:
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md)

## Examples

``` r
craddock200_subcortical()
#> 
#> ── craddock200_subcortical ggseg atlas ─────────────────────────────────────────
#> Type: subcortical
#> Regions: 19
#> Hemispheres: NA
#> Views: axial_2, coronal_2
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (meshes)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi region      label    display
#> 1  <NA>    015 Parcel_015 Parcel 015
#> 2  <NA>    018 Parcel_018 Parcel 018
#> 3  <NA>    030 Parcel_030 Parcel 030
#> 4  <NA>    037 Parcel_037 Parcel 037
#> 5  <NA>    045 Parcel_045 Parcel 045
#> 6  <NA>    047 Parcel_047 Parcel 047
#> 7  <NA>    048 Parcel_048 Parcel 048
#> 8  <NA>    067 Parcel_067 Parcel 067
#> 9  <NA>    068 Parcel_068 Parcel 068
#> 10 <NA>    084 Parcel_084 Parcel 084
#> ... with 9 more rows
```
