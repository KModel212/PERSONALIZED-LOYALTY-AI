# 🤖 Personalized Loyalty AI

**Personalized Loyalty AI** is an end-to-end retail customer intelligence project that transforms transaction data into actionable CRM decisions using machine learning, customer segmentation, churn prediction, and recommendation techniques.

The project demonstrates a complete data science pipeline, from customer behavior modeling to AI-driven marketing decision support.

---

# 📌 Project Overview

Retail businesses generate massive amounts of transaction data, but turning those records into personalized customer experiences remains challenging.

This project builds an AI-powered CRM decision engine that helps marketing teams answer questions such as:

- Which customers belong to each behavioral segment?
- Which customers are at risk of churning?
- Which promotion should each customer receive?
- Which products should be recommended next?
- How can transaction data drive personalized retention and cross-selling strategies?

---

# 📊 Dataset

Online Retail transaction dataset containing over **541,000 purchase records**.

After preprocessing:

- 397K+ valid transactions
- 4,338 unique customers

> The original dataset is not included in this repository.

---

# 🚀 Project Pipeline

```text
Transaction Data
        │
        ▼
Data Cleaning & Validation
        │
        ▼
Feature Engineering
(RFM + Customer Behavior)
        │
        ▼
Customer Segmentation (KMeans)
        │
        ├───────────────┐
        ▼               ▼
Churn Prediction   Product Recommendation
        └───────────────┐
                        ▼
CRM Decision Engine
                        ▼
Campaign Recommendation
```

---

# 🧠 Key Features

## 📈 Data Preparation

- Data cleaning and preprocessing
- Invalid transaction filtering
- Missing value handling
- Customer-level feature engineering

---

## 👥 Customer Segmentation

Behavior-based customer segmentation using:

- RFM Analysis
- Average basket value
- Visit interval
- Product category preference
- K-Means clustering

The project automatically evaluates multiple values of **K (2–8)** and selects the most actionable segmentation using both clustering quality and CRM business constraints.

Each customer is assigned:

- Cluster ID
- Business-friendly segment name
- Customer profile

---

## 📉 Churn Prediction

Estimate customer churn risk using behavioral features to identify customers requiring retention actions.

Outputs include:

- Churn probability
- Churn risk level
- Retention priority

---

## 🛒 Product Recommendation

Generate personalized product recommendations using Association Rule Mining.

Features include:

- Frequently bought together analysis
- Cross-selling opportunities
- Next-best product recommendation

---

## 🎯 CRM Decision Engine

Customer segmentation is integrated directly into business decision making.

Recommendations are generated using both:

- Customer Segment
- Churn Probability

The system automatically recommends:

- VIP rewards
- Personalized coupons
- Win-back campaigns
- Cross-selling offers
- Bundle promotions
- Retention strategies

instead of relying on generic marketing rules.

---

# 🧱 Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Mlxtend
- Matplotlib
- Jupyter Notebook

---

# 📂 Project Structure

```text
Personalized-Loyalty-AI
│
├── Personalized_Loyalty_AI.ipynb
├── outputs/
│   ├── customer_scores.csv
│   ├── campaign_recommendations.csv
│   └── segment_profiles.csv
├── requirements.txt
├── .gitignore
└── README.md
```

---

# 📈 Results

The pipeline successfully:

- Processed 541K+ retail transactions
- Cleaned 397K+ valid purchase records
- Generated customer-level behavioral features
- Segmented customers into **6 CRM-ready customer segments**
- Built personalized campaign recommendations
- Generated cross-selling opportunities
- Produced customer scores for CRM activation
- Exported marketing-ready outputs for downstream business use

---

# 🔮 Future Improvements

- Customer Lifetime Value (CLV) prediction
- Gradient Boosting/XGBoost churn model
- Hybrid recommendation system
- Real-time recommendation API
- Streamlit dashboard
- FastAPI deployment
- MLOps pipeline with model monitoring

---

# 📌 Project Highlights

- End-to-end retail customer analytics pipeline
- Business-driven K-Means customer segmentation
- CRM decision engine integrating segmentation and churn prediction
- Personalized marketing campaign generation
- Recommendation system using association rule mining
- Production-style customer scoring outputs

---

## 📄 License

This project is intended for educational and portfolio purposes.
