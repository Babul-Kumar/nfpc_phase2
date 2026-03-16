# AML Mule Detection Pipeline

This repository contains a complete machine learning pipeline for detecting mule bank accounts and identifying suspicious transaction windows.
The solution is implemented as a **single Jupyter notebook (`aml_hackathon_pipeline.ipynb`)** that performs feature engineering, model training, validation, and inference in one run.

The pipeline builds behavioral features from transaction history, trains an ensemble of gradient boosting models, and produces the final hackathon submission file.

---

# Solution Overview

The goal of this project is to detect **mule accounts involved in suspicious financial activity** and identify the **time window in which suspicious transactions occur**.

Key components of the solution include:

* Large-scale feature engineering using transaction history
* Leakage-safe training setup using anchor dates
* Behavioral transaction pattern detection
* Ensemble modeling using gradient boosting algorithms
* Cross-validation based model blending
* Automated suspicious window detection

The final model produces predictions for:

* `is_mule` – probability that the account is a mule account
* `suspicious_start` – beginning of suspicious activity window
* `suspicious_end` – end of suspicious activity window

---

# Dataset Note

The dataset is **NOT included in this submission** as per hackathon rules.

The pipeline expects the competition dataset to be placed in the following directory structure:

```
rbih-nfpc-phase-2/versions/2/
```

Expected files:

```
accounts.parquet
accounts-additional.parquet
branch.parquet
customer_account_linkage.parquet
customers.parquet
demographics.parquet
product_details.parquet
train_labels.parquet
test_accounts.parquet
```

Transaction folders:

```
transactions/
   batch-*/*.parquet

transactions_additional/
   batch-*/*.parquet
```

All feature engineering and model training are performed dynamically using these files.

---

# Environment Setup

Python version required:

```
Python 3.10+
```

Install dependencies using:

```
pip install -r requirements.txt
```

Main libraries used:

* pandas
* numpy
* duckdb
* scikit-learn
* catboost
* lightgbm (optional)
* xgboost (optional)

---

# Running the Pipeline

1. Place the dataset in the required folder structure.

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Open the notebook:

```
aml_hackathon_pipeline.ipynb
```

4. Run all cells sequentially.

The notebook will automatically:

* Load and preprocess data
* Generate feature caches
* Train machine learning models
* Perform cross-validation
* Generate predictions
* Detect suspicious transaction windows
* Produce the final submission file

---

# Feature Engineering Highlights

The pipeline extracts a wide range of behavioral and structural features from transaction data.

### Transaction Activity Features

* total transaction volume
* number of active transaction days
* transaction frequency and velocity

### Counterparty Behavior

* unique counterparties
* counterparty diversity
* repeated counterparty interactions

### Structuring Indicators

* near-50k or near-100k transaction amounts
* rounded transaction values
* repeated structured deposits

### Temporal Behaviour

* transaction patterns by time of day
* inactivity gaps
* recent vs historical activity velocity

### Early-Life Account Signals

* spikes shortly after account opening
* abnormal early transaction patterns

### Graph Exposure Features

* shared counterparties
* shared IP or geographic activity
* network connectivity signals

---

# Modeling Pipeline

The solution uses an ensemble of gradient boosting models.

### CatBoost Models

Two CatBoost models are trained:

* **Robust model** trained on all labels
* **Clean model** trained on high-confidence positive samples

### Additional Models (Optional)

If installed, the pipeline also trains:

* LightGBM
* XGBoost

### Ensemble Strategy

* Cross-validation used for model evaluation
* Predictions blended using optimized weights
* Optional stacking model used when it improves validation performance

---

# Suspicious Window Detection

For accounts predicted as mule accounts:

1. A **365-day daily transaction series** is constructed.
2. Statistical signals are computed:

   * transaction amount z-scores
   * transaction count spikes
   * counterparty count spikes
3. Rolling windows detect clusters of abnormal activity.
4. The suspicious window is expanded slightly to capture the full activity period.

Accounts below the risk threshold receive empty suspicious window fields.

---

# Outputs

Running the notebook generates the following outputs.

### Final Submission File

```
submission_hackathon.csv
```

Columns:

```
account_id
is_mule
suspicious_start
suspicious_end
```

### Model Artifacts

Saved inside:

```
artifacts/
```

These may include:

```
cv_fold_metrics.csv
feature_importance.csv
blend_weights.csv
oof_predictions.csv
selector_feature_importance.csv
stack_feature_importance.csv
```

---

# Reproducibility

To reproduce results:

1. Place the dataset in the expected folder structure.
2. Install dependencies.
3. Run all cells in `aml_hackathon_pipeline.ipynb`.

The notebook will automatically perform feature engineering, model training, and prediction generation.

---

# Project Structure

```
aml_hackathon_pipeline.ipynb   # main pipeline notebook
requirements.txt
README.md

artifacts/                     # generated model artifacts and metrics
submission_hackathon.csv      # generated prediction file
```

---

# Author

Babul Kumar
B.Tech Computer Science Engineering (2nd Year)
