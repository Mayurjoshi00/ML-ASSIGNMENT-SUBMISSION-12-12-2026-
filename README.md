# ML Self-Study Assignment — Part D & Part E

Machine Learning self-study assignment, Part D (Python Data Stack) and Part E
(Mini Project — Exploratory Data Analysis).

- **Name:** Mayur Joshi
- **USN:** 1MS25MC052
- **Program:** MCA, MS Ramaiah Institute of Technology (VTU)

## Contents

- `ML_Self_Study_Part_D_E.ipynb` — executed Jupyter notebook with all code,
  outputs and plots for:
  - **Part D, Exercise 7:** NumPy array operations
  - **Part D, Exercise 8:** Pandas DataFrame operations on the student dataset
  - **Part E, Exercise 9:** EDA mini-project on the **Titanic** dataset
    (https://www.kaggle.com/competitions/titanic/data)
- `data/titanic.csv` — original Titanic dataset used for the EDA
- `data/titanic_cleaned.csv` — cleaned Titanic dataset produced by the notebook
  (missing `Age` filled with median, missing `Embarked` filled with mode,
  `Cabin` column dropped, duplicates removed)
- `data/student_scores.csv` — output of the Part D Pandas exercise (student
  marks with Total/Average columns, sorted by Average)

## Running it yourself

```bash
pip install numpy pandas matplotlib seaborn jupyter
jupyter nbconvert --to notebook --execute --inplace ML_Self_Study_Part_D_E.ipynb
```
