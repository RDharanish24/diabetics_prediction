# 🩺 Diabetes Prediction Using Machine Learning (SVM)

This project builds a **machine learning model** to predict whether a person has diabetes based on diagnostic measurements. It uses the **Support Vector Machine (SVM)** algorithm, along with **data preprocessing** and **standardization** for better performance.

---

## 📥 Dataset

The dataset used in this project is the **Pima Indians Diabetes Database**.

📎 **Download dataset:**  
https://www.dropbox.com/scl/fi/0uiujtei423te1q4kvrny/diabetes.csv?rlkey=20xvytca6xbio4vsowi2hdj8e&st=dotf85w4&dl=0

---

## 🧠 Machine Learning Details

- **Algorithm:** Support Vector Machine (SVM) with linear kernel  
- **Preprocessing:** StandardScaler for feature scaling  
- **Evaluation:** Accuracy score on training & testing data  
- **Serialization:** Model saved using `pickle`

---

## 📊 Columns/Features

| Feature | Description |
|---------|-------------|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-Hour serum insulin (mu U/ml) |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Genetic likelihood |
| Age | Age in years |
| Outcome | 0 = Non-Diabetic, 1 = Diabetic |

---

## 🛠 Prerequisites

Before you begin, make sure you have installed the required libraries listed in `requirements.txt`.

---

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/RDharanish24/diabetics_prediction
   cd diabetics_prediction

2.Install dependencies:



```bash
pip install -r requirements.txt
```
#### ▶️ How to Run
Place diabetes.csv (downloaded above) into the project directory.

#### Run the main script:



```
python diabetes_predict.py
```
#### You’ll see:

Training accuracy

Testing accuracy

Prediction for a sample input

### 🧪 Example Input
The model example uses:



```
(3, 158, 70, 30, 328, 35.5, 0.344, 35)
```
#### Meaning:

3 pregnancies

Glucose = 158

BloodPressure = 70

SkinThickness = 30

Insulin = 328

BMI = 35.5

DiabetesPedigreeFunction = 0.344

Age = 35

#### 💾 Model Saving & Loading
#### The model is saved as:


```
trained_model.sav
```
It can be loaded later for future predictions without retraining.

### 🧩 Output
Final output will be either:

```
Non-Diabetic
or
Diabetic
```
### 📌 Notes
This is a basic ML classification model for educational purposes.

You can improve performance using other algorithms (e.g., Random Forest, XGBoost).

Feature selection and parameter tuning may further enhance accuracy.

### ⭐ Future Enhancements
✔ Add hyperparameter tuning (GridSearch / RandomSearch)
✔ Build a Web interface with Flask / Streamlit
✔ Add ROC curve, Confusion Matrix & Evaluation plots