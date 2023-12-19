# Week 4: Classification Models

## Objective
This assignment reviews the basic concepts and applications of **classification models** in machine learning.  
It includes both conceptual questions and applied exercises in Python.

Topics covered:
- Logistic Regression
- Linear Discriminant Analysis (LDA)
- Quadratic Discriminant Analysis (QDA)
- K-Nearest Neighbors (KNN)
- Confusion matrices and classification metrics

---

## Repository Structure
```
classification-models-assignment/
│── README.md
│── requirements.txt
│── .gitignore
│── Week4_Classification.ipynb
└── Dataset/
├── weekly_data.csv
└── Auto.csv

```

---

## Datasets
This assignment uses **two public datasets**:

1. **Weekly dataset (weekly_data.csv)** – Weekly stock market data from *An Introduction to Statistical Learning*.  
   - Includes lag variables (`Lag1`–`Lag5`), `Volume`, and market `Direction`.  
   - Used to test classifiers (Logistic Regression, LDA, QDA, KNN).  

2. **Auto dataset (Auto.csv)** – Automobile data from *An Introduction to Statistical Learning*.  
   - Includes features like `mpg`, `cylinders`, `displacement`, `horsepower`, `weight`, `acceleration`, `year`, `origin`.  
   - Used to build a binary classification model predicting whether a car has high or low gas mileage (`mpg01`).  

---

## Setup Instructions
Use the shared virtual environment `~/venvs/ml-env` across assignments.

```bash
# Navigate to repo
cd ~/projects/classification-models-assignment

# Activate shared environment
source ~/venvs/ml-env/bin/activate

# Install dependencies
pip install -r requirements.txt
```

Required libraries include:
`numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `statsmodels`

---

## References

* James, Witten, Hastie, Tibshirani (2021). *An Introduction to Statistical Learning with Applications in Python*.
* Scikit-learn documentation: [https://scikit-learn.org/](https://scikit-learn.org/)
* Statsmodels documentation: [https://www.statsmodels.org/](https://www.statsmodels.org/)
* Seaborn documentation: [https://seaborn.pydata.org/](https://seaborn.pydata.org/)

```

---
