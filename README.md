# 🍽️ Restaurant Menu Optimization Using Customer Ordering Patterns

## 📌 Project Overview

This project uses **Unsupervised Machine Learning** to analyze restaurant customer ordering patterns and group similar orders into meaningful clusters. The objective is to help restaurants understand customer behavior, improve menu planning, optimize promotional offers, and support better business decisions.

---

## 🎯 Problem Statement

Restaurants receive thousands of customer orders every day, making it difficult to identify hidden ordering patterns manually. This project applies clustering techniques to segment customers based on their ordering behavior, spending habits, discounts, delivery details, and order characteristics.

---

## 📂 Dataset

- **Source:** Kaggle
- **Records:** 21,321
- **Features:** 29 (before preprocessing)

---

## 📊 Data Preprocessing

- Removed unnecessary columns
- Handled missing values
- Removed irrelevant features
- Feature Engineering
- Label Encoding
- Feature Scaling using StandardScaler

---

## 📈 Exploratory Data Analysis

The following visualizations were performed:

- Order Status Distribution
- Total Bill Distribution
- Delivery Type Distribution
- Total Bill by City
- Correlation Heatmap

---

## 🤖 Machine Learning Models

The following clustering algorithms were implemented:

- K-Means Clustering
- Hierarchical Clustering
- DBSCAN

---

## 📊 Model Evaluation

| Model | Silhouette Score |
|--------|-----------------:|
| K-Means | 0.1703 |
| Hierarchical Clustering | 0.1568 |
| DBSCAN | 0.0607 |

**Best Model:** K-Means Clustering

---

## 📁 Project Structure

```
Restaurant-Menu-Optimization-Using-Customer-Ordering-Patterns/
│
├── data/
│   └── restaurant_orders.csv
│
├── models/
│   ├── kmeans_model.pkl
│   └── scaler.pkl
│
├── notebook/
│   └── Restaurant_Menu_Optimization.ipynb
│
├── report/
│   └── Project_Report.pdf
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 🚀 How to Run

1. Clone this repository.

```bash
git clone <repository-link>
```

2. Install dependencies.

```bash
pip install -r requirements.txt
```

3. Open the notebook.

4. Run all cells in sequence.

---

## 📌 Results

- Successfully grouped customer orders into **4 clusters**.
- K-Means achieved the highest Silhouette Score (**0.1703**).
- The identified customer segments provide insights into customer spending, ordering patterns, and discount usage.

---

## 🔮 Future Scope

- Deploy the clustering model as a web application.
- Integrate live restaurant order data.
- Recommend personalized offers based on customer segments.
- Improve clustering using advanced feature engineering and additional evaluation metrics.

---

## 👩‍💻 **Sudiksha Chauhan**

