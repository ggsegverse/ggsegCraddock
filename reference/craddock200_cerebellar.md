# Craddock 200 Cerebellar Parcellation

Cerebellar regions from the Craddock 200-parcel spatially constrained
spectral clustering parcellation (Craddock et al., 2012), drawn on the
SUIT cerebellar flatmap. The parcellation covers the whole brain, so the
parcels that fall in the cerebellum are separated out here rather than
left among the subcortical structures.

## Usage

``` r
craddock200_cerebellar()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cerebellar).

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
[`craddock200_cortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_cortical.md),
[`craddock200_subcortical()`](https://ggsegverse.github.io/ggsegCraddock/reference/craddock200_subcortical.md)

Other cerebellar_atlases:
[`adhd200_200_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_200_cerebellar.md),
[`adhd200_400_cerebellar()`](https://ggsegverse.github.io/ggsegCraddock/reference/adhd200_400_cerebellar.md)

## Examples

``` r
craddock200_cerebellar()
#> 
#> ── craddock200_cerebellar ggseg atlas ──────────────────────────────────────────
#> Type: cerebellar
#> Regions: 17
#> Hemispheres: left, right, midline
#> Views: flatmap
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>     hemi region            label    display
#> 1   left    009  left_Parcel_009 Parcel 009
#> 2  right    010 right_Parcel_010 Parcel 010
#> 3   left    036  left_Parcel_036 Parcel 036
#> 4  right    041 right_Parcel_041 Parcel 041
#> 5   left    052  left_Parcel_052 Parcel 052
#> 6  right    077 right_Parcel_077 Parcel 077
#> 7   left    080  left_Parcel_080 Parcel 080
#> 8  right    086 right_Parcel_086 Parcel 086
#> 9   left    103  left_Parcel_103 Parcel 103
#> 10 right    118 right_Parcel_118 Parcel 118
#> ... with 7 more rows
```
