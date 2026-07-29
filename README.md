# Oncology Length of Stay Prediction

## Project Overview

This project uses the 2024 New York Statewide Planning and Research Cooperative System (SPARCS) Hospital Inpatient Discharges dataset to predict length of stay for malignant oncology and treatment-related hospitalizations. The goal is to develop data-driven insights that could help a hospital operations audience better understand oncology inpatient stay patterns, resource needs, and planning limitations.

The analysis follows a structured machine learning process that includes data understanding, data preparation, exploratory data analysis, cohort refinement, preprocessing, model development, model evaluation, feature importance analysis, and business recommendations.

## Business Problem

Oncology hospitalizations can require complex care coordination, bed planning, staffing, and discharge management. Hospitals need to understand which types of oncology-related inpatient stays are associated with longer length of stay and whether historical administrative data can support operational planning.

This project focuses on answering the following business questions:

- Can inpatient length of stay be predicted for malignant oncology and treatment-related hospitalizations?
- Which administrative and diagnosis-related variables are most useful for predicting length of stay?
- How well do different regression models perform compared with a simple median-prediction baseline?
- Does the final model perform differently for short, medium, and prolonged hospital stays?
- What recommendations can help hospital stakeholders use the results responsibly for operational planning?

## Dataset

This project uses the 2024 SPARCS Hospital Inpatient Discharges, De-Identified dataset from the New York State Department of Health.

Dataset source: New York State Department of Health, NY Open Data

Dataset link: https://health.data.ny.gov/Health/Hospital-Inpatient-Discharges-SPARCS-De-Identified/sf4k-39ay

Note: The full raw CSV file is approximately 976 MB and is not included directly in this repository. The dataset can be downloaded from the NY Open Data link above, or the notebook API-loading code can be used to retrieve and filter the data.

This project uses neoplasm-related Clinical Classifications Software Refined (CCSR) diagnosis categories to identify oncology-related records. Benign neoplasm records are then removed to create the final malignant oncology and treatment-related cohort.

## Data Access Instructions

To reproduce this project:

1. Open the SPARCS dataset link listed above.
2. Download the 2024 SPARCS Hospital Inpatient Discharges dataset as a CSV, or use the API-loading code included in the notebook.
3. If using a downloaded CSV, place the file in a local `data/` folder.
4. Do not commit the raw CSV file to GitHub because it is too large.
5. Run the notebook cells in order to recreate the cohort filtering, preprocessing, modeling, and final evaluation.

## Tools and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- GitHub

## Project Files

- `Oncology_LOS.ipynb` - Main Jupyter Notebook containing the full analysis and machine learning workflow
- `README.md` - Project overview and documentation
- `.gitignore` - File used to prevent large raw data files and temporary files from being committed
- `models/tuned_random_forest_los_pipeline.pkl` - Saved final scikit-learn pipeline containing preprocessing and the tuned Random Forest model

## Analysis Summary

The analysis found several important patterns in the oncology length-of-stay data:

- The final malignant oncology and treatment-related cohort contains 86,048 inpatient discharge records.
- The target variable, length of stay, is strongly right-skewed.
- The median length of stay is 5 days, while the mean length of stay is 8.13 days.
- Prolonged stays are less common but operationally important. In the final cohort, 3,208 records had stays greater than 30 days.
- Length of stay varies across diagnosis categories, admission types, payer groups, age groups, emergency department status, and hospital geography.
- Grouped diagnosis code, hospital county, admission type, and age group were among the most important predictors in the final Random Forest model.

The project compared a median-prediction baseline, Multiple Linear Regression, Decision Tree Regression, Random Forest Regression, and a tuned Random Forest Regression model.

The tuned Random Forest model was selected as the final model because it had the strongest overall test-set performance based on Mean Absolute Error.

Final test-set results:

- Median baseline MAE: 5.764 days
- Tuned Random Forest MAE: 5.630 days
- MAE improvement: 0.134 days
- MAE improvement percentage: 2.32%
- Tuned Random Forest R-squared: 0.147

Although the tuned Random Forest improved average prediction error, the improvement was modest. The model did not improve the percentage of predictions within plus or minus two days, and it strongly underpredicted prolonged stays of 31 days or more.

## Key Recommendations

### Use the model as a retrospective operational planning tool

The model can help summarize broad length-of-stay patterns across oncology diagnosis groups, admission types, hospital counties, payer groups, and age groups. It should be used to support operational insight rather than exact individual discharge prediction.

### Avoid using the model for individual clinical decisions

The dataset is administrative discharge data and does not contain complete clinical context. The model should not be used for treatment decisions, clinical risk scoring, or patient-level discharge planning.

### Monitor prolonged-stay cases separately

The model performed poorly for hospital stays of 31 days or more. These cases are operationally important and may require a separate prolonged-stay risk model or additional clinical variables.

### Add more clinical detail in future work

Future modeling could be improved by adding procedure-level information, lab results, treatment details, acuity indicators, complications, or other clinical variables that better explain long and complex hospital stays.

## How to Use This Repository

1. Open `Oncology_LOS.ipynb` in Jupyter Notebook or VS Code.
2. Download the SPARCS dataset from the NY Open Data link if the raw data file is not available locally.
3. Place the raw CSV file in a local `data/` folder.
4. Run the notebook cells in order.
5. Review the exploratory analysis, preprocessing steps, model results, error analysis, feature importance, and recommendations.
6. Use the saved model pipeline in the `models/` folder if model reuse is needed.

## Reproducibility

The final tuned Random Forest pipeline was saved using `joblib`:

`models/tuned_random_forest_los_pipeline.pkl`

The saved pipeline includes both preprocessing and the trained model. This allows the final workflow to be reused without rebuilding the preprocessing and model steps manually.

The raw SPARCS CSV file is intentionally excluded from the repository because of file size.

## Limitations

- The dataset is observational and administrative, so the model can identify patterns but cannot prove causation.
- SPARCS does not include complete clinical context such as lab results, detailed treatment information, tumor-specific variables, complications, or provider notes.
- Some variables are based on discharge-level administrative coding, so the project is best interpreted as retrospective analysis.
- The final model showed only modest improvement over the median baseline.
- The model underpredicted prolonged hospital stays, especially stays of 31 days or more.
- The results should not be used for clinical decision-making or exact discharge-date prediction.
- Findings are based on New York inpatient discharge data and may not generalize to other states or healthcare systems.

## Author

Prepared by Anna Lunova
