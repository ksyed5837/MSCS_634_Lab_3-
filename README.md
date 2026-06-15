# MSCS 634 - Lab 3
## Clustering Analysis Using K-Means and K-Medoids

Kashif Ali Syed

University of Cumberlands

MSCS-630-A01 – Advanced Operating System

Professor Satish Penmatsa


---

## Purpose of the Lab

The purpose of this lab was to explore clustering techniques using the Wine dataset from the Scikit-Learn library. The lab focused on implementing and comparing two clustering algorithms: K-Means and K-Medoids.

The dataset was standardized using z-score normalization before clustering to ensure that all features contributed equally to the distance calculations. Both algorithms were evaluated using clustering performance metrics and visualized using Principal Component Analysis (PCA).

---

## Dataset Information

The Wine dataset contains:

- 178 wine samples
- 13 numerical features
- 3 wine classes

The dataset was loaded from the sklearn.datasets package.

---

## Clustering Methods

### K-Means

K-Means clustering was implemented with:

- Number of clusters (k) = 3
- Random state = 42

### K-Medoids

K-Medoids clustering was implemented with:

- Number of clusters (k) = 3
- Random state = 42

---

## Performance Results

| Algorithm | Silhouette Score | Adjusted Rand Index |
|------------|------------|------------|
| K-Means | 0.2849 | 0.8975 |
| K-Medoids | 0.1548 | 0.3413 |

---

## Key Insights

The K-Means algorithm produced better clustering results than K-Medoids for the Wine dataset.

Key observations include:

- K-Means achieved a higher Silhouette Score, indicating better cluster separation.
- K-Means achieved a significantly higher Adjusted Rand Index, showing strong agreement with the actual wine classes.
- The PCA visualization showed more distinct clusters for K-Means.
- K-Medoids produced overlapping clusters and lower performance metrics.

Overall, K-Means was more effective for this dataset.

---

## Challenges and Decisions

One challenge encountered during the lab was that the scikit-learn-extra package required for K-Medoids was not compatible with the installed Python version. To address this issue, a custom K-Medoids implementation was created using pairwise distance calculations.

Another important decision was to standardize the dataset before clustering. Since the Wine dataset contains features with different scales, normalization was necessary to ensure fair distance calculations.

---

## Conclusion

The lab demonstrated how clustering algorithms can be applied to discover patterns in data. Based on the evaluation metrics and visual analysis, K-Means outperformed K-Medoids on the Wine dataset and provided clusters that closely matched the actual class labels.
