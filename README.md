# Credit Risk Analysis

This repository contains a notebook-based exploratory analysis of loan application data. The aim is to understand patterns associated with repayment difficulties and to practice using data analysis to support credit-risk questions.

## Data used

The notebook is set up to read two CSV files:

- `application_data.csv`
- `previous_application.csv`

The data files are not stored in this repository. The notebook currently contains local file paths from the original working environment; update those paths to point to your own copies before running it. Do not commit customer-level or otherwise sensitive banking data.

## Analysis workflow

The notebook introduces the business problem and loads the current and previous application tables for inspection. It is an exploratory analysis exercise; this repository does not currently document a deployed credit-scoring API or a production lending decision system.

## Running the notebook

1. Install the packages listed in `requirements.txt` or use the supplied `environment.yml`.
2. Obtain the permitted dataset files from their original source.
3. Update the two CSV paths in `Bank_Project.ipynb`.
4. Open the notebook in Jupyter and run the cells in order.

## Scope and limitations

The notebook is intended for learning and analysis. It should not be used to approve or reject real loan applications. Any future predictive model would need a clearly defined target, leakage checks, time-aware validation where appropriate, calibration, fairness assessment and documented model limitations.
