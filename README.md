# Customer Churn Prediction with Logistic Regression

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange) ![ML](https://img.shields.io/badge/Model-Logistic%20Regression-success)

A supervised-learning notebook using the **Telco Customer Churn** dataset to explore binary classification of customer churn from attributes such as tenure, contract type and monthly charges. Logistic Regression serves as the baseline model.

## Problem statement
Customer churn can affect recurring revenue and retention planning. This project demonstrates a data-science workflow for preparing customer records, training a classifier and evaluating predictions. It is an educational experiment, not a production customer-risk decision system.

## Files
- `Customer Churn Prediction.ipynb` — data exploration, preprocessing and model workflow.
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` — dataset.

## ML workflow

```mermaid
flowchart TD
 A[Telco CSV] --> B[Load and inspect]
 B --> C[Clean and preprocess]
 C --> D[Encode categorical features]
 D --> E[Train/test split]
 E --> F[Logistic Regression]
 F --> G[Predict churn]
 G --> H[Evaluate classification]
```

## Technology
Python, Jupyter, Pandas, NumPy and scikit-learn; plotting libraries may be used in notebook cells.

## Setup and execution
**Prerequisites:** Python 3 and Jupyter.

```bash
git clone https://github.com/M-Abdullah-Shahzad/logistic-churn-model.git
cd logistic-churn-model
python -m venv .venv
```

Activate:

```powershell
# Windows
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install common notebook dependencies and launch:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Open **Customer Churn Prediction.ipynb** and execute cells sequentially. Keep the CSV in the project root or update the notebook's data path.

## Validation and test cases
No separate automated test suite is documented. Suggested notebook checks:

| Test case | Expected result |
|---|---|
| Read dataset | CSV and expected columns load |
| Target inspection | Churn labels and class distribution are visible |
| Preprocessing | Numeric and categorical features transform successfully |
| Split | Feature and target dimensions align |
| Model fit | Logistic Regression trains without error |
| Prediction | Predicted labels align with test rows |
| Evaluation | Confusion matrix, precision, recall and F1 are available |

Inspect precision, recall and F1 in addition to accuracy, particularly if classes are imbalanced. These are manual validation scenarios, not test results.

## Reproducibility and limitations
Run cells in order, preserve the source CSV, record package versions and random seeds, and avoid fitting preprocessing on test data. A predicted churn label is not proof that a customer will leave. Add cross-validation, calibration and cost-sensitive evaluation before operational use.

## License
No license is declared.
