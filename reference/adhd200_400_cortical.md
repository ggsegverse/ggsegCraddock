# ADHD-200 CC400 Cortical Atlas

Cortical parcellation from the Craddock CC400 spatially constrained
spectral clustering of 650 ADHD-200 subjects.

## Usage

``` r
adhd200_400_cortical()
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
[`adhd200_200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cortical.md),
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md),
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

Other cortical_atlases:
[`adhd200_200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cortical.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md)

## Examples

``` r
adhd200_400_cortical()
#> 
#> ── adhd200_400_cortical ggseg atlas ────────────────────────────────────────────
#> Type: cortical
#> Regions: 272
#> Hemispheres: left, right
#> Views: inferior, lateral, medial, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi      region          label     display
#> 1  left region 0001 lh_region_0001 region_0001
#> 2  left region 0006 lh_region_0006 region_0006
#> 3  left region 0008 lh_region_0008 region_0008
#> 4  left region 0011 lh_region_0011 region_0011
#> 5  left region 0012 lh_region_0012 region_0012
#> 6  left region 0014 lh_region_0014 region_0014
#> 7  left region 0015 lh_region_0015 region_0015
#> 8  left region 0016 lh_region_0016 region_0016
#> 9  left region 0020 lh_region_0020 region_0020
#> 10 left region 0023 lh_region_0023 region_0023
#> ... with 286 more rows
```
