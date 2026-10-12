# Running on a Local Machine

Start in the repository root with the [environment installed](Installation). These examples use the Mac profile and `~/Data`; substitute `-p local` or an explicit profile file on another machine.

## July 2008 MODIS Example

The baseline selects Terra and Aqua C6.1, each with Dark Target and Deep Blue streams. First inspect the resolved configuration and NASA's inventory:

```bash
SARB_RUN=config/runs/modis_l2_200807_gls_rho05.yaml
export MPLCONFIGDIR="$PWD/.cache/matplotlib"
sarb-aod show-config -c "$SARB_RUN"
sarb-aod stage -c "$SARB_RUN" --dry-run
```

Download and audit the selected granules:

```bash
sarb-aod stage -c "$SARB_RUN"
sarb-aod audit -c "$SARB_RUN"
```

Downloads are resumable. Files are checked against CMR size and format signatures before replacement; rerunning skips verified files. A collection reported as unavailable is not downloaded. An audit checks existing staging manifests, so “no manifests found” does not certify a complete input archive.

For scale, the recorded July C6.1 staging set contains 9,518 granules and about 23.7 GiB of inputs. A full month is unnecessary for a first trial: use the [one-day configuration](Configuration#minimal-complete-run) to limit staging as well as gridding. The `grid --day` option alone does not limit `stage`.

Run a one-day smoke test from the monthly configuration, validate its output, and then finish the month:

```bash
sarb-aod grid -c "$SARB_RUN" --day 2008-07-01 --workers 1
sarb-aod validate "$HOME/Data/CAM7/MODIS_VIIRS_AOD_3hr_f09/modis_l2_200807_gls_rho05/2008/07/01"
sarb-aod grid-months -c "$SARB_RUN" --workers 2
```

The smoke day produces eight files. A completed July produces 248. `grid-months` reuses the valid smoke day, processes remaining days, and writes monthly summaries and timing metrics. Choose workers to fit local CPU, memory, and disk throughput; workers process separate days. For a single day, extra workers do not accelerate that day's reader.

Inspect the final archive and summary:

```bash
sarb-aod validate "$HOME/Data/CAM7/MODIS_VIIRS_AOD_3hr_f09/modis_l2_200807_gls_rho05/2008/07"
sarb-aod summarize -c "$SARB_RUN"
```

The explicit `summarize` command writes a summary for the configured period. For this one-month example it shares the month's summary destination. `validate` checks selected files; it does not infer whether a directory contains every expected window. `grid-months` additionally checks the expected daily file set and processing compatibility.

## September 2020 Mixed-Sensor Example

```bash
SARB_RUN=config/runs/mixed_l2_202009_gls_rho05.yaml
sarb-aod show-config -c "$SARB_RUN"
sarb-aod stage -c "$SARB_RUN" --dry-run
sarb-aod stage -c "$SARB_RUN"
sarb-aod audit -c "$SARB_RUN"
sarb-aod grid -c "$SARB_RUN" --day 2020-09-08 --workers 1
sarb-aod grid-months -c "$SARB_RUN" --workers 2
```

This configuration mixes MODIS C6.1 with SNPP and NOAA-20 VIIRS, using DT Collection 2.1 and DB Collection 2. The recorded baseline has about 175 GiB of input files; the larger staging set including a DB 2.1 comparison is about 213 GiB. Check the dry-run inventory and local free space for your own selection. A complete September yields 240 output files.

## Resuming and Preserving Comparisons

Rerun the same command after an interruption. A day is skipped only when all eight expected files pass the contract, have the correct window times, and match the processing definition. Stale or incomplete days are rebuilt. `--overwrite` explicitly recomputes valid days.

Use a separate config filename or explicit `name` for each retained processing variant. Editing science settings under an existing run name causes incompatible output to be rebuilt in that tree. Resumption is not a general checksum audit of every source granule; staging audits and archive inventories serve different purposes.

For a long Mac session, a detached job can keep the laptop awake while writing a repository-local log:

```bash
mkdir -p .cache
screen -dmS sarb-grid zsh -c 'caffeinate -i "$HOME/miniforge3/envs/sarb-aod/bin/sarb-aod" grid-months -c config/runs/modis_l2_200807_gls_rho05.yaml --workers 2 >> .cache/grid-july.log 2>&1'
```

Then continue with [AERONET evaluation and plots](Validation-and-Plots). Output structure and CAM namelist setup are described in [Outputs and Troubleshooting](Outputs-and-Troubleshooting).
