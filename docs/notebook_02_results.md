# Notebook 02 — Detrending and Transit Detection Results

This document records the key experiments, comparisons, and results from Notebook 02. It covers detrending methods and window-length selection, raw and detrended Box Least Squares (BLS) searches, an independent target analysis using π Mensae, and a multiple-planet search for Kepler-10 c.

## 1. Detrending Method and Window-Length Comparison

Three detrending methods were investigated: median, Savitzky–Golay (SavGol), and biweight smoothing. Each method was tested using window lengths ranging from 0.1 to 3.0 days.

The experiment compared the recovered transit depth with the injected depth of approximately 1,345 ppm, while also examining the estimated noise.

The results showed that short detrending windows could strongly suppress the transit signal. For median detrending, a 3-day window recovered a depth of 1,342 ppm, close to the injected value, but the estimated noise increased to 212 ppm. The Savitzky–Golay and biweight methods showed different depth-recovery and noise behaviours across the tested windows.

This experiment demonstrated that detrending performance depends on both the smoothing method and window length. Recovering a depth close to the injected value does not necessarily mean that the overall result has the lowest noise.

Figure: Window-length trade-off across detrending methods:
![Window trade-off comparison](../figures/window_tradeoff_comparison.png)


## 2. Raw BLS Search Without Detrending

The first experiment applied Box Least Squares (BLS) directly to the original Kepler-10 light curve without detrending.

### Results:

| Parameter | Raw BLS | Detrended BLS (0.5-day window) |
|-----------------|-------------|------------|
| Period (days) | 0.83768 | 0.83766 |
| Transit duration (hours) | 1.92 | 1.92 |
| Transit depth (ppm) | 163 ± 2 | 148 ± 2 |
| SNR | 89.5 | 81.5 |
| SDE | 27.5 | 29.9 |
| Number of transits | 127 | 127 |

The raw BLS search recovered a period close to the published value of 0.8374907 days.

Although the transit remained detectable without detrending, its measured depth differed from the detrended result. The detrended search also produced a higher SDE.

Interpretation: Detrending is important for reliable transit characterisation, even when a strong transit signal can be detected in raw data.

Figure: 
![Kepler-10 Raw BLS Periodogram](../figures/kepler10_raw_bls_periodogram.png)

## 3. Effect of Detrending Window Selection

The median detrending window was varied to investigate its effect on transit recovery.

### Results:

| Parameter | 0.1-day window | 0.5-day window | 3-day window |
|---|---:|---:|---:|
| Period (days) | 0.83749 | 0.83766 | 0.83766 |
| Transit depth (ppm) | 45 | 148 | 158 |
| SNR | 21.6 | 81.5 | 87.1 |
| SDE | 35.2 | 29.9 | 27.2 |
| Number of transits | 127 | 127 | 127 |

The 0.1-day window significantly suppressed the recovered transit depth, while the 3-day window preserved a deeper transit signal.

Interestingly, the shortest window produced the highest SDE, but this did not correspond to the most accurate transit-depth recovery.

Interpretation: Detrending-window selection involves balancing the preservation of transit signals against the removal of stellar variability. A window that is too short can partially remove the transit itself.

## 4. Independent Target Analysis — π Mensae

The complete transit-detection pipeline was applied to π Mensae (TIC 261136679), using TESS Sector 1 observations from the SPOC pipeline.

### Dataset:

| Parameter | Value |
|-------------|-------------|
| Target | π Mensae |
| Target ID | TIC 261136679 |
| Mission | TESS |
| Sector | 1 |
| Exposure time | 120 seconds |
| Original data points | 18,264 |
| Points after detrending | 18,264 |
| Points after sigma clipping | 18,247 |
| Estimated noise | 120.98 ppm |

### BLS Detection Results:

| Parameter | Measured value |
|--------------|-------------|
| Period | 6.26734 days |
| Transit epoch (BTJD) | 1325.5050 |
| Transit duration | 2.88 hours |
| Transit depth | 231 ± 4 ppm |
| SNR | 53.0 |
| SDE | 18.7 |
| Number of transits | 5 |

The published orbital period used for comparison was 6.2679 days.

The detected period differs from the published period by approximately 48 seconds.

The measured transit depth was 231 ppm, compared with the approximately 290 ppm depth estimated using published planetary and stellar radii. The measured and estimated values should not be treated as identical: observational noise, detrending, and transit geometry can affect the recovered depth.

### Transit Vetting:

| Check | Measured depth |
|---|---|
| Odd transits | 249.3 ± 11.8 ppm |
| Even transits | 245.8 ± 8.5 ppm |
| Phase 0.5 | −17.1 ± 9.6 ppm |

The odd and even transit depths were consistent within their reported uncertainties. The phase-0.5 measurement was not significantly different from zero.

These checks support the transit interpretation, although only five transits were available.

Figures:
- Pi men BLS Periodogram:
![pi men BLS Periodogram](../figures/pi_men_bls_periodogram.png)
- Pi men folded lightcurve:
![pi men folded lightcurve](../figures/pi_men_folded_lightcurve.png)

## 5. Multiple-Planet Search — Kepler-10 c

The multiple-planet search was used to identify additional transit signals after masking previously detected signals.

Initial Multiple-Planet Search

### The initial search recovered:

| Candidate | Period (days)| Transit depth (ppm)| SNR | SDE | Transits |
|---|---:|---:|---:|---:|---:|
| First candidate (Kepler-10 b) | 0.83773 | 155 | 82.04 | 30.40 | 127 |
| Second candidate (Kepler-10 c) | 45.32229 | 122 | 14.99 | 11.64 | 3 |
| Third candidate | 0.83690 | 17 | 12.90 | 13.90 | 128 |

The second signal was consistent with the known orbital period of Kepler-10 c, approximately 45.3 days.

Longer Detrending Window:

A longer median detrending window of 3 days was tested, and the maximum BLS search period was increased to 60 days.

### The second candidate was recovered with the following parameters:

| Parameter | Value |
|---|---|
| Period | 45.26708 days |
| Transit depth | 426 ppm |
| Transit duration| 0.20 days |
| SNR | 58.21 |
| SDE | 25.57 |
| Number of transits | 3 |

The SNR increased from 14.99 in the initial search to 58.21 with the longer detrending window.

This suggests that the longer detrending window preserved the long-duration transit signal more effectively, improving its detectibility in BLS search.

The recovered transit depth depends strongly on the detrending window. Therefore, the 426 ppm measurement should be treated as a result of this particular analysis rather than an independently validated estimate of the planet's true physical transit depth.

### Duration-Grid Robustness Check:

The BLS duration grid was inspected. Its default maximum duration was 0.33 days, which already included the approximately 7-hour expected transit duration.

An additional search explicitly included a 7-hour duration in the grid.

| Parameter| 3-day search | Explicit duration-grid search |
|---|---|---|
| Period| 45.26708 days | 45.28741 days |
| Transit depth | 426 ppm | 424 ppm |
| SNR | 58.21 | 53.43 |
| Number of transits | 3 | 3 |

The period and depth remained similar, indicating that the detection was reasonably stable under this change to the duration grid. The best-fitting box duration remained approximately 0.20 days.

### Transit Vetting:

| Check | Measured depth |
|---|---|
| Odd transits | 471.8 ± 21.8 ppm |
| Even transits | 390.9 ± 31.8 ppm |
| Phase 0.5 | −5.8 ± 13.9 ppm |

The odd and even transit measurements showed transit-like dips, while the phase-0.5 measurement was consistent with zero within uncertainty.

Because only three transits were detected, these checks are useful consistency tests rather than definitive validation.

Figure: Kepler-10c Folded lightcurve:
![Kepler-10c Folded lightcurve](../figures/kepler10c_folded_lightcurve.png)

## 6. Overall Conclusions:

Important aspects of transit detection and analysis:

1. A strong transit signal can be recovered from raw photometric data, but detrending affects the measured transit parameters.
2. Detrending-window selection is important because excessively short windows can suppress transit signals.
3. The BLS detection pipeline was successfully applied to an independent TESS target, π Mensae, recovering a period close to its published orbital period.
4. A multiple-planet search recovered a second signal consistent with Kepler-10 c, with three observed transits.
5. Increasing the detrending window substantially improved the Kepler-10 c detection.

These experiments provided practical experience with light-curve processing, BLS period searches, transit vetting, and the importance of testing analysis parameters for their effect on scientific results.