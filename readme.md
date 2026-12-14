# Presentation Outline: Credit Card Spending Analysis in India

*(Copy each slide section into PowerPoint/Google Slides or render directly using Marp)*

---

## Slide 1: Title Slide

* **Title:** Credit Card Transactions Analysis & Predictive Modeling in India
* **Subtitle:** Exploratory Data Analysis & Regression Benchmarking (2013–2015)
* **Presenter:** \[Your Name\]
* **Tech Stack:** Python | Pandas | Seaborn | Scikit-Learn

---

## Slide 2: Project Objectives & Dataset

* **Objective:** Analyze consumer credit card spending patterns across Indian cities and evaluate machine learning models for transaction amount prediction.
* **Dataset Snapshot:**
  * **Volume:** 26,052 transactions (Zero missing values)
  * **Date Range:** October 2013 – May 2015
  * **Dimensions:** City, Date, Card Type (4 tiers), Expense Type (6 categories), Gender, and Amount (INR).

---

## Slide 3: Data Cleaning & Feature Engineering

* **Data Hygiene:**
  * Standardized column names and removed redundant index columns.
  * Cleaned city labels (removed `", India"` suffix).
* **Feature Extraction:**
  * Parsed dates into `Transaction_Year` and `Transaction_Month`.
  * Grouped cities outside the **Top 10** into `"Other"` to reduce noise.
  * Applied **One-Hot Encoding** (`drop_first=True`) $\rightarrow$ **21 ML-ready features**.

---

## Slide 4: Geographic Insights — Top Spending Cities

* **The "Big Four" Dominance:**
  1. **Greater Mumbai:** ₹576.75M
  2. **Bengaluru:** ₹572.33M
  3. **Ahmedabad:** ₹567.79M
  4. **Delhi:** ₹556.93M
  5. **Kolkata:** ₹115.47M
* **Key Takeaway:** The top 4 cities generate nearly equal total revenue and outperform the 5th city by nearly **5x**.
* *(Visual: Insert Top 5 Cities Bar Plot)*

---

## Slide 5: Spending Behavior by Category & Card Tier

* **Expense Categories:**
  * `Bills` record the highest average transaction amount (\~₹165k).
  * `Food`, `Grocery`, `Fuel`, `Entertainment`, and `Travel` average \~₹150k.
* **Card Tiers (`Silver`, `Gold`, `Platinum`, `Signature`):**
  * Average transaction sizes remain consistent across all card tiers.
* **Distribution:**
  * Majority of transactions fall between ₹1k and ₹300k, with a right-skewed tail up to ₹1M.
* *(Visual: Insert Exp_Type Bar Plot & Amount Histogram)*

---

## Slide 6: Machine Learning Methodology

* **Train-Test Split:** 80% Training (20,841 rows) / 20% Testing (5,211 rows).
* **Models Evaluated:**
  1. **Linear Regression** (Baseline parametric model)
  2. **Decision Tree Regressor** (`max_depth=5`, non-linear rule-based model)
  3. **Support Vector Regressor (SVR)** (RBF kernel)
* **Evaluation Metric:** $R^2$ Score (Variance Explained).

---

## Slide 7: Model Performance & Results

| Model | $R^2$ Score | Key Observation |
| :--- | :---: | :--- |
| **Linear Regression** | **1.53%** | Best performance; captures minor category baselines |
| **Decision Tree (Depth 5)** | **0.60%** | Limited by high target variance within leaf nodes |
| **SVR (Default)** | **-0.06%** | Affected by unscaled `Year` vs. binary features |

* **Diagnostic Insight:** Low $R^2$ confirms that transaction metadata (`City`, `Gender`, `Card Type`) alone cannot predict exact swipe amounts due to wide spending variance within every category.

---

## Slide 8: Conclusion & Future Roadmap

* **Summary:**
  * Metro hubs (Mumbai, Bengaluru, Ahmedabad, Delhi) drive the bulk of credit card volume.
  * Spending behavior is stable across years and card types.
* **Next Steps:**
  * Apply `StandardScaler` to improve SVR convergence.
  * Test ensemble methods (**XGBoost / Random Forest**) and log-transform the target variable.
  * Pivot to **aggregated time-series forecasting** (monthly city spend) or **high-value transaction classification**.