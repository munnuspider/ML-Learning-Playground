# ML-Learning-Playground
Everything I've learned so far regarding ML including my minor projects such as House Price Predictor and Iris species assignment. 

## Minor Projects:
# Iris Assignment:
An end to end ML classification project that predicts the specific species of an Iris flower (Setosa, Versicolor and Virginia) based on its physical characteristics such as sepal length, sepal width, petal length and petal width.

Tech Stack and Key Features:
-EDA with seaborn and matplotlib to visualise key feature correlations and distinct species clusters.
-Used sci-kit learn to to train and compare multi-class classification algorithms using Logistic Regression.
-Preprocessing: Pipeline includes feature scaling with StandardScaler and train-test splitting to ensure robust evaluation without data leakage.

# House Price Predictor
A predictive regression project designed to estimate real estate market values. This model analyses residential housing data—factoring in critical variables like property size, location metrics, number of rooms, and build year—to accurately forecast house sale prices.

Tech Stack & Key Features:
-Feature Engineering: Handled missing data, managed multi-collinearity, and applied transformation techniques (like log transformations) to fix highly skewed numerical distributions.
-Encoding & Scaling: Implemented OneHotEncoding for categorical variables (neighborhoods, building types) and scaled features for optimal model performance.
-Model Pipeline: Built and tuned regression model (Linear Regression) using scikit-learn, evaluating success via Mean Absolute Error (MAE) and R2 scores.

## SmartCart Customer Clustering

An unsupervised ML project that segments 2,240 supermarket customers into distinct groups based on demographics, income and purchasing behaviour, so each group can be targeted with the right marketing strategy.

**Tech Stack & Key Features:**
- **Feature Engineering:** Created `Age`, `Customer_Tenure_Days`, `Total_Spending` and `Total_Children`. Grouped `Education` into 3 levels and `Marital_Status` into a simple `Living_With` (Partner/Alone) feature. Filled missing `Income` values with the median.
- **Outlier Removal:** Used pair plots to spot and remove extreme values (Age 90 or over, Income of 600,000 or more).
- **Encoding & Scaling:** Applied OneHotEncoder to categorical features and StandardScaler to all features before clustering.
- **Dimensionality Reduction:** Reduced the data to 3 components with PCA and visualised the clusters in 3D.
- **Choosing K:** Used the Elbow Method (with `KneeLocator`) alongside Silhouette Scores, which both pointed to **K = 4**.
- **Model Comparison:** Compared K-Means with Agglomerative (Ward) Clustering, and went with Agglomerative because its clusters were more clearly separated.

**Customer Segments:**

| Cluster | Profile | Suggested Strategy |
|---|---|---|
| 0 | Family Shoppers | Coupons and discounts |
| 1 | High spenders with partners | Loyalty programmes |
| 2 | Digital Browsers (low income, low spending) | Sales and heavy discounts |
| 3 | High income, high spending singles (best campaign response) | Premium and personalised services |

Clusters 1 and 3 form the **Premium tier** (high income, high spending, fewer children, mostly offline purchases). Clusters 0 and 2 are the **price-sensitive tier**.

**Tools:** Python, pandas, seaborn, matplotlib, scikit-learn, kneed
