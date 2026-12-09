# Case Study 5: Bias Audit of a Hiring Algorithm Using IBM AIF360 and SHAP

## Project Overview
This project provides an end-to-end framework to audit, visualize, and mitigate demographic biases in predictive pipelines.

**Note on Dataset**: The project utilizes the UCI Adult Census Income dataset (specifically adult.data containing 32,561 original records, with 30,162 remaining after missing-value removal) to predict whether an individual's income exceeds $50K. In this case study, we frame the predictor as an **employment/income-screening proxy** (suitability screening tool) to simulate how algorithmic bias manifests in automated hiring software, rather than representing actual hiring outcomes.

## Mitigation and Auditing
* **Audits**: Conducts detailed sex and multi-group race selection audits.
* **Pre-processing**: Pre-processing via Reweighing instance-level adjustments.
* **Post-processing**: Calibration through Equalized Odds Post-processing optimization algorithms.

## Setup & Running
Install dependencies:
`pip install -r requirements.txt`
Then, open and run all cells in the Jupyter/Colab notebook.
