# Command Reference

Run `sarb-aod --help` or `sarb-aod COMMAND --help` for the installed CLI. Options belong after the subcommand. All leaf commands accept `--help`. Except `validate`, every leaf command below requires `--config PATH` / `-c PATH` and accepts `--profile NAME_OR_PATH` / `-p NAME_OR_PATH`.

## Commands and Options

| Command | Additional options/arguments | Result |
|---|---|---|
| `show-config` | None | Prints merged, expanded YAML and derived CAM namelist path/template comments |
| `stage` | `--dry-run`; repeatable `--product NAME`; repeatable `--collection VERSION` | Searches/downloads selected L2 inputs; filters narrow the configured staging selections |
| `audit` | None | Rechecks staging manifest files against local granule size/signature |
| `grid` | `--day YYYY-MM-DD`; `--workers INTEGER` (default 1, minimum 1); `--overwrite` | Processes all configured dates or one date, writing eight validated files/day |
| `grid-months` | `--workers INTEGER` (default 1, minimum 1); `--overwrite` | Processes calendar-month chunks with summaries and `.metrics.json` files |
| `validate` | One or more positional NetCDF file/directory paths | Recursively checks `.nc` files in directories; no config/profile option |
| `summarize` | None | Writes the configured-period coverage, distribution, and source-count TSV |
| `aeronet stage` | `--dry-run` | Fetches/resumes daily AERONET caches for exactly the configured period |
| `aeronet audit` | None | Checks configured daily caches and checksum manifests without network |
| `evaluate` | `--level grid` or `l2` (default `grid`); `--pairing auto`, `daily`, `default`, or `cam7` (default `auto`) | Writes matchups, statistics, and scientific gate report |
| `plot` | Repeatable `--compare CONFIG`; `--prefetch-maps` | Renders configured PDF suites or downloads map assets and exits |

`evaluate --pairing auto` means daily pairing for grid and overpass pairing for L2. L2 accepts only `auto` or `default`. `--pairing default` explicitly means historical three-hour comparison at grid level. Pairing is a CLI choice, not a YAML key.

`grid-months` includes partial first/last months and leap days. It preserves the run identity and processing definition. Its preflight checks reject colliding monthly summary/metric/output paths. `--overwrite` applies to gridding, not to staging or evaluating. No general CLI `--set` override exists; edit YAML for science settings.

## Exit Status

| Operation | 0 | 1 | 2 |
|---|---|---|---|
| `grid`, `grid-months` | All requested work succeeded/resumed | A day/month failed; successful output retained | Reported argument/configuration/orchestration error |
| `evaluate` | Scientific gate passed | Scientific gate failed; reports retained | Reported input or processing error |
| `validate` | All discovered files valid | Invalid files or no files found | CLI usage error |
| `stage`, `audit`, AERONET commands | No reported transfer/audit failures | Reported transfer/audit failure | CLI/configuration error where handled |
| `plot` | Render/prefetch succeeded | Not used for its handled failures | Reported rendering/input/configuration error |
| `summarize` | Summary written | Reported summary input/processing error | CLI/configuration error |

Unexpected exceptions can also terminate a command nonzero; retain the error log. A satellite staging audit with no manifests prints that fact and can exit 0. `validate` checks only files it discovers, so an incomplete directory of individually valid files can also pass. Use the gridding driver's expected-day/window checks to establish completeness.

## Environment Variables

| Variable | Meaning |
|---|---|
| `SARB_AOD_PROFILE` | Profile override when `-p` is absent |
| `SARB_AOD_PROFILE_DIR` | First directory searched for a named profile |
| `SARB_AOD_DATA_ROOT` | Root referenced by the generic `ami` profile or custom YAML; not a universal override of all profiles |
| `EARTHDATA_USERNAME`, `EARTHDATA_PASSWORD`, `EARTHDATA_TOKEN` | Credentials for environment-based Earthdata authentication; do not log them |
| `MPLCONFIGDIR` | Matplotlib's writable cache/config directory; use `$PWD/.cache/matplotlib` |
| `SARB_AOD_REPO` | AMI wrapper checkout override; default `$HOME/CERES-SARB-MODIS-VIIRS` |
| `SARB_AOD_ENV` | AMI wrapper environment-prefix override; default `$HOME/miniforge3/envs/sarb-aod` (do not append `/bin`) |
| `SGE_TASK_ID` | Scheduler-provided array index; day index in `ami_grid.sh`, manifest line in `ami_grid_years.sh` |
| `NSLOTS` | Scheduler allocation; yearly wrapper requires 1 |
| `NUMBA_NUM_THREADS`, `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `MKL_NUM_THREADS` | AMI wrappers set these to 1 to match a serial slot |

Any additional environment variable can be explicitly referenced as `${NAME}` in YAML. Shell variables such as `SARB_RUN`, `SARB_LOG`, and `SARB_ENV_BIN` in the examples are conveniences, not loader options.

## AMI Wrapper Arguments

| Script invocation | Behavior |
|---|---|
| `scripts/ami_grid.sh [RUN_CONFIG]` | Serial `grid-months`; default is the July C7 run |
| `scripts/ami_grid.sh RUN_CONFIG YYYY-MM-DD` | One-day `grid` smoke test |
| `scripts/ami_grid.sh RUN_CONFIG` under a day array | Uses `SGE_TASK_ID` to select a date; array selection takes priority over a second argument |
| `scripts/ami_grid_years.sh [MANIFEST]` under an annual array | Selects one config from the manifest; default is the 22-year C7 campaign |

Both wrappers use Bash, one worker, joined stdout/stderr, and `scf.q`. The monthly/day wrapper requests two hours; the annual wrapper requests twelve hours. Log destination and array/concurrency limits are submission options: supply `-o`, `-t`, and `-tc` to `qsub`. No scheduler section exists in run YAML. See [AMI Production](AMI-Production) for complete submission examples.
