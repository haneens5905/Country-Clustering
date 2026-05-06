# Country Clustering

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white" alt="matplotlib" />
</p>

Clustering countries by socioeconomic indicators to help aid organizations identify which nations need the most support and allocate resources effectively.

---

## Project Overview

Every year, international aid organizations face the challenge of deciding which countries need the most urgent support. This project applies unsupervised machine learning to cluster 167 countries based on their socioeconomic and health indicators, producing clear, data-driven development groupings that can guide resource allocation.

The analysis covers the full clustering pipeline:
- Validating that the data is suitable for clustering using the **Hopkins Statistic**
- Determining the optimal number of clusters K using three assessment methods
- Applying and comparing **K-Means** and **DBSCAN** clustering algorithms
- Evaluating quality intrinsically using the **Silhouette Score**
- Visualizing all results using **PCA** for dimensionality reduction

---

## Dataset

**Source:** [Unsupervised Learning on Country Data — Kaggle](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data)

167 countries, 9 numerical socioeconomic and health features:

| Feature | Description |
|---|---|
| `child_mort` | Child mortality rate per 1,000 births |
| `exports` | Exports as % of GDP |
| `health` | Health spending as % of GDP |
| `imports` | Imports as % of GDP |
| `income` | Net income per person (USD) |
| `inflation` | Annual inflation rate (%) |
| `life_expec` | Life expectancy (years) |
| `total_fer` | Total fertility rate (children per woman) |
| `gdpp` | GDP per capita (USD) |

---

## Repository Structure

```
Country-Clustering/
├── README.md                   ← Project documentation
├── .gitignore                  ← Files excluded from version control
├── Country-data.csv            ← Dataset (167 countries, 9 features)
├── clustering.ipynb            ← Full analysis notebook
├── docs/
│   └── Clustering_Report.pdf  ← Full project report
└── plots/
    ├── elbow_plot.png          ← Elbow method for K selection
    ├── cv_plot.png             ← Cross validation for K selection
    ├── kmeans_plot.png         ← K-Means clustering PCA visualization
    ├── kdistance_plot.png      ← K-distance plot for DBSCAN eps selection
    └── dbscan_plot.png         ← DBSCAN clustering PCA visualization
```

---

## Methodology

### 1. Clustering Tendency — Hopkins Statistic
Before applying any algorithm, we tested whether the data actually has a tendency to form clusters. A Hopkins Statistic close to 1.0 indicates strong clustering tendency. Our result: **H = 1.0** — the data is highly suitable for clustering.

### 2. K Assessment
Three methods were used to determine the optimal number of clusters:

- **Empirical method:** K ≈ √(n/2) = √(167/2) ≈ **9** (upper bound estimate)
- **Elbow method:** Inertia curve flattens around **K = 3–5**
- **Cross Validation:** Score stabilizes around **K = 5**, with K = 3 also a strong candidate

K = 5 was tested first but produced two tiny outlier clusters (3 and 1 country). **K = 3 was selected** as it produced three balanced, meaningful groups.

| Elbow Method | Cross Validation |
|---|---|
| ![elbow](plots/elbow_plot.png) | ![cv](plots/cv_plot.png) |

### 3. K-Means Clustering
K-Means was applied with K = 3, producing three clearly interpretable development-level clusters.

![kmeans](plots/kmeans_plot.png)

| Cluster | Label | Countries | child_mort | income | gdpp |
|---|---|---|---|---|---|
| 0 | Developed | 36 | 5.0 | 45,672 | 42,494 |
| 1 | Underdeveloped | 47 | 93.0 | 3,942 | 1,922 |
| 2 | Developing | 84 | 21.9 | 12,306 | 6,486 |

### 4. DBSCAN Clustering
DBSCAN was applied using a k-distance plot to estimate eps, followed by a parameter grid search over eps (1.5–4.0) and min_samples (3–10).

| K-Distance Plot | DBSCAN Clustering |
|---|---|
| ![kdistance](plots/kdistance_plot.png) | ![dbscan](plots/dbscan_plot.png) |

**Best parameters:** eps = 1.5, min_samples = 3

| Label | Description | Countries |
|---|---|---|
| Cluster 0 | Main dense group | 139 |
| Cluster 1 | Small dense group | 3 |
| Noise (-1) | Outliers | 25 |

Notable noise countries include high-income outliers (Luxembourg, Qatar, Singapore, Norway, USA) and extreme low-development cases (Angola, Nigeria, Sierra Leone, Haiti).

---

## Results & Comparison

| Metric | K-Means | DBSCAN |
|---|---|---|
| Number of clusters | 3 | 2 |
| Noise points | 0 | 25 |
| Silhouette Score | **0.2833** | 0.2261 |

**K-Means suited this dataset better.** Countries exist on a continuous development spectrum with no naturally isolated dense pockets — a distribution that favors centroid-based clustering. K-Means produced three balanced, interpretable groups directly useful for aid allocation. DBSCAN's strength here was identifying outlier countries rather than producing meaningful development groupings.

---

## How to Run

**Requirements:**
```bash
pip install pandas numpy scikit-learn matplotlib
```

**Steps:**
1. Clone the repository
2. Make sure `Country-data.csv` is in the root folder
3. Open `clustering.ipynb` in Jupyter Notebook or Google Colab
4. Run all cells in order

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| pandas | Data loading and preprocessing |
| scikit-learn | Hopkins statistic, StandardScaler, K-Means, DBSCAN, PCA, Silhouette Score |
| matplotlib | All visualizations and plots |
