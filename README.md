# Customer Segmentation for Credit Card Users

## 📌 Project Overview
Customer segmentation is the practice of dividing a customer base into groups of individuals that are similar in specific ways relevant to marketing, such as spending habits, credit utilization, and payment behaviors. For this project, the focus is on **financial behaviors**.

### Key Objectives:
* **Data Quality Assessment:** Handle missing records and analyze structural feature distributions.
* **Feature Engineering & Transformation:** Manage highly skewed financial data distributions without losing valuable outlier data.
* **Dimensionality Reduction:** Utilize t-SNE to inspect high-dimensional feature distributions and visually estimate structural cluster counts.
* **Probabilistic Clustering:** Implement a **Gaussian Mixture Model (GMM)** to assign customers to behavioral groups based on soft-clustering principles.

---

## 📊 Dataset Description
The project utilizes the `CC GENERAL.csv` dataset, which contains the usage behavior of approximately 9,000 active credit card holders.


---

## 🛠️ Pipeline Architecture

### 1. Data Cleaning & Imputation
* Dropped `CUST_ID` as it serves as a unique identifier providing no statistical value.
* **Missing Value Handling:** 
    * For records where `PAYMENTS == 0` and `MINIMUM_PAYMENTS` was missing, values were imputed with `0`.
    * Remaining missing records in `MINIMUM_PAYMENTS` and `CREDIT_LIMIT` were imputed using their respective **median values** to maintain distribution safety against extreme outliers.

### 2. Exploratory Data Analysis (EDA)
* **Correlation Analysis:** A comprehensive heatmap was built to detect linear dependencies across features (e.g., strong relationships between `PURCHASES` and `ONEOFF_PURCHASES`).
* **Outlier Treatment:** Boxplot analysis revealed significant long-tail distributions. **Outliers were retained** intentionally because in credit card profiling, extreme spenders and high-balance accounts often represent the most profitable customer segments.
* **Feature Transformation:** Applied a log-transformation, across all heavily skewed monetary and transaction frequency features to stabilize variance and normalize distributions before clustering.

### 3. Dimensionality Reduction (t-SNE)
Standardized data was passed through **t-Distributed Stochastic Neighbor Embedding (t-SNE)**. Visualizing the two-dimensional embedding space suggested an underlying structural distribution corresponding to approximately **7 distinct behavioral clusters**.




### 4. Cluster Modeling (Gaussian Mixture Models)
Instead of traditional hard-clustering algorithms like K-Means, a **Gaussian Mixture Model (GMM)** was trained with 7 components. GMM provides a probabilistic framework that handles elliptical cluster shapes more effectively than distance-based alternatives.



## 👥 Deep-Dive Cluster Profiles & Business Personas

Based on the Gaussian Mixture Model results and downstream statistical profiling, the credit card user base is divided into 7 distinct behavioral segments:

> ### 🔹 Cluster 0: The Balanced Borrowers
* **Behavior:** Moderate balance and credit limit with a heavy reliance on cash advances rather than purchases.
* **Business Insight:** These customers likely use the card for emergency cash or specific bills rather than daily shopping.

> ### 🔹 Cluster 1: High-Engagement Borrowers *(The Most Profitable)*
* **Behavior:** Highest average balance and highest credit limit. They exhibit moderate purchase activity but also the highest cash advance usage and highest payments.
* **Business Insight:** These are high-income users who utilize all aspects of the card. They are highly profitable for the bank due to carrying large balances.

> ### 🔹 Cluster 2: Premium Shoppers
* **Behavior:** High credit limits and the highest overall purchase volume, paired with very low cash advance usage.
* **Business Insight:** These are "ideal" retail customers. They use the card primarily for transactions and shopping, likely to accumulate loyalty rewards or points.

> ### 🔹 Cluster 3: Mid-Tier Transactors
* **Behavior:** Below-average balances and near-zero cash advances, with moderate purchase activity relative to their credit limit.
* **Business Insight:** Stable, low-risk customers who use the card consistently for smaller, regular purchases but avoid carrying heavy debt.

> ### 🔹 Cluster 4: Cash Borrowers *(Emergency Users)*
* **Behavior:** High balance relative to a moderate credit limit, with significant cash advance activity and very low purchases.
* **Business Insight:** These customers may be experiencing financial strain, using the credit card as a primary source of liquid cash. They represent a higher credit risk for the bank.

> ### 🔹 Cluster 5: The Loyal Mid-Range
* **Behavior:** Balanced profile with a steady mix of regular purchases and consistent payments.
* **Business Insight:** General-purpose users. They are well-rounded and represent the baseline "average", reliable customer segment within the dataset.

> ### 🔹 Cluster 6: Low-Usage *(Inactive)*
* **Behavior:** Lowest across almost all metrics: lowest balance, lowest purchases, and lowest credit limit.
* **Business Insight:** These are likely entry-level accounts or accounts where customers have stopped actively using the card. They serve as prime candidates for targeted win-back and re-engagement campaigns.

---

## 💻 Tech Stack
* **Language:** Python
* **Environment:** Google Colab / Jupyter Notebooks
* **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
