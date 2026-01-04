# Customer Churn Prediction App

A Streamlit-based web application that predicts customer churn based on various features like Age, Gender, Tenure, and Monthly Charges.

## 📊 Project Overview

This machine learning application predicts whether a customer will churn (leave) based on their demographic and account information. The model was trained using multiple classification algorithms and the best performing model (SVC) was selected.

## 🚀 Quick Start

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Installation Steps

1. **Clone the project directory**
   ```bash
   https://github.com/sanketbhamare656/churn_prediction_ks.git
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

   This will install:
   - streamlit
   - scikit-learn
   - joblib
   - numpy

### Running the Application

1. **Start the Streamlit app**
   ```bash
   streamlit run app.py
   ```

2. **Access the app**
   - The app will open automatically in your default web browser at `http://localhost:8501`
   - If it doesn't open automatically, navigate to the URL shown in the terminal

## 📝 Usage Instructions

1. **Enter Customer Information:**
   - **Age**: Enter the customer's age (10-100)
   - **Tenure**: Enter how long the customer has been with the company (0-130 months)
   - **Monthly Charge**: Enter the monthly billing amount ($30-$150)
   - **Gender**: Select the customer's gender (Male/Female)

2. **Get Prediction:**
   - Click the "Predict!!" button
   - The app will display whether the customer is likely to churn ("Yes" or "No")

## 🔧 Features Used by the Model

The model uses the following features (in order):
1. Age
2. Gender (1 = Female, 0 = Male)
3. Tenure (months)
4. Monthly Charges ($)

## 📁 Project Structure

```
churn-prediction/
├── app.py           # Main Streamlit application
├── model.pkl        # Trained SVC model
├── scaler.pkl       # StandardScaler for feature normalization
├── requirements.txt # Python dependencies
└── README.md        # This file
```

## 🛠️ Model Details

- **Algorithm**: Support Vector Classifier (SVC)
- **Preprocessing**: StandardScaler for feature normalization
- **Best Parameters**: C=0.1, kernel='linear' (from GridSearchCV)

## 📦 Dependencies

```
streamlit>=1.0.0
scikit-learn>=1.0.0
joblib>=1.0.0
numpy>=1.20.0
```

## ⚠️ Troubleshooting

**Issue**: Module not found errors
**Solution**: Make sure you've installed all dependencies:
```bash
pip install -r requirements.txt
```

**Issue**: Model/scaler file not found
**Solution**: Ensure you're running the app from the correct directory where model.pkl and scaler.pkl are located.

**Issue**: Port already in use
**Solution**: Specify a different port:
```bash
streamlit run app.py --server.port 8502
```

## 📄 License

This project is for educational and demonstration purposes.

## 👨‍💻 Author

Created as part of a customer churn prediction analysis project.

