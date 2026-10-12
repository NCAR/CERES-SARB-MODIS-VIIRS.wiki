# CERES-SARB-MODIS-VIIRS User Guide

CERES-SARB-MODIS-VIIRS converts MODIS and VIIRS Level-2 aerosol retrievals into 550 nm aerosol optical depth (AOD) files for CAM7 AOD nudging. It supports MODIS-only, VIIRS-only, and mixed-sensor processing. The Python package is `sarb_aod`; its command is `sarb-aod`.

The pipeline stages or discovers satellite granules, applies quality control, averages observations onto the CAM f09 grid in three-hour UTC windows, and writes validated NetCDF files. Optional AERONET evaluation and PDF plots help assess the results.

## Start Here

1. [Install the conda environment](Installation).
2. Follow the [local workflow](Local-Workflow) or [AMI production workflow](AMI-Production).
3. Learn how to [configure a run](Configuration).
4. [Evaluate and plot](Validation-and-Plots) the resulting product.

## Reference

| Page | Contents |
|---|---|
| [Configuration Reference](Configuration-Reference) | Every run/profile setting, its default, constraints, and meaning |
| [Catalog Reference](Catalog-Reference) | Products, collections, stream identifiers, and every custom-catalog setting |
| [Command Reference](Command-Reference) | All CLI commands and options; environment and job-wrapper controls |
| [Algorithms](Algorithms) | Quality control, time handling, weighting, corrections, filtering, and validation, without equations |
| [Outputs and Troubleshooting](Outputs-and-Troubleshooting) | File layout, CAM integration, provenance, recovery, and common errors |

## Working Defaults and Scope

The working configuration uses retrieval-team quality thresholds, GLS weighting with within-stream correlation `rho: 0.5`, uncertainty inflation when streams disagree, and at least one accepted pixel per cell/window. Small valid negative retrievals are retained during averaging; final CAM means are clipped at zero. Spatial despeckling is disabled by default and never changes the canonical CAM field when enabled for comparison.

These settings are working choices, not a claim of globally calibrated uncertainty. Daily AERONET acceptance uses independent daily means and equal-site regional averages. Regional failures, C7 scientific acceptance, and uncertainty calibration remain open. The completed July 2008 despeckle trial did not change any paired AERONET site-day value. Temporal smoothing and AERONET-fitted VIIRS-to-MODIS bias correction are not implemented.

This guide describes the code and tracked workflows inspected on **2026-10-11**, source revision `e3a682b822c720d0b8315be18c4e398b1c1b57b0`. Job IDs and dated measurements in linked records are historical evidence; they are not a live production-status display.

[Source repository](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS) · [Implementation plan and scientific open items](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/docs/IMPLEMENTATION_PLAN.md) · [Validation evidence](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/tree/main/docs/validation)
