# Predicting Concrete Compressive Strength

A machine-learning case study that predicts the 28-day compressive strength of
concrete directly from its mix design and curing age — turning a 28-day lab wait
into a same-day decision for quality control, cost control, and mix optimization.

## Results

| Metric | Value |
| --- | --- |
| R² (test) | **0.93** |
| Typical error (MAE) | **± 3.0 MPa** |
| Strength range covered | 2 – 83 MPa |
| Lab mixes analyzed | 1,030 |

The best model (histogram gradient boosting) predicts strength across the full
operating range with unbiased residuals. Linear models plateau near R² ≈ 0.59 —
concrete strength is too nonlinear for them — while tree ensembles reach 0.91–0.93.

## The edge: materials knowledge as features

The features that mattered most were **domain-engineered**: the water/binder and
water/cement ratios (Abrams' law), total binder content, and the supplementary-
materials fraction — none of which exist in the raw data. Permutation importance
ranks these engineered ratios among the strongest predictors, alongside curing age.
The physics that governs concrete is the same signal the model finds most useful.

## What's in this repo

- `Concrete_Strength_Prediction.ipynb` — the full analysis: data quality checks,
  exploratory analysis, domain feature engineering, model comparison, evaluation,
  and interpretation. GitHub renders it directly in the browser.
- `concrete_data.csv` — the dataset (also loaded from a public URL inside the notebook).

## How to run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook Concrete_Strength_Prediction.ipynb
```

The notebook loads the data from a public URL, so it runs anywhere with no local
setup. Methodology: 80/20 train–test split, 5-fold cross-validation, `random_state=42`.

## Data & license

Concrete Compressive Strength dataset — I-Cheng Yeh, UCI Machine Learning Repository
(DOI 10.24432/C5PK67), licensed CC BY 4.0.

## Author

Prepared by **[EKEN NGANDJUI Adamou Augustin]** — EKEYA Global Holdings LLC, Engineering & Data Analytics.
[ekeyaglobal.com](https://ekeyaglobal.com)
