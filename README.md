# Student Academic Outcome Classification

## Project Overview

This project was developed as part of the **Machine Learning for AI** module at **CCT College Dublin**.

The objective of this assessment was to build a machine learning classification solution using the dataset `student_dataV3.csv`.

The project focuses on predicting the `Target` variable, which represents student academic outcomes. This is a **multi-class classification problem** with the following outcome categories:

- Dropout
- Enrolled
- Graduate

The full analysis and modelling process was completed in a Jupyter Notebook using Python.

---

## Assessment Context

The assignment required the following tasks:

- Perform initial Exploratory Data Analysis using Python
- Discuss the relevance of EDA findings to classification algorithms
- Prepare and clean the dataset
- Explain the rationale behind the data preparation steps
- Implement at least two classification algorithms
- Test and improve the models
- Select a final classification algorithm
- Make predictions using test data
- Compare training and testing accuracy
- Discuss the final model performance

---

## Dataset

The project uses the following files:

- `student_dataV3.csv`
- `student_data_dictionary.xlsx`

The CSV file contains the main student dataset, while the Excel file provides supporting descriptions for the variables.

The dataset contains **4,424 rows** and **37 columns**. One column is the target variable, and the remaining columns are predictor variables.

The predictor variables include a mix of:

- demographic information
- academic information
- economic indicators
- coded categorical variables
- numerical features

---

## Exploratory Data Analysis

The notebook includes an initial exploratory analysis of the dataset.

The EDA process included:

- checking dataset dimensions
- reviewing column names and data types
- previewing the dataset and data dictionary
- inspecting the target variable
- standardising target labels
- analysing target class distribution
- checking missing values
- checking invalid placeholder values
- checking duplicate records
- reviewing numerical feature distributions
- analysing relationships between numerical features and the target
- reviewing categorical feature distributions
- analysing categorical features by target class
- checking correlations between numerical variables

The EDA stage helped identify important patterns in the dataset and supported the later modelling decisions.

---

## Data Preparation

The data preparation stage prepared the dataset for machine learning models.

The main preparation steps included:

- handling missing values
- checking invalid placeholders
- correcting data types
- preparing the target variable
- separating predictors and target
- encoding categorical variables
- creating training and testing sets
- preparing scaled and unscaled versions of the data depending on model requirements

A stratified train/test split was used to preserve the class distribution between training and testing data.

---

## Classification Models

Several classification models were tested and compared.

The baseline models included:

- Logistic Regression
- K-Nearest Neighbours
- Decision Tree
- Random Forest
- Support Vector Machine

The models were evaluated using stratified cross-validation.

Scale-sensitive models such as Logistic Regression, K-Nearest Neighbours and Support Vector Machine were placed inside pipelines with `StandardScaler`.

Tree-based models such as Decision Tree and Random Forest were tested using the unscaled dataset.

---

## Baseline Model Results

The baseline comparison showed the following mean cross-validation accuracy results:

| Model | Mean CV Accuracy |
|---|---:|
| Random Forest | 0.7718 |
| Logistic Regression | 0.7622 |
| Support Vector Machine | 0.7392 |
| Decision Tree | 0.6794 |
| K-Nearest Neighbours | 0.6074 |

Random Forest achieved the strongest baseline performance, followed closely by Logistic Regression.

---

## Model Tuning

The strongest models were tuned and compared.

The tuned candidate models included:

- Logistic Regression
- Random Forest
- Support Vector Machine

The best tuned results were:

| Model | Best Mean CV Accuracy | Best Parameters |
|---|---:|---|
| Random Forest | 0.7755 | `n_estimators=200`, `max_depth=20` |
| Support Vector Machine | 0.7724 | `kernel=linear`, `C=10.0`, `gamma=scale` |
| Logistic Regression | 0.7633 | `C=1.0`, `solver=liblinear` |

Additional tests with `class_weight="balanced"` were also performed, but they did not improve overall cross-validation accuracy.

---

## Final Model Selection

The final selected model was:

```python
RandomForestClassifier(
    n_estimators=200,
    max_depth=20,
    random_state=42
)
```

Random Forest was selected because it achieved the highest cross-validation accuracy and provided good robustness for this classification problem.

It also provided better interpretability than some alternatives because feature importance could be inspected.

---

## Final Test Results

The final Random Forest model was trained on the training set and evaluated on the test set.

Final accuracy results:

| Dataset | Accuracy |
|---|---:|
| Training Set | 0.9864 |
| Testing Set | 0.7667 |

The accuracy difference between training and testing was:

```text
0.2197
```

This showed that the model fitted the training data very strongly, while still achieving a reasonable test accuracy for the student outcome classification task.

---

## Classification Report

The final test classification report showed stronger performance for the `Graduate` and `Dropout` classes than for the `Enrolled` class.

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Dropout | 0.7910 | 0.7465 | 0.7681 |
| Enrolled | 0.5897 | 0.2911 | 0.3898 |
| Graduate | 0.7803 | 0.9501 | 0.8569 |

Overall test accuracy:

```text
0.7667
```

The `Enrolled` class was harder to predict, which may be due to class overlap or less clearly separated patterns in the dataset.

---

## Technologies Used

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- K-Nearest Neighbours
- Decision Tree
- Random Forest
- Support Vector Machine
- Stratified K-Fold Cross-Validation
- Confusion Matrix
- Classification Report

---

## Project Structure

```text
.
├── ThiagoGoncalves_ML_CA1.ipynb
├── student_dataV3.csv
├── student_data_dictionary.xlsx
├── CA Cover Sheet & GitHub Link.docx
├── ML_CA1_ V7.docx
└── README.md
```

---

## Key Learning Outcomes

This project demonstrates understanding of:

- Exploratory data analysis for classification problems
- Identifying target class distribution
- Handling mixed data types
- Preparing data for machine learning
- Encoding categorical variables
- Using train/test split
- Applying stratified cross-validation
- Comparing multiple classification algorithms
- Tuning model parameters
- Evaluating classification performance
- Interpreting confusion matrices and classification reports
- Selecting a final model based on performance and suitability

---

## Academic Context

This project was completed as part of the **Machine Learning for AI** module at **CCT College Dublin**.

The work demonstrates the full machine learning workflow for a supervised classification problem, from initial data exploration to final model evaluation.

---

## Author

This project was developed by **Thiago Goncalves da Costa** as part of the **Bachelor of Science in Computing and Information Technology** at **CCT College Dublin**.

During my studies, I used the institutional GitHub account associated with my student email:

**2022161@student.cct.ie**

Since institutional accounts and student emails may be deactivated after graduation, this repository was migrated to my personal GitHub account:

**https://github.com/ThiagoGoncos**

This ensures long-term preservation of the project, commit history, and academic work completed during the degree program.