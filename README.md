Chronic Kidney Disease Prediction

A Machine Learning project that uses patient health data to predict the likelihood of Chronic Kidney Disease (CKD).

Project Overview

Chronic Kidney Disease is a condition that affects kidney function over time. Early identification and appropriate clinical evaluation are important in managing the condition.

This project explores the application of supervised machine learning to CKD prediction using patient health information.

The project includes a trained machine learning model and a Streamlit web application that allows users to enter patient-related parameters and obtain a model prediction.

Project Objectives

- Explore the application of machine learning in healthcare.
- Build a predictive model using patient health data.
- Develop an interactive web application using Streamlit.
- Demonstrate a practical application of Python and machine learning.

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Jupyter Notebook
- Pickle

Project Structure

Chronic-kidney-disease-prediction/
│
├── app.py
├── ckd_model.pkl
├── feature_columns.pkl
├── kidney project.ipynb
├── requirements.txt
└── README.md

Installation and Usage

1. Clone the repository

git clone https://github.com/jasperotene/Chronic-kidney-disease-prediction-.git

2. Navigate into the project folder

cd Chronic-kidney-disease-prediction-

3. Install dependencies

pip install -r requirements.txt

4. Run the application

streamlit run app.py

Model

The project uses a previously trained machine learning model saved as "ckd_model.pkl".

The associated feature columns are stored in "feature_columns.pkl" to maintain the expected input structure during prediction.

The Jupyter Notebook contains the model development workflow.

Disclaimer

This project is an educational machine learning demonstration. Its predictions are not a medical diagnosis and should not be used as a substitute for professional medical evaluation.

Author

Jasper Otene

GitHub: "jasperotene" (https://github.com/jasperotene)

---

Exploring the intersection of Artificial Intelligence, Machine Learning, and Healthcare.
## Application Preview

The application allows users to enter patient health parameters
and receive a machine-learning prediction.

![CKD Prediction Demo](screenshots/ckd-app-demo.jpg)

*Example prediction using synthetic data. Not for clinical use.*
