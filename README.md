# ✈️ Travel Insurance Claim Prediction

## 📌 Project Overview

This project is a machine learning capstone focused on predicting whether a travel insurance customer will file a claim based on their travel and policy characteristics.

Travel insurance is an optional product that provides coverage for incidents such as trip cancellation, baggage loss, flight delays, and medical emergencies. Since not all customers file claims, the dataset is highly imbalanced, making prediction challenging.

The main objective of this project is to build a predictive model that helps identify high-risk customers who are more likely to file a claim.

---

## 🎯 Business Problem

The insurance company faces several challenges:

- Financial loss due to unexpected claim costs  
- Inefficient targeting of insurance products  
- Suboptimal pricing strategy  
- Difficulty in identifying high-risk customers  

Without a proper predictive model, the company risks misallocating marketing efforts and increasing financial exposure.

---

## 🎯 Project Goals

This project aims to:

- Predict the probability of a customer filing a claim  
- Identify key factors influencing claim behavior  
- Improve recall for the minority class (claim = Yes)  
- Support data-driven decision making for pricing and marketing strategy  

---

## 📊 Dataset Description

The dataset contains the following features:

- Agency: Travel agency code  
- Agency Type: Type of agency (Airlines / Travel Agency)  
- Distribution Channel: Online or Offline sales channel  
- Product Name: Insurance product type  
- Destination: Travel destination country  
- Duration: Trip duration (days)  
- Net Sales: Revenue from insurance sales  
- Commission (in value): Commission earned  
- Age: Customer age  
- Claim: Target variable (0 = No claim, 1 = Claim)  

---

## 🧹 Data Preprocessing

Key preprocessing steps include:

- Removing irrelevant feature (`Gender`) due to high missing values and potential bias  
- Handling duplicate records  
- Treating outliers using IQR capping  
- Log transformation for skewed numerical features  
- Feature engineering by grouping destination countries into continents  
- Encoding categorical variables using One-Hot Encoding  

---

## ⚖️ Handling Imbalanced Data

The dataset is highly imbalanced, with far more non-claim cases than claim cases.

To address this issue:

- SMOTE (Synthetic Minority Over-sampling Technique) was applied  
- Class weighting was used in the Random Forest model  
- Threshold tuning was performed to optimize recall for the minority class  

---

## 🤖 Model Development

Several machine learning techniques were used:

- Logistic Regression (baseline comparison)  
- Decision Tree  
- Random Forest Classifier (final model)  

The final model was chosen based on its ability to handle non-linear relationships and imbalanced data effectively.

---

## ⚙️ Hyperparameter Tuning

Grid Search Cross Validation was used to optimize the Random Forest model using:

- n_estimators  
- max_depth  
- min_samples_split  
- min_samples_leaf  
- max_features  
- class_weight  

---

## 📈 Evaluation Metrics

Due to class imbalance, the following metrics were prioritized:

- Recall (primary metric)  
- Precision  
- F1-score  
- Confusion Matrix  
- PR-AUC (recommended for imbalanced classification)  

Threshold tuning was also applied to improve recall performance for the minority class.

---

## 🏆 Key Results

- The model successfully improves detection of claim cases (minority class)  
- Recall was significantly improved through SMOTE and threshold tuning  
- The final model is optimized for minimizing false negatives (missed claims)  

---

## 💡 Business Insights

- Travelers to certain regions (especially Asia) show higher claim rates  
- Online distribution channels slightly increase claim probability  
- Agency type also influences claim likelihood  

These insights can support:  
- Risk-based pricing strategy  
- Customer segmentation  
- Targeted insurance offerings  

---

## 🚀 Future Improvements

- Try advanced models such as XGBoost or LightGBM  
- Add SHAP for model interpretability  
- Improve feature engineering for destination risk scoring  
- Use probability calibration for better decision-making  

---

## ▶️ How to Run

1. Clone this repository  
git clone https://github.com/yourusername/travel-insurance-claim-prediction.git  
cd travel-insurance-claim-prediction  

2. Install dependencies  
pip install -r requirements.txt  

3. Run Jupyter Notebook  
jupyter notebook  

OR run Python script (if available)  
python train.py  

---

## 👨‍💻 Author
https://github.com/AndreSetiawan-85