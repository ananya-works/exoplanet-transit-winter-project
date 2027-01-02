# Notebook 01 – Results and Analysis

## 1. Selected Target

- **Host Star:** pi Mensae (pi Men) 
- **Planet:** pi Men c 
- **Mission:** TESS 
- **Data Source:** SPOC pipeline 
- **Sector:** 1 
- **Cadence:** 120 seconds 

## 2. Published Stellar and Planetary Parameters

| Parameter | Value | Uncertainty |
|---|---|---|
| Stellar Mass | 1.094 M☉ | ±0.039 M☉ |
| Stellar Radius | 1.100 R☉ | ±0.023 R☉ |
| Orbital Period | 6.2679 days | ±0.00046 days |
| Planet Radius | 2.042 R⊕ | ±0.050 R⊕ |

References: Huang, C. X., et al. (2018). TESS Discovery of a Transiting Super-Earth in the pi Mensae System. The Astrophysical Journal Letters, 868(2), L39.
https://doi.org/10.3847/2041-8213/aaef91
- Stellar mass and radius: Table 1.
- Planet orbital period and radius: Table 2.

## 3. Expected Transit Signal-to-Noise Ratio

| Measurement | Result |
|---|---:|
| Expected Transit Depth | 289.6 ppm |
| Expected Transit Duration | 3.57 hours |
| Observation Span | 27.88 days |
| Estimated Orbital Cycles Covered | 4.4 |
| In-transit Data Points | 477 |
| Estimated Noise | 125.5 ppm |
| Expected SNR | 50.40 |

## 4. Figures Generated

1. Comparison of SAP and PDCSAP light curves:
![Comparison of SAP and PDCSAP light curves](../figures/pi_men_sap_pdcsap.png)

2. Normalised stellar brightness over time:
![Normalised stellar brightness over time](../figures/pi_men_variability.png)

3. Lomb–Scargle periodogram:
![Lomb–Scargle periodogram](../figures/pi_men_periodogram.png)

## 5. Key Observations

- Compared raw SAP flux with corrected PDCSAP flux.
- Investigated stellar brightness variations over time.
- Explored the Lomb–Scargle periodogram to investigate possible periodic signals.
- Calculated the expected transit depth, duration and signal-to-noise ratio using published parameters and observed data.