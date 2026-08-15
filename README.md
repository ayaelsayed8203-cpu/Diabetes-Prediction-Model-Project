# Diabetes-Prediction-Model-Project


## Project Objective

The objective of this project is to build a machine learning classification model that predicts whether a patient has diabetes based on diagnostic medical measurements. The project follows the complete machine learning workflow, including data exploration, preprocessing, model training, evaluation, and prediction.

---

## Dataset

The project uses the **diabetes.csv** dataset, which contains medical information about patients.

### Features
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

### Target
- Outcome
  - 0 = Non-Diabetic
  - 1 = Diabetic

---

## Project Steps

### 1. Exploratory Data Analysis (EDA)
- Loaded the dataset.
- Displayed the first rows of the data.
- Checked dataset information.
- Generated statistical summaries.
- Checked for missing values.
- Visualized the target distribution.
- Explored feature distributions using histograms.
- Examined correlations between features.

### 2. Data Preprocessing
- Split the data into features and target.
- Divided the dataset into training and testing sets.
- Applied StandardScaler to normalize the feature values.

### 3. Model Building
Two machine learning models were implemented:

- Logistic Regression
- Random Forest Classifier

Both models were trained using the training dataset.

### 4. Model Evaluation
The models were evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report

The performance of both models was compared.

### 5. Prediction System
A prediction system was created to classify a new patient as:
- Diabetic
- Non-Diabetic

based on the patient's medical information.

---

## Models Used

1. Logistic Regression
2. Random Forest Classifier

---

## Results

| Model | Accuracy |
|--------|----------|
| Logistic Regression | **75.32%** |
| Random Forest | **73.38%** |

Logistic Regression achieved the highest accuracy and performed better than Random Forest on this dataset.

---

## Conclusion

This project successfully developed a diabetes prediction system using machine learning techniques.

After comparing the implemented models, Logistic Regression produced the best performance with an accuracy of approximately **75.32%**.

The final model can predict whether a patient is diabetic or non-diabetic based on medical measurements, demonstrating how machine learning can support healthcare decision-making.

---

## Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Author

Aya Elsayed 
