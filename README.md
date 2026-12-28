# AIML Minor Project 2 — Predict New York City Airbnb Prices

**Student:** Sanket Parikh  
**Course:** Artificial Intelligence and Machine Learning  
**Batch:** December–February  
**IDE:** VS Code

## Project objective
Build a Linear Regression model to estimate nightly Airbnb listing prices in New York City using the AB_NYC_2019 dataset.

## Dataset
Download the dataset from [Kaggle — New York City Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data). Place `AB_NYC_2019.csv` beside the notebook. Do not commit the dataset unless its redistribution terms permit it.

## Setup
1. Install Python and open this repository in VS Code.
2. In the terminal, run `pip install -r requirements.txt`.
3. Open the Jupyter notebook and select your Python kernel.
4. Place `AB_NYC_2019.csv` in the project folder.
5. Run all cells from top to bottom.

## Method
The notebook performs data auditing, missing-value handling, outlier filtering, One-Hot Encoding, an 80:20 train/test split, Linear Regression training, R²/MAE/MSE/RMSE evaluation and residual analysis.

## Reproducibility
The train/test split uses `random_state=42`.

## Important
Run the notebook with the downloaded dataset before submitting. Report only the metric values produced by your actual run. The one-page report should be updated with those values.
