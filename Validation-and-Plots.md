# Validation and Plots

`validate` checks the CAM file contract. `evaluate` measures agreement with AERONET. A structurally valid file may fail a scientific gate; both results matter.

## Stage AERONET

After gridding the baseline, download its daily all-site reference caches:

```bash
SARB_RUN=config/runs/modis_l2_200807_gls_rho05.yaml
sarb-aod aeronet stage -c "$SARB_RUN" --dry-run
sarb-aod aeronet stage -c "$SARB_RUN"
sarb-aod aeronet audit -c "$SARB_RUN"
```

The default is quality-assured Level 2.0 (`AOD20`), all observations. The service is paced at least six seconds between requests. A complete UTC day is requested through the following midnight. Responses are structurally checked, cached atomically, and accompanied by checksums. Site selection happens when reading the shared cache; selecting a few sites does not trigger separate per-site downloads.

Evaluation requires `aeronet.avg: all_points`. Daily service averages can be staged for other uses but cannot replace these caches in the implemented evaluator. Satellite Earthdata authentication is not used by this AERONET fetcher.

## Evaluate Daily Grid Means

```bash
sarb-aod evaluate -c "$SARB_RUN" --level grid
```

This defaults to daily pairing; `--pairing daily` makes it explicit. A site-day uses independent daily AERONET observations and a count-weighted mean of available satellite cell-windows at the nearest grid center. Active paired sites are averaged equally within each region/day. The global daily series supplies the run acceptance gate.

The output includes NetCDF matchups, CSV and JSON statistics, sensitivity diagnostics, and a report beneath `paths.evaluation_dir`. Acceptance requires absolute mean bias at most 0.03, RMSE at most 0.10, and correlation at least 0.8, evaluated without display rounding. Too few samples or undefined metrics cannot establish a pass. Regional failures remain meaningful even if the global gate passes.

Exit status 0 means the evaluated gate passed; 1 means a scientific gate failed and the evidence was saved; 2 indicates an input or processing error. When scripting further plots after an exit status of 1, handle that status explicitly rather than assuming the report was not written.

## Evaluate Individual Overpasses

L2 comparisons use the configured spatial radius and time tolerance, with minimum pixel and reference-observation counts. They require AERONET caches for the day before and day after the entire run period. `aeronet stage` fetches exactly its configured dates and does not add this padding automatically.

For July, create an AERONET-only staging configuration with the padded period:

```bash
cp config/runs/modis_l2_200807_gls_rho05.yaml config/runs/my_aeronet_200807_padded.yaml
```

Edit only its period to:

```yaml
period:
  start: 2008-06-30
  end: 2008-08-01
```

Then stage the shared caches and evaluate the original July run:

```bash
sarb-aod aeronet stage -c config/runs/my_aeronet_200807_padded.yaml
sarb-aod aeronet audit -c config/runs/my_aeronet_200807_padded.yaml
sarb-aod evaluate -c config/runs/modis_l2_200807_gls_rho05.yaml --level l2
```

There is no need to grid or stage satellite data for the padded config. Default AERONET paths do not include the run name, so both configurations read the same date/product caches.

Historical diagnostic pairings remain available:

```bash
sarb-aod evaluate -c "$SARB_RUN" --level grid --pairing default
sarb-aod evaluate -c "$SARB_RUN" --level grid --pairing cam7
```

`default` explicitly selects the old three-hour grid comparison. `cam7` uses the historical hourly spectral-conversion/pairing convention. Neither replaces the daily acceptance basis or supplies an external SP1 archive comparison by itself.

## Render Maps

```bash
sarb-aod plot -c "$SARB_RUN" --prefetch-maps
sarb-aod plot -c "$SARB_RUN"
```

The default suites include absolute AOD maps and differences. The map suite includes daily and period-mean figures; it is not a monthly-only command. Mixed-sensor differences can compare MODIS and VIIRS within one run. To compare processing variants, first grid both runs, then use:

```bash
sarb-aod plot -c config/runs/modis_l2_200807_gls_rho05.yaml \
  --compare config/runs/modis_l2_200807_count.yaml
```

Differences are current run minus comparison run. `--compare` is repeatable. A command-line profile override applies to comparison configs too.

Every figure is saved as a PDF, PNG preview, and protocol report under `paths.plot`. The protocol checks labels, scale choices, dense-layer rasterization, and layout. Inspect the PNG previews as well as the report before accepting a deliverable. Absolute AOD uses the shared DAVINCI-style scale; difference maps use a symmetric diverging scale. Numerical layers are rasterized while text and axes remain vector.

## AERONET Plot Suites

Set `plots.suites` in a complete config or a copy that keeps the baseline's explicit `name` and science settings. Plotting does not generate missing evaluation archives automatically. Generate both grid/daily and L2 matchups before requesting the full collection of AERONET suites.

| Suite | Main purpose |
|---|---|
| `aod_maps` | Daily and period AOD, coverage, count, and uncertainty maps |
| `aod_differences` | Within-run sensor differences and requested run comparisons |
| `aod_despeckle_comparison` | Paired unfiltered/filtered maps and filtering diagnostics |
| `aeronet_site_bias` | Site performance maps |
| `aeronet_site_timeseries` | Site AOD series |
| `aeronet_regional_timeseries` | Equal-site daily regional comparisons |
| `aeronet_scatter` | AERONET/satellite scatter diagnostics |
| `evaluation_summary` | Grouped evaluation summaries |

The tracked July summary layout is ready to use once its baseline daily evaluation exists:

```bash
sarb-aod plot -c config/plots/modis_c61_200807_regional_summary.yaml --prefetch-maps
sarb-aod plot -c config/plots/modis_c61_200807_regional_summary.yaml
```

This renders a top daily time series with provenance, context map, and scatter/statistics below. The summary configuration requests only the regional suite and uses daily grid matchups. `plots.regions` selects region keys or `all`; `plots.sites` selects site names or the most sampled sites. `regional_city_limit: 0` disables city labels.

The regional bands show 25th–75th percentiles across active sites, not uncertainty. The scatter uses exactly the regional daily values shown in the curves. Region boxes overlap and have no land/ocean mask; do not add regional sample counts to reconstruct global counts. In particular, Southern Ocean stations are mostly land/coastal and do not establish open-ocean skill.

## Despeckle Comparisons

The tracked trial configs are:

```text
config/runs/modis_c61_l2_200807_f09_3hr_gls_rho05_despeckle_off.yaml
config/runs/modis_c61_l2_200807_f09_3hr_gls_rho05_despeckle_n65_mask.yaml
config/runs/modis_c61_l2_200807_f09_3hr_gls_rho05_despeckle_n65_mean.yaml
```

Grid an enabled run before plotting `aod_despeckle_comparison`. Its files contain both variants. For an ordinary summary, grid evaluation, or plot using filtered values and common support, add:

```yaml
evaluation:
  aod_variant: filtered
  sample_support: common
```

Use a copy retaining the enabled run's `name` and processing settings to read those paired files. Outputs for each variant/support selection receive distinct suffixes. These grid-selection settings do not affect L2 evaluation, which always uses the original corrected retrievals and available overpass support. Default consumers select unfiltered/available. Canonical CAM output always remains unfiltered. See [Algorithms](Algorithms#experimental-spatial-despeckling) for interpretation and the [July trial report](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/docs/validation/july2008_despeckle.md) for assessed results.
