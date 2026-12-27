# ADHD-200 CC200 Cortical Atlas

Cortical parcellation from the Craddock CC200 spatially constrained
spectral clustering of 650 ADHD-200 subjects.

## Usage

``` r
adhd200_200_cortical()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cortical).

## References

Craddock RC, et al. (2012). *Human Brain Mapping*, 33(8):1914-1928.
[doi:10.1002/hbm.21333](https://doi.org/10.1002/hbm.21333)

## See also

Other ggseg_atlases:
[`adhd200_200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cerebellar.md),
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md),
[`adhd200_400_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cortical.md),
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

Other cortical_atlases:
[`adhd200_400_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cortical.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md)

## Examples

``` r
adhd200_200_cortical()
#> 
#> ── adhd200_200_cortical ggseg atlas ────────────────────────────────────────────
#> Type: cortical
#> Regions: 152
#> Hemispheres: left, right
#> Views: inferior, lateral, medial, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi      region          label     display
#> 1  left region 0013 lh_region_0013 region_0013
#> 2  left region 0015 lh_region_0015 region_0015
#> 3  left region 0016 lh_region_0016 region_0016
#> 4  left region 0017 lh_region_0017 region_0017
#> 5  left region 0021 lh_region_0021 region_0021
#> 6  left region 0026 lh_region_0026 region_0026
#> 7  left region 0027 lh_region_0027 region_0027
#> 8  left region 0028 lh_region_0028 region_0028
#> 9  left region 0032 lh_region_0032 region_0032
#> 10 left region 0036 lh_region_0036 region_0036
#> ... with 156 more rows
```
