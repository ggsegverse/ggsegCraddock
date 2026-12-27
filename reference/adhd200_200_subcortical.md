# ADHD-200 CC200 Subcortical Atlas

Subcortical parcellation from the Craddock CC200 clustering.

## Usage

``` r
adhd200_200_subcortical()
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
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md),
[`adhd200_400_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cortical.md),
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

Other subcortical_atlases:
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

## Examples

``` r
adhd200_200_subcortical()
#> 
#> ── adhd200_200_subcortical ggseg atlas ─────────────────────────────────────────
#> Type: subcortical
#> Regions: 16
#> Hemispheres: NA
#> Views: axial_2, coronal_2
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (meshes)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi      region       label     display
#> 1  <NA> region 0001 region_0001 region_0001
#> 2  <NA> region 0008 region_0008 region_0008
#> 3  <NA> region 0014 region_0014 region_0014
#> 4  <NA> region 0031 region_0031 region_0031
#> 5  <NA> region 0033 region_0033 region_0033
#> 6  <NA> region 0040 region_0040 region_0040
#> 7  <NA> region 0045 region_0045 region_0045
#> 8  <NA> region 0046 region_0046 region_0046
#> 9  <NA> region 0054 region_0054 region_0054
#> 10 <NA> region 0067 region_0067 region_0067
#> ... with 6 more rows
```
