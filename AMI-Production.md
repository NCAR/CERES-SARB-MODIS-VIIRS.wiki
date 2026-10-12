# Running on CERES Production AMI

AMI production reads existing aerosol archives and writes project outputs beneath `/CERES/sarb/dfillmor/MODIS_VIIRS`. Use the dedicated archive profiles; the generic `ami` profile describes a separately staged data tree.

## Login and Environment

Use your established institutional SSH/PIV access to the AMI host. The project deployment uses `dfillmor@rbsp1.larc.nasa.gov`. The account's default shell is tcsh; start Bash before following the shell examples:

```bash
ssh dfillmor@rbsp1.larc.nasa.gov
bash
cd "$HOME/CERES-SARB-MODIS-VIIRS"
```

For a first installation, clone the repository into that location and create the environment as described in [Installation](Installation), using conda from Bash. For the existing deployment:

```bash
git pull --ff-only origin main
SARB_ENV_BIN="$HOME/miniforge3/envs/sarb-aod/bin"
"$SARB_ENV_BIN/python" -m pip install --no-deps --no-build-isolation -e .
export MPLCONFIGDIR="$PWD/.cache/matplotlib"
```

The separate AMI `sarb-aod` environment was prepared offline from the compatible local `davinci` environment, without changing the original. `--no-build-isolation` avoids fetching build dependencies when setuptools is already available. Use the environment binaries directly in jobs; shell activation is unnecessary.

Develop and review changes locally, commit/push `main`, then fast-forward pull on AMI. Keep the executable checkout and configs fixed while jobs run: the editable installation reads that checkout.

## Select the Correct Profile

| Profile | Input layout | Intended use |
|---|---|---|
| `ami-modis-c7` | `/ASDC_archive/MODIS/{platform}/C7/{year}/{doy}` | Terra/Aqua MODIS C7 |
| `ami-viirs-noaa20` | `/ASDC_archive/VIIRS/J1/{file_token}/{year}/{doy}` | NOAA-20 only; J1 is its archive name |
| `ami` | Default staged product tree under `SARB_AOD_DATA_ROOT` | A separately staged tree, not the existing mixed archive |

The two archive profiles set `paths.archive_read_only: true` and filter filenames by aerosol product, date, and collection. Do not call `stage` against them; it is disabled even for a dry run. Earthdata credentials are unnecessary when gridding these existing inputs. `audit` checks staging manifests and is not an archive-completeness inventory.

Writable outputs are organized as:

```text
/CERES/sarb/dfillmor/MODIS_VIIRS/
  grids/<run>/YYYY/MM/DD/
  summaries/<run>/
  evaluation/<run>/
  plots/<run>/
  logs/<run>/
  cartopy/
```

## July C7 Smoke Test and Monthly Job

Load Grid Engine settings without Bash nounset, then inspect the effective configuration:

```bash
set +u
source /SPG_ops/utils/altair/current/default/common/settings.sh
SARB_RUN=config/runs/modis_c7_l2_200807_f09_3hr_gls_rho05.yaml
SARB_LOG=/CERES/sarb/dfillmor/MODIS_VIIRS/logs/modis_c7_l2_200807_f09_3hr_gls_rho05
mkdir -p "$SARB_LOG"
"$SARB_ENV_BIN/sarb-aod" show-config -c "$SARB_RUN"
qsub -N sarb_c7_smoke -o "$SARB_LOG" scripts/ami_grid.sh "$SARB_RUN" 2008-07-01
```

Record the returned job ID. Check the queue, accounting, log, and eight expected files before proceeding:

```bash
qstat -u "$USER"
# Replace 1234567 with the returned job ID.
qacct -j 1234567
"$SARB_ENV_BIN/sarb-aod" validate /CERES/sarb/dfillmor/MODIS_VIIRS/grids/modis_c7_l2_200807_f09_3hr_gls_rho05/2008/07/01
```

Completed tasks should report both `failed=0` and `exit_status=0`. A job disappearing from `qstat` does not prove success; accounting can take time to appear.

Choose one of the following processing modes. A serial monthly submission runs `grid-months`, including the summary and metrics:

```bash
qsub -N sarb_c7_july -o "$SARB_LOG" scripts/ami_grid.sh "$SARB_RUN"
```

Alternatively, use a day array with four tasks active at most:

```bash
qsub -N sarb_c7_july -t 1-31 -tc 4 -o "$SARB_LOG" scripts/ami_grid.sh "$SARB_RUN"
```

Array task 1 processes the first configured date; task 31 processes the last. Each task uses one serial slot and one Python worker. After **all** daily tasks finish successfully, submit the serial monthly command above to validate/resume the files and generate monthly summaries. Do not run the serial and array versions concurrently against the same days.

`ami_grid.sh` requests `scf.q` and two hours per job/task. Numerical libraries are restricted to one thread. Do not request the site's `make` parallel environment for local Python workers: its slots may be distributed across hosts. These are the tracked site settings inspected on 2026-10-11; check current site limits when planning a different workload.

## September NOAA-20 Example

The tracked archive run selects DT and DB **Collection 002**. Its DT product version is 2.0.1; this is deliberately different from the local baseline's DT 021. September aerosol 021 files were absent in the recorded AMI inventory.

```bash
SARB_RUN=config/runs/viirs_noaa20_c2_l2_202009_f09_3hr_gls_rho05.yaml
SARB_LOG=/CERES/sarb/dfillmor/MODIS_VIIRS/logs/viirs_noaa20_c2_l2_202009_f09_3hr_gls_rho05
mkdir -p "$SARB_LOG"
"$SARB_ENV_BIN/sarb-aod" show-config -c "$SARB_RUN"
qsub -q scf.q -N noaa20_c2_202009 -t 1-30 -tc 4 -o "$SARB_LOG" scripts/ami_grid.sh "$SARB_RUN"
```

A full run produces 240 files. Once daily tasks complete, submit the wrapper without `-t` to generate monthly summary/metrics. This profile must not be reused for SNPP or MODIS inputs.

## April 2000–March 2022 C7 Campaign

The tracked manifest contains 22 nonoverlapping April–March configurations. They share a run name so outputs form one continuous tree, but monthly summaries have distinct date names. All select four MODIS C7 streams, native combined diagnostics, `grid.missing_products: fill`, and `despeckle.enabled: false`.

With `fill`, absent satellites contribute no observations. A day with neither satellite still gets eight valid contract files with missing AOD and zero counts. No observations are invented. Corrupt files and permission errors still fail. Missing products are recorded in NetCDF and monthly metrics; if a missing product later appears, rerunning rebuilds that day's outputs.

The campaign has 8,035 dates and 64,280 expected files, including gaps. The recorded projection is roughly 340 GiB of grid storage and 6.5–7.5 hours per full two-satellite year, based on July timings; archive load and queue wait can change elapsed time.

The following starts the full campaign. Check the queue and campaign records before submitting a duplicate production job:

```bash
SARB_LOG_DIR=/CERES/sarb/dfillmor/MODIS_VIIRS/logs/modis_c7_l2_200004_202203_f09_3hr_gls_rho05
mkdir -p "$SARB_LOG_DIR"
qsub -q scf.q -l h_rt=12:00:00 -t 1-22 -tc 4 \
  -N modis_c7_years -o "$SARB_LOG_DIR" \
  scripts/ami_grid_years.sh config/campaigns/modis_c7_200004_202203.txt
```

Each task runs one annual config through `grid-months --workers 1`. Use the twelve-hour yearly wrapper rather than the two-hour monthly wrapper. It requires an array task ID and rejects multiple allocated slots. The configuration files remain ordinary complete run YAMLs and can also be inspected with `show-config`.

## Recovery and Completion

Resubmit only failed array indices with the same manifest and configs, for example `-t 7-7` for annual task 7. Completed days are reused; a partial month resumes. A failed day marks the month failed, while later months can continue. Review each month's `.metrics.json`, especially failed days, missing products, validated file counts, and bytes. A previously written TSV can remain after a failed rerun; current metrics determine status.

`SARB_AOD_REPO` and `SARB_AOD_ENV` can override the wrappers' checkout and environment prefixes. Export them and explicitly pass them with `qsub -v SARB_AOD_REPO,SARB_AOD_ENV` if needed. See [Command Reference](Command-Reference) for all runtime controls.

The recorded July C7 and September NOAA-20 runs passed file/operational checks. Scientific acceptance remains separate; the scripts do not run AERONET evaluation or plots. See the repository's [AMI production record](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/docs/AMI_PRODUCTION.md) and [annual campaign record](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/docs/AMI_MODIS_C7_CAMPAIGN.md) for measured evidence and submission history.
