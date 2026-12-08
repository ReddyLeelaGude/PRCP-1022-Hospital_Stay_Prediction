# 🏥 Hospital Stay Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting the length of hospital stay of patients using Machine Learning techniques.

The objective is to predict the patient's expected hospital stay range at the time of admission based on patient details, hospital information, admission type, severity of illness, and previous admission history.

This prediction can help hospitals improve bed allocation, staff planning, and resource management.

## 🎯 Objectives

- Analyze hospital admission data.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Engineer meaningful features using patient and hospital history.
- Build and compare multiple Machine Learning models.
- Predict hospital stay across 11 duration categories.
- Evaluate model performance and identify the best model.

## 📂 Dataset Information

| Description | Details |
|---|---|
| Total Records | 318,438 |
| Usable Features | 15 |
| Target Variable | Stay |
| Problem Type | Multi-class Classification |
| Number of Classes | 11 |

The target variable represents hospital stay ranges from `0-10` days to `More than 100 Days`.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- Jupyter Notebook

## 🔄 Project Workflow

1. Data loading and understanding.
2. Data cleaning and missing value treatment.
3. Exploratory Data Analysis.
4. Target label correction and categorical preprocessing.
5. Feature engineering using patient history and hospital-level statistics.
6. Patient-level train, validation, and test splitting.
7. Machine Learning model development.
8. Hyperparameter tuning using early stopping.
9. Model comparison and evaluation.
10. Final model training and testing.

## 🤖 Machine Learning Models

The following models were implemented:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- LightGBM

Additional techniques:
- Feature Engineering
- Stratified Group K-Fold Cross-Validation
- Hyperparameter Tuning
- Early Stopping
- Feature Importance Analysis

## 📊 Model Evaluation

Models were evaluated using:

- Accuracy
- Macro F1-Score
- Weighted F1-Score
- ROC-AUC
- Log Loss
- Within ±1 Bin Accuracy

## 🏆 Best Model & Results

**Selected Model: Tuned LightGBM with Feature Engineering**

The tuned LightGBM model achieved the best validation accuracy among the compared models.

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 42.57% |
| Macro F1-Score | 25.48% |
| Weighted F1-Score | 39.04% |
| ROC-AUC | 81.03% |
| Log Loss | 1.5022 |
| Within ±1 Bin | 72.57% |

The model achieved 42.57% exact accuracy, while 72.57% of predictions were either correct or within one stay-duration category of the actual value.

## 💡 Key Findings

- Patient admission history provides useful predictive information.
- Hospital and department-level features help capture differences in stay patterns.
- The dataset contains 11 imbalanced stay categories, making accurate prediction challenging.
- Feature engineering and hyperparameter tuning improved the LightGBM model.
- Predictions can support hospital capacity and resource planning.

## 🏁 Conclusion

Developed a complete Machine Learning pipeline for predicting hospital stay duration, including data preprocessing, exploratory analysis, feature engineering, model development, hyperparameter tuning, and independent testing.

The tuned LightGBM model was selected as the final model, achieving 42.57% test accuracy and 72.57% Within ±1 Bin performance.

The project demonstrates how Machine Learning can support hospital planning, bed allocation, and resource management.

## ⚠️ Limitations & Future Improvements

- Incorporate clinical information such as diagnosis and treatment details.
- Improve prediction of rare hospital stay categories.
- Explore CatBoost and advanced ensemble techniques.
- Apply SHAP for model explainability.
- Monitor model performance using new hospital admission data.

## 📁 Project Structure

```text
PRCP-1022-Hospital-Stay-Prediction/
│
├── PRCP_1022_Hospital_Stay_Prediction.ipynb
└── README.md
```

## ⚙️ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ReddyLeelaGude/PRCP-1022-Hospital-Stay-Prediction.git
```

**2. Install dependencies**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn lightgbm
```

**3. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the notebook and execute the cells.

## 👩‍💻 Author

**Gude Reddy Leela**

B.Tech – Computer Science and Engineering (Data Science)

GitHub: [ReddyLeelaGude](https://github.com/ReddyLeelaGude)
