# 📈 Stock Market Prediction (Task 1)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

This repository contains the source code for **Task 1: Stock Market Prediction**, completed as part of the AI/ML Engineering Internship.

## 📌 Objective
To build a machine learning model that predicts future stock closing prices based on historical data using **Linear Regression**. The goal is to analyze market trends and evaluate the model's ability to forecast short-term price movements.

## 🛠️ Technologies Used
* **Python**: Core programming language.
* **Pandas & NumPy**: For data manipulation and analysis.
* **Matplotlib & Seaborn**: For data visualization and plotting trends.
* **Scikit-Learn**: For implementing the Linear Regression model.

## 📂 Project Structure
* **`code of task 1.ipynb`**: The main Jupyter Notebook. It includes:
    * Data loading and preprocessing.
    * Exploratory Data Analysis (EDA).
    * Model training (Linear Regression).
    * Evaluation metrics (MSE/RMSE/R2 Score).
* **`requirements.txt`**: List of dependencies required to run the environment.

## 📊 Model Evaluation & Analysis
| Metric | Score | Analysis |
| :--- | :--- | :--- |
| **Accuracy (R2 Score)** | **99.37%** | The model successfully identified the linear relationship in the data. |

### 💡 Key Findings
* **Why is the accuracy so high?**
  Stock prices have high **auto-correlation**, meaning tomorrow's price is usually very close to today's price. The Linear Regression model successfully captured this immediate trend ($Price_{t+1} \approx Price_t$).

* **Critical Observation:**
  While the model is statistically accurate, in a real-world trading scenario, it might lag behind sudden market shocks. A more robust strategy for the future would involve **Sentiment Analysis** (news data) or **LSTM (Deep Learning)** networks.

## 🚀 How to Run
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
