# Configuration Reference

This reference covers **every public field** in the run/profile schema, including nested maps and metadata declarations. Defaults, types, enumerations, and numeric constraints were extracted from `sarb_aod/config/schema.py` at source revision `e3a682b822c720d0b8315be18c4e398b1c1b57b0` (2026-10-11); explanations and cross-field rules were checked against the implementation. Profiles and run YAML can override these defaults. `sarb-aod show-config` is the effective configuration for a particular invocation.

See [Configuring a Run](Configuration) for loading rules and complete examples; [Command Reference](Command-Reference) for CLI/environment controls; [Catalog Reference](Catalog-Reference) for the separate product schema. Numbers are ordinary YAML numbers, booleans are `true`/`false`, and optional values use `null`. Placeholders such as `<stream>` denote user-selected map keys, not literal YAML keys. Model class names in the type column identify nested objects described below.

## Sections

[Top Level](#top-level-keys) · [Paths](#paths) · [Period](#period) · [Stage](#stage) · [Grid](#grid) · [Streams](#stream-selection) · [Time](#time) · [AOD Correction](#aod-correction) · [QC](#qc) · [Uncertainty](#uncertainty) · [Weighting](#weighting) · [Output](#output) · [Combined Product](#combined-product) · [Despeckle](#despeckle) · [AERONET](#aeronet) · [Evaluation](#evaluation) · [Plots](#plots) · [Provenance](#provenance) · [Path Templates](#path-template-rules) · [Regions](#region-keys)

## Top-Level Keys

Only `paths`, `period`, and `stage` are required sections. Defaults below describe the schema before profile/run overrides. Empty `grid.streams` supports staging-only configs; gridding requires a nonempty selection.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `name` | `"run"` | string (pattern `^[A-Za-z0-9_.-]+$`) | Output/run identity. The YAML loader defaults this to the config filename stem; `run` is only the direct Python-model default. Use distinct names for retained processing variants. |
| `profile` | `null` | string or null | Machine profile name or YAML pathname. Selection priority: CLI, environment, then this field. |
| `catalog` | `null` | string (path) or null | Optional complete replacement catalog pathname, relative to the working directory if not absolute. Null uses the packaged catalog; see [Catalog Reference](Catalog-Reference). |
| `paths` | **Required** | object (PathsConfig) | Machine locations and path templates; see Paths below. |
| `period` | **Required** | object (Period) | Inclusive UTC date interval; see Period. |
| `stage` | **Required** | object (StageConfig) | Product/collection declaration and download controls, required even for read-only archive runs. |
| `grid` | Section defaults below | object (GridConfig) | Stream selection, grid, and missing-input policy. |
| `time` | Section defaults below | object (TimeConfig) | TAI93 conversion policy. |
| `aod_correction` | `{}` | mapping to object (AODCorrectionConfig) | Mapping from selected stream IDs to scale/offset objects. Omitted streams use identity correction. |
| `despeckle` | Section defaults below | object (DespeckleConfig) | Experimental spatial filter and paired-output controls. |
| `uncertainty` | Section defaults below | object (UncertaintyConfig) | Per-pixel weighting uncertainty controls; separate from evaluation expected errors. |
| `qc` | Section defaults below | object (QCConfig) | Retrieval quality and AOD-range controls. |
| `weighting` | Section defaults below | object (WeightingConfig) | Pixel/source aggregation and minimum-count controls. |
| `output` | Section defaults below | object (OutputConfig) | Canonical CAM output naming and clipping. |
| `combined_product` | Section defaults below | object (CombinedProductConfig) | Independent producer-combined AOD diagnostics, supported by the C7 catalog. |
| `aeronet` | Section defaults below | object (AeronetConfig) | Reference data acquisition and spectral conversion. |
| `evaluation` | Section defaults below | object (EvaluationConfig) | Matchup selection, sample support, and reporting. |
| `plots` | Section defaults below | object (PlotsConfig) | Plot suite, selection, style, and layout controls. |
| `provenance` | Section defaults below | object (ProvenanceConfig) | Declared software-development assistance metadata. |

## Paths

All templates are strings. Required placeholders and legal substitutions are listed after the field tables. Run paths override matching profile paths.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `paths.data_root` | **Required** | string (path) | Required root for default inputs, outputs, and caches. A production archive can use a separate absolute granule template. |
| `paths.granule_dir` | `"{data_root}/{platform}/{instrument}/{short_name}.{file_token}/{year}/{month}/{day}"` | string | Directory rendered per product, collection, and acquisition date. |
| `paths.granule_pattern` | `"*"` | string | Nonrecursive basename glob used to discover inputs. No slash, backslash, or `**`; must be nonempty. Use exact product/date/token filters for mixed archives. |
| `paths.archive_read_only` | `false` | boolean | Disables satellite staging, including dry-run staging, into this archive. Existing granules remain readable. |
| `paths.manifest` | `"{data_root}/{platform}/{instrument}/{short_name}.{file_token}/manifests/manifest_{start}_{end}.tsv"` | string | Satellite staging manifest TSV destination, rendered per product, collection, and period. |
| `paths.output` | `"{data_root}/CAM7/{stem}/{run}/{year}/{month}/{day}/{stem}.{yyyymmdd}.{sssss}.nc"` | string | Per-window NetCDF destination. Must contain `{sssss}` and a complete date. |
| `paths.evaluation_dir` | `"{data_root}/evaluation/{run}"` | string | Directory for matchup NetCDFs and CSV/JSON evaluation reports. |
| `paths.plot` | `"{data_root}/plots/{run}/{suite}/{name}.{start}-{end}.pdf"` | string | PDF path; must include `{run}`, `{suite}`, `{name}`, `{start}`, `{end}` and end in `.pdf`. Previews/reports use companion suffixes. |
| `paths.cartopy_data_dir` | `"{data_root}/cartopy"` | string | Explicit Natural Earth cache; normal plotting does not download assets. |
| `paths.summary` | `"{data_root}/CAM7/{stem}/{run}/summary_{start}_{end}.tsv"` | string | TSV destination. Include `{start}` and `{end}` for distinct monthly summaries; the monthly driver rejects collisions. |
| `paths.aeronet` | `"{data_root}/AERONET/{product}/{year}/{month}/{day}/AERONET_{product}_{avg}_{yyyymmdd}.csv"` | string | Daily cache path; must include `{product}`, `{avg}`, and a complete date. Site subsets share all-site caches. |

## Period

Both endpoints are UTC calendar dates and are included. End must not precede start.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `period.start` | **Required** | string (date) | First processing date, `YYYY-MM-DD`. |
| `period.end` | **Required** | string (date) | Last processing date, `YYYY-MM-DD`. |

## Stage

Collection values are quoted catalog keys. Each product needs a nonempty collection list. This declaration does not start acquisition.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `stage.products` | **Required** | mapping to list of string (min entries 1) | Mapping from product short name to collection strings. Every selection must exist in the catalog; every grid selection must be declared here. |
| `stage.auth_strategy` | `"netrc"` | `"netrc"`, `"environment"`, `"interactive"`, `"all"` | Earthaccess authentication strategy. `netrc` reads private credentials; `environment` uses Earthdata environment variables; `interactive` prompts; `all` lets earthaccess choose. |
| `stage.threads` | `8` | integer (at least 1; at most 32) | Download concurrency, independent of gridding workers. |
| `stage.size_rtol` | `0.0001` | number (at least 0.0; less than 0.1) | Relative tolerance when comparing local byte counts with CMR-advertised file sizes. |

## Grid

The only supported spatial grid is f09 and cadence is eight three-hour windows per day.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `grid.source` | `"f09"` | string | `f09`, or `file:<path>` to verify NetCDF `lat` and `lon` against canonical f09 centers to 0.000001 degree. File bounds are ignored; this is not an arbitrary-grid option. |
| `grid.times_per_day` | `8` | `8` only | Fixed at 8; other cadences are unsupported. |
| `grid.edge_granules` | `false` | boolean | Also read the previous acquisition day’s final matching granule for products with primary-day data. Missing edges are recorded. Default is off. |
| `grid.missing_products` | `"error"` | `"error"`, `"fill"` | `error` fails a day if a selected product has no primary granules. `fill` uses remaining products and writes missing-AOD/zero-count windows when none remain; I/O and corrupt-file errors still fail. |
| `grid.streams` | `{}` | mapping to object (StreamSelection) | Mapping from stream IDs to product/collection objects. All streams of one product must use the same collection. See [Catalog Reference](Catalog-Reference). |

## Stream Selection

Repeat this object for each platform/algorithm stream. For example `terra_dt: {product: MOD04_L2, collection: "6.1"}`.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `grid.streams.<stream>.product` | **Required** | string | Catalog product short name compatible with the stream prefix and algorithm. |
| `grid.streams.<stream>.collection` | **Required** | string | One catalog collection string; must also appear in `stage.products` for this product. |

## Time

Applies to TAI93 timestamps; VIIRS DT coverage-attribute timing is handled by its reader.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `time.leap_seconds` | `"apply"` | `"apply"`, `"ignore"` | `apply` converts TAI93 to UTC using leap-second offsets; `ignore` reproduces the historical naive convention. |

## AOD Correction

Keys must be selected `grid.streams` IDs. Values must be finite. Corrections apply after retrieval QC and uncertainty estimation, throughout the period; original pixel uncertainty is retained. Coefficients are manual, not fitted.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `aod_correction.<stream>.scale` | `1.0` | number | Multiplier applied to retained satellite AOD. Any finite number is accepted; no positivity constraint is imposed. |
| `aod_correction.<stream>.offset` | `0.0` | number | Additive AOD adjustment after scaling. Corrected pixels are not clipped or QC-screened again; final CAM clipping remains controlled by `output`. |

## QC

The retrieval-team preset uses DT land QA 3, DT ocean QA at least 1, and DB QA at least 2. Family/surface overrides take priority. Bounds are inclusive.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `qc.preset` | `"retrieval_team"` | `"retrieval_team"`, `"cam7_v2"` | `retrieval_team` uses Average Ocean and six-decimal decoded AOD. `cam7_v2` uses QA at least 1, MODIS Best Ocean, and unrounded scaling; it does not choose weighting or time settings. |
| `qc.aod_min` | `-0.05` | number | Finite lower AOD limit. Default becomes 0 when `preset: cam7_v2`; that preset forbids negative lower bounds. |
| `qc.aod_max` | `5.0` | number | Finite upper AOD limit; must not be below `aod_min`. |
| `qc.overrides` | `{}` | mapping to mapping to object (QAOverride) | Mapping from `modis_dt`, `modis_db`, `viirs_dt`, or `viirs_db` to `land`/`ocean` QA override objects. Omitted entries retain preset rules. |

## QA Override

Each explicit surface override requires its threshold.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `qc.overrides.<family>.<surface>.qa_min` | **Required** | integer (at least 1; at most 3) | Strict integer minimum QA, from 1 through 3. QA itself must be an integral flag in the source-valid range. |

## Uncertainty

Supplied retrieval uncertainty takes precedence. Missing DB uncertainty remains missing. Envelope coefficients are finite nonnegative pairs: a constant contribution followed by an AOD-magnitude-dependent coefficient.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `uncertainty.sigma_floor` | `0.01` | number (greater than 0) | Positive minimum pixel uncertainty, also used by count weighting for a single pixel when requested. |
| `uncertainty.envelopes` | `{"modis_dt": {"land": [0.05, 0.15], "ocean": [0.03, 0.1]}, "viirs_dt": {"land": [0.05, 0.15], "ocean": [0.05, 0.15]}}` | mapping to mapping to pair of number, number (min items 2; max items 2) | Mapping of `modis_dt`/`viirs_dt` to `land`/`ocean` pairs. A user-supplied mapping replaces schema defaults rather than filling unspecified schema entries; supply all needed families/surfaces. |

## Weighting

See [Algorithms](Algorithms) for the interpretation of uncertainty and stream correlation.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `weighting.method` | `"gls"` | `"gls"`, `"count"` | `gls` uses pixel uncertainty and a correlated within-stream error model. `count` gives accepted retrievals equal influence. |
| `weighting.rho` | `0.5` | number (at least 0; at most 1) | Within-stream error correlation, 0 through 1, used only by GLS. The default 0.5 remains provisional. |
| `weighting.birge` | `true` | boolean | In GLS, inflate uncertainty when multiple streams disagree more than expected; never reduces uncertainty or changes the mean. |
| `weighting.min_pixels` | `1` | integer (at least 1) | Strict positive integer minimum total accepted pixel count for an estimate. Includes accepted pixels lacking sigma, though those pixels cannot enter GLS weighted sums. |
| `weighting.single_pixel_sigma` | `"floor"` | `"floor"`, `"zero"` | Count weighting only: use `uncertainty.sigma_floor` or zero when just one pixel contributes. |

## Output

File destinations are configured separately in `paths.output`.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `output.stem` | `"MODIS_VIIRS_AOD_3hr_f09"` | string (pattern `^[A-Za-z0-9_.-]+$`) | Filename stem: letters, digits, underscore, dot, or hyphen only. |
| `output.clip_negative_mean` | `true` | boolean | Clip final primary/sensor AOD means at zero while preserving missing values. Native C7 combined diagnostics retain their own negative values. |

## Combined Product

Each selected grid collection must define a native combined recipe when enabled. This independent arithmetic diagnostic never contributes as an extra source in the primary merge.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `combined_product.enabled` | `false` | boolean | Write producer-supplied combined AOD and algorithm-category diagnostics; supported for MODIS C7. |
| `combined_product.qa_min` | `0` | integer (at least 0; at most 3) | Minimum native combined QA. At 0, finite AOD with QA 0 is retained; source QA must still be an integer 0–3 and its algorithm flag 0–2. |
| `combined_product.aod_min` | `-0.1` | number | Finite inclusive native AOD lower bound; must be strictly below `aod_max`. No final nonnegative clipping. |
| `combined_product.aod_max` | `5.0` | number | Finite inclusive native AOD upper bound. |

## Despeckle

Disabled by default. Enabled runs require latitude bands and write paired fields while preserving canonical CAM AOD. These defaults are trial settings, not scientifically promoted thresholds.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `despeckle.enabled` | `false` | boolean | Activate per-stream spatial filtering and paired output. |
| `despeckle.latitude_bands` | `[]` | list of pair of number, number (min items 2; max items 2) | List of `[south, north]` degree pairs, from -90 through 90 with south less than north. Center endpoints are inclusive. Overlapping/touching bands are merged; at least one is required when enabled. |
| `despeckle.radius_km` | `150.0` | number (greater than 0; at most 20015.086796020572) | Positive great-circle neighborhood radius, at most half Earth’s circumference using a 6371 km radius; neighbors may lie outside target bands. |
| `despeckle.aod_min` | `0.5` | number (at least 0) | Nonnegative high-AOD candidate threshold. Candidates at or above this threshold are tested. |
| `despeckle.min_valid_area_fraction` | `0.2` | number (greater than 0; at most 1) | Required valid-neighbor area fraction, greater than zero through 1. |
| `despeckle.min_valid_neighbors` | `5` | integer (at least 3) | Strict integer minimum valid neighbors, at least 3. |
| `despeckle.spike` | Section defaults below | object (DespeckleSpikeConfig) | Robust high-spike detection/replacement settings in addition to isolation masking. |

## Despeckle Spike

These controls take effect only when parent despeckling is enabled. Disabling spike detection leaves isolation filtering active.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `despeckle.spike.enabled` | `true` | boolean | Enable supported high-spike detection. |
| `despeckle.spike.mad_multiplier` | `3.0` | number (greater than 0) | Positive multiplier of the robust median-absolute-deviation spread threshold. |
| `despeckle.spike.min_excess` | `0.2` | number (greater than 0) | Positive minimum AOD excess over neighborhood median required for a spike. |
| `despeckle.spike.action` | `"neighbor_mean"` | `"neighbor_mean"`, `"mask"` | `neighbor_mean` replaces eligible spikes using supported original unflagged neighbors; `mask` makes them missing. Insufficient replacement support is masked. |

## AERONET

The evaluator requires all-point caches. Site choices are checked against the service catalog; caches still contain all sites.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `aeronet.product` | `"AOD20"` | `"AOD10"`, `"AOD15"`, `"AOD20"` | Direct-sun quality level: `AOD10` Level 1.0, `AOD15` Level 1.5, or `AOD20` Level 2.0. |
| `aeronet.avg` | `"all_points"` | `"all_points"`, `"daily"` | Fetch all observations or service daily averages. Use `all_points` for every implemented evaluation mode. |
| `aeronet.min_interval_s` | `6.0` | number (at least 6.0) | Minimum seconds between service requests; cannot be less than 6. |
| `aeronet.retries` | `3` | integer (at least 0) | Strict nonnegative integer retry count for fetch failures. |
| `aeronet.sites` | `null` | list of string or null | Null selects all sites; otherwise provide a nonempty list of unique, trimmed service site identifiers. |
| `aeronet.spectral` | `"quadratic_loglog"` | `"quadratic_loglog"`, `"angstrom_500"` | Convert to 550 nm using the quadratic log-log method with long-wave fallback, or the 500 nm Ångström method. |
| `aeronet.include_extrapolated` | `true` | boolean | Retain flagged long-wave spectral extrapolations in primary comparisons; exclusion keeps diagnostic identity. |
| `aeronet.instrument_sigma` | `0.01` | number (greater than 0) | Positive reference instrument uncertainty contribution. Reference-window uncertainty also includes observation spread, not a standard error. |

## Evaluation

Pairing mode is selected by the CLI. Daily acceptance thresholds are fixed in code. Gridded variants use separate output suffixes. These settings do not affect L2 evaluation, which always uses the original corrected retrievals and available overpass support.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `evaluation.aod_variant` | `"unfiltered"` | `"unfiltered"`, `"filtered"` | Choose unfiltered or paired filtered AOD for grid evaluation, summaries, and ordinary plots. Filtered requires enabled paired grid files. |
| `evaluation.sample_support` | `"available"` | `"available"`, `"common"` | `available` uses each variant’s valid cells/windows. `common` intersects paired support before temporal averaging using original counts. |
| `evaluation.min_samples` | `3` | integer (at least 1) | Strict positive integer minimum paired samples for reported statistics; distinct from spatial/temporal observation minima. |
| `evaluation.round_precision` | `4` | integer (at least 0; at most 15) | Decimal places in display/output formatting, 0 through 15. Scientific gates use unrounded metrics. |
| `evaluation.ee` | `{"dt_land": {"lower_intercept": 0.05, "lower_slope": 0.15, "upper_intercept": 0.05, "upper_slope": 0.15}, "dt_ocean": {"lower_intercept": 0.02, "lower_slope": 0.1, "upper_intercept": 0.04, "upper_slope": 0.1}, "db_land": {"lower_intercept": 0.05, "lower_slope": 0.2, "upper_intercept": 0.05, "upper_slope": 0.2}, "viirs_db_water": {"lower_intercept": 0.03, "lower_slope": 0.1, "upper_intercept": 0.03, "upper_slope": 0.1}}` | mapping to object (ExpectedErrorEnvelopeConfig) | All four named expected-error envelopes; independent of weighting sigma. Supplying this mapping must define exactly the four required classes. |
| `evaluation.radius_km` | `25` | number (greater than 0) | Positive L2 pixel-to-site search radius; daily grid selection uses nearest cell centers instead. |
| `evaluation.time_minutes` | `30` | number (at least 0) | Nonnegative L2 matching tolerance on each side of the overpass. |
| `evaluation.min_pixels` | `3` | integer (at least 1) | Strict positive integer minimum satellite pixels in an L2 matchup; distinct from `weighting.min_pixels`. |
| `evaluation.min_aeronet` | `2` | integer (at least 1) | Strict positive integer minimum reference observations in an L2 matchup. |
| `evaluation.min_aeronet_grid` | `2` | integer (at least 1) | Strict positive integer minimum reference observations for a grid matchup/day. |
| `evaluation.high_elevation_m` | `1000` | number | Finite site-elevation threshold in meters for diagnostic flags, not an automatic site exclusion. |

## Expected-Error Envelope

Classes must be exactly `dt_land`, `dt_ocean`, `db_land`, and `viirs_db_water`. The lower/upper values describe allowed error magnitudes below/above the reference. Each object requires all four finite, nonnegative values; defaults for the complete mapping appear above.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `evaluation.ee.<class>.lower_intercept` | **Required** | number (at least 0) | Constant contribution to the lower expected-error magnitude. |
| `evaluation.ee.<class>.lower_slope` | **Required** | number (at least 0) | AERONET-AOD-dependent contribution to the lower expected-error magnitude. |
| `evaluation.ee.<class>.upper_intercept` | **Required** | number (at least 0) | Constant contribution to the upper expected-error magnitude. |
| `evaluation.ee.<class>.upper_slope` | **Required** | number (at least 0) | AERONET-AOD-dependent contribution to the upper expected-error magnitude. |

## Plots

Suite names are enumerated in the table. Map selection always includes global; `all` adds regions active during the period. Rendering needs grids and any required evaluation archives.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `plots.context` | `"publication"` | `"default"`, `"presentation"`, `"publication"` | DAVINCI-style font/layout scale context. |
| `plots.aod_fill` | `"pcolormesh"` | `"pcolormesh"`, `"contourf"` | Dense AOD rendering as `pcolormesh` or `contourf`; filled layers remain rasterized. |
| `plots.coastline_resolution` | `"110m"` | `"110m"`, `"50m"` | Cached Natural Earth coastline resolution. |
| `plots.suites` | `["aod_maps", "aod_differences"]` | list of `"aod_maps"`, `"aod_differences"`, `"aod_despeckle_comparison"`, `"aeronet_site_bias"`, `"aeronet_site_timeseries"`, `"aeronet_regional_timeseries"`, `"aeronet_scatter"`, `"evaluation_summary"` | Nonempty list of unique suite names. The full enum is shown below; see [Validation and Plots](Validation-and-Plots) for purposes. |
| `plots.regions` | `null` | `"all"` only or list of string or null | Null or an empty list gives global only; `all` adds active regions; a list selects known region names/aliases. Duplicate normalized regions are rejected. |
| `plots.sites` | Section defaults below | object (PlotSiteSelection) or list of string | Explicit unique site-name list or top-N selection object; an empty list selects no individual sites. |
| `plots.site_sources` | `"product"` | `"product"`, `"sensor"`, `"stream"` | Source detail for site plots: combined product, sensor aggregates, or individual streams. |
| `plots.regional_layout` | `"timeseries"` | `"timeseries"`, `"summary"` | `timeseries` uses the existing inset layout; `summary` adds bottom provenance, context map, and daily-mean scatter panels. |
| `plots.regional_map_padding` | `0.25` | number (at least 0.05; at most 1) | Context-map geographic padding fraction for summary layout, 0.05 through 1. |
| `plots.regional_city_limit` | `6` | integer (at least 0; at most 20) | Strict integer maximum labeled cities in summary layout, 0 through 20. Zero disables cities; positive values require the prefetched populated-places layer. |

## Top-N Site Selection

Use this object instead of an explicit site-name list.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `plots.sites.select` | `"top_n"` | `"top_n"` only | Only `top_n` is supported. |
| `plots.sites.n` | `20` | integer (at least 1) | Strict positive integer number of most sampled sites to select. |

## Provenance

These settings describe development assistance, not numerical model execution. Configuration snapshots are embedded in outputs; never store credentials here.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `provenance.development_agents` | `[]` | list of object (DevelopmentAgent) | List of declaration objects. No agents are inferred automatically; leave unverified model details unknown. |

## Development Agent

All fields are strings. Repeat for each declared development/review tool. Defaults are intentionally conservative.

| Option | Default | Type / Allowed Values | Meaning |
|---|---|---|---|
| `provenance.development_agents[].tool` | `"unknown"` | string | Tool name/version when known. |
| `provenance.development_agents[].provider` | `"unknown"` | string | Tool/model provider when known. |
| `provenance.development_agents[].model_name` | `"unknown"` | string | Verified model name; do not infer it. |
| `provenance.development_agents[].model_version` | `"unknown"` | string | Verified model snapshot/version. |
| `provenance.development_agents[].reasoning_effort` | `"unknown"` | string | Verified declared effort setting. |
| `provenance.development_agents[].role` | `"code_development"` | string | Development role, for example `code_development` or `code_review`. |
| `provenance.development_agents[].notes` | `""` | string | Free-text context for the declaration. |

## Mapping Defaults and Validation

Profile/run nested dictionaries are deep-merged with each other, but Pydantic does not automatically merge a user-supplied mapping with a field's schema default mapping. If you set `uncertainty.envelopes`, supply every family/surface needed by the selected streams. If you set `evaluation.ee`, supply all four classes and all four coefficients per class. `qc.overrides` is intentionally sparse because its resolver falls back to the chosen preset.

`cam7_v2` dynamically changes an omitted `qc.aod_min` to 0. Collection/version values must be strings. All streams from the same product must select the same collection and must be declared in `stage.products`. Correction keys must match selected streams. Enabling combined diagnostics requires a compatible catalog recipe for every selected collection. Enabled despeckling requires at least one valid latitude band.

There is no temporal smoothing, automatic coefficient fitting, cross-stream correlation setting, arbitrary-grid/cadence setting, or configurable scientific acceptance threshold. `--workers`, `--pairing`, and job scheduling are command-level controls.

## Path Template Rules

Use plain named placeholders, for example `{year}/{month}/{day}`, without integer format specifiers: the renderer already supplies zero-padded strings. `year` is four digits, `month`/`day` two, `doy` three, `yyyymmdd` eight, `sssss` five, and `start`/`end` are `YYYYMMDD`. `{collection}` is the catalog key; `{cmr_version}` the CMR search version; `{file_token}` the filename token. `{avg}` is `ALLPOINTS` or `DAILY` in AERONET filenames. Unknown placeholders are rejected.

| Setting | Allowed placeholders |
|---|---|
| `paths.granule_dir` | `{cmr_version}`, `{collection}`, `{data_root}`, `{day}`, `{doy}`, `{file_token}`, `{instrument}`, `{month}`, `{platform}`, `{short_name}`, `{year}`, `{yyyymmdd}` |
| `paths.granule_pattern` | `{cmr_version}`, `{collection}`, `{day}`, `{doy}`, `{file_token}`, `{instrument}`, `{month}`, `{platform}`, `{short_name}`, `{year}`, `{yyyymmdd}` |
| `paths.manifest` | `{cmr_version}`, `{collection}`, `{data_root}`, `{end}`, `{file_token}`, `{instrument}`, `{platform}`, `{short_name}`, `{start}` |
| `paths.output` | `{data_root}`, `{day}`, `{doy}`, `{month}`, `{run}`, `{sssss}`, `{stem}`, `{year}`, `{yyyymmdd}` |
| `paths.aeronet` | `{avg}`, `{data_root}`, `{day}`, `{doy}`, `{month}`, `{product}`, `{year}`, `{yyyymmdd}` |
| `paths.evaluation_dir` | `{data_root}`, `{run}` |
| `paths.cartopy_data_dir` | `{data_root}` |
| `paths.summary` | `{data_root}`, `{end}`, `{run}`, `{start}`, `{stem}` |
| `paths.plot` | `{data_root}`, `{end}`, `{name}`, `{run}`, `{start}`, `{suite}` |

A complete date in output/AERONET paths means `{yyyymmdd}`, all of `{year}/{month}/{day}`, or `{year}/{doy}`. Output additionally requires `{sssss}`. The validator allows a day-of-year layout, but the verified CAM namelist translation does not. CAM templates also forbid percent literals and format conversions/specifiers, require a directory prefix ending in `/`, and enforce template/path length limits. Prefer the shipped output layouts.

Use distinct `{run}` directories for retained variants even though the output schema does not require that placeholder. Monthly summaries must resolve to unique paths across the configured period. Filtered/common-support consumers add a variant/support suffix to summary, matchup/report, and ordinary plot names; the paired despeckle comparison suite manages its own names.

## Region Keys

Extents are west, east, south, north in degrees. Boxes include boundaries unless stated, can overlap, and apply no land/ocean mask. Global statistics are calculated from the original paired cohort, not summed from regions. Plot `all` omits date-limited regions outside their active interval.

| Key | Display name | Extent | Activity |
|---|---|---|---|
| `north_atlantic_ocean` | North Atlantic Ocean | `(-80.0, -10.0, 0.0, 35.0)` | All dates |
| `south_atlantic_ocean` | South Atlantic Ocean | `(-40.0, 20.0, -35.0, 0.0)` | All dates |
| `north_indian_ocean` | North Indian Ocean | `(40.0, 100.0, 0.0, 24.0)` | All dates |
| `north_africa` | North Africa (Sahara) | `(-18.0, 30.0, 0.0, 30.0)` | All dates |
| `southern_africa` | Southern Africa | `(8.0, 35.0, -30.0, 0.0)` | All dates |
| `eastern_us` | Eastern US | `(-95.0, -68.0, 25.0, 48.0)` | All dates |
| `western_us` | Western US | `(-125.0, -95.0, 25.0, 48.0)` | All dates |
| `canada` | Canada | `(-160.0, -60.0, 48.0, 70.0)` | All dates |
| `south_america` | South America | `(-80.0, -35.0, -35.0, 0.0)` | All dates |
| `middle_east` | Middle East | `(30.0, 70.0, 10.0, 32.0)` | All dates |
| `east_asia` | East Asia | `(100.0, 140.0, 20.0, 48.0)` | All dates |
| `india` | India | `(68.0, 95.0, 8.0, 35.0)` | All dates |
| `global` | Global | `(-180, 180, -90, 90)` | All dates |
| `southern_ocean` | Southern Ocean | `(-180, 180, -90, -40)` | All dates; excludes north boundary |
| `labor_day_2020_smoke` | Labor Day Smoke | `(-125, -116, 36, 49)` | 2020-09-08 through 2020-09-14 |

Aliases: `sahara` → `north_africa`; `saharan_north_africa` → `north_africa`; `south_africa` → `southern_africa`; `eastern_usa` → `eastern_us`; `western_usa` → `western_us`; `north_atlantic` → `north_atlantic_ocean`; `south_atlantic` → `south_atlantic_ocean`. Human-friendly case, spaces, and hyphens are normalized.
