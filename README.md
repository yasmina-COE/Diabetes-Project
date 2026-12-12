# Diabetes-Project
# Diabetes Hospital Readmission Analysis

## Project Objectives

This project analyzes hospital readmission records for patients with diabetes. Its objectives are to explore the factors and patterns associated with readmission, prepare the data for analysis, and organize the processed data for further modeling.

## Dataset

The project uses the **Diabetes 130-US Hospitals for Years 1999–2008** dataset from the UCI Machine Learning Repository. It contains hospital encounter information, including patient demographics, admission details, diagnoses, laboratory tests, medications, and readmission status.

Dataset source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us-hospitals-for-years-1999-2008)

## Methodology

The project follows these steps:

1. Load the hospital encounter data and the ID mapping file.
2. Explore the dataset and review its columns and readmission labels.
3. Clean and prepare the data for analysis.
4. Save the processed data in separate CSV files for further analysis and modeling.

The analysis is documented in the Jupyter Notebook included in this repository.

## Key Findings

- The dataset records readmission outcomes as **less than 30 days**, **more than 30 days**, or **no readmission**.
- Patient, admission, diagnosis, medication, and laboratory information can be examined to explore patterns related to readmission.
- Cleaning and organizing the original data creates processed files that are easier to use for analysis and modeling.

## Repository Files

- `ISE291_Project_Diabetes_Readmission (3).ipynb` — Jupyter Notebook containing the project analysis.
- `diabetic_data.csv` — Original hospital encounter data.
- `IDS_mapping.csv` — Mapping information for selected dataset identifiers.
- `diabetic_data_clean.csv` — Cleaned data.
- `diabetic_data_model.csv` — Data prepared for modeling.

## Tools

- Python
- Jupyter Notebook
- CSV datasets

## Limitations

This project analyzes historical records from 1999–2008. The results describe patterns in this dataset and should not be used by themselves to make medical decisions.
