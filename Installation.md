# Installation

Use the repository's conda environment on macOS or Linux. It supplies the scientific libraries, HDF4 and NetCDF readers, plotting tools, and development checks. All dependencies come from conda-forge; `nodefaults` prevents mixing in Anaconda's default channel. The environment currently pins Python 3.13. The broader package metadata is not a substitute for the tested environment.

## Create the Environment

Install Miniforge or Miniconda if conda is not already available, then run these commands in Bash or Zsh:

```bash
git clone ssh://git@github.com/NCAR/CERES-SARB-MODIS-VIIRS
cd CERES-SARB-MODIS-VIIRS
conda env create -f environment.yml
conda activate sarb-aod
python -m pip install --no-deps -e .
export MPLCONFIGDIR="$PWD/.cache/matplotlib"
sarb-aod --help
sarb-aod show-config -c config/runs/modis_l2_200807_gls_rho05.yaml
```

`mamba env create -f environment.yml` is also supported. The editable installation makes this checkout the package source. Neither DAVINCI nor `monetio` needs to be installed. `pyhdf` is required for MODIS C6.1; C7 and VIIRS use NetCDF4.

For scripts and batch jobs, invoke the environment's binaries directly. Adjust the prefix if your conda installation is elsewhere:

```bash
SARB_ENV_BIN="$HOME/miniforge3/envs/sarb-aod/bin"
"$SARB_ENV_BIN/sarb-aod" --help
```

Keep the checkout available after installing editable. Run relative-path examples from the repository root. `MPLCONFIGDIR` directs matplotlib's writable cache into the repository's ignored `.cache` directory.

## Update an Existing Installation

```bash
git pull --ff-only origin main
conda env update -n sarb-aod -f environment.yml
conda activate sarb-aod
python -m pip install --no-deps -e .
```

On AMI, follow the [deployment instructions](AMI-Production) and keep the executable checkout fixed while its jobs run. The existing AMI environment was cloned from a compatible local environment for offline deployment; creating a fresh environment from `environment.yml` is the normal setup route. Do not modify another project's environment.

## Earthdata Downloads

Earthdata credentials are needed for satellite downloads, not for public CMR searches or reading existing AMI archive files. The default authentication method is `netrc`. Add your own credentials to `~/.netrc` using a private editor:

```text
machine urs.earthdata.nasa.gov
  login YOUR_EARTHDATA_USERNAME
  password YOUR_EARTHDATA_PASSWORD
```

```bash
chmod 600 "$HOME/.netrc"
```

Keep credentials out of YAML, Git, job logs, and copied examples. Batch deployments can select `stage.auth_strategy: environment` and supply `EARTHDATA_USERNAME`/`EARTHDATA_PASSWORD` or `EARTHDATA_TOKEN` through their credential setup. Interactive and automatic strategies are also listed in the [reference](Configuration-Reference#stage).

## Plotting Assets

Prefetch map assets once while network access is available:

```bash
sarb-aod plot -c config/runs/modis_l2_200807_gls_rho05.yaml --prefetch-maps
```

This command populates the configured Cartopy cache and exits; it does not render figures. Ordinary rendering uses cached coastlines. For regional summary plots with city labels, prefetch using the summary configuration so the populated-places layer is cached too:

```bash
sarb-aod plot -c config/plots/modis_c61_200807_regional_summary.yaml --prefetch-maps
```

## Verify the Installation

The project's development checks are:

```bash
SARB_ENV_BIN="$HOME/miniforge3/envs/sarb-aod/bin"
export MPLCONFIGDIR="$PWD/.cache/matplotlib"
"$SARB_ENV_BIN/python" -m pytest -m "not network"
"$SARB_ENV_BIN/mypy" sarb_aod
"$SARB_ENV_BIN/black" --check .
"$SARB_ENV_BIN/isort" --check-only .
```

Tests that require local granules can skip when those granules are absent. Tests marked `network` are separate. The environment definition is maintained in [environment.yml](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/environment.yml).
