# SomniCare – Sleep Health Analysis and Prediction

## Project Overview

SomniCare merupakan proyek akademik Sains Data yang bertujuan menganalisis karakteristik kesehatan tidur dan mengelompokkan tingkat risiko berdasarkan kondisi fisiologis serta pola hidup individu.

Proyek ini menggabungkan metode unsupervised learning menggunakan K-Means Clustering dan supervised learning menggunakan Decision Tree Classification, serta mengimplementasikan model ke dalam aplikasi berbasis Streamlit.

## Project Objectives

- Melakukan pengolahan dan analisis data kesehatan tidur.
- Mengelompokkan data menggunakan K-Means Clustering.
- Mengembangkan model klasifikasi menggunakan Decision Tree.
- Mengevaluasi performa model dan menganalisis feature importance.
- Mengimplementasikan model ke dalam aplikasi SomniCare.

## Dataset

- Dataset: Sleep Health and Lifestyle Dataset
- Source: Kaggle
- Total records: 374
- Selected features: 10
- Training data: 299 records
- Testing data: 75 records

### Input Features

- Gender
- Age
- Sleep Duration
- Quality of Sleep
- Physical Activity Level
- Stress Level
- Heart Rate
- Daily Steps
- Systolic Blood Pressure
- Diastolic Blood Pressure

## Methodology

1. Data Collection
2. Missing Value and Duplicate Checking
3. Blood Pressure Transformation
4. Label Encoding
5. Feature Selection
6. Data Standardization
7. K-Means Clustering
8. Cluster Labeling
9. Data Splitting
10. Decision Tree Classification
11. Model Evaluation
12. Feature Importance Analysis
13. Streamlit Deployment

## K-Means Clustering

- Number of clusters: 3
- Distance metric: Euclidean Distance
- Standardization: StandardScaler
- Cluster evaluation: Elbow Method and Silhouette Score
- Number of iterations: 5
- Silhouette Score: 0.2273

### Cluster Labels

| Cluster | Category |
|---|---|
| Cluster 1 | Moderate Risk |
| Cluster 2 | Normal |
| Cluster 3 | High Risk |

## Decision Tree Classification

- Algorithm: Decision Tree Classifier
- Criterion: Gini Impurity
- Training and testing split: 80:20
- Data splitting: Stratified sampling

## Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 96.00% |
| Precision (Weighted) | 96.41% |
| Recall (Weighted) | 96.00% |
| F1-Score (Weighted) | 96.11% |

The model correctly classified 72 out of 75 test samples based on the cluster-generated labels.

## Confusion Matrix

| Actual / Predicted | Normal | Moderate Risk | High Risk |
|---|---:|---:|---:|
| Normal | 52 | 2 | 0 |
| Moderate Risk | 0 | 16 | 1 |
| High Risk | 0 | 0 | 4 |

## Feature Importance

| Feature | Importance |
|---|---:|
| Stress Level | 43.10% |
| Diastolic | 27.39% |
| Heart Rate | 23.29% |
| Age | 3.59% |
| Gender | 1.51% |
| Sleep Duration | 1.12% |

Stress Level was the most influential feature in the trained Decision Tree model.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Streamlit

## System Architecture

Dataset → Preprocessing → K-Means Clustering → Cluster Labeling → Decision Tree → Streamlit Application

## Project Limitations

The classification labels were generated through K-Means Clustering rather than independently verified clinical diagnoses.

The Silhouette Score indicates limited separation between clusters. Clustering was also performed before the classification train-test split, which limits the independence of the evaluation.

The reported classification accuracy reflects agreement with cluster-generated labels, not clinically validated diagnostic accuracy.

SomniCare is an academic prototype and is not intended for medical diagnosis.

## Academic Information

- University: Universitas Teknologi Yogyakarta
- Study Program: Data Science
- Course: Pemodelan dan Simulasi Sains Data
- Project Type: Academic Project

## Portfolio

Nur Salsabiyla Arzi

[LinkedIn](https://www.linkedin.com/in/nur-salsabiyla-arzi-600b76390/)

## Repository Status

This repository presents academic project documentation and previously reported experimental results.

The original dataset, trained model, and complete source code are not currently included.
