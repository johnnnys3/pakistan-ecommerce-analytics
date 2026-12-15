# Pakistan E-Commerce Analytics Dashboard

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)

A data analytics and business intelligence project exploring Pakistan's largest e-commerce dataset. The analysis turns raw transaction records into insights about revenue performance, customer behavior, payment preferences, seasonal trends, and operational opportunities.

## Features

- Data cleaning pipeline for a 1M+ row transaction dataset (584,504 records after cleaning)
- Product category and payment method performance analysis
- Seasonal and time-based revenue trend detection
- Statistical analysis of payment/order-status relationships and price distributions
- ARIMA-based sales forecasting
- Business recommendations derived from the analysis

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Installation

```bash
git clone https://github.com/johnnnys3/pakistan-ecommerce-analytics.git
cd pakistan-ecommerce-analytics
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
jupyter notebook Ecommerce_analysis.ipynb
```

## Data

The notebook analyses the *Pakistan Largest E-Commerce Dataset* (July 2016 - August 2018: order details, product categories, payment methods, customer information, dates and prices). The raw file is not stored in this repository.

1. Download the dataset (search for the dataset name on Kaggle).
2. Create a `data/` folder in the project root and put the CSV in it.
3. If your file name differs, update `DATA_PATH` in the first code cell of the notebook.

`data/` is listed in `.gitignore`, so the dataset is never committed.

## Project Structure

```text
pakistan-ecommerce-analytics/
├── Ecommerce_analysis.ipynb   # Setup, cleaning, EDA, statistics, forecasting
├── requirements.txt
├── .gitignore
├── data/                      # (not committed) place the downloaded CSV here
└── README.md
```

## Contributing

Create a feature branch and open a pull request describing your changes. Keep notebook outputs and the README in sync with any analysis change.
