# Household Energy Consumption Forecasting

This project uses an LSTM neural network to forecast the next 24 hours of household electricity consumption from the previous 7 days of hourly measurements.

The project was completed for EECE 6544: Introduction to Machine Learning and Pattern Recognition.

## Dataset

The project uses the UCI Individual Household Electric Power Consumption dataset:

https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

Download and extract the dataset, then place this file in the project folder:

```text
household_power_consumption.txt
```

The dataset is not included in this repository because it is too large.

## Project Requirements

The notebook includes:

- Missing-value analysis and gap handling
- Hourly aggregation of minute-level sensor data
- Chronological training, validation, and test splits
- MinMax scaling fitted only on training data
- A 168-hour input window and 24-hour forecast horizon
- Weekly persistence baseline
- LSTM model training and evaluation
- MAPE, MAE, and RMSE calculations
- Single-forecast inference latency testing
- Residual-based anomaly alerts

## Repository Contents

```text
Assignment06_household_lstm.ipynb
README.md
requirements.txt
.gitignore
```

## Setup

Create and activate a virtual environment.

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter lab
```

Open `Assignment06_household_lstm.ipynb` and run the cells in order.

## Data Splitting

The data is divided chronologically:

- Training: all data before the validation period
- Validation: the three months before the test period
- Test: the final six months of the dataset

No random time-series split is used.

## Forecasting Task

The model input contains the previous 168 hourly observations, which represents 7 days.

The model output contains 24 values, which represents the next 24 hours of global active power consumption.

## Notes

The exact model accuracy and inference time depend on the computer and TensorFlow version used. Results should be recorded from the final notebook run rather than copied from another system.

The anomaly system uses validation residuals to select a threshold. Since the dataset does not contain confirmed anomaly labels, the reported alert rate is an estimate rather than a verified false-positive rate.
