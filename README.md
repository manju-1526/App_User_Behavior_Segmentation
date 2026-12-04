# 📱 App User Behavior Segmentation Using Unsupervised Machine Learning

## 📌 Project Overview

This project analyzes app user behavior using K-Means Clustering to identify different user segments based on app usage, engagement levels, and churn risk.

## 🎯 Project Objectives

- Understand user behavior and engagement patterns.
- Identify different customer segments.
- Identify high-risk users for retention strategies.
- Support personalized marketing and business decisions.

## 🛠️ Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Google Colab

## 📂 Dataset Overview

- Total Records: 50,000
- Original Features: 25
- Dataset: App User Behavior Data

## 🔄 Project Workflow

- Data Collection and Understanding
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering and Selection
- Feature Scaling using StandardScaler
- Elbow Method and Silhouette Score Analysis
- K-Means Clustering
- Cluster Profiling and User Identification
- Customer-Level Profiling
- PCA Visualization
- Business Insight Generation and Customer Action Mapping

## ⚙️ Selected Features

- Weekly Usage Minutes
- Engagement Score
- Churn Risk Score

## 🤖 Model Evaluation

| Number of Clusters | Silhouette Score |
|---|---:|
| K = 3 | 0.2899 |
| K = 4 | 0.2752 |

K = 4 was selected because it provides better engagement differentiation and meaningful customer segments for business analysis.

## 📊 Cluster Segmentation Results

| Cluster | User Segment | User Count |
|---|---|---:|
| 0 | High Engagement - High Risk Users | 14,395 |
| 1 | Low Engagement Users | 12,941 |
| 2 | Low Risk Users | 16,578 |
| 3 | High Usage Users | 6,086 |
| | **Total** | **50,000** |

## 📈 PCA Visualization

PCA was used to reduce the selected features into two principal components. The visualization shows four user segments with partial separation and some overlap.

## 💡 Business Insights & Customer Action Mapping

- **High Engagement - High Risk Users:** Provide personalized retention offers and collect customer feedback.
- **Low Engagement Users:** Improve engagement through personalized notifications and recommendations.
- **Low Risk Users:** Maintain engagement through personalized content and regular updates.
- **High Usage Users:** Provide loyalty rewards and premium subscription offers.

## 📋 Project Results

Successfully segmented 50,000 users into four behavioral groups, providing meaningful insights for targeted marketing, customer engagement, and retention strategies.
