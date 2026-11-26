# Medical Insurance Cost Prediction

End-to-end machine learning workflow in [`notebook/insurance.ipynb`](notebook/insurance.ipynb) to predict individual medical insurance charges (`charges`) using demographic and health-related attributes from the **Medical Cost Personal Datasets**.

## Dataset Source

- **Dataset:** [Medical Cost Personal Datasets (Kaggle)](https://www.kaggle.com/datasets/mirichoi0218/insurance) by Miri Choi
- **File:** `insurance.csv` (~55.6 KB, **1,338 rows**, **7 columns**)
- **Target Variable:** `charges` — individual medical costs billed by health insurance

### Features & Schema

| Column | Type | Description |
| :--- | :--- | :--- |
| `age` | Numeric (`int`) | Age of the primary beneficiary |
| `sex` | Categorical (`female`, `male`) | Insurance contractor gender |
| `bmi` | Numeric (`float`) | Body Mass Index (`kg / m²`), ideal range typically `18.5`–`24.9` |
| `children` | Numeric (`int`) | Number of children / dependents covered by health insurance |
| `smoker` | Categorical (`yes`, `no`) | Whether the beneficiary smokes |
| `region` | Categorical | Beneficiary's US residential area (`northeast`, `southeast`, `southwest`, `northwest`) |
| `charges` | Numeric (`float`) | **Target:** Individual medical insurance cost billed |

## Repository Structure

```text
insurance_prediction_model/
├── notebook/
│   └── insurance.ipynb    # EDA, preprocessing, model training, and evaluation
└── README.md
