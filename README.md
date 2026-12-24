# 🛒 SmartCart – E-commerce Customer Segmentation System

## 📌 Project Overview

SmartCart is an Unsupervised Machine Learning-based E-commerce Customer Segmentation System that identifies distinct customer groups based on their income, purchasing behavior, spending patterns, and demographic information.

The system applies clustering algorithms such as K-Means and Agglomerative Clustering to segment customers and uncover meaningful shopping patterns.

It helps businesses understand customer behavior, identify high-value customers, and develop targeted marketing strategies using data-driven insights.

## 🎯 Project Objectives

- Segment customers based on income and purchasing behavior.
- Identify high-value and low-value customer groups.
- Analyze customer spending patterns and shopping preferences.
- Apply dimensionality reduction using Principal Component Analysis (PCA).
- Implement and compare different clustering algorithms.
- Extract meaningful business insights from customer segments.

## 📂 Dataset

**Dataset:** `smartcart_customers.csv`

The dataset contains 2,240 customer records and 22 original features.

It includes information about:

- Customer demographics (Age, Education, Marital Status).
- Annual Income.
- Household information (Children and Teenagers).
- Product spending (Wines, Fruits, Meat, Fish, Sweets, and Gold).
- Shopping behavior (Web, Catalog, and Store Purchases).
- Customer complaints and campaign responses.

## 🛠️ Technologies & Libraries Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Scikit-learn** – Machine Learning and preprocessing.
- **PCA** – Dimensionality reduction.
- **K-Means** – Partition-based clustering.
- **Agglomerative Clustering** – Hierarchical clustering.
- **KneeLocator** – Optimal cluster selection.
- **Silhouette Score** – Clustering evaluation.

## ⚙️ Project Workflow

### 1. Data Preprocessing

- Loaded and explored the dataset.
- Identified missing values.
- Handled missing Income values using median imputation.

### 2. Feature Engineering

Created meaningful features to improve customer analysis:

- **Age:** Calculated using Year of Birth.
- **Customer Tenure:** Calculated using customer registration date.
- **Total Spending:** Combined spending across six product categories.
- **Total Children:** Combined the number of children and teenagers.
- **Living With:** Simplified marital status into Alone and Partner.
- **Education:** Grouped education categories into Undergraduate, Graduate, and Postgraduate.

### 3. Outlier Handling

- Analyzed feature distributions using pair plots.
- Removed customers with Age greater than or equal to 90.
- Removed customers with Income greater than or equal to 600,000.

**Final dataset:** 2,236 customer records.

### 4. Feature Encoding & Scaling

- Applied One-Hot Encoding to categorical features.
- Used StandardScaler to standardize numerical features.
- Prepared 18 features for dimensionality reduction and clustering.

### 5. Dimensionality Reduction – PCA

- Applied Principal Component Analysis (PCA).
- Reduced the feature space to 3 principal components.
- Visualized customer distribution using a 3D scatter plot.

**Explained Variance Ratio:**

- PCA Component 1: 23.16%
- PCA Component 2: 11.39%
- PCA Component 3: 10.41%
- **Total Explained Variance: 44.95%**

### 6. Optimal Cluster Selection

Evaluated the optimal number of clusters using:

**Elbow Method**

- Analyzed Within-Cluster Sum of Squares (WCSS).
- Identified the elbow point to estimate the optimal number of clusters.

**Silhouette Score**

- Evaluated cluster cohesion and separation.
- Compared silhouette scores for different cluster counts.

The Elbow Method suggested **4 clusters**.

### 7. Clustering Algorithms

Implemented two clustering algorithms:

**K-Means Clustering**

- Applied K-Means with 4 clusters.
- Identified customer groups based on similarity.

**Agglomerative Clustering**

- Applied hierarchical clustering.
- Used Ward linkage with 4 clusters.
- Analyzed customer groups based on hierarchical relationships.

### 8. Cluster Characterization

Analyzed the characteristics of each customer segment using:

- Customer distribution across clusters.
- Income vs. Total Spending visualization.
- Average income and spending.
- Shopping channel preferences.
- Customer demographics.
- Campaign response and purchasing behavior.

## 📊 Key Findings & Business Insights

Agglomerative Clustering identified four distinct customer segments.

### Cluster Summary

| Cluster   | Average Income | Average Spending | Customer Segment                          |
| --------- | -------------: | ---------------: | ----------------------------------------- |
| Cluster 0 |         39,681 |              222 | Lower-income, lower-spending customers    |
| Cluster 1 |         72,808 |            1,237 | Higher-income, high-spending customers    |
| Cluster 2 |         36,960 |              166 | Lower-income, very low-spending customers |
| Cluster 3 |         70,723 |            1,190 | Higher-income, high-spending customers    |

### Business Insights

- **Clusters 1 and 3:** Represent high-value customer segments with higher purchasing power and spending.
- **Clusters 0 and 2:** Represent lower-spending customer segments with relatively lower income.
- Higher-income customers show greater engagement with catalog and store purchases.
- Lower-income customer segments demonstrate comparatively higher web visits but lower overall spending.
- Cluster 3 has the highest campaign response rate among all four clusters.

These findings can help businesses develop personalized marketing campaigns, customer retention strategies, and targeted promotional offers.

## 📈 Visualizations

The project includes:

- Pair plots for feature distribution and relationships.
- Correlation heatmap.
- 3D PCA visualization.
- Elbow Method plot.
- Silhouette Score plot.
- K-Means clustering visualization.
- Agglomerative clustering visualization.
- Income vs. Total Spending scatter plot.
- Cluster distribution and summary analysis.

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Nanshi-Mehta/SmartCluster.git
```

### 2. Navigate to the Project Directory

```bash
cd SmartCluster
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kneed jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## 📁 Project Structure

```text
SmartCluster/
│
├── smartcart_customers.csv
├── SmartCart.ipynb
├── README.md
```

## 🔮 Future Improvements

- Experiment with DBSCAN and other clustering algorithms.
- Perform more detailed cluster evaluation.
- Develop an interactive customer segmentation dashboard.
- Build a recommendation system based on customer segments.
- Explore targeted marketing strategies for individual customer groups.

## 👩‍💻 Author

**Nanshi Mehta**

B.Tech – Computer Science Engineering (AI & ML)

GitHub: [Nanshi-Mehta](https://github.com/Nanshi-Mehta)

**Project Repository:** [SmartCluster](https://github.com/Nanshi-Mehta/SmartCluster)

---

⭐ If you find this project interesting, feel free to star the repository!
