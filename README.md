[README.md](https://github.com/user-attachments/files/36196239/README.md)
# Can Citizens Verify a Water Treaty? Measuring Observability and Opacity in the Ural (Zhayik) Basin

DOI (all versions): [10.5281/zenodo.24093639](https://doi.org/10.5281/zenodo.24093639) · Current version: v2.0 (11 December 2026)

## 1. What this project is
This project examines whether citizens can independently verify the implementation of transboundary water agreements using publicly available information. It focuses on the Ural (Zhayik) River agreements between Kazakhstan and Russia and compares their observability with obligations in the 1998 Syr Darya agreement. The main question is: which treaty obligations can citizens verify using open information, and which remain difficult to check?

## 2. How it works
The project uses the Citizen Verifiability Index (CVI) to assess treaty obligations across three dimensions:

- **Accessibility:** whether relevant information is publicly accessible.
- **Clarity:** whether the obligation and responsible parties are clearly specified.
- **Timeliness:** whether information is available within a useful timeframe.

Each dimension is scored from 0 to 2. The total score is converted into a percentage of the maximum possible score.

The analysis covers 56 obligations from the Ural agreements and 11 obligations from the 1998 Syr Darya agreement.

A separate satellite-data analysis uses Sentinel-2 SR_HARMONIZED imagery in Google Earth Engine. It examines water-surface observations at Iriklinskoye Reservoir and Shardara Reservoir during 2015–2024. A Bayesian analysis using three priors is also included. Satellite observations measure water-surface area, not water volume or treaty compliance directly.

## 3. Main results

![Citizen Verifiability Index by treaty](figures/cvi_by_treaty.png)

- **H1 — Ural observability:** The Ural CVI is 18.45%, below the 50% threshold. The hypothesis is supported.
- **H2 — Information exchange vs. water-volume obligations:** The observed averages were 0.83 and 0.50, respectively. The difference was in the opposite direction to the predicted one, and its interval included zero.
- **H3 — Public disclosure:** Explicit public-disclosure obligations account for 1.8% (1/56) of Ural obligations. The hypothesis is supported.
- **H4 — Satellite observations:** For Iriklinskoye (corrected area of interest, 64 usable months), the estimated water-area trend was −0.52 km²/year, with a 95% credible interval of [−2.15, +1.09]. The interval includes zero, so the trend direction is not established. Results are similar under all three priors (−0.46, −0.52, −0.51), and all models converged. Under the OSF decision rule, H4 is supported because water-surface area was assessed; water volume was not obtained from satellite images.
- **H7 — Cross-river comparison:** The Ural CVI was 18.45%, compared with 27.27% for the Syr Darya. The difference was +8.82 percentage points, with an interval of [−0.24, 18.53]. The interval includes zero, so the comparison is inconclusive.
- **H8 — Institutional responsibilities:** Joint-commission obligations had a CVI of 28.12%, compared with 14.71% for obligations assigned to the two states. This comparison is descriptive.
- **H9 — Confidentiality:** 5.4% (3/56) of Ural obligations were classified as confidentiality-restricted.
- **H5 and H6:** These hypotheses were not completed in this version. No information requests were sent for H5, and the flood chronology required for H6 was not completed.

![Iriklinskoye monthly water area, v1 and v2](figures/iriklinskoye_area_v1_v2.png)

In v2.0 the Iriklinskoye area of interest was corrected (Deviation Log DL-15). The first version covered only part of the reservoir (55–82 km² against a reference area of about 260 km²). The v1 files are kept in this repository for transparency.

### Additional exploratory analysis: checking official volume statements
This analysis was not pre-registered (Deviation Log DL-16). Water-level data from DAHITI (ID 20036) were combined with the satellite water area to estimate volume, and two official statements about the reservoir's free capacity were checked.

![Official free capacity vs. citizen estimate](figures/claims_check.png)

The estimates were 4.3% and 9.6% above the official figures. Both are higher, possibly because the assumed full level (the DAHITI maximum, 245.28 m) is above the true full level. The 2024 check is weak, because the level on that date was interpolated during a fast flood rise.

## 4. Limitations
The Syr Darya analysis includes only 11 obligations. Its inter-rater Cohen's kappa for Clarity was 0.25, indicating limited agreement. Satellite observations are incomplete: only 64 of 120 months were valid for Iriklinskoye. The Shardara study area also included nearby lakes, so its measured water area cannot be attributed exclusively to the reservoir. Missing or invalid months were not filled with estimated values. The 2010 Ural agreement text is a draft version. The volume check depends on an assumed full level and is exploratory.

## 5. Files
- `code/` — contains `analysis.py` and `twci_2_bayes.py` for analysis and Bayesian calculations.
- `data/` — contains `ural.csv`, `syrdarya.csv`, monthly Iriklinskoye and Shardara data files, Blind Spot Register lists, and DAHITI water-level data (`dahiti_iriklinskoye_20036.csv`). Files ending in `_v2` use the corrected Iriklinskoye area; files without it are the original v1.
- `results/` — contains `results_H1-H9.txt`, area-change results, trend files for the three priors (`_v2` = corrected area), and `Iriklinskoye_claims_check.csv`.
- `notebooks/` — contains `TWCI_1_satellite.ipynb` (with the corrected area) and `TWCI_2_bayes.ipynb`.
- `figures/` — charts used in this README.

## 6. Preregistration and deviations
The research plans were preregistered on OSF: [OSF Registration #1](https://osf.io/h3wgn) · [OSF Registration #2](https://osf.io/z4vde)

Deviations from the preregistrations are documented in the Deviation Log:
- `TWCI_Deviation_and_Disclosure_Log_EN.pdf` — English version (v2.0, includes DL-15 to DL-17).
- `TWCI_Deviation_and_Disclosure_Log.pdf` — original Kazakh version.

## 7. AI use and transparency
Claude and ChatGPT were used for selected research-support tasks, including text editing, method explanations, translation, and code-related assistance. The researcher made the research decisions, evaluated treaty obligations, entered the scores, and determined the final interpretations. The v2.0 updates to this README and the charts were drafted with Claude's help and checked by the researcher. Further details are provided in the Disclosure Log.

## 8. Contact and license
Author: Markizat Rakhymzhankyzy

See the LICENSE file for licensing terms.
