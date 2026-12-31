# ADHD-200 CC400 Subcortical Atlas

Subcortical parcellation from the Craddock CC400 clustering.

## Usage

``` r
adhd200_400_subcortical()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (subcortical).

## References

Craddock RC, et al. (2012). *Human Brain Mapping*, 33(8):1914-1928.
[doi:10.1002/hbm.21333](https://doi.org/10.1002/hbm.21333)

## See also

Other ggseg_atlases:
[`adhd200_200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cerebellar.md),
[`adhd200_200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cortical.md),
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md),
[`adhd200_400_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cortical.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

Other subcortical_atlases:
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

## Examples

``` r
adhd200_400_subcortical()
#> 
#> ── adhd200_400_subcortical ggseg atlas ─────────────────────────────────────────
#> Type: subcortical
#> Regions: 36
#> Hemispheres: NA
#> Views: axial_2, coronal_1, coronal_2
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (meshes)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi region       label     display
#> 1  <NA>   0018 region_0018 Region 0018
#> 2  <NA>   0030 region_0030 Region 0030
#> 3  <NA>   0034 region_0034 Region 0034
#> 4  <NA>   0035 region_0035 Region 0035
#> 5  <NA>   0038 region_0038 Region 0038
#> 6  <NA>   0045 region_0045 Region 0045
#> 7  <NA>   0068 region_0068 Region 0068
#> 8  <NA>   0080 region_0080 Region 0080
#> 9  <NA>   0083 region_0083 Region 0083
#> 10 <NA>   0085 region_0085 Region 0085
#> ... with 26 more rows
```
