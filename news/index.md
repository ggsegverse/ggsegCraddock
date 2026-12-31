# Changelog

## ggsegCraddock 2.0.2

- The package describes itself as part of the ggsegverse

## ggsegCraddock 2.0.1

- `region` drops the tokens that name no structure – a hemisphere left
  inside the name, and generic filler like `region`, `parcel` and
  `7networks`. Where the hemisphere was in the name, `region` now groups
  the two sides instead of splitting them
- Auto-derived `display` names are readable: separators become spaces
  and the result is title-cased. Acronyms and designations keep the
  source’s own casing, and a curated `display` is untouched
- `label` is unchanged, so anything keyed on it – as it should be – is
  unaffected

## ggsegCraddock 2.0.0

- All nine atlases are rebuilt with the current ggseg.extra pipeline as
  S7 `ggseg_atlas` objects; `$` access no longer works, use the
  ggseg.formats accessors. `region` follows the label/region/display
  contract and `display` keeps the source spelling. Requires
  ggseg.formats \>= 0.0.4.9073
- The subcortical backdrop is the `aseg` cortical ribbon; the 4 mm grids
  are regridded onto the `aseg` first (ggseg.extra \>= 1.9.9.9198)
- Subcortical parcels keep most of their voxel outline (light Chaikin
  polish, prune floor 10) and are shown in three slabs, so the
  functional clusters read as continuing from slice to slice rather than
  as dots

## ggsegCraddock 1.0.3

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped
  installs. Plots are unchanged.

## ggsegCraddock 1.0.0

- Initial release with `craddock200_cortical` and
  `craddock200_subcortical` atlases as unified `ggseg_atlas` objects for
  the ggseg 2.0 ecosystem.
