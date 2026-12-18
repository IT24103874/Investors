# HDFC Bank Price-Movement Analysis

An end-to-end Jupyter Notebook pipeline for analyzing and modeling historical price movements of HDFC Bank (`HDFCBANK.NS`).

## Overview

This integrated notebook executes a complete financial machine learning workflow from start to finish. Running the notebook from the first cell to the last automatically runs all four stages of the pipeline in sequence, without requiring any pre-run artifacts.

## Pipeline Components

1. **Data Cleaning & Exploratory Data Analysis (EDA):** Ingests raw historical market data, handles formatting/missing values, and generates exploratory summaries and visualizations.
2. **Feature Engineering & Chronological Data Preparation:** Constructs time-series features and splits the dataset chronologically to prevent data leakage.
3. **Model Training & Validation:** Trains predictive models on the prepared training set and evaluates/tunes them on the validation split.
4. **Test Evaluation & Backtesting:** Assesses final model performance on unseen test data and simulates trading performance through backtesting.

## Dataset & Privacy Notice

The historical dataset (`hdfc_bank_historical_data.csv`) is **not included** in this repository due to privacy restrictions.

To run the notebook, provide your own historical OHLCV dataset formatted with the following columns:
- `Date`
- `Open`
- `High`
- `Low`
- `Close`
- `Adj Close`
- `Volume`

Place the CSV file in the expected input path (or update the data-loading cell to point to your local file) before executing the notebook.

## Usage

1. Ensure you have Python 3.8+ and Jupyter Notebook / JupyterLab installed, along with standard data science libraries (`pandas`, `numpy`, `matplotlib`, `scikit-learn`, etc.).
2. Open the integrated `.ipynb` notebook.
3. Run all cells sequentially from **Cell 1 to the last cell** (`Kernel` → `Restart & Run All`).

## Outputs

Upon execution, the notebook automatically creates an output directory named `hdfc_run_outputs/` in the same directory as the notebook. All generated artifacts are saved there, including:
- Summary tables
- EDA and evaluation plots
- Processed CSV files
- Trained model files
