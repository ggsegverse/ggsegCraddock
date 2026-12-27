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
#>     hemi     region            label    display
#> 1   left parcel 009  left_Parcel_009 Parcel_009
#> 2  right parcel 010 right_Parcel_010 Parcel_010
#> 3   left parcel 036  left_Parcel_036 Parcel_036
#> 4  right parcel 041 right_Parcel_041 Parcel_041
#> 5   left parcel 052  left_Parcel_052 Parcel_052
#> 6  right parcel 077 right_Parcel_077 Parcel_077
#> 7   left parcel 080  left_Parcel_080 Parcel_080
#> 8  right parcel 086 right_Parcel_086 Parcel_086
#> 9   left parcel 103  left_Parcel_103 Parcel_103
#> 10 right parcel 118 right_Parcel_118 Parcel_118
#> ... with 7 more rows
```
