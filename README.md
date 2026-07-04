# machine-learning-model-minor-project-2
# Customer Segmentation using K-Means Clustering

## 📌 Project Overview

Customer segmentation is one of the most widely used applications of unsupervised machine learning. It helps businesses group customers with similar purchasing behavior, enabling personalized marketing strategies and better decision-making.

In this project, the K-Means Clustering algorithm is used to segment customers based on demographic and spending-related features.

---

## 🎯 Problem Statement

The objective of this project is to group customers into different clusters based on their demographic and spending characteristics using the K-Means clustering algorithm.

Since the dataset does not contain predefined labels, this is an **Unsupervised Machine Learning** problem.

---

## 📂 Dataset

* **Dataset Name:** Mall Customer Segmentation Dataset
* **Source:** Kaggle
* **Dataset Link:** https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

### Dataset Features

* CustomerID
* Gender
* Age
* Annual Income (k$)
* Spending Score (1-100)

---

## 🛠 Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Pickle

---

## 📊 Data Preprocessing

The following preprocessing steps were performed:

* Checked dataset information
* Verified missing values
* Checked duplicate records
* One-Hot Encoding for Gender
* Removed CustomerID
* Feature Scaling using StandardScaler

---

## 📈 Exploratory Data Analysis (EDA)

EDA was performed using:

* Gender Distribution
* Age Distribution
* Annual Income Distribution
* Spending Score Distribution
* Income vs Spending Scatter Plot

The analysis helped understand customer demographics and spending behavior before clustering.

---

## 🤖 Machine Learning Model

* K-Means Clustering

---

## 📉 Finding the Optimal Number of Clusters

The **Elbow Method** was used to determine the optimal number of clusters.

The elbow point was observed at **K = 5**, therefore **5 clusters** were selected for K-Means clustering.

---

## 📊 Model Evaluation

The clustering model was evaluated using the **Silhouette Score**, which measures the quality of clustering by calculating how similar a customer is to its own cluster compared to other clusters.

---

## 💾 Saved Files

* kmeans_model.pkl
* scaler.pkl

---

## 📁 Project Structure

```text
Customer-Segmentation-KMeans/

├── data/
│   └── Mall_Customers.csv
│
├── notebook/
│   └── Customer_Segmentation.ipynb
│
├── model/
│   ├── kmeans_model.pkl
│   └── scaler.pkl
│
├── README.md
│
└── report.pdf
```

---

## 🚀 Future Improvements

* Compare K-Means with DBSCAN and Hierarchical Clustering
* Use PCA for dimensionality reduction and visualization
* Perform hyperparameter tuning
* Deploy the clustering model as a web application

---

## 👨‍💻 Author

**Aayush**

Minor Project 2 – Unsupervised Machine Learning
