# Development Log

## 17 December 2026 — Initial Gaia DR3 Data Analysis

### Objective
Begin analysing Gaia DR3 data for a preliminary investigation of the Pleiades star cluster.

### Work Completed
- Downloaded a dataset of 50,000 Gaia DR3 sources from a 2-degree region around the Pleiades.
- Saved the dataset as `pleiades_gaia.csv`.
- Set up the Python analysis environment using Pandas, NumPy, and Matplotlib.
- Created a Python script (`analysis.py`) to load and analyse the dataset.
- Successfully loaded all 50,000 observations.
- Inspected the dataset structure, column names, statistical summaries, and missing values.
- Confirmed that the selected columns contained no missing values.
- Generated and saved three preliminary visualisations:
  1. Proper motion distribution (`pmra` against `pmdec`).
  2. Parallax-based distance distribution.
  3. Colour–magnitude diagram using Gaia photometry.

### Initial Observations
- The dataset contains 50,000 astronomical sources.
- The mean RUWE value is approximately 1.09.
- The median BP−RP colour is approximately 1.38.
- The sample covers a region around the Pleiades and includes both potential cluster members and unrelated background or foreground stars.

### Problems Encountered and Solutions
| Problem | Solution |
|---|---|
| Python initially unavailable in the terminal | Installed/configured Python and verified that it worked. |
| CSV file not found | Corrected the dataset path and added automatic CSV detection. |
| Permission error when loading data | Specified the CSV file rather than its containing folder. |
| Figures folder did not exist | Added automatic directory creation using `mkdir()`. |
| Only the first plot appeared initially | Checked the Matplotlib display behaviour and confirmed that all three figures were generated and saved. |

### Current Status
**Completed:** Initial data loading, dataset inspection, and preliminary visualisation.

### Next Steps
- Examine the proper motion distribution to identify possible cluster populations.
- Investigate the parallax distribution and its uncertainties.
- Develop selection criteria for potential Pleiades members.
- Compare the colour–magnitude diagram before and after applying membership selection.
- Record the scientific justification for each selection criterion.

### Scientific Limitations
The 50,000 sources are not confirmed Pleiades members. A 2-degree spatial selection alone cannot distinguish cluster members from unrelated stars. The current plots are exploratory and do not yet establish scientific conclusions about cluster membership.
