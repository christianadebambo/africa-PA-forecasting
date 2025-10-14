# Conformal Tabular Forecasts of African Protected-Area Visitation

## Overview

Protected areas in Africa depend on steady visitor flows for revenue and local livelihoods.  
This project builds a **reproducible forecasting pipeline** using the **PAVIS v1.0** dataset, applying:

- **FT-Transformer** for tabular time-series forecasting  
- **Split conformal prediction** for calibrated 90% uncertainty intervals  
- **Strict temporal splits** (train ≤2015, validation 2016–2017, calibration 2018–2019, test 2020–2023)  
- **Ablations** comparing FT-Transformer with a plain MLP baseline  

All experiments run in one Kaggle-ready notebook with fixed seeds for full reproducibility.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/christianadebambo/africa-PA-forecasting.git
cd africa-PA-forecasting
```

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

Open the notebook:

```bash
jupyter notebook africa-pa-forecasting.ipynb
```

The notebook runs end-to-end:
- Downloads and verifies the PAVIS dataset from Zenodo (MD5 check)
- Cleans and filters areas with at least four annual observations
- Creates lag features (t-1, t-2, t-3 visitors) and basic geography columns
- Trains an FT-Transformer and MLP baseline
- Wraps model predictions with split conformal intervals
- Evaluates year-by-year coverage (2020–2023)
- Produces CSV and figure outputs under `pavis/artifacts_v1/`
- Exports a reproducible release bundle (`release_v1.zip`)


> **Note:** Paths are set for Kaggle’s `/kaggle/working environment`.  
> Update `ROOT` if running locally.

## Outputs

Key files written to `pavis/artifacts_v1/`:
- `results_ablation.csv` -> model and feature ablation metrics
- `by_year_metrics.csv` -> yearly RMSE, MAE, RMSLE, coverage
- `ablations_rmse.png`, `ablations_coverage.png` -> bar plots
- `permutation_importance_val.csv` -> validation feature importance
- `conformal_meta.txt` -> α, q-value, and calibration size

The cleaned data and exact train/val/calib/test splits are also saved for audit.
