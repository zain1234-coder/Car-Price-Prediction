
# 🚗 Car Price Prediction  

## 📌 Overview  
Machine Learning project to predict used **car prices** using features like year, fuel type, transmission, and kms driven.  

## 📂 Dataset  
- File: `car data.csv`  
- Target: **Selling Price**  

## ⚙️ Steps  
- Data cleaning & preprocessing  
- Log transformation on price  
- One-Hot Encoding for categorical features  
- Model: **RandomForestRegressor (200 estimators)**  
- Evaluation: **R², MAE, RMSE**  

## 📦 Install  
```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib
```

## ▶️ Run

```bash
jupyter notebook car_price._pred.ipynb
```

## 💾 Save Model

```python
import joblib
joblib.dump(model_pipeline, "car_price_model.pkl")
model = joblib.load("car_price_model.pkl")
```