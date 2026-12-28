# Earthquake Damage Classification Using Machine Learning

Code for classifying reinforced concrete building damage after the 2023 Kahramanmaraş earthquakes (slightly, moderately and heavily damaged).

## Notebooks

| Notebook | Result in the paper |
|---|---|
| `datapreperation.ipynb` | Vs30, Rjb, period, spectral acceleration and combined energy |
| `Nested_CV_XGB.ipynb` | Table 3 (nested CV row), Table 4 (XGBoost), final hyperparameters |
| `06a_LightGBM.ipynb` | Table 4 (LightGBM) |
| `06b_CatBoost.ipynb` | Table 4 (CatBoost) |
| `09a_RF.ipynb` | Table 4 (Random Forest) |
| `09b_MLP.ipynb` | Table 4 (MLP) |
| `09c_DT.ipynb` | Table 4 (Decision Tree) |
| `09d_PolySVM.ipynb` | Table 4 (Poly-SVM) |
| `09e_RBFSVM.ipynb` | Table 4 (RBF-SVM) |
| `08c_Literatur_metrikler.ipynb` | Table 6 |

All notebooks are in `notebooks_v2/`. Spectral acceleration follows Akkar and Cagnan (2010) with the Boore and Atkinson (2008) site term.

## Data

The building data are restricted by the Ministry of Environment, Urbanization and Climate Change of Türkiye and are not included here.

The model notebooks read `comparison_preprocessed_v2.csv` from the repository root. Required columns:

- Features: `Building Age`, `Number of Floors`, `slenderness`, `Vs30_AFAD`, `Sa_max_r`, `LatE`, `LonE`, `Combined Energy`
- Target: `Damage` (0 slightly, 1 moderately, 2 heavily damaged)
- Checks: `Province`, `Rjb_Elbistan`, `Rjb_Pazarcik`, `T_est`, `Sa_max`
- Only for `08c_Literatur_metrikler.ipynb`: `Living Area`, `Sa_0.3s`, `Vs30`, `Construction Year`, `Latitude`, `Longitude`, `Coordinate String`, `PGA_Elbistan`, `Station_Distance`

## Running

Python 3.13.5, `pip install -r requirements.txt`. Run the notebooks from inside `notebooks_v2/`, with `Nested_CV_XGB.ipynb` before `08c_Literatur_metrikler.ipynb`. The latter also needs `gadm41_TUR_2.json` (https://gadm.org) in the repository root.
