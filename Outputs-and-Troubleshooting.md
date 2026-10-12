# Outputs and Troubleshooting

## CAM7 Files

Each UTC date produces eight NetCDF4 files on the 192 × 288 f09 grid. The default filename is:

```text
MODIS_VIIRS_AOD_3hr_f09.YYYYMMDD.SSSSS.nc
```

`SSSSS` is the five-digit window-start second of day: `00000`, `10800`, `21600`, `32400`, `43200`, `54000`, `64800`, or `75600`. The first July file is `MODIS_VIIRS_AOD_3hr_f09.20080701.00000.nc`. Its scalar time describes 01:30 UTC, the center of the first window. Dates in filenames have four-digit years.

| Field | Meaning |
|---|---|
| `lat`, `lon` | CAM f09 centers, checked to the contract tolerance |
| `aod_weighted_mean` | Canonical 550 nm AOD read by CAM; unfiltered even in a despeckle run |
| `aod_count` | Accepted-count contribution where the product is estimable; zero for missing estimates |
| `aod_uncertainty` | Three-hour estimated uncertainty from the selected weighting method |
| `aod_weighted_mean_modis`, `aod_weighted_mean_viirs` | Sensor-specific companion means |
| `lat_bnds`, `lon_bnds`, `time_bnds`, `time` | Spatial/window bounds and scalar CF time in hours |
| Per-stream means/counts and QC diagnostics | Source contributions, negative counts, missing uncertainty, and high-AOD rejection information |
| `aod_weighted_mean_unfiltered`, `aod_weighted_mean_filtered` | Paired fields when despeckling is enabled, with sensor/source companions and action/support flags |

CAM regards values above -900 as valid; the missing-AOD fill is -999. A missing observation leaves the model untouched. Optional diagnostic fields do not become additional CAM inputs.

C7 native combined output adds `AOD_550_Dark_Target_Deep_Blue_Combined_Land_Ocean`, `AOD_550_Dark_Target_Deep_Blue_Combined_Algorithm_Flag_Land_Ocean`, and category counts. Flag 0 means all native DT, 1 all DB, 2 all native mixed, 3 multiple native categories within the grid cell/window, and -999 no contributing retrieval. Flag 3 is a gridded extension. The diagnostic retains native negatives and has no estimated uncertainty.

## CAM Namelist

Use `show-config` to derive paths rather than constructing them by hand:

```bash
sarb-aod show-config -c config/runs/modis_c7_l2_200807_f09_3hr_gls_rho05.yaml
```

For this run, the relevant CAM settings are:

```fortran
aod_obs_path = '/CERES/sarb/dfillmor/MODIS_VIIRS/grids/modis_c7_l2_200807_f09_3hr_gls_rho05/'
aod_obs_template = '%y/%m/%d/MODIS_VIIRS_AOD_3hr_f09.%y%m%d.%s.nc'
```

These are the observation path/template entries; other CAM experiment settings belong to the CAM configuration. The path must end in `/` because CAM concatenates it with the template. Here `%y` means a four-digit year and `%s` a five-digit second of day. Subdirectories are supported. The template must be at most 80 characters and the expanded full path shorter than 256 characters.

Python output templates can express day-of-year layouts, but the verified CAM translation cannot. A `show-config` comment saying the CAM namelist is unavailable must be resolved before handing off the files. Confirm actual consumption in CAM's `atm.log`: missing files can make CAM run freely without an error.

## Provenance and Summaries

New grids and matchup files record the repository URL, full Git revision, tag-relative revision, exact tags, host/OS, Python/native environment, effective configuration, and original run/profile YAML snapshots and hashes. Declared development-agent metadata describes software development assistance; it is not an LLM processing the scientific data. Existing files retain their recorded creation history when resumed.

Do not put credentials into run/profile YAML: snapshots are embedded in output metadata. Unknown development model details should remain `unknown`, not be guessed. See [full provenance attribute documentation](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/docs/PROVENANCE.md).

The processing fingerprint covers the numerical definition and reader mappings. It is distinct from full configuration and code provenance. Plot-only settings can change without requiring new grids. Reusing valid files preserves their original producing revision.

`summarize` writes a TSV of coverage, distributions, and stream counts; its period mean uses count-weighted temporal cell means and area weighting across cells. `grid-months` writes a monthly TSV plus `.metrics.json` containing timings, processed/resumed/failed days, missing products, file counts, bytes, and failures. Resume-only throughput is not fresh processing throughput. Evaluation and plotting write their own files under the configured paths.

## Troubleshooting

| Symptom | What to check or do |
|---|---|
| `sarb-aod` not found | Activate the environment or use its full `bin/sarb-aod` path; install the checkout editable |
| Missing `pyhdf` | Recreate/update the conda environment; MODIS C6.1 needs HDF4 support |
| Profile not found | Run from the repo root; use `-p config/profiles/mac.yaml` or set `SARB_AOD_PROFILE_DIR` when configs live elsewhere |
| Unset environment variable | Set the variable referenced by YAML; `SARB_AOD_DATA_ROOT` affects only profiles that reference it |
| Unknown or duplicate YAML key | Compare with the exhaustive reference; YAML is strict and has no `include`, `workers`, or `pairing` field |
| Invalid stream/collection | Use catalog string keys, declare the selection in `stage.products`, and select one collection per product |
| Authentication/download failure | Check the chosen authentication strategy and private credentials; rerun staging after network recovery |
| CMR reports unavailable collection | Verify requested product/dates; catalog support alone is not public availability; AMI can use existing C7 files directly |
| Archive staging rejected | Expected for `archive_read_only`; use `grid` with the correct archive profile |
| No primary granules | Check profile directories and basename filter; `error` is the default. Use explicit `fill` only when gap files are intended |
| Corrupt source or directory permission error | Repair source access; `missing_products: fill` does not suppress these errors |
| Grid contains many missing cells | Orbit coverage is sparse within three hours; inspect counts, QA losses, missing uncertainty, and minimum count before changing settings |
| `validate` passed but files are missing | It checks discovered files only. Rerun `grid`/`grid-months` to verify all eight windows per date |
| A day is recomputed on resume | One file may be corrupt/missing/stale or a previously missing product appeared; inspect the log and processing settings |
| Summary rejects processing definition | Use the generating config or intentionally regenerate under the changed definition; keep different variants in different run trees |
| Evaluation lacks boundary-day AERONET | L2 needs one padded day on each side; stage those caches using a padded-period config |
| Evaluation rejects daily AERONET cache | Select `aeronet.avg: all_points` and stage that cache; daily service averages are unsupported for evaluation |
| Evaluation exits 1 | Read the saved science report; file validity and scientific agreement are separate checks |
| Plot cannot find evaluation archives | Run the required daily grid and/or L2 evaluation first, using matching science settings and paths |
| Missing coastline/city assets | Run `plot --prefetch-maps` with the intended layout config while network access is available |
| Missing filtered fields | Grid an enabled despeckle configuration first; changing only `evaluation.aod_variant` does not create paired fields |
| AMI shell rejects Bash syntax | Start Bash explicitly; the default account shell is tcsh |
| `qsub` not found or setup complains about `MANPATH` | Source the vendor settings in Bash with nounset disabled |
| Job vanished from queue | Check `qacct` and logs for every task, then verify outputs and monthly metrics |
| CAM appears unaffected | Check `atm.log`, the trailing slash, template expansion, available dates, and missing-AOD flags |

Follow the [local workflow](Local-Workflow) or [AMI recovery instructions](AMI-Production#recovery-and-completion) to resume without discarding completed work.
