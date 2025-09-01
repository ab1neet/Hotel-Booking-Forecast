# Hotel Booking Forecasting & Analysis

This repository contains a Jupyter Notebook that analyzes and forecasts hotel booking data using machine learning and time-series models.

## 📌 Project Overview
The project aims to:
- Preprocess and clean hotel booking data.
- Explore booking patterns and trends.
- Build predictive models using **Gradient Boosting Regressor** and **Facebook Prophet**.
- Evaluate models with error metrics such as **MAPE, MAE, RMSE, and R²**.

## 📂 Dataset
The project uses the dataset:
- `hotel_bookings.csv`

This dataset includes information on hotel reservations, such as number of guests, stay duration, and booking details.

## ⚙️ Features
- Data Cleaning (handling missing values, filtering out invalid entries)
- Feature Engineering
- Time Series Forecasting using **Prophet**
- Regression Modeling using **Sklearn GradientBoostingRegressor**
- Visualization of booking trends
- Model evaluation and comparison

## 🛠️ Requirements
Install the required libraries before running the notebook:

```bash
pip install pandas numpy matplotlib scikit-learn prophet
```

## 🚀 Usage
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/hotel-booking-forecast.git
   cd hotel-booking-forecast
   ```

2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook hbmodelf.ipynb
   ```

3. Run all cells to:
   - Load and clean the dataset
   - Train forecasting models
   - Visualize and evaluate results

## 📊 Model Evaluation
The models are evaluated using:
- **MAPE (Mean Absolute Percentage Error)**
- **MAE (Mean Absolute Error)**
- **RMSE (Root Mean Squared Error)**
- **R² Score**

## 📈 Results
- Gradient Boosting is used for regression-based predictions.
- Prophet is used for time-series forecasting.
- Visualizations help in understanding seasonality and booking trends.

## 🤝 Contributing
Contributions are welcome! Feel free to fork the repo and submit a pull request.

## 📜 License
This project is licensed under the MIT License.

