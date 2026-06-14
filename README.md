# SmartCart — Customer Segmentation System

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange) ![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF) ![Unsupervised](https://img.shields.io/badge/Type-Unsupervised-purple)

## Problem Statement

**SmartCart**, a growing e-commerce platform, uses generic marketing strategies for all customers — resulting in inefficient campaigns and missed retention opportunities. This project builds an **intelligent customer segmentation system** using unsupervised ML to group customers into meaningful clusters based on their purchase behaviour, engagement levels, and loyalty indicators.

---

## Dataset

- **Source:** Kaggle
- **Records:** 2,240 customers
- **Features:** 22 attributes across 4 categories:
  - **Demographics** — Year of birth, Education, Marital Status, Income, Children at home
  - **Purchase Behaviour (Amount)** — Spending on Wine, Fruits, Meat, Fish, Sweets, Gold
  - **Purchase Behaviour (Frequency)** — Web, Catalog, Store, Deal purchases; Web visits/month
  - **Engagement** — Recency (days since last purchase), Complaints
- **Target:** None (unsupervised)

---

## Project Workflow

```
Raw Data → EDA → Preprocessing → Feature Engineering → Optimal K Selection → Clustering → Segment Profiling
```

### Steps
1. **EDA** — Spending distribution, income vs purchase patterns, recency analysis
2. **Preprocessing** — Missing value handling, feature scaling (StandardScaler), date feature extraction
3. **Optimal K** — Elbow Method to determine best number of clusters
4. **Clustering** — K-Means applied to scaled features
5. **Profiling** — Each cluster analysed by spending, recency, income, and channel preference

---

## Cluster Profiles

| Cluster | Profile | Key Traits |
|---------|---------|------------|
| 0 | High-value customers | High income, high spending, low recency |
| 1 | Deal-seekers | Medium income, discount-driven, frequent web visits |
| 2 | Churn-prone | Low engagement, high recency, low spending |
| 3 | New/growing customers | Young, moderate income, building loyalty |

> Note: Cluster labels may vary based on random seed. Always re-profile after fitting.

---

## Key Insights

- **Income and spending** are the strongest separators between clusters
- **High-value customers** (Cluster 0) show low recency and prefer catalog/store over web
- **Churn-prone segment** (Cluster 2) can be targeted with re-engagement campaigns
- Directly applicable to personalised marketing, loyalty programs, and retention strategy

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| Data Handling | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| ML Models | Scikit-learn |
| Algorithms | K-Means Clustering |
| Scaling | StandardScaler |
| Environment | Jupyter Notebook |

---

## Files

| File | Description |
|------|-------------|
| `smartcart_clustering.ipynb` | Main notebook — EDA, preprocessing, clustering, segment profiling |
| `smartcart_dataset.csv` | Customer records dataset (Kaggle) |
| `README.md` | Project documentation |

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/ramuakula2337-source/smartcart-customer-segmentation

# 2. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 3. Open the notebook
jupyter notebook smartcart_clustering.ipynb
```
