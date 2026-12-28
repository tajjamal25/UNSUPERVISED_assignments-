# UNSUPERVISED_assignments-
# Mall Customer Segmentation Using K-Means Optimization

## 1. Introduction

This project applies K-Means Clustering to segment mall customers based on their Annual Income and Spending Score.

Five optimization methods are implemented and compared to investigate their performance in minimizing clustering loss and producing well-separated customer groups.

## 2. Project Objectives

- Apply K-Means clustering using different optimization methods.
- Compare the performance of five optimizers.
- Minimize the Within-Cluster Sum of Squares (WCSS).
- Evaluate clustering quality using multiple metrics.
- Analyze convergence behavior and execution time.

## 3. Dataset Description

The Mall Customers dataset contains 200 customer records and five original attributes:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## 4. Data Preprocessing

- Removed the CustomerID column.
- Encoded Gender into numerical values.
- Selected Annual Income and Spending Score for clustering.
- Applied StandardScaler to standardize the selected features.
- Checked missing values and duplicate records.

## 5. Optimization Methods

The following optimization methods were implemented:

1. Gradient Descent (GD)
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. RMSProp
5. Adam

All methods use the same dataset, selected features, number of clusters (K=5), and initial centroids to support a fair comparison.

## 6. Evaluation Metrics

- **WCSS:** Measures the sum of squared distances between data points and their assigned centroids. Lower values are better.
- **Silhouette Score:** Measures cluster cohesion and separation. Higher values are better.
- **Calinski-Harabasz Index:** Evaluates the separation between clusters. Higher values are better.
- **Davies-Bouldin Index:** Measures similarity between clusters. Lower values are better.
- **Execution Time:** Measures the time required for optimization.

## 7. Results and Comparison

The performance of the five optimization methods is compared using the evaluation metrics.

<!-- Add the final comparison table here -->

## 8. Visualizations

<!-- Add Elbow Method plot here -->

<!-- Add Cluster Visualization here -->

<!-- Add Loss Comparison plot here -->

<!-- Add Silhouette plots here -->

## 9. Conclusion

The experimental results are used to compare the optimization methods in terms of clustering quality, loss minimization, convergence behavior, and execution time.

The final comparison identifies the optimizer that provides the most suitable clustering performance for this dataset.
