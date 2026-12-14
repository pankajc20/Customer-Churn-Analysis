# Telco Customer Churn Analysis

This project is organized for analysis of the Telco Customer Churn dataset.

## Project layout

- `dataset/` - place `WA_Fn-UseC_-Telco-Customer-Churn.csv` here.
- `notebooks/customer_churn_analysis.ipynb` - notebook for inspecting and analyzing the project and dataset.
- `visualizations/` - location for exported charts.
- `reports/` - location for analysis reports.

## Dataset

The CSV is not included in this repository because its source identifies the data files as copyrighted by the original authors and does not provide a redistribution license. To obtain it, visit the [Kaggle Telco Customer Churn dataset page](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), download the dataset, and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the `dataset/` folder. Review the source's terms before using or redistributing the data.

## Run

Open `notebooks/customer_churn_analysis.ipynb` in VS Code or Jupyter and run its cells. The notebook expects the CSV at `dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv`. If the dataset is absent, it will report that clearly; it will not download, replace, or modify the dataset.
