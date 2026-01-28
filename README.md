Adult Income – Feature Encoding & Scaling
1. Project Overview
This project uses the Adult Income (Census Income) dataset to practice feature engineering, specifically encoding categorical variables and scaling numerical features to make the data model‑ready.

The prediction task is to classify whether a person’s income is <=50K or >50K per year based on demographic and work‑related attributes.

2. Dataset
Source: Adult / Census Income dataset (UCI / Kaggle).

Each row represents one individual with 14 input features and 1 target label (income).
​
​

Main columns used:

Numerical: age, fnlwgt, education-num, capital-gain, capital-loss, hours-per-week.

Categorical: workclass, education, marital-status, occupation, relationship, race, sex, native-country.

Target: income (<=50K, >50K).

3. Steps Performed
3.1 Data Loading & Cleaning
Loaded the raw CSV without headers and manually assigned column names in the correct order.

Treated "?" as missing values and removed leading spaces from categorical fields (e.g., " State-gov" → "State-gov").

3.2 Feature Identification
Identified numerical vs categorical features using Pandas dtypes and domain knowledge.

Marked education as an ordinal feature (has natural order), and other categorical columns as nominal.
​

3.3 Encoding
Applied Ordinal Encoding to education using a defined order (e.g., Preschool < HS-grad < Bachelors < Masters < Doctorate).

Applied One‑Hot Encoding to nominal categorical variables (workclass, marital-status, occupation, relationship, race, sex, native-country).

Analogy:
Ordinal encoding is like ranking students 1st, 2nd, 3rd where order matters, while one‑hot encoding is like giving each club in college its own yes/no checkbox.

3.4 Scaling
Used StandardScaler to standardize numerical features (mean 0, standard deviation 1).

Built two preprocessing pipelines:

Pipeline 1: encoding only (no scaling).

Pipeline 2: encoding + scaling.

Analogy:
Scaling is like converting all measurements to the same unit so that no feature dominates just because it uses “bigger” numbers.

3.5 Model Readiness & Comparison
Split the data into train and test sets using train_test_split.
​

Trained Logistic Regression on:

Encoded features without scaling.

Encoded + scaled features.

Compared test accuracy to observe the impact of scaling on a gradient‑based classifier.

4. Files in This Repository
Path / File	Description
data/adult.raw.csv (or adult.data)	Original Adult Income dataset (raw). 
data/adult_processed.csv	Final encoded and scaled dataset ready for modeling.
notebooks/01_feature_encoding_scaling.ipynb	Jupyter notebook with full preprocessing pipeline.
models/adult_income_pipeline.pkl	Saved scikit‑learn pipeline (encoding + scaling + model).
README.md	Project description and task documentation.
(Adjust paths/names based on how you actually structured your repo.)

5. Key Learning Outcomes
Understood the difference between Label/Ordinal Encoding and One‑Hot Encoding, and when to use each.
​

Learned why feature scaling is important for distance‑based and gradient‑based algorithms (e.g., KNN, SVM, Logistic Regression).

Practiced building a reusable preprocessing pipeline using ColumnTransformer and Pipeline in scikit‑learn.
​

Saved a processed dataset and a trained pipeline for future modeling and deployment.

