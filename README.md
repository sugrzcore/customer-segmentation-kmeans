# Customer Segmentation Using K-Means Clustering

## Overview
![Customer Segments](images/customer_segments.png)
Customer segmentation is an important business strategy that helps organizations understand different customer groups and design targeted marketing campaigns.

In this project, K-Means Clustering was applied to the Mall Customer Segmentation Dataset to identify distinct customer segments based on demographic and spending behavior.

The project covers:
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Standardization
- Optimal Cluster Selection using Elbow Method and Silhouette Score
- K-Means Clustering
- Customer Segment Visualization
- Business-Oriented Segment Interpretation

---

## Dataset

**Dataset:** Mall Customer Segmentation Dataset

The dataset contains information about 200 customers and includes the following features:

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Male / Female |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousand dollars |
| Spending Score (1-100) | Customer spending behavior score |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

The dataset was explored to understand:
- Age distribution
- Income distribution
- Spending Score distribution
- Relationship between income and spending behavior

### 2. Data Preprocessing

The following preprocessing steps were performed:
- Gender encoding
- Removal of CustomerID
- Feature scaling using StandardScaler

### 3. Optimal Cluster Selection

Two approaches were used:
- Elbow Method
- Silhouette Score

The analysis indicated that **K = 5** provides a good balance between clustering performance and interpretability.

### 4. K-Means Clustering

K-Means clustering was applied using both:

- All available features (Gender, Age, Annual Income, Spending Score)
- Behavioral features only (Annual Income and Spending Score)

The behavioral-feature approach produced more interpretable and visually distinct customer segments, making it more suitable for business analysis.

### 5. Visualization

Customer segments were visualized using Annual Income and Spending Score to better understand customer behavior patterns.

---

## Customer Segments

| Segment | Description |
|---|---|
| VIP Customers | High income, high spending |
| At-Risk Customers | High income, low spending |
| Conservative Customers | Moderate income and spending |
| Young Spenders | Young customers with active spending behavior |
| Budget-Conscious Customers | Lower spending and more price-sensitive customers |

---

## Key Findings

- Five distinct customer segments were identified.
- Annual Income and Spending Score were the strongest drivers of customer segmentation.
- VIP customers represent the highest-value customer group.
- High-income, low-spending customers present opportunities for targeted marketing campaigns.
- Behavioral-feature clustering produced clearer and more actionable business insights than clustering with all features.

---

## Future Improvements

- Compare K-Means with DBSCAN and Hierarchical Clustering.
- Build an interactive dashboard using Streamlit.
- Deploy the project as a web application.
- Validate cluster stability across different random seeds.

---

## Repository Structure

```
├── Customer_Segmentation_KMeans.ipynb
├── Mall_Customers.csv
├── requirements.txt
└── README.md
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/sugrzcore/customer-segmentation-kmeans.git
   cd customer-segmentation-kmeans
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `Customer_Segmentation_KMeans.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
4. Run all cells in order.

---

## Author

**Shirin Abdolahzadeh**

B.Sc. Student in Computer Science
Islamic Azad University, Tehran Central Branch

GitHub: [https://github.com/sugrzcore](https://github.com/sugrzcore)


[def]: images/customer_segments.png