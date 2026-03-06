# Airline Customer Segmentation: K-Means & DBSCAN

This project focuses on identifying passenger segments for **East-West Airlines** using unsupervised machine learning. By clustering customers based on their flying patterns and frequent flyer rewards usage, the airline can tailor its marketing strategies and loyalty programs.

## 📁 Project Structure
* `Clustering_Analysis.ipynb`: The main notebook containing data cleaning, feature engineering, and clustering models.
* `EastWestAirlines.xlsx - data.csv`: Dataset containing 3,999 records of customer frequent flyer activity.
* `EastWestAirlines.xlsx - Description.csv`: Detailed documentation of the features (miles earned, credit card usage, etc.).

## 📊 Dataset Highlights
The analysis processes 12 key features, including:
* **Balance**: Number of miles eligible for award travel.
* **Qual_miles**: Miles counted as qualifying for Topflight status.
* **cc1_miles, cc2_miles, cc3_miles**: Miles earned with different types of airline credit cards.
* **Bonus_miles**: Miles earned from non-flight bonus transactions.
* **Days_since_enroll**: Number of days since the customer joined the program.
* **Award?**: Whether the person had an award flight or not.

## 🚀 Machine Learning Pipeline

1. **Exploratory Data Analysis (EDA)**: Visualized feature distributions and correlations to understand customer behavior patterns.
2. **Feature Scaling**: Implemented `StandardScaler` to normalize features, ensuring that variables with large ranges (like `Balance`) do not dominate the distance metrics.
3. **Clustering Algorithms**:
   * **K-Means Clustering**: Utilized the **Elbow Method** (WCSS) to determine the optimal number of clusters ($k=4$).
   * **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**: Applied to identify dense clusters and isolate outliers/noise in the passenger data.
4. **Dimensionality Reduction**: Used **PCA (Principal Component Analysis)** to reduce the 12D data into 2D for intuitive visual validation of the clusters.

## 🛠️ Requirements
To run this project, you will need:
* Python 3.x
* Pandas, NumPy
* Scikit-Learn
* Matplotlib, Seaborn

```bash
pip install pandas scikit-learn matplotlib seaborn
