# Explainable ML for Osteoporosis Fall Risk Stratification
### A SHAP-Based Preventive Physiotherapy Planning Framework

[![Python](https://img.shields.io/badge/Python-3.10-blue)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()

## 📋 Overview
This repository contains the complete code for:
- Fall risk stratification in osteoporotic patients
- SHAP-based explainable AI for physiotherapists
- Automated preventive PT plan generation

## 📊 Results
| Model | Accuracy | AUC | CV-AUC |
|---|---|---|---|
| Random Forest (tuned) | **88.8%** | **0.890** | **0.934** |
| XGBoost | 86.7% | 0.897 | 0.885 |
| Gradient Boosting | 88.5% | 0.890 | 0.914 |

## 🔑 Key Features
- 4-model comparison with hyperparameter optimization
- SHAP global + patient-level explanations
- Statistically optimized threshold (0.505)
- Evidence-informed PT protocols (NICE 2023, ACSM)

## 📁 Dataset
[Lifestyle Factors Influencing Osteoporosis - Kaggle](https://www.kaggle.com/datasets/amitvkulkarni/lifestyle-factors-influencing-osteoporosis)

## ⚙️ Installation
pip install -r requirements.txt

## 👩‍⚕️ Author
**Doaa Ayman, DPT
*Egypt
