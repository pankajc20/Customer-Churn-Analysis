# Telco Customer Churn Analysis

## Project Overview

This project explores customer churn in the telecom industry using the IBM Telco Customer Churn sample dataset. The notebook examines customer and service attributes in relation to churn, helping organize the data for exploration and communicate patterns through charts. It is an exploratory analysis project; it does not train or evaluate a predictive model.

## Project Objectives

- Load and inspect the Telco Customer Churn data.
- Review data quality, including missing values, duplicate rows, and data types.
- Explore churn alongside selected customer, contract, service, and billing attributes.
- Create additional analysis features from existing columns.
- Visualize the data and calculate summary tables for further investigation.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The project uses the IBM Telco Customer Churn sample dataset. The CSV is not included because the Kaggle source identifies the data files as copyrighted by the original authors and does not provide clear redistribution permission.

Download the dataset from the [Kaggle Telco Customer Churn dataset page](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), review its terms, and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the `dataset/` directory before running the analysis.

## Project Structure

```text
Customer-Churn-Analysis/
├── dataset/                              # Place the downloaded CSV here
├── notebooks/
│   └── customer_churn_analysis.ipynb
├── visualizations/
│   ├── 01_churn_count.png
│   ├── 02_churn_percentage.png
│   ├── 03_gender_churn.png
│   ├── 04_contract_churn.png
│   ├── 05_tenure_distribution.png
│   ├── 06_monthly_charges.png
│   ├── 07_tenure_boxplot.png
│   ├── 08_charges_boxplot.png
│   ├── 09_payment_method.png
│   ├── 10_internet_service.png
│   └── 11_correlation_heatmap.png
├── .gitignore
├── README.md
└── requirements.txt
```

The 11 generated charts are stored in the root-level `visualizations/` directory. The empty `reports/` directory is not tracked by Git, so it is not shown in this repository tree.

## Analysis Steps

1. **Data loading** - Read the CSV into a Pandas DataFrame.
2. **Data cleaning and inspection** - Review columns, types, missing values, and duplicate rows.
3. **Exploratory data analysis** - Examine churn across selected customer, contract, payment, and service attributes.
4. **Feature engineering** - Create tenure, contract, and monthly charge categories, plus a total-services feature.
5. **Visualization** - Generate charts to explore churn counts, customer attributes, charges, tenure, services, and numeric correlations.
6. **Insights** - Calculate summary churn measures and grouped or cross-tabulated summaries for interpretation.

## Visualizations

The project contains 11 generated charts in `visualizations/`: churn count, churn percentage, gender comparison, contract comparison, tenure distribution, monthly charges distribution, tenure boxplot, charges boxplot, payment method comparison, internet service comparison, and a correlation heatmap.

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset as described above and place the CSV in `dataset/`.
3. From the project root, install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open `notebooks/customer_churn_analysis.ipynb` in VS Code or Jupyter, select a Python environment with the listed dependencies, and run the notebook cells.

The notebook expects the CSV at `dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv` when run from the `notebooks/` directory. It does not automatically download the dataset.

## Key Learnings

- Use Pandas and NumPy to inspect tabular data and derive analysis features.
- Use grouped summaries and cross-tabulations to compare churn across categories.
- Use Matplotlib and Seaborn to communicate exploratory comparisons.
- Treat patterns in exploratory data as associations to investigate, not proof of cause.

## Conclusion

This project provides a reproducible starting point for exploring telecom customer churn through data inspection, feature engineering, summary analysis, and visualization. The notebook's summaries can support further investigation, but this repository does not claim predictive performance or specific business outcomes.
