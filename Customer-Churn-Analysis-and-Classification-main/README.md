# Customer Churn Analysis & Classification

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

## 📋 Project Overview

An end-to-end customer churn analysis project for a telecom company that combines exploratory data analysis, machine learning classification, and a Power BI dashboard. The project uses the Telco Customer Churn dataset to identify at-risk customers and build a predictive model.

## 🎯 Objectives

- Perform EDA to understand churn patterns and key drivers
- Build a classification model to predict which customers are likely to churn
- Visualise insights through an interactive Power BI dashboard
- Deploy a simple prediction script for real-time churn scoring

## 📊 Key Findings

- Contract type and tenure are the strongest predictors of churn
- Month-to-month contract customers churn at a significantly higher rate
- Customers with higher monthly charges and no tech support are at greater risk

## 🗂️ Project Structure

```
Customer-Churn-Analysis-and-Classification/
│
├── Churn Analysis - EDA.ipynb              # Exploratory data analysis
├── Churn Analysis - Model Building.ipynb   # ML model training & evaluation
├── Customer Churn Knowledge.py             # Feature engineering utilities
├── prediction.py                           # Prediction script
├── churm analysis.pbix                     # Power BI dashboard
├── model.sav                               # Saved trained model
├── WA_Fn-UseC_-Telco-Customer-Churn.csv    # Original dataset
├── first_telc.csv                          # Processed dataset
├── tel_churn.csv                           # Cleaned dataset
└── Pages/                                  # Dashboard screenshots
```

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **Language** | Python 3.8+ |
| **ML Libraries** | scikit-learn, pandas, numpy |
| **Visualisation** | matplotlib, seaborn, Power BI |
| **Model** | Classification (Logistic Regression / Random Forest) |
| **Dashboard** | Power BI Desktop |

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Power BI Desktop
- pip

### Installation

```bash
git clone https://github.com/thesayambatra/customer-churn-analysis.git
cd customer-churn-analysis
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Run EDA

```bash
jupyter notebook "Churn Analysis - EDA.ipynb"
```

### Run Model Training

```bash
jupyter notebook "Churn Analysis - Model Building.ipynb"
```

### Run Prediction

```bash
python prediction.py
```

### Open Dashboard

Open `churm analysis.pbix` in Power BI Desktop and connect to your data source.

## 👤 Author

**Sayam Batra**

- Portfolio: [sayambatra.in/portfolio](https://sayambatra.in/portfolio)
- GitHub: [@thesayambatra](https://github.com/thesayambatra)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
