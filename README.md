# Diabetes Prediction using Linear Regression

A machine learning project that applies Linear Regression to the Pima Indians 
Diabetes dataset to explore the relationship between health indicators and 
blood glucose levels.

## 📂 Files
- `assignment_3.ipynb` — Main notebook with full analysis and model
- `diabetes.csv` — Pima Indians Diabetes dataset

## 📌 What's Covered
- Loading and exploring the diabetes dataset with Pandas
- Simple Linear Regression: predicting Blood Glucose from BMI
- Multiple Linear Regression: using all features to predict Outcome
- Train/Test Split (70/30)
- Model evaluation using R² Score and RMSE
- K-Fold Cross-Validation (6 splits) for generalization assessment

## 📊 Dataset Features
| Feature | Description |
|--------|-------------|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-Hour serum insulin |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Diabetes likelihood based on family history |
| Age | Age in years |
| Outcome | 1 = Diabetic, 0 = Non-diabetic |

## 📈 Results
- **R² Score:** 0.28
- **Cross-Validation Mean Score:** 0.32 (±0.07 std)

## 🛠️ Tech Stack
- Python 3.10
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## 🚀 How to Run
1. Clone the repository
```bash
   git clone https://github.com/Amir-Baddour/diabetes-linear-regression.git
```
2. Install dependencies
```bash
   pip install pandas numpy scikit-learn matplotlib
```
3. Open the notebook
```bash
   jupyter notebook assignment_3.ipynb
```
