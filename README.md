# Mall Customer Segmentation Using K-Means Optimization

## 1. Introduction

This project applies K-Means clustering to segment mall customers based on their annual income and spending score.

Five optimization methods were implemented to optimize the clustering process and compare their performance using different evaluation metrics.

## 2. Project Objectives

- Apply K-Means clustering using different optimization methods.
- Compare the performance of five optimizers.
- Evaluate clustering quality using different evaluation metrics.
- Analyze the effect of optimization methods on clustering results.
- Identify the optimizer that achieves the best clustering performance.

## 3. Dataset Description

The project uses the Mall Customers dataset, which contains 200 customer records and five original features.

The dataset includes:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

For clustering, two features were selected:

- Annual Income (k$)
- Spending Score (1-100)

## 4. Data Preprocessing

The following preprocessing steps were performed:

- Checked for missing values.
- Checked for duplicate records.
- Removed the CustomerID column because it is an identifier.
- Selected Annual Income and Spending Score for clustering.
- Applied StandardScaler to scale the selected features.

The final dataset contains 200 records and 2 scaled features.

## 5. K-Means Clustering Configuration

The number of clusters was set to **K = 5**.

The same dataset, selected features, number of clusters, and initial centroids were used across the experiments to support a fair comparison.

A custom WCSS loss function was implemented to measure clustering error.

## 6. Optimization Methods

Five optimization methods were implemented:

1. **Gradient Descent (GD):** Updates cluster centroids using the calculated gradient over the complete dataset.
2. **Stochastic Gradient Descent (SGD):** Updates centroids using individual data points.
3. **Mini-Batch Gradient Descent:** Updates centroids using small batches of data.
4. **RMSProp:** Adjusts the learning rate using a moving average of squared gradients.
5. **Adam:** Combines momentum and adaptive learning rates to update centroids.

All methods were trained for 100 epochs.

## 7. Evaluation Metrics

The models were evaluated using the following metrics:

- **WCSS (Inertia):** Measures the sum of squared distances between data points and their assigned centroids. Lower values indicate more compact clusters.
- **Silhouette Score:** Measures how well data points fit within their assigned clusters compared to other clusters. Higher values indicate better separation.
- **Calinski-Harabasz Index:** Evaluates cluster compactness and separation. Higher values are better.
- **Davies-Bouldin Index:** Measures similarity between clusters. Lower values are better.
- **Execution Time:** Measures the time required to complete training.

## 8. Results and Comparison

The following table summarizes the results obtained from the five optimization methods.

| Optimizer | WCSS | Silhouette | Calinski-Harabasz | Davies-Bouldin | Epochs | Time (s) |
|---|---:|---:|---:|---:|---:|---:|
| GD | 66.6128 | 0.5539 | 248.6019 | 0.5708 | 100 | ~0.04 |
| SGD | 98.8090 | 0.4622 | 148.6031 | 0.7440 | 100 | 0.2996 |
| Mini-Batch GD | 65.9308 | 0.5547 | 248.6493 | 0.5722 | 100 | 0.1123 |
| RMSProp | 129.3030 | 0.3850 | 104.5551 | 0.8710 | 100 | 0.0388 |
| Adam | 134.6056 | 0.3526 | 98.0404 | 0.9054 | 100 | 0.0354 |

### Results Discussion

Mini-Batch GD achieved the lowest WCSS value and the highest Silhouette Score and Calinski-Harabasz Index among the tested methods.

GD also achieved competitive results, with performance close to Mini-Batch GD.

SGD showed different results across repeated runs because of random data shuffling. Mini-Batch GD also showed small variations between runs.


her WCSS values and lower Silhouette Scores i<img width="780" height="547" 
n these experiments.

## 9. Visualizations

### 9.1 Loss Visualization

![GD Loss](images/gd_loss.png)
<img width="695" height="470" alt="GD2" src="https://github.com/user-attachments/assets/d8ed73d8-0fed-4a19-9583-22e85b8a1354" />


![SGD Loss](images/sgd_loss.png)
<img width="695" height="470" alt="SGDLOSS" src="https://github.com/user-attachments/assets/1fb1dd19-49e2-4681-a478-139936b69973" />


![Mini-Batch GD Loss](images/minibatch_loss.png)
<img width="695" height="470" alt="MINIBATCH-LOSS" src="https://github.com/user-attachments/assets/8e320425-5770-43b9-b450-b38368768536" />

![RMSProp Loss](images/rmsprop_loss.png)
<img width="695" height="470" alt="RMSLOSS,png" src="https://github.com/user-attachments/assets/160a4be6-9627-4e42-ac78-1990be25b31c" />


![Uploading ADAMLOS.png…]()
<img width="695" height="470" alt="ADAMLOS" src="https://github.com/user-attachments/assets/9bf0c987-a49f-467c-be1d-5a0fe176626a" />



### 9.2 Cluster Visualization

![GD Clusters](images/gd_clusters.png)
<img width="780" height="547" alt="GD1CLUS" src="https://github.com/user-attachments/assets/035d4c8f-7824-430f-8f6c-8b0e481d2c0c" />

![SGD Clusters](images/sgd_clusters.png)
<img width="750" height="547" alt="SGDCLUS" src="https://github.com/user-attachments/assets/af973b10-2f99-48db-91a4-6e9acb481d41" />

![Mini-Batch GD Clusters](images/minibatch_clusters.png)
<img width="750" height="547" alt="MINIBATCHCLUST" src="https://github.com/user-attachments/assets/45dbacd1-aea3-4844-a14e-3b5342287156" />

![RMSProp Clusters](images/rmsprop_clusters.png)
<img width="750" height="547" alt="RMSCLUS" src="https://github.com/user-attachments/assets/0184d76a-f517-4bed-b965-a7be2d2313bd" />

![Adam Clusters](images/adam_clusters.png)
<img width="750" height="547" alt="ADAMCCLUS" src="https://github.com/user-attachments/assets/6af463b4-2883-4d4b-8e9d-90befe3e7859" />

## 10. Conclusion

This project compared five optimization methods for K-Means clustering using the Mall Customers dataset.

The results showed that Mini-Batch GD achieved the best overall clustering quality based on WCSS, Silhouette Score, and Calinski-Harabasz Index.

GD also achieved competitive clustering performance. The experiments demonstrate that the choice of optimization method affects clustering quality, convergence behavior, and execution time.
