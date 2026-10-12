# Algorithms

This page describes the implemented processing in words. Defaults and controls are listed in [Configuration Reference](Configuration-Reference).

## Input Streams and Quality Control

A stream is one platform and retrieval algorithm: for example Terra Dark Target (`terra_dt`) or NOAA-20 Deep Blue (`noaa20_db`). A catalog maps product variables, collection versions, geolocation, and wavelength dimensions to those streams. MODIS C6.1 is HDF4; C7 and VIIRS are NetCDF4. Wavelength selection uses dimension names, since dimension order differs between products.

Readers mask packed fill and invalid values, apply source scaling, and select 550 nm AOD. Surface classification follows the valid land or ocean AOD field, not the unreliable MODIS land/sea flag. The retrieval-team preset rounds decoded physical values to six decimal places to preserve inclusive endpoints despite packed scaling roundoff.

| Retrieval | Land minimum QA | Ocean/water minimum QA |
|---|---:|---:|
| MODIS Dark Target | 3 | 1 |
| VIIRS Dark Target | 3 | 1 |
| MODIS Deep Blue | 2 | 2 where supported |
| VIIRS Deep Blue | 2 | 2 |

VIIRS DB water QA takes values 1 or 3, so a minimum of 2 retains 3. MODIS C6.1 DB is land-only; C7 adds DB ocean retrievals. The default Dark Target ocean source is Average Ocean AOD. The physical AOD bounds are inclusive, from -0.05 through 5. Valid small negative DT land retrievals remain in averages to avoid shifting low-AOD samples upward. Output clipping occurs after aggregation.

`cam7_v2` selects QA at least 1 throughout, nonnegative AOD, MODIS Best Ocean AOD, and historical unrounded decoding. The preset alone does not change time handling or weighting. The full tracked `modis_l2_200807_cam7_v2.yaml` also chooses count weighting, ignored leap seconds, zero single-pixel uncertainty, and no edge granules to reproduce a particular CAM7 diagnostic. It does not represent the separate SP1 archive.

## Pixel Uncertainty

Deep Blue uses the product's supplied uncertainty when available. Missing supplied uncertainty stays missing. A negative supplied uncertainty is treated as a magnitude; finite values receive the configured positive floor. Dark Target has no supplied AOD uncertainty in the supported recipes, so an expected-error approximation grows with the magnitude of the retrieval. Coefficients depend on sensor family and surface.

C7 DT currently uses the MODIS approximation provisionally. Reflectance spread and fit residuals are not substituted for AOD uncertainty. The uncertainty settings used for weighting are separate from the expected-error envelopes used to summarize validation performance.

## Time and Grid Assignment

TAI93 timestamps are converted to UTC with leap seconds by default: six seconds in July 2008 and ten seconds from 2017 in the implemented table. VIIRS DT derives scan times from its coverage attributes because it lacks per-pixel timestamps. `time.leap_seconds: ignore` is a historical reproduction option.

The output grid is CAM f09: 192 pole-centered latitude rows and 288 longitude columns. An optional grid file verifies these same centers; it does not enable arbitrary grid resolution. Each day is split into eight three-hour windows, including the starting boundary and excluding the ending boundary. An observation at 03:00 belongs to the 03:00–06:00 window. The filename uses the starting time; NetCDF `time` records the center.

Accepted observations are accumulated by stream, cell, and window. The accumulator retains counts, negative counts, missing-uncertainty counts, sums, spread, and precision information. Optional edge discovery adds the previous acquisition day's final granule when primary-day inputs exist, addressing scans that cross the UTC boundary. Edge discovery is off by default.

## GLS Weighting

Generalized least squares first forms an uncertainty-weighted mean within each stream. More precise pixels have more influence. A configured within-stream error correlation prevents a dense cluster of similar observations from being treated as entirely independent information. At zero correlation, the assumed errors are independent; at full correlation, repeated observations cannot reduce the correlated component of uncertainty.

Stream estimates then combine according to their estimated precision. The current implementation treats different streams as independent at this combination step, even though DT and DB can observe the same scene. When enabled, Birge inflation enlarges the final uncertainty if the streams disagree more than their estimated errors predict. It does not shift the final mean.

Pixels without usable uncertainty still appear in accepted-count diagnostics and the minimum-count check, but do not contribute to GLS precision sums. If no stream has usable precision, the cell mean is missing. `rho: 0.5` is a provisional working value; the evaluated settings did not establish global uncertainty calibration.

## Count Weighting

Count weighting gives every accepted retrieval equal influence across streams. A stream with more pixels therefore contributes more than a stream with fewer pixels. Retrieval uncertainty does not affect this mean, and accepted observations with missing uncertainty can contribute.

The reported uncertainty is the sample standard error of the pooled pixels. With one pixel, it uses the configured uncertainty floor or zero. `rho` and Birge inflation apply only to GLS. The reported count is zero where a product estimate cannot be formed; separate diagnostic counts preserve the underlying observations.

Both methods require the configured minimum accepted count. Final canonical and sensor output means are clipped at zero when `output.clip_negative_mean` is true. Ordinary per-stream diagnostic means retain their pre-clipping values. Missing values remain missing.

## Per-Source AOD Corrections

An optional scale and offset modifies each selected stream's AOD after retrieval QC and uncertainty estimation, before gridding. Coefficients are constant over the whole analysis period. Missing coefficients imply no adjustment. Corrected pixels are not clipped or screened again; original pixel uncertainties are retained. Negative-pixel diagnostics describe the corrected observations.

The same adjustments apply to satellite L2 matchups. AERONET stays unchanged. Grid uncertainty can still change through spread or disagreement calculations. Invalid or unrepresentable corrected values cause a failure. The correction is manually specified; the program does not fit a bias model. C7's separate producer-combined diagnostic retains its native AOD.

## Experimental Spatial Despeckling

When enabled, each stream's unfiltered three-hour cell field is examined independently inside selected latitude bands. Geographic neighbors are selected by great-circle distance and weighted by cell area. Neighborhoods cross the longitude seam and band boundaries; only target cells inside the selected bands can change. The target itself is excluded from its neighbors.

Only high-AOD candidates are considered. A high value with insufficient valid neighbor area or neighbor count is masked as isolated. If spike detection is enabled and enough support exists, a robust neighborhood median and median absolute deviation identify unusually high spikes, also requiring the configured minimum absolute excess. A spike is masked or replaced by the area-weighted mean of eligible original neighbors, according to `action`. Insufficient replacement support results in masking. Decisions use original fields, so replacements do not cascade through the grid. Missing targets are never filled.

Filtered streams are combined using frozen original source coefficients for surviving contributors. Paired unfiltered and filtered fields, support information, and action flags are stored together. The canonical `aod_weighted_mean`, original counts, and original uncertainty retain the unfiltered product. Filtered uncertainty is unavailable where a contributing source changes. Filtering can remove a real narrow plume and remains disabled in production.

For comparisons, available support uses each variant's own valid observations. Common support intersects valid unfiltered and filtered cell-windows before averaging with original count weights, separating a changed mean from a changed sample. The completed July 2008 trial includes masking and neighbor-mean runs; no paired AERONET site-day value changed. See [trial evidence](https://github.com/NCAR/CERES-SARB-MODIS-VIIRS/blob/main/docs/validation/july2008_despeckle.md).

## C7 Native Combined Diagnostic

When enabled, the producer's combined DT/DB AOD is gridded separately by arithmetic averaging. Each native observation contributes once even when both DT and DB streams are selected. It is not an extra source in the primary merge. Its own QA and range controls permit native negative AOD, and it receives no final CAM clipping or source-specific correction.

Algorithm categories are preserved, not averaged. A cell reports native DT, DB, or mixed when all its pixels share that category; an additional gridded category marks multiple contributing categories. Per-category counts retain the distribution. No uncertainty is claimed for this separate diagnostic.

## AERONET Comparison

AERONET direct-sun observations are converted to 550 nm before averaging. The default method fits a quadratic curve in logarithmic wavelength/AOD space when at least three positive bands between 340 and 1020 nm bracket 550 nm. Otherwise, the two shortest available wavelengths at or above 550 nm provide a log-linear fallback flagged as extrapolation. Observations without either basis remain missing. The alternative uses the 500 nm AOD and reported Ångström exponent. Selection can exclude extrapolated values.

L2 comparison matches individual overpasses to nearby AERONET sites, normally within 25 km and 30 minutes on either side. The grid acceptance comparison uses independent UTC daily means: all eligible AERONET observations form each site's daily reference, while available satellite cell-windows form a count-weighted daily estimate. Site-days are paired, then active sites receive equal weight in each region's daily mean. Acceptance statistics compare those daily regional values; the run gate uses the global series.

The fixed limits are absolute mean bias at most 0.03, RMSE at most 0.10, and correlation at least 0.8. They use unrounded metrics. Pooled site-day errors, historical three-hour matches, and CAM7-style matches remain separate diagnostics. Daily satellite uncertainty is unavailable until a temporal covariance model is defined. Regional plot bands show the middle half of site values, not uncertainty intervals. See [Validation and Plots](Validation-and-Plots) for execution examples.
