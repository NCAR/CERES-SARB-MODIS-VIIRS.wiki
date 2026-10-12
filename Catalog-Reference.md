# Catalog Reference

The packaged [catalog.yaml](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/sarb_aod/data/catalog.yaml) defines product versions and reader variable maps. Most users only select its products and streams in run YAML. This page documents every catalog field for users who need a complete custom catalog. Unknown fields are forbidden. Use unique YAML keys; unlike the run/profile loader, the catalog's YAML reader does not independently reject duplicate keys before schema validation.

## Supported Products and Streams

| Product | Platform | Stream IDs | Catalog collections → filename tokens | Format |
|---|---|---|---|---|
| `MOD04_L2` | Terra | `terra_db`, `terra_dt` | `6.1` → `061`, `7` → `007` | hdf4, netcdf4 |
| `MYD04_L2` | Aqua | `aqua_db`, `aqua_dt` | `6.1` → `061`, `7` → `007` | hdf4, netcdf4 |
| `AERDB_L2_VIIRS_SNPP` | SNPP | `snpp_db` | `2` → `002`, `2.1` → `021` | netcdf4 |
| `AERDB_L2_VIIRS_NOAA20` | NOAA-20 | `noaa20_db` | `2` → `002`, `2.1` → `021` | netcdf4 |
| `AERDT_L2_VIIRS_SNPP` | SNPP | `snpp_dt` | `2.1` → `021` | netcdf4 |
| `AERDT_L2_VIIRS_NOAA20` | NOAA-20 | `noaa20_dt` | `2` → `002`, `2.1` → `021` | netcdf4 |

MODIS C6.1 is HDF4 and C7 is NetCDF4. C7 includes DB ocean and a native combined-product recipe. VIIRS DB 2.1 is only a historical option for NOAA-20 in September 2020; SNPP DB 2.1 begins in June 2026 in the recorded catalog notes. The AMI NOAA-20 DT `2` recipe was checked against product version 2.0.1 files; it is distinct from DT `2.1` (token `021`). Catalog support does not guarantee public CMR availability or local archive completeness for a date.

## Custom Catalog Example

Copy the full packaged catalog before editing variables:

```bash
cp sarb_aod/data/catalog.yaml config/catalogs/my_catalog.yaml
```

Add this to a complete run config:

```yaml
catalog: config/catalogs/my_catalog.yaml
```

For example, a variable reference can select a wavelength by its actual named dimension:

```yaml
name: Corrected_Optical_Depth_Land
select:
  "Solution_3_Land:mod04": 1
```

That example is the MODIS C6.1 land recipe, not a universal dimension name. Inspect the chosen collection's existing recipe and real file metadata before changing it. The tracked `config/catalogs/modis_best_ocean.yaml` is a complete alternate catalog used for a Best Ocean sensitivity experiment. Reader-map changes affect processing fingerprints and can invalidate grid resumption.

The following tables cover the full catalog schema. Required/default semantics are the same as in [Configuration Reference](Configuration-Reference).

## Catalog Root

Set `catalog: path/to/catalog.yaml` in a run to replace the packaged catalog completely. Start by copying the packaged file; a partial override is not merged into it.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `products` | **Required** | mapping to object (ProductSpec) | Mapping from short name to product definition; all selected run products must exist here. |

## Product

Product short names are the keys under `products`.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `products.<product>.platform` | **Required** | string | Platform label used in input templates, such as `Terra`, `Aqua`, `SNPP`, or `NOAA20`. |
| `products.<product>.instrument` | **Required** | string | Instrument label used in input templates, normally `MODIS` or `VIIRS`. |
| `products.<product>.provider` | `"LAADS"` | string | CMR provider passed to satellite search. |
| `products.<product>.stream_prefix` | **Required** | string (pattern `^[a-z][a-z0-9]*$`) | Lowercase letter followed by lowercase letters/digits. Stream ID combines this prefix with `_dt` or `_db`. |
| `products.<product>.collections` | **Required** | mapping to object (CollectionSpec) | Mapping from quoted version keys to collection definitions. |

## Collection

The key is the run’s collection identifier. Reader activation requires appropriate geolocation and algorithm maps.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `products.<product>.collections.<collection>.cmr_version` | **Required** | string | Version identifier used for CMR search. |
| `products.<product>.collections.<collection>.file_token` | **Required** | string | Collection token in source filenames, such as `061`, `007`, `002`, or `021`. |
| `products.<product>.collections.<collection>.file_format` | **Required** | `"hdf4"`, `"netcdf4"` | File format for verification and reader dispatch. |
| `products.<product>.collections.<collection>.geolocation` | `null` | object (Geolocation) or null | Geolocation/time mapping; required whenever `algorithms` is nonempty. |
| `products.<product>.collections.<collection>.algorithms` | `{}` | mapping to object (AlgorithmSpec) | Mapping of `dt` and/or `db` to algorithm specifications; empty means no gridding reader is declared. |
| `products.<product>.collections.<collection>.combined_product` | `null` | object (CombinedProductSpec) or null | Optional independent native combined recipe, required by an enabled combined diagnostic run. |

## Geolocation

Here and below `<collection>` abbreviates `products.<product>.collections.<collection>`.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `<collection>.geolocation.lat` | **Required** | string (min length 1) | Nonempty latitude variable/group path. |
| `<collection>.geolocation.lon` | **Required** | string (min length 1) | Nonempty longitude variable/group path. |
| `<collection>.geolocation.time` | **Required** | string or null | Required key. Nonempty variable path for `tai93`; explicitly null for `coverage_attrs`. |
| `<collection>.geolocation.time_kind` | **Required** | `"tai93"`, `"coverage_attrs"` | Read TAI93 variable values or derive times from coverage attributes. |

## Algorithm

The suffix of `family` must agree with the algorithm key. C6.1 DB has land only; recipes may support both surfaces.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `<collection>.algorithms.<dt_or_db>.family` | **Required** | `"modis_dt"`, `"modis_db"`, `"viirs_dt"`, `"viirs_db"` | Selects QC and uncertainty families. |
| `<collection>.algorithms.<dt_or_db>.surfaces` | **Required** | mapping to object (SurfaceVars) (min entries 1) | Nonempty mapping of `land` and/or `ocean` to surface-variable objects. |
| `<collection>.algorithms.<dt_or_db>.alternates` | `{}` | mapping to mapping to object (SurfaceVars) | Preset-name mapping to replacement surface-variable objects. Alternate surfaces must already exist in the base recipe; for example `cam7_v2` changes MODIS ocean fields. |

## Surface Variables

`<algorithm>` abbreviates a complete collection/algorithm path. The same object is used under `<algorithm>.alternates.<preset>.<surface>`.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `<algorithm>.surfaces.<surface>.aod` | **Required** | object (VarRef) | Variable reference for physical AOD. |
| `<algorithm>.surfaces.<surface>.qa` | **Required** | object (VarRef) | Variable reference for QA. |
| `<algorithm>.surfaces.<surface>.sigma` | `null` | object (VarRef) or null | Optional retrieval uncertainty variable. Null selects the family fallback when available; it does not synthesize missing DB uncertainty. |

## Variable Reference

Used for every `aod`, `qa`, `sigma`, and combined `algorithm_flag` reference.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `<variable>.name` | **Required** | string (min length 1) | Nonempty HDF SDS name or NetCDF group/variable path. |
| `<variable>.select` | `null` | mapping to integer or null | Optional mapping from nonempty dimension names to nonnegative indices. Always select wavelength by name, not positional dimension order. |

## Combined Recipe

Producer-supplied combined diagnostic, independent of primary DT/DB streams.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `<collection>.combined_product.aod` | **Required** | object (VarRef) | Native combined AOD variable reference. |
| `<collection>.combined_product.qa` | **Required** | object (VarRef) | Native combined QA variable reference. |
| `<collection>.combined_product.algorithm_flag` | **Required** | object (VarRef) | Native DT/DB/mixed category variable reference. |
