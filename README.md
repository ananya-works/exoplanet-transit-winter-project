# Exoplanet Transit Detection — Astronomy Research Project

An independent implementation and exploration of exoplanet transit analysis using Python, Kepler and TESS data.

This repository documents my progress through a four-week astronomy project focused on detecting and analysing exoplanets using stellar light curves.

The project explores how astronomers use changes in a star's brightness to identify possible transiting planets. Using Python and scientific libraries, I investigate real observations, compare photometric data products, study stellar variability and calculate expected transit signal-to-noise ratios.

The work is based on the Exoplanet Transit Detection winter project by the Astronomy Club, with my own target analysis and documented results.

## Current Progress

| Notebook | Work completed | Status |
|---|---|---|
| 00 — Python Crash Course | Python fundamentals and scientific computing practice | Completed |
| 01 — Light Curve Inspection | Kepler-10 data exploration, TESS data analysis and pi Men target investigation | Completed |
| 02 — Detrending and BLS | Transit signal search | Upcoming |
| 03 — Transit Fitting | Planet radius estimation and uncertainty analysis | Upcoming |
| 04 — Injection–Recovery | Detection efficiency and completeness analysis | Upcoming |

## Individual Target: pi Mensae

For my individual target investigation, I selected pi Mensae (pi Men) and its transiting planet pi Men c.

- Mission: NASA TESS
- Data source: SPOC pipeline
- Sector: 1
- Cadence: 120 seconds
- Published orbital period: 6.2679 ± 0.00046 days
- Published planet radius: 2.042 ± 0.050 Earth radii

## Expected Transit Analysis

| Measurement | Result |
|---|---:|
| Expected transit depth | 289.6 ppm |
| Expected transit duration | 3.57 hours |
| Observation span | 27.88 days |
| Approximate transit opportunities | 4.4 |
| Estimated noise | 125.5 ppm |
| Expected SNR | 50.40 |

These are expected values calculated using published system parameters and the downloaded TESS observations. The SNR is an estimate, not a measured transit-detection result.

Reference: Huang, C. X., et al. (2018), *TESS Discovery of a Transiting Super-Earth in the pi Mensae System*, The Astrophysical Journal Letters, 868(2), L39. [https://doi.org/10.3847/2041-8213/aaef91](https://doi.org/10.3847/2041-8213/aaef91)

## Analysis Figures

SAP and PDCSAP comparison
![pi Men SAP and PDCSAP light curves](figures/pi_men_sap_pdcsap.png)

Stellar variability
![pi Men stellar variability](figures/pi_men_variability.png)

Lomb–Scargle periodogram
![pi Men periodogram](figures/pi_men_periodogram.png)

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Lightkurve
- Astropy
- Git and GitHub

## Repository

The repository contains the notebooks, analysis figures, project documentation, source code and supporting tests.

GitHub: https://github.com/ananya-works/exoplanet-transit-winter-project

**Project guide:** [docs/exoplanet_project_guide.pdf](docs/exoplanet_project_guide.pdf)

**Notebook 01 results:** [docs/notebook_01_results.md](docs/notebook_01_results.md)

**Work log:** [LOG.md](LOG.md)

---

## The four weeks

| Week | Theme | You finish with | Notebook | My progress |
|---|---|---|---|---|
| 1 | **Foundations** | Python basics, Git, transit physics, a real Kepler light curve, your own target | [00](notebooks/00_python_crash_course.ipynb) · [01](notebooks/01_download_and_plot.ipynb) | Completed |
| 2 | **Find it** | Detrending + BLS; Kepler-10 b recovered blind; your target searched | [02](notebooks/02_detrend_and_bls.ipynb) | Upcoming |
| 3 | **Measure it** | Transit fit, error bars, planet radius compared with literature | [03](notebooks/03_fit_transit_radius.ipynb) | Upcoming |
| 4 | **Know your limits** | Injection–recovery completeness map, a controlled experiment, final report | [04](notebooks/04_injection_recovery.ipynb) | Upcoming |

## Dates and submission

The project starts on **Monday 7 December 2026**. All deadlines are **23:59 IST**.

| Week | Dates | Due |
|---|---|---|
| 1 | 7–13 Dec 2026 | Checkpoint 1: repo created, first light curve plotted, target chosen |
| 2 | 14–20 Dec 2026 | Checkpoint 2: Kepler-10 b periodogram and folded transit, period recovered |
| 3 | 21–27 Dec 2026 | Checkpoint 3: planet radius with error bar vs. published value; Methods draft |
| 4 | 28 Dec 2026 – 11 Jan 2027 | **Final submission (extended to Monday 11 Jan 2027):** repo tagged `v1.0`, report PDF, completeness map |

Deadline extension: The organisers announced a one-week extension to the final submission deadline. The revised deadline is Monday, 11 January 2027.

**How to submit:** use the project's submission **Google Form** (link in the project announcements). For each
checkpoint, submit your public repo link and the commit or tag to review. For the final submission, push the report
PDF to `report/` in your repo, tag `v1.0`, and submit the repo link and tag. There is no separate portal.

**Who can join:** all undergraduate and postgraduate students (BTech, BS, MSc, MTech, PhD), from any institute.
Postgraduates follow the *juniors & seniors* expectations in the guide.

Core track: **10–15 h/week** (two club sessions + self-paced). Every week has a *Going further*
section for anyone who can work full-time.

### Open in Colab (zero install)

| Notebook | Open in Colab |
|---|---|
| 00 Python crash course | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ananya-works/exoplanet-transit-winter-project/blob/main/notebooks/00_python_crash_course.ipynb) |
| 01 Download & plot | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ananya-works/exoplanet-transit-winter-project/blob/main/notebooks/01_download_and_plot.ipynb) |
| 02 Detrend & BLS | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nightwings24/exoplanet-transit-winter-project/blob/main/notebooks/02_detrend_and_bls.ipynb) |
| 03 Fit & radius | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nightwings24/exoplanet-transit-winter-project/blob/main/notebooks/03_fit_transit_radius.ipynb) |
| 04 Injection–recovery | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nightwings24/exoplanet-transit-winter-project/blob/main/notebooks/04_injection_recovery.ipynb) |

---

## Quick start (Windows)

### Clone the repository
```powershell
git clone https://github.com/ananya-works/exoplanet-transit-winter-project.git
cd exoplanet-transit-winter-project

python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1

python -m pip install -r requirements.txt
python -m pip install -e .

pytest -q

```

## Run the whole pipeline from the command line

The following commands demonstrate the baseline analysis pipeline using synthetic data or astronomical observations.

Baseline analysis

Offline demonstration using synthetic data:

```powershell
python scripts/run_baseline.py --synthetic
```

### Kepler-10 b:

```powershell
python scripts/run_baseline.py --target "Kepler-10" --mission Kepler --quarter 3 4 5 --rstar 1.065 --rstar-err 0.009 --max-period 10
```

### pi Mensae using TESS data:

```powershell
python scripts/run_baseline.py --target "pi Men" --mission TESS --sector 1 --rstar 1.10 --rstar-err 0.02 --exptime 120
```

### Injection–recovery

Quick synthetic demonstration:

```powershell
python scripts/run_injection_recovery.py --synthetic --fast
```

For a real-data injection–recovery experiment, first run the baseline pipeline and use its results to configure the known-planet masking parameters.

The injection–recovery script measures detection efficiency across a grid of injected planetary periods and radii.

### Pipeline outputs

The baseline pipeline generates:

- `raw.png`
- `periodogram.png`
- `fold.png`
- `result.json`

### The injection–recovery pipeline generates:

- `injections.csv`
- `completeness.png`
- `efficiency_curve.png`

Generated outputs are saved in the specified output directory.

## What is in here

```
src/transitpipe/      Core Python package for transit analysis
  io.py               LightCurve container; MAST download via lightkurve; CSV
  detrend.py          median / Savitzky-Golay / biweight; gaps; sigma clip; masked 2nd pass
  search.py           Box Least Squares (astropy), period grid, SDE/SNR, multi-planet, aliases
  fit.py              trapezoid + batman transit fits, error bars, density prior, bootstrap
  inject.py           synthetic light curves, injection-recovery engine, completeness maps
  plotting.py         raw/trend, periodogram, folded transit, efficiency curve
  utils.py            constants, depth -> radius, durations, stellar density, folding
notebooks/            Step-by-step Jupyter notebooks for the project milestones
scripts/              Command-line tools for baseline analysis and injection–recovery
tests/                physics facts + an end-to-end "inject a planet, find it" test
docs/                 project guide (PDF + LaTeX), references.bib, RESOURCES.md, report template
figures/              Saved analysis figures
data/                 Local astronomical data files (not tracked by Git)
``` 

## Reference Results

The following results are reference values provided by the original project for comparison with independently reproduced analyses. They are not results from my individual pi Mensae investigation documented above.

| Target | Data / model | Found P | Measured Rp | Published |
|---|---|---|---|---|
| Kepler-10 b | Kepler Q3–4, trapezoid | 0.83766 d | 1.49 ± 0.02 R⊕ | 1.47 R⊕ |
| Kepler-10 b | Same, batman + ρ★ prior | 0.83766 d | 1.45 ± 0.02 R⊕ (b = 0.36) | 1.47 R⊕ |
| π Men c | TESS S1, batman + ρ★ prior | 6.2672 d | 1.92 ± 0.04 R⊕ (b = 0.57) | 2.04 R⊕ |

## Building the guide PDF

```bash
cd docs
latexmk -pdf exoplanet_project_guide.tex
# or: pdflatex, bibtex, pdflatex, pdflatex
```

The guide compiles with a basic TeX Live install and on Overleaf. It uses Palatino-style fonts when
`newpx` is installed and falls back to Latin Modern otherwise.

## Project Development and Reproducibility

This repository is an independent implementation of the Exoplanet Transit Detection winter project.

The project is being developed incrementally, with each stage documented through Jupyter notebooks and supporting analysis files.

### Development Practices

1. Each completed notebook and its supporting figures are committed to the GitHub repository.
2. `LOG.md` records development progress, completed tasks, important decisions and upcoming work.
3. Scientific results are documented with relevant references and reproducible analysis steps.
4. The project uses Python, scientific computing libraries and real astronomical observations from NASA missions.

### Final Submission

The planned final submission will include:

- Completed project notebooks and supporting Python code.
- Analysis figures and documented scientific results.
- A final report in PDF format.
- A GitHub release tagged `v1.0`.

**Final deadline:** Monday, 11 January 2027, as announced by the project organisers in the official WhatsApp group.

## Credits and licence

MIT licence (see `LICENSE`). Built on [Lightkurve](https://lightkurve.github.io/lightkurve/),
[Astropy](https://www.astropy.org/), [batman](https://lkreidberg.github.io/batman/docs/html/index.html)
and [wotan](https://github.com/hippke/wotan). This work uses data from the Kepler and TESS missions,
obtained from MAST at the Space Telescope Science Institute.
