# Global Diabetes Burden: Epidemiology, Machine Learning & Inequality Analysis

Python code for a country-level panel dataset on diabetes (199 countries, 1990–2022, WHO regions):
descriptive statistics, multicollinearity, missing-data audit, ML/DL prediction of prevalence,
SHAP interpretation, socioeconomic inequality analysis, and forecasting.

> **Data are not included.** Add your own `Diabetes_Dataset.xlsx` (see *Data format*).

## Files (code provided as `.txt`)

| File | Technique | Main outputs |
|------|-----------|--------------|
| `00_config_shared_settings.txt` | Shared paths, column names, predictor list, split years | – |
| `00b_excel_utils_model_table_helper.txt` | Excel table writer (metric with 95% CI) | – |
| `01_VIF_Multicollinearity.txt` | VIF for Both (Y1) / Male (Y3) / Female (Y2) scenarios; second run drops Y4, Y16, Y19 | `VIF_results*.xlsx` |
| `02_Missing_Data_Audit.txt` | Missingness by variable, year, country, region | 4 PNG + 3 CSV |
| `03_Region_Country_Summary_Table.txt` | Countries per WHO region | Excel table |
| `04_EDA_Descriptive_Stats_Age_Gender_Gap.txt` | Summaries, top/bottom countries, age and gender gaps | `Diabetes_EDA_Output.xlsx` |
| `05_Lancet_Style_Excel_Tables.txt` | Journal-style Tables 1–3 | formatted Excel |
| `06_Temporal_Heatmaps_Region_Year.txt` | Region × year heatmaps of X1–X6 (5 variants) | PNG |
| `07_CrossValidation_XGB_RF_LGBM_ElasticNet_SHAP_Figure2.txt` | 5-fold CV, SHAP, 3-panel Figure 2 | PNG/PDF/TIFF, SHAP table |
| `08_Inequality_ConcentrationIndex_OaxacaBlinder_GapMap.txt` | 2022 treatment-gap map, concentration curves/index, Oaxaca–Blinder | PNG, CSV |
| `09_Policy_Scenario_Forecast_2050.txt` | Illustrative scenario projections to 2050 | PNG |
| `10_ML_vs_DL_MLP_CNN_LSTM_Comparison.txt` | XGBoost/RF/LightGBM vs MLP/CNN/LSTM, temporal split, bootstrap CI | Excel |
| `11_Panel_ML_vs_BiLSTM_TCN_Transformer.txt` | Lag-feature ML vs BiLSTM / Temporal CNN / Transformer on country sequences | Excel |
| `12_RandomForest_SHAP_Quick.txt` | RF + SHAP: top-10, groups, region heatmaps | Excel, 4 PNG |
| `13_RandomForest_SHAP_Publication_Figures.txt` | Full RF + SHAP: main figure A–D, supporting S1–S11, 10-sheet workbook | PNG, Excel |
| `14_RandomForest_Lag_Forecast_2040.txt` | Regularised RF with lags; recursive forecast 2023–2040; maps | PNG, Excel, CSV |

## Setup

1. Rename for use as Python:
   - `00_config_shared_settings.txt` → **`config.py`**
   - `00b_excel_utils_model_table_helper.txt` → **`excel_utils.py`**
   - every other `.txt` → `.py` (any name; keep them in the same folder as the two above)
2. Install: `pip install numpy pandas openpyxl matplotlib seaborn statsmodels scikit-learn xgboost lightgbm shap geopandas tensorflow missingno`
3. Put `Diabetes_Dataset.xlsx` in a `data/` folder next to the scripts' parent folder, or set paths:
   ```
   # Windows PowerShell
   $env:DIABETES_DATA = "J:\Research\Research\database\Diabetes_Dataset.xlsx"
   $env:DIABETES_OUT  = "J:\Research\Research\database\results"
   ```
4. Run, e.g. `python 04_EDA_Descriptive_Stats_Age_Gender_Gap.py`

Scripts 08 and 14 download a Natural Earth shapefile (internet needed). Scripts 10 and 11 train many neural networks and are slow.

## Data format

Workbook `Diabetes_Dataset.xlsx`:
- Sheet **`Data1`**: `Region`, `Country`, `Year`, `X1`–`X6`, `Y1`–`Y23`
- Sheet **`missing`**: same ID columns, used by the missing-data audit

| Variable | Meaning |
|---|---|
| X1 | Diabetes prevalence, 18+, both sexes (**target**) |
| X2 | Both sexes, 30+ |
| X3 / X4 | Female 30+ / 18+ |
| X5 / X6 | Male 18+ / 30+ |
| Y1 / Y2 / Y3 | Treatment coverage: both / female / male |
| Y4–Y11 | Obesity, overweight, underweight, non-HDL, HDL, physical inactivity, alcohol, kcal/day |
| Y12–Y16 | GDP per capita, literacy, unemployment, school enrolment, poverty |
| Y17–Y20 | Urban population, undernourishment, agriculture share, electricity access |
| Y21–Y23 | Health expenditure, hospital beds, medical doctors |

Y4, Y16, Y19 are excluded from predictive models. Please verify against your codebook.

## Methodological notes

- Temporal split: train 1990–2017, test 2018–2022 (script 14: ≤2016 / ≥2017).
- 5-fold CV uses random folds, so the same country appears in train and validation; CV scores are optimistic. Prefer the temporal hold-out or `GroupKFold` by country.
- Missing predictors: forward/backward fill within country, then median. Report in methods.
- Lagged target features (scripts 11, 14) can dominate importance; interpret SHAP accordingly.
- Choose hyperparameters by validation performance, not toward a target R².
- Script 09 uses fixed multipliers on a constant trend: illustrative, not model-based.
- Script 14 holds predictors constant at last observed values when forecasting.
- Map country names are matched manually; unmatched countries show as "No data".
- Seeds are fixed (42); results may vary slightly across library versions/hardware.

## License / citation
Add your citation and a license (e.g. MIT for code). Do not upload the dataset unless you may redistribute it.

