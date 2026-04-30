# Diabetes Classification (Notebook)

A concise, end-to-end notebook that explores a diabetes dataset, cleans data, and trains classification models. The notebook compares multiple models and ends with a Random Forest classifier plus a simple prediction helper.

## Contents
- [main.ipynb](main.ipynb): EDA, cleaning, model selection, training, and evaluation.
- [diabetes.csv](diabetes.csv): Dataset used by the notebook.

## Quick Start
1. Open [main.ipynb](main.ipynb) in Jupyter or VS Code.
2. Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

3. Run the cells top to bottom.

## Notes
- The notebook standardizes features before training.
- Model comparison is done with cross-validation and grid search.
- The prediction helper expects inputs in this order:
  Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DPF, Age.

