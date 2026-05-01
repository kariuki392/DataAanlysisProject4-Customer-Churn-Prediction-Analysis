# Customer Churn Prediction Analysis

End-to-end churn analysis project using the IBM Telco Customer Churn dataset.  
The notebook explores churn drivers, segments customers by risk, trains multiple classification models, and translates results into business retention actions.

## Project Structure

```text
CustomerChurnPredictionanalysisproject/
├── data/
│   └── raw/
│       └── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── notebooks/
    └── customer_churn_prediction.ipynb
```

## Dataset

- Source: IBM Telco Customer Churn dataset
- Records: 7,043 customers
- Core target: `Churn` (converted in notebook to `Churn_Binary`)
- Input features: demographic, account, service usage, contract, and billing fields

## Analysis Covered in Notebook

The notebook `notebooks/customer_churn_prediction.ipynb` includes:

1. Setup and data loading
2. Exploratory data analysis (EDA)
3. Churn-driver deep dive
4. Correlation and feature analysis
5. Customer risk segmentation (KMeans-based segment profiling)
6. Churn prediction model training and comparison
7. Model evaluation and interpretation
8. Business impact and revenue analysis
9. Retention strategy recommendations
10. Final conclusions

## Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## Quick Start

### 1) Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2) Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3) Launch Jupyter and open the notebook

```bash
jupyter notebook
```

Then open:

- `notebooks/customer_churn_prediction.ipynb`

## Running the Analysis

- Ensure the dataset is available at `data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv`.
- If needed, update the CSV read path in the notebook to match your working directory.
- Run all cells in order (`Kernel -> Restart & Run All`) for full reproducibility.

## Key Results Snapshot

- Baseline churn rate: ~26.5%
- Best-performing model in current run: **Gradient Boosting**
  - Test AUC: ~0.841
  - Cross-validated AUC: ~0.842
- Risk segmentation identifies distinct customer groups for prioritized retention intervention.

## Outputs

The notebook generates model/analysis plots and may save artifacts such as:

- `model_evaluation.png` (from evaluation section)

## Business Use Case

This project supports retention teams by:

- Identifying high-risk churn cohorts
- Estimating revenue at risk
- Simulating ROI of retention campaigns
- Guiding contract and service-bundle retention strategy

## Notes

- The repository currently centers on a single notebook workflow.
- For productionization, next steps can include:
  - exporting reusable preprocessing/model functions
  - adding a fixed `requirements.txt`
  - adding automated weekly scoring pipeline scripts
