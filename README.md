# 🛍️ Task 12: Customer Segmentation (K-Means)

## 📌 Project Overview
This project uses **Unsupervised Learning** to group mall customers based on their spending habits. Unlike previous tasks, we had no labels—the AI discovered the groups on its own.

## 🧠 Key Concepts
### 1. K-Means Clustering
An algorithm that groups data points by assigning them to the nearest "centroid" (center point). It keeps moving the centroids until the groups are stable.

### 2. The Elbow Method
To decide how many groups (K) to use, we ran the model 10 times. We plotted the error rate and found a sharp "elbow" bend at **K=5**. This mathematically proves that 5 is the optimal number of segments.

## 📊 The 5 Customer Segments
The model identified these natural groups:
1.  **Low Income, Low Spend:** The "Sensible Savers."
2.  **Low Income, High Spend:** The "Careless" (likely students/young people).
3.  **Moderate Income, Moderate Spend:** The "Average" (the bulk of customers).
4.  **High Income, High Spend:** The "VIPs" (Targets for luxury ads).
5.  **High Income, Low Spend:** The "Frugal Wealthy."

## 📂 Deliverables
* `task12_kmeans.ipynb`: The code containing the Elbow Plot and Cluster Map.
* `segmented_customers.csv`: The final dataset with cluster labels.