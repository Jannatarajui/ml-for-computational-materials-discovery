# Machine Learning Prediction of Band Gaps for ABO₃-type Oxides

Predicting DFT (PBE) band gaps of ternary oxides from chemical composition alone, using data from the [Materials Project](https://materialsproject.org), and testing the model against my own CASTEP calculations on Pb-doped BaZrO₃.

## Motivation

First-principles (DFT) calculations are accurate but expensive, especially when exploring many compositions, dopant configurations and large supercells. This project is an exploratory study of how far machine learning can go as a fast complement to DFT, and where it breaks down.

## Data

- Source: Materials Project API (`mp-api`).
- Query: ternary oxides with anonymous formula `ABC3` containing oxygen, energy above hull ≤ 0.1 eV/atom.
- 1,462 raw entries → **739 unique formulas** (lowest-energy polymorph kept per formula, to avoid near-duplicates appearing in both training and test folds).
- 221 metals (band gap = 0) removed → **518 compounds** used for regression.

## Method

1. **Features:** 132 composition-based Magpie descriptors from `matminer` (element property statistics such as electronegativity, valence electron counts, atomic radius, etc.).
2. **Models:** Ridge regression (baseline), Random Forest, XGBoost.
3. **Evaluation:** 5-fold cross-validation, reporting mean absolute error (MAE) and R².
4. **Analysis:** parity plots, feature importance, error analysis by band-gap range, and a test on my own DFT results.

## Results

| Model | MAE (eV) | R² |
|---|---|---|
| Ridge (baseline) | 0.869 | 0.456 |
| Random Forest | 0.624 | 0.688 |
| **XGBoost** | **0.582** | **0.711** |

![Parity plots](parity_plots.png)

**Key descriptors:** the most important features are related to d-electron count (average deviation, mean and maximum of `NdValence`), which is physically sensible because oxide band gaps are largely controlled by transition-metal d-states.

![Feature importance](feature_importance.png)

**Where the model fails:** errors are largest for compounds with small gaps (MAE ≈ 0.90 eV for gaps ≤ 1 eV, compared with ≈ 0.4–0.5 eV for larger gaps). The worst predictions are mostly near-zero-gap compounds containing f-electron or open-shell transition-metal elements (e.g. Eu, Ce, Nd, U, Mn), whose DFT gaps are very sensitive to magnetism and the Hubbard-U correction.

## Test on Pb-doped BaZrO₃ (comparison with my CASTEP calculations)

| Composition | ML prediction (Random Forest) | CASTEP (my calculation) |
|---|---|---|
| BaZrO₃ | 3.22 eV | 3.15 eV |
| Ba₀.₈₇₅Pb₀.₁₂₅ZrO₃ (12.5% Pb) | 1.31 eV | 3.22 eV |

- The undoped BaZrO₃ value agrees well, but BaZrO₃ is very likely part of the training data, so this is not an independent test.
- For 12.5% Pb doping, the model predicts a gap about **1.9 eV lower** than the DFT result, which is more than three times its typical cross-validation error. My CASTEP results show almost no change in the gap on doping.
- This is a single data point, so it illustrates a limitation rather than proving one. The 0.07 eV change in my CASTEP gap is also small and may be within the uncertainty of the supercell and convergence settings.

## Limitations

- **Composition-only features** cannot distinguish polymorphs or describe local structure, so the model cannot capture dilute doping effects, as the Pb-doped BaZrO₃ test shows.
- **Small dataset** (518 compounds) for 132 features.
- **PBE band gaps** underestimate experimental gaps and are unreliable for magnetic and f-electron systems, so the labels themselves are noisy.
- The `ABC3` + oxygen query also returns a few compounds that are not true ABO₃ oxides (e.g. fluorides such as BiOF₃), which adds noise.
- An error of about 0.6 eV is acceptable for rough screening but too large for deciding anything about a specific material.

## Next steps

- Restrict the dataset to true ABO₃ stoichiometry (exactly three oxygens) and add a mean-prediction baseline.
- Tune XGBoost hyperparameters and use it for the doped-compound predictions.
- Add structure-aware features and test graph neural networks (e.g. CGCNN, MEGNet).
- Move towards defect- and dopant-aware models, and automated high-throughput point-defect workflows.

## How to run

1. Get a free API key from the [Materials Project](https://next-gen.materialsproject.org/api).
2. Open `bandgap_ml_project.ipynb` in [Google Colab](https://colab.research.google.com).
3. Run the cells in order and paste your API key when prompted (it is hidden and is not stored in the notebook).

**Requirements:** `mp-api`, `matminer`, `pymatgen`, `xgboost`, `scikit-learn`, `pandas`, `matplotlib` (installed in the first notebook cell).

## Author

[Jannat Ara Jui, MSc Physics. Interests: computational materials science, defect and dopant engineering, data-driven materials discovery.

## License

MIT
