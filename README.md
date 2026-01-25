# 🌱 Crop Type Prediction Using Soil Measurements

## 📌 Project Overview

Selecting the right crop for a field is crucial for maximizing yield. Soil properties such as nitrogen, phosphorous, potassium levels, and pH value play a major role in determining which crop will grow best.

In this project, we use **machine learning** to identify the **single soil feature that has the strongest predictive power** for classifying crop types. The goal is to help farmers prioritize which soil metric to measure when time or budget is limited.

---
![Farmer](farmer_in_a_field.jpg)
---

## 🧠 Problem Statement

Given soil measurement data, determine:

> **Which single soil feature best predicts the optimal crop type?**

- Target variable: `crop` (multi-class)
- Constraint:
  - Use **only one feature at a time**
  - Select the feature with the best predictive performance

---

## 📊 Dataset Description

The dataset (`soil_measures.csv`) contains soil measurements for different fields.

| Column | Description |
|------|------------|
| N | Nitrogen content ratio |
| P | Phosphorous content ratio |
| K | Potassium content ratio |
| ph | pH value of the soil |
| crop | Optimal crop for the soil (target variable) |

Each row represents soil conditions for a specific field, and the `crop` column indicates the most suitable crop.

---

## ⚙️ Methodology

1. **Data Validation**
   - Checked for missing values
   - Confirmed multiple crop classes

2. **Modeling Approach**
   - Trained **multinomial logistic regression models**
   - One model per feature (`N`, `P`, `K`, `ph`)
   - Used a train–test split (80/20)

3. **Evaluation Metric**
   - **Weighted F1-score**
     - Suitable for multi-class classification
     - Balances precision and recall
     - Accounts for class imbalance

4. **Feature Selection**
   - Compared F1-scores across all single-feature models
   - Selected the feature with the highest score

---

## 🏆 Results

The soil feature with the strongest predictive performance is:

| Best Feature | Metric | Score |
|-------------|--------|-------|
| **Potassium (`K`)** | Weighted F1-score | Highest among all features |

### Final Output Variable

```python
best_predictive_feature = {"K": feature_performance["K"]}
