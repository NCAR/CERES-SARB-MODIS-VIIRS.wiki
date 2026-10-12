# Configuring a Run

A run YAML describes what to process. A machine profile describes where inputs, outputs, and caches live. Paths are configuration, so moving from a laptop to AMI does not require editing Python code.

## Loading Rules

Profile selection has this precedence: command-line `--profile` / `-p`, then `SARB_AOD_PROFILE`, then the run's `profile` field. A profile may be a YAML pathname or a name such as `mac`.

Named profiles are searched in `SARB_AOD_PROFILE_DIR`, then `profiles/` beside the run YAML, then `profiles/` one level above it. Thus a run in `config/runs/` finds `config/profiles/`. Copying a run elsewhere may require an explicit profile path.

The loader merges the run over the selected profile. Nested mappings merge; lists and scalar values replace. Selecting a profile does not override paths explicitly written in the run. There is no run-to-run inheritance or `include` setting.

String values expand `${VARIABLE}`, bare `$VARIABLE` path segments, and a leading `~`. Unset referenced environment variables are errors. Template placeholders such as `{run}` are expanded later for their particular output. Relative filesystem paths are relative to the command's working directory, not automatically to the YAML file.

Unknown run/profile keys and duplicate YAML keys fail loading. Quote collection identifiers such as `"6.1"`, `"7"`, and `"2"`; they are catalog string keys, not floating-point version numbers. Dates use `YYYY-MM-DD`; both period endpoints are included.

Always inspect the effective configuration:

```bash
sarb-aod show-config -c config/runs/modis_l2_200807_gls_rho05.yaml
sarb-aod show-config -c config/runs/modis_c7_l2_200807_f09_3hr_gls_rho05.yaml -p mac
```

## Minimal Complete Run

Save this as `config/runs/my_modis_day.yaml`. It uses the Mac profile and processes one day with the default science settings:

```yaml
profile: mac
period:
  start: 2008-07-01
  end: 2008-07-01
stage:
  products:
    MOD04_L2: ["6.1"]
    MYD04_L2: ["6.1"]
grid:
  streams:
    terra_dt: {product: MOD04_L2, collection: "6.1"}
    terra_db: {product: MOD04_L2, collection: "6.1"}
    aqua_dt: {product: MYD04_L2, collection: "6.1"}
    aqua_db: {product: MYD04_L2, collection: "6.1"}
```

The run name defaults to the filename stem, here `my_modis_day`. Set `name` explicitly only when you intend to share an output identity, such as a plot-only configuration or nonoverlapping annual production intervals.

`stage.products` is required even for an archive-only run. It declares allowed product/collection selections; it does not cause downloads until `stage` is invoked. Every gridded stream must appear there. Gridding chooses one collection per product; Terra DT and Terra DB cannot select different collections in the same run. Compare separate runs instead.

## Portable Local Profile

For a machine with a different data disk, save this as `config/profiles/local.yaml`:

```yaml
paths:
  data_root: ${SARB_AOD_DATA_ROOT}
  cartopy_data_dir: "{data_root}/cartopy"
```

```bash
export SARB_AOD_DATA_ROOT=/path/to/your/data
sarb-aod show-config -c config/runs/my_modis_day.yaml -p local
```

The default layout then applies beneath that root. A profile can override any run setting, but keeping machine paths in profiles makes science comparisons easier to review.

## Choosing a Tracked Example

All paths below are relative to the repository root.

| Configuration | Purpose |
|---|---|
| `config/runs/modis_l2_200807_gls_rho05.yaml` | Local July 2008 Terra/Aqua C6.1 baseline |
| `config/runs/modis_l2_200807_count.yaml` | Same period with count weighting |
| `config/runs/modis_l2_200807_cam7_v2.yaml` | Historical CAM7 diagnostic reproduction settings |
| `config/runs/mixed_l2_202009_gls_rho05.yaml` | September 2020 MODIS C6.1 plus VIIRS DT 2.1 / DB 2 |
| `config/runs/viirs_l2_202009_gls_rho05.yaml` | September VIIRS-only baseline |
| `config/runs/mixed_db21_l2_202009_gls_rho05.yaml` | NOAA-20 DB 2.1 comparison |
| `config/runs/modis_c7_l2_200807_f09_3hr_gls_rho05.yaml` | AMI July MODIS C7, including native combined diagnostics |
| `config/runs/viirs_noaa20_c2_l2_202009_f09_3hr_gls_rho05.yaml` | AMI September NOAA-20 DT/DB Collection 002 |
| `config/plots/modis_c61_200807_regional_summary.yaml` | Regional summary plots using the existing C6.1 baseline |
| `config/campaigns/modis_c7_200004_202203.txt` | Manifest of 22 annual AMI C7 configs |

The original `modis_l2_200807.yaml` staging example requests both C6.1 and C7 but grids C6.1. Use the explicit GLS baseline above to request only C6.1 locally. The catalog's support for a collection does not guarantee that public CMR currently supplies it for your dates.

## Changing Science Settings

Make a copy with a distinct run name before experimenting so the baseline remains available. These fragments belong in a complete run YAML:

```yaml
weighting:
  method: count
  single_pixel_sigma: floor
qc:
  preset: retrieval_team
  overrides:
    modis_dt:
      ocean: {qa_min: 3}
```

```yaml
aod_correction:
  terra_dt: {scale: 1.02, offset: -0.01}
```

The correction coefficients above illustrate syntax, not recommended calibration. Corrections act after retrieval QC, retain original pixel uncertainty, and apply throughout the run. Changing them changes processing compatibility. See [Algorithms](Algorithms) before selecting them.

Run/profile fields are exhaustively listed in [Configuration Reference](Configuration-Reference); custom product maps are in [Catalog Reference](Catalog-Reference). There are no YAML settings for worker count, pairing mode, arbitrary grid dimensions, acceptance thresholds, temporal smoothing, or fitted bias correction. Workers and pairing are [CLI options](Command-Reference); the remaining behavior is fixed or deferred.
