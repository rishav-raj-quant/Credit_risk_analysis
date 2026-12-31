# Credit Risk Analysis

This repository contains a starter Jupyter notebook for a banking credit-risk exploratory data analysis exercise. The notebook introduces the lending-risk problem, imports the application datasets and loads them into pandas DataFrames.

## Current notebook scope

Use `Bank_Project_Clean.ipynb` for new runs. It keeps the notebook source, clears stale saved outputs from the previous computer and uses portable data paths. `Bank_Project.ipynb` is retained as the original reference copy.

The current notebook includes:
- A short business introduction to loan-default risk.
- Basic Python data-analysis imports and display settings.
- Loading of `application_data.csv` and `previous_application.csv`.

The notebook currently stops after loading the two datasets. It does not yet contain the later EDA, feature analysis or predictive modelling steps. I have kept the project description at that level rather than claiming a completed credit-scoring model.

## Data

The datasets are not included in this repository. Place the permitted source files in a local `data/` folder:

```text
data/
  application_data.csv
  previous_application.csv
```

The notebook now uses these relative paths instead of a path tied to one computer. Do not commit private or customer-identifiable banking data.

## Run

Install the packages used in the notebook, open `Bank_Project_Clean.ipynb` in Jupyter, and run the cells in order after adding the two data files.

## Next steps

Continue with missing-value analysis, target and class-balance checks, univariate and bivariate analysis, feature relationships, and documented findings. Any predictive model should be a separate step with leakage checks, a time-aware or otherwise justified validation strategy, calibration and fairness assessment.

This is a learning exercise and should not be used to make real lending decisions.
