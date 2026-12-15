# Diabetes Prediction using Machine Learning

Predict whether a person is diabetic based on medical diagnostic measurements using a trained Machine Learning model. The project includes data preprocessing, exploratory data analysis, feature standardization, model training, and prediction.

## Run it (Windows)

Open this folder (the one containing `Diabetes_Prediction.ipynb` and `diabetes.csv`) in VS Code, open a terminal, then:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open `Diabetes_Prediction.ipynb` in VS Code or Jupyter Notebook and run the cells.

**Always run the notebook with the project's `.venv` environment selected as the Python kernel.** Make sure `diabetes.csv` is in the same folder as the notebook so the dataset can be loaded correctly.

## Workflow

1. Load the diabetes dataset using Pandas.
2. Perform data preprocessing and exploratory data analysis.
3. Visualize data distributions and relationships using Matplotlib and Seaborn.
4. Split the dataset into training and testing sets.
5. Standardize features using `StandardScaler`.
6. Train and evaluate the Machine Learning classifier.
7. Provide patient measurements to predict diabetes.

## Input Features

The model uses eight medical features:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

## Project Structure

- `Diabetes_Prediction.ipynb` - Data analysis, preprocessing, model training, evaluation, and prediction.
- `diabetes.csv` - Dataset containing patient medical measurements and diabetes outcomes.
- `requirements.txt` - Required Python dependencies.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Output

The model predicts one of two outcomes:

- **0** - The person is not diabetic.
- **1** - The person is diabetic.

## Disclaimer

This project is developed for educational and machine learning purposes. Predictions are not a substitute for professional medical diagnosis.
