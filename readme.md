# Bulldozer Price Prediction

This is a machine learning project to predict bulldozer sale prices using regression. It's based on the Kaggle Blue Book for Bulldozers dataset. The notebook handles data loading, exploration, preprocessing, model training (with RandomForestRegressor), and evaluation.

# Getting Started

# Prerequisites
- Python 3.11+ (or whatever version you used)
- Install dependencies: `pip install -r requirements.txt`

# Dataset
The notebook uses `TrainAndValid.csv` from the Kaggle competition: [Blue Book for Bulldozers](https://www.kaggle.com/c/bluebook-for-bulldozers/data). Download it and place it in a `data/` folder in the repo root. If you didn't include the data in the repo, grab it from Kaggle and unzip into `data/`.

# Running the Notebook
1. Clone the repo: `git clone https://github.com/yourusername/bulldozer-price-prediction.git`
2. Navigate to the folder: `cd bulldozer-price-prediction`
3. Install requirements: `pip install -r requirements.txt`
4. Open the notebook: `jupyter notebook bulldozer_price.ipynb`
5. Run the cells step by step. It imports libraries, loads the data, checks for missing values, plots feature importances, etc.

## Key Steps in the Notebook
- Load and inspect the data with pandas.
- Handle missing values and explore with info(), isna(), etc.
- Train a RandomForestRegressor.
- Evaluate with metrics (looks like RMSLE from the context).
- Plot feature importances.

If you hit issues, make sure the data path is correct and libraries are installed.

# License
See LICENSE file for details.