# Concrete Compressive Strength Prediction

Predicting the 28-day compressive strength of concrete from mix proportions and curing age.

Strength is the number that decides whether a mix can be poured, and confirming it means
casting cylinders and crushing them 28 days later. The question here is how close you can
get to that number on day one, using the mix design alone.

## Results

| Metric | Value |
|---|---|
| R² (test set) | 0.93 |
| Mean absolute error | 3.0 MPa |
| Strength range in data | 2 – 83 MPa |
| Mixes analyzed | 1,030 |

Linear models stop at R² ≈ 0.59. Strength does not respond linearly to its inputs, so the
tree ensembles do far better: random forest and both gradient boosting variants land
between 0.91 and 0.93. Residuals stay centered on zero across the range, with no drift at
the high-strength end.

The raw data was complete but held 25 identical mixes. Those were dropped before splitting,
otherwise the same row can sit in both train and test and inflate the score.

## Feature engineering

Most of the gain comes from variables that are not in the raw file:

- water/cement ratio (Abrams)
- water/binder ratio, which accounts for slag and fly ash
- total binder content
- supplementary cementitious fraction
- coarse/fine aggregate ratio

Permutation importance puts water/binder and water/cement among the top predictors, behind
curing age. The quantities a mix designer actually adjusts are the ones the model leans on.

## Files

- `Concrete_Strength_Prediction.ipynb` — data checks, exploration, feature engineering,
  model comparison, evaluation, interpretation. GitHub renders it in the browser.
- `concrete_data.csv` — the dataset. The notebook also pulls it from a public URL.

## Running it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook Concrete_Strength_Prediction.ipynb
```

80/20 train-test split, 5-fold cross-validation, `random_state=42` throughout.

## Data

Concrete Compressive Strength, I-Cheng Yeh, UCI Machine Learning Repository
(DOI 10.24432/C5PK67), CC BY 4.0.

## Author

Eken Ngandjui Adamou Augustin
EKEYA Global Holdings LLC — engineering and data analytics
[ekeyaglobal.com](https://ekeyaglobal.com)
