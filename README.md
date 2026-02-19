# 🩺 Pima Indians Diabetes Prediction

A machine learning project that uses **Logistic Regression** to predict diabetes in Pima Indian women based on diagnostic health measurements.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

This project explores the **Pima Indians Diabetes Dataset** and builds a binary classification model to predict whether a patient has diabetes. The full analysis — from data exploration to model evaluation — is documented in a Jupyter Notebook.

## 📊 Dataset

The dataset is originally from the [National Institute of Diabetes and Digestive and Kidney Diseases](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database). It contains **768 records** with the following features:

| Feature                    | Description                                      |
| -------------------------- | ------------------------------------------------ |
| Pregnancies                | Number of times pregnant                         |
| Glucose                    | Plasma glucose concentration (2h oral glucose test) |
| BloodPressure              | Diastolic blood pressure (mm Hg)                 |
| SkinThickness              | Triceps skinfold thickness (mm)                   |
| Insulin                    | 2-Hour serum insulin (mu U/ml)                   |
| BMI                        | Body mass index (weight in kg / height in m²)    |
| DiabetesPedigreeFunction   | Diabetes pedigree function (genetic influence)   |
| Age                        | Age in years                                     |
| **Outcome**                | **Target variable — 1 = Diabetes, 0 = No Diabetes** |

## 🔄 Project Workflow

1. **Load & Explore Data** — Load the CSV and inspect summary statistics, data types, and missing/zero values.
2. **Data Visualization** — Histograms of all features and a correlation heatmap.
3. **Data Preprocessing** — Replace invalid zero values with column medians, split into train/test sets (80/20), and apply standard scaling.
4. **Model Training** — Train a Logistic Regression model on the scaled training data.
5. **Model Evaluation** — Evaluate with accuracy, ROC-AUC score, classification report, confusion matrix, and ROC curve.

## 📈 Visualizations

### Feature Distributions
<p align="center">
  <img src="images/histograms.png" alt="Feature Histograms" width="700"/>
</p>

### Correlation Heatmap
<p align="center">
  <img src="images/correlation_heatmap.png" alt="Correlation Heatmap" width="600"/>
</p>

## 🏆 Results

| Metric         | Score  |
| -------------- | ------ |
| **Accuracy**   | 76.62% |
| **ROC-AUC**    | 81.97% |

### Classification Report

| Class        | Precision | Recall | F1-Score | Support |
| ------------ | --------- | ------ | -------- | ------- |
| 0 (No Diabetes) | 0.81   | 0.83   | 0.82     | 99      |
| 1 (Diabetes)    | 0.68   | 0.65   | 0.67     | 55      |

### Confusion Matrix
<p align="center">
  <img src="images/confusion_matrix.png" alt="Confusion Matrix" width="450"/>
</p>

### ROC Curve
<p align="center">
  <img src="images/roc_curve.png" alt="ROC Curve" width="550"/>
</p>

## 🛠️ Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install dependencies with:

```bash
pip install -r requirements.txt
```

## 🚀 Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/roshanaryal1/diabetes-prediction.git
   cd diabetes-prediction
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open and run the notebook:
   ```bash
   jupyter notebook "Pima Indians Diabetes-checkpoint.ipynb"
   ```

## 📂 Project Structure

```
diabetes-prediction/
├── diabetes.csv                              # Dataset
├── Pima Indians Diabetes-checkpoint.ipynb    # Main analysis notebook
├── README.md                                 # Project documentation
├── requirements.txt                          # Python dependencies
└── images/                                   # Plots & visualizations
    ├── histograms.png
    ├── correlation_heatmap.png
    ├── confusion_matrix.png
    └── roc_curve.png
```

## 💡 Possible Improvements

- Try other algorithms: **Random Forest**, **SVM**, **XGBoost**
- Perform hyperparameter tuning with `GridSearchCV`
- Apply **k-fold cross-validation** for more robust evaluation
- Engineer new features (e.g., age groups, BMI categories)
- Handle class imbalance with **SMOTE** or class weights

## 📄 License

This project is open-source and available for educational purposes.
