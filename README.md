# Pandas Data Exploration & Processing

**Student Name:** Rashmi Kundoor  
**Assignment:** Explore real e-commerce data across multiple CSV files, make reasoned cleaning decisions, process files, and validate results.

##  Tools & Versions

* **Operating System:** macOS
* **Version Control:** Git
* **Programming Language:** Python 3.9.6
* **Development Environment:** VS Code / iTerm2, Pandas, JupyterLab

##  Dataset source and the five CSV files used

Source: Kaggle — Olist Brazilian E-Commerce Public Dataset

olist_orders_dataset.csv

olist_customers_dataset.csv

olist_order_items_dataset.csv

olist_products_dataset.csv

olist_order_reviews_dataset.csv

## Environment Setup
```bash
## Create the virtual environment
python3 -m venv .venv

## Activate it (macOS/Linux)
source .venv/bin/activate

## Install the required packages
pip install --upgrade pip
pip install -r requirements.txt
```

## Running the Jupyter Exploration Notebook
```bash
jupyter lab
```
Navigate to `notebooks/01_data_exploration.ipynb` to view the initial data analysis and the reasoning for the transformations. The observations are documented in `docs/observations.md`.

## Running the Processing Script
```bash
python3 src/process_olist_data.py
```

## Running the Jupyter Validation Notebook
After running the script, go back to JupyterLab and open `notebooks/02_validate_processed_data.ipynb` to verify that the generated processed data meets the expectations.