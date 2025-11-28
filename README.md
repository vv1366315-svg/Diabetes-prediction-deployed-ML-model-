# 🩺 Diabetes Prediction Using SVM

A Machine Learning project that predicts the likelihood of diabetes
using the **Support Vector Machine (SVM)** algorithm. The model is
deployed using **Streamlit** for the UI and developed using **Spyder
(Anaconda)**.

## 📘 Project Overview

This project uses the **Pima Indians Diabetes Dataset** to build a
predictive model.

-   Data cleaning & preprocessing\
-   Splitting into training & testing sets\
-   Training an SVM classifier\
-   Model evaluation\
-   Saving the trained model using `pickle`\
-   Creating an interactive **Streamlit web app**

## 🛠️ Tech Stack Used

-   Python\
-   SVM (Scikit-Learn)\
-   Spyder (Anaconda)\
-   Streamlit\
-   NumPy, Pandas, Scikit-learn

## 📂 Project Structure

    Diabetes-Prediction-Using-SVM/
    │
    ├── data/
    │   └── diabetes.csv
    │
    ├── model/
    │   └── svm_diabetes_model.pkl
    │
    ├── app.py
    ├── train_model.py
    ├── README.md
    └── requirements.txt

## 🚀 Running the Project

### Install requirements

    pip install -r requirements.txt

### Run Streamlit app

    streamlit run app.py

## 📜 Requirements

    numpy
    pandas
    scikit-learn
    streamlit
    pickle-mixin

## 🤝 Contributions

Pull requests are welcome.

## 📄 License

Open-source project.
