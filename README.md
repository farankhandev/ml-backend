#  House Price Prediction API

A Machine Learning powered REST API that predicts house prices based on property features such as area, number of bedrooms, and house age.

The project demonstrates the complete ML workflow:
- Data preprocessing
- Machine Learning model training
- Model serialization
- Backend API development
- Real-time prediction using Flask

---

##  Features

✅ Machine Learning regression model  
✅ Flask REST API backend  
✅ Real-time house price prediction  
✅ JSON request/response handling  
✅ Saved ML model using Joblib  
✅ CORS enabled for frontend integration  

---

##  Tech Stack

### Machine Learning
- Python
- Scikit-learn
- NumPy
- Joblib

### Backend
- Flask
- Flask-CORS
- REST API

### Tools
- VS Code
- Git & GitHub

---

#  Project Structure

```
house-price-prediction-api/
│
├── app.py                 # Flask API server
├── house_price_model.pkl  # Trained ML model
├── requirements.txt       # Project dependencies
├── README.md              # Documentation
│
└── model_training/
    └── train_model.py     # Model training script
```

---

#  Installation & Setup

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/house-price-prediction-api.git
```

Go into project folder:

```bash
cd house-price-prediction-api
```

---

## 2. Create Virtual Environment

```bash
python -m venv .venv
```

Activate environment:

### Windows

```bash
.venv\Scripts\activate
```

### Mac/Linux

```bash
source .venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

#  Run the API

Start Flask server:

```bash
python app.py
```

Server will run:

```
http://127.0.0.1:5000
```

---

# 🔌 API Endpoints

## Home

### GET /

Response:

```text
🏠 ML Backend API is running!
```

---

## Predict House Price

### POST

```
/predict
```

### Request Body

```json
{
    "area": 2500,
    "bedrooms": 3,
    "age": 10
}
```

### Response

```json
{
    "predicted_price": 350000
}
```

---

#  Machine Learning Workflow

```
Dataset
   |
   ↓
Data Cleaning & Feature Selection
   |
   ↓
Model Training
   |
   ↓
Model Evaluation
   |
   ↓
Save Model (.pkl)
   |
   ↓
Flask API Deployment
   |
   ↓
Real-Time Predictions
```

---

# 📌 How It Works

1. User sends house information through API.
2. Flask receives the JSON request.
3. Features are converted into a NumPy array.
4. The trained ML model predicts the price.
5. API returns the predicted value as JSON.

---

# 🎯 Future Improvements

- Add more housing features
- Improve model accuracy with advanced algorithms
- Add model evaluation metrics
- Build a React frontend interface
- Deploy API using cloud services

---

# 👨‍💻 Author

**Muhammad Faran Ullah Khan**

Aspiring AI Engineer | Machine Learning Intern @ FlyRank AI

Skills:
Python • Machine Learning • React • Next.js

---

⭐ If you find this project useful, consider giving it a star!
