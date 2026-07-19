# Titanic Survival — Data Science Project (BCS 428)

**Course:** BCS 428 – Introduction to Data Science with Python
**Institution:** Accra Technical University, Department of Computer Science
**Lecturer:** Dr. Joseph Dadzie
**Academic Year:** 2025/2026 Second Semester
**Name:** Stacy Ama Appiah

## Overview
This repository contains a complete exploratory data analysis, statistical
analysis, and machine learning workflow applied to the Kaggle Titanic
dataset, predicting passenger survival.

## Repository Structure
```
├── data/
│   └── titanic.csv              # Raw Titanic training dataset
├── notebook/
│   └── Titanic_Project.ipynb    # Full analysis notebook (Tasks 1–6)
├── figures/
│   └── fig1..fig7.png           # Exported charts used in the report
├── report/
│   └── Titanic_Project_Report.docx / .pdf   # Full written report
└── README.md
```

## How to Run
1. Install dependencies:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. Open `notebook/Titanic_Project.ipynb` in Jupyter and run all cells.

## Summary of Results
- **Dataset:** 891 passengers, 12 columns (Kaggle Titanic `train.csv`).
- **Cleaning:** Age imputed by Pclass/Sex median; Cabin converted to a
  `HasCabin` binary indicator; Embarked imputed with mode; no duplicate
  rows found.
- **Key statistical findings:** Sex is the strongest survival factor
  (74.2% female vs 18.9% male survival); survival falls from 63.0% (1st
  class) to 24.2% (3rd class); `Pclass` has the strongest negative
  correlation with survival (r = -0.34) and `HasCabin` the strongest
  positive (r = 0.32).
- **Model:** Logistic Regression classifier — **81.01% test accuracy**,
  outperforming the 61.6% majority-class baseline.

## Author
- Name: *[STACY AMA APPIAH]*
- Index Number: *[01251736B]*

## License / Data Source
Dataset sourced from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data),
used here for educational purposes only.
