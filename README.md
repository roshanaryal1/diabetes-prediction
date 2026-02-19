# 🩺 Pima Indians Diabetes Prediction

A machine learning project that predicts diabetes in Pima Indian women using diagnostic health measurements. Includes a **baseline** model and an **improved** version with advanced techniques.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

This project explores the **Pima Indians Diabetes Dataset** and builds binary classification models to predict whether a patient has diabetes. Two approaches are provided:

| Notebook | Description |
|---|---|
| `Pima Indians Diabetes-checkpoint.ipynb` | **Baseline** — Simple Logistic Regression with median imputation |
| `diabetes_prediction_improved.ipynb` | **Improved** — Multi-model comparison, KNN imputation, pipelines, GridSearchCV |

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

### Baseline Notebook
1. **Load & Explore Data** — Summary statistics, data types, missing/zero values
2. **Data Visualization** — Histograms and correlation heatmap
3. **Data Preprocessing** — Median imputation, 80/20 split, standard scaling
4. **Model Training** — Single Logistic Regression model
5. **Model Evaluation** — Accuracy, ROC-AUC, confusion matrix, ROC curve

### Improved Notebook
1. **Load & Explore Data** — Deep EDA with class distribution and duplicate check
2. **Zero Value Analysis** — Quantify biologically impossible zeros
3. **Data Visualization** — Feature distributions split by Outcome + correlation bar chart
4. **KNN Imputation** — Replace zeros using 5-nearest-neighbor imputation
5. **Stratified Split** — Preserve class ratios in train/test sets
6. **Pipeline Construction** — StandardScaler → Model (prevents data leakage)
7. **Multi-Model Comparison** — Logistic Regression, Random Forest, Gradient Boosting
8. **5-Fold Stratified Cross Validation** — Robust performance estimation
9. **Hyperparameter Tuning** — GridSearchCV on the best model
10. **Final Evaluation** — Overfitting check (CV vs test gap)
11. **Confusion Matrix Analysis** — Counts + percentages with medical interpretation
12. **ROC Curve & Feature Importance** — Optimal threshold + feature ranking

## 📈 Visualizations

### Baseline — Feature Distributions
<p align="center">
  <img src="images/histograms.png" alt="Feature Histograms" width="700"/>
</p>

### Improved — Feature Distributions by Outcome
<p align="center">
  <img src="images/improved/feature_distributions.png" alt="Feature Distributions by Outcome" width="700"/>
</p>

### Baseline — Correlation Heatmap
<p align="center">
  <img src="images/correlation_heatmap.png" alt="Correlation Heatmap" width="600"/>
</p>

### Improved — Correlation Analysis (Heatmap + Bar Chart)
<p align="center">
  <img src="images/improved/correlation_analysis.png" alt="Correlation Analysis" width="800"/>
</p>

### Improved — KNN Imputation (Before vs After)
<p align="center">
  <img src="images/improved/knn_imputation.png" alt="KNN Imputation" width="700"/>
</p>

## 🏆 Results — Baseline vs Improved

### Performance Comparison

| Metric         | Baseline (Simple LR) | Improved (Tuned LR) |
| -------------- | :-------------------: | :------------------: |
| **Accuracy**   | 76.62%               | 72.08%               |
| **ROC-AUC**    | 81.97%               | 81.22%               |
| **F1 Score**   | —                    | 63.87%               |
| **Recall**     | 65%                  | **70.37%** ✅        |
| **Precision**  | 68%                  | 58.46%               |

> 💡 **Key Insight:** The improved model trades some accuracy for **higher recall** (70% vs 65%) — meaning it catches more actual diabetes cases. In medical diagnostics, **missing a diabetic patient (False Negative) is worse than a false alarm**, making the improved model clinically more useful.

### Techniques Comparison

| Technique | Baseline | Improved |
|---|:---:|:---:|
| Missing value handling | Median replacement | ✅ KNN Imputation |
| Train/test split | Random | ✅ Stratified |
| Class imbalance | Not handled | ✅ `class_weight='balanced'` |
| Cross validation | None | ✅ 5-Fold Stratified CV |
| Hyperparameter tuning | None | ✅ GridSearchCV |
| Data leakage prevention | Manual scaling | ✅ Pipeline |
| Models compared | 1 | ✅ 3 (LR, RF, GB) |

### Classification Report (Improved Model)

| Class        | Precision | Recall | F1-Score | Support |
| ------------ | --------- | ------ | -------- | ------- |
| No Diabetes  | 0.82      | 0.73   | 0.77     | 100     |
| Diabetes     | 0.58      | 0.70   | 0.64     | 54      |

### Confusion Matrix
<p align="center">
  <img src="images/confusion_matrix.png" alt="Baseline Confusion Matrix" width="400"/>
  <img src="images/improved/confusion_matrix.png" alt="Improved Confusion Matrix" width="700"/>
</p>

### ROC Curve & Feature Importance (Improved)
<p align="center">
  <img src="images/improved/roc_curve_feature_importance.png" alt="ROC Curve and Feature Importance" width="800"/>
</p>

### Most Important Feature: 🏆 **Glucose**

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
3. Run the **baseline** notebook:
   ```bash
   jupyter notebook "Pima Indians Diabetes-checkpoint.ipynb"
   ```
4. Run the **improved** notebook:
   ```bash
   jupyter notebook "diabetes_prediction_improved.ipynb"
   ```

## 📂 Project Structure

```
diabetes-prediction/
├── diabetes.csv                              # Dataset (768 records)
├── Pima Indians Diabetes-checkpoint.ipynb    # Baseline notebook
├── diabetes_prediction_improved.ipynb        # Improved notebook
├── README.md                                 # Project documentation
├── requirements.txt                          # Python dependencies
└── images/                                   # Plots & visualizations
    ├── histograms.png                        #   Baseline plots
    ├── correlation_heatmap.png
    ├── confusion_matrix.png
    ├── roc_curve.png
    └── improved/                             #   Improved plots
        ├── feature_distributions.png
        ├── correlation_analysis.png
        ├── knn_imputation.png
        ├── confusion_matrix.png
        └── roc_curve_feature_importance.png
```

## 💡 Future Improvements

- Try **XGBoost** or **LightGBM** for potentially higher performance
- Apply **SMOTE** for synthetic oversampling of the minority class
- Engineer new features (e.g., age groups, BMI categories, glucose-insulin interaction)
- Deploy the model as a **Flask/Streamlit** web app
- Add **SHAP** values for model explainability

## 📄 License

This project is open-source and available for educational purposes.
