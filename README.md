# Earthquake Damage Classification Using Machine Learning

Code for classifying reinforced concrete building damage after the 2023 Kahramanmaraş earthquakes (slightly, moderately and heavily damaged).

## Notebooks

| Notebook | Result in the paper |
|---|---|
| `datapreperation.ipynb` | Input table with all model features |
| `Nested_CV_XGB.ipynb` | Table 3 (nested CV row), Table 4 (XGBoost), final hyperparameters |
| `06a_LightGBM.ipynb` | Table 4 (LightGBM) |
| `06b_CatBoost.ipynb` | Table 4 (CatBoost) |
| `09a_RF.ipynb` | Table 4 (Random Forest) |
| `09b_MLP.ipynb` | Table 4 (MLP) |
| `09c_DT.ipynb` | Table 4 (Decision Tree) |
| `09d_PolySVM.ipynb` | Table 4 (Poly-SVM) |
| `09e_RBFSVM.ipynb` | Table 4 (RBF-SVM) |
| `08c_Literatur_metrikler.ipynb` | Table 7 |

All notebooks are in `notebooks_v2/`.

## Features

- `Rjb_Pazarcik`, `Rjb_Elbistan`: shortest distance to the surface rupture in EPSG:32637. Pazarcık includes the Narlı segment. Elbistan uses the Çardak-Sürgü rupture without the Sisne branch.
- `Vs30_AFAD`: AFAD Vs30 map. `Vs30`: USGS Vs30 map, used for spectral acceleration.
- `slenderness`: `Living Area` / `Number of Floors`.
- `T_est`: Ct (3 x number of floors)^0.75, with Ct = 0.07 for buildings built after 2000 and 0.10 otherwise.
- `Sa_max_r`: larger of the spectral accelerations of the two earthquakes at `T_est`, as (ln Sa - median) / sigma, limited to ±4. Akkar and Cagnan (2010) with the Boore and Atkinson (2008) site term.
- `Combined Energy`: sum of 10^(1.5 Mw + 4.8) / R^2 over the two earthquakes, R being the epicentral distance.
- `Latitude`, `Longitude`: recorded coordinates. `LatE`, `LonE`: modified coordinates (beta = 250 m).

## Data

The building data are restricted by the Ministry of Environment, Urbanization and Climate Change of Türkiye and are not included here.

`datapreperation.ipynb` reads these files from the repository root and writes `comparison_preprocessed_v2.csv`:

- `allprovinces.csv`: building records
- `simple_fault_v1.1_202402.geojson`: surface rupture traces
- `vs30_mosaic.tif`, `vs30_bestfit.tif`: USGS and AFAD Vs30 maps
- `06022023_102447_ElbistanKahramanmaraş_7.6.csv`: station records of the Elbistan earthquake

The model notebooks read `comparison_preprocessed_v2.csv` from the repository root. Required columns:

- Features: `Building Age`, `Number of Floors`, `slenderness`, `Vs30_AFAD`, `Sa_max_r`, `LatE`, `LonE`, `Combined Energy`
- Target: `Damage` (0 slightly, 1 moderately, 2 heavily damaged)
- Checks: `Province`, `Rjb_Elbistan`, `Rjb_Pazarcik`, `T_est`, `Sa_max`
- Only for `08c_Literatur_metrikler.ipynb`: `Living Area`, `Sa_0.3s`, `Vs30`, `Construction Year`, `Latitude`, `Longitude`, `Coordinate String`, `PGA_Elbistan`, `Station_Distance`

## Running

Python 3.13.5, `pip install -r requirements.txt`. Run the notebooks from inside `notebooks_v2/`, starting with `datapreperation.ipynb`, and `Nested_CV_XGB.ipynb` before `08c_Literatur_metrikler.ipynb`. The latter also needs `gadm41_TUR_2.json` (https://gadm.org) in the repository root.
