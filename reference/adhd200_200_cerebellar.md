# ADHD-200 CC200 Cerebellar Atlas

Cerebellar parcellation from the Craddock CC200 clustering, drawn on the
SUIT cerebellar flatmap.

## Usage

``` r
adhd200_200_cerebellar()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cerebellar).

## References

Craddock RC, et al. (2012). *Human Brain Mapping*, 33(8):1914-1928.
[doi:10.1002/hbm.21333](https://doi.org/10.1002/hbm.21333)

## See also

Other ggseg_atlases:
[`adhd200_200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cortical.md),
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md),
[`adhd200_400_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cortical.md),
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

Other cerebellar_atlases:
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md)

## Examples

``` r
adhd200_200_cerebellar()
#> 
#> ── adhd200_200_cerebellar ggseg atlas ──────────────────────────────────────────
#> Type: cerebellar
#> Regions: 22
#> Hemispheres: left, right, midline
#> Views: flatmap
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>     hemi      region             label     display
#> 1   left region 0009  left_region_0009 region_0009
#> 2   left region 0019  left_region_0019 region_0019
#> 3  right region 0030 right_region_0030 region_0030
#> 4  right region 0050 right_region_0050 region_0050
#> 5   left region 0057  left_region_0057 region_0057
#> 6   left region 0061  left_region_0061 region_0061
#> 7  right region 0069 right_region_0069 region_0069
#> 8   left region 0079  left_region_0079 region_0079
#> 9   left region 0102  left_region_0102 region_0102
#> 10 right region 0104 right_region_0104 region_0104
#> ... with 12 more rows
```
