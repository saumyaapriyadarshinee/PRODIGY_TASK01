Customer Segmentation using K-Means Clustering
This project implements customer segmentation using the K-Means Clustering algorithm. By analyzing customer data from a mall, we identify distinct groups of customers based on their age, annual income, and spending score. This analysis helps in understanding customer behavior and developing targeted marketing strategies.

📌 Project Overview
Customer segmentation is the process of dividing a customer base into groups of individuals that share similar characteristics. In this project, we explore the "Mall Customers" dataset and apply Unsupervised Machine Learning to find hidden patterns.

Key Objectives:

Perform Exploratory Data Analysis (EDA) to understand data distributions and correlations.

Determine the optimal number of clusters using the Elbow Method.

Apply K-Means Clustering on different combinations of features:

Age vs. Spending Score

Annual Income vs. Spending Score

Age vs. Annual Income vs. Spending Score (3D)

Visualize the clusters using Matplotlib, Seaborn, and Plotly.

📂 Dataset
The dataset used is the Mall Customer Segmentation Data. It contains the following fields:

CustomerID: Unique ID assigned to the customer.

Gender: Gender of the customer.

Age: Age of the customer.

Annual Income (k$): Annual Income of the customer.

Spending Score (1-100): Score assigned by the mall based on customer behavior and spending nature.

Note: The dataset file is expected to be named Mall_Customers.csv.

🛠️ Technologies Used
Python 3.x

Pandas: Data manipulation and analysis.

NumPy: Numerical operations.

Matplotlib & Seaborn: 2D Data visualization.

Plotly: Interactive 3D visualization.

Scikit-learn: Machine Learning (K-Means).

📊 Methodology
Data Preprocessing: Loading data, checking for null values, and understanding statistical properties.

Exploratory Data Analysis (EDA):

Distribution plots for Age, Income, and Spending Score.

Correlation Matrix heatmap.

Pairplots to observe relationships between variables based on Gender.

Clustering Analysis:

Elbow Method: Used to find the optimal value of k (number of clusters) by minimizing the Within-Cluster Sum of Square (WCSS).

2D Clustering: Segmenting based on Income vs. Spending Score.

3D Clustering: Segmenting based on Age, Income, and Spending Score simultaneously.

Model Export: The final dataframe with assigned cluster labels is saved as segmented_customers.csv.

📈 Results
The project successfully identifies distinct customer segments. For example, in the Income vs. Spending Score analysis, 5 distinct clusters are usually observed:

Low Income, Low Spending

Low Income, High Spending

Medium Income, Medium Spending

High Income, Low Spending

High Income, High Spending
