# ADHD-200 CC400 Cerebellar Atlas

Cerebellar parcellation from the Craddock CC400 clustering, drawn on the
SUIT cerebellar flatmap.

## Usage

``` r
adhd200_400_cerebellar()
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
[`adhd200_200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cerebellar.md),
[`adhd200_200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cortical.md),
[`adhd200_200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_subcortical.md),
[`adhd200_400_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cortical.md),
[`adhd200_400_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_subcortical.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md),
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

Other cerebellar_atlases:
[`adhd200_200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cerebellar.md),
[`craddock200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cerebellar.md)

## Examples

``` r
adhd200_400_cerebellar()
#> 
#> ── adhd200_400_cerebellar ggseg atlas ──────────────────────────────────────────
#> Type: cerebellar
#> Regions: 43
#> Hemispheres: right, left, midline
#> Views: flatmap
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>     hemi region             label     display
#> 1  right   0003 right_region_0003 Region 0003
#> 2  right   0007 right_region_0007 Region 0007
#> 3  right   0019 right_region_0019 Region 0019
#> 4   left   0036  left_region_0036 Region 0036
#> 5  right   0039 right_region_0039 Region 0039
#> 6  right   0042 right_region_0042 Region 0042
#> 7   left   0043  left_region_0043 Region 0043
#> 8   left   0046  left_region_0046 Region 0046
#> 9  right   0057 right_region_0057 Region 0057
#> 10  left   0067  left_region_0067 Region 0067
#> ... with 33 more rows
```
