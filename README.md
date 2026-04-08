# A/B Testing Analysis: Optimizing Marketing Promotions

![Analysis](https://img.shields.io/badge/Statistical_Test-Independent_T--Test-blue)

## 📌 Project Overview
A fast-food chain plans to add a new item to its menu but is undecided between three potential marketing campaigns. To identify the most effective strategy, the new item was introduced in several randomly selected markets. Each location used one of three promotions, and sales were tracked over four weeks.

**The Goal:** Evaluate the A/B testing results to determine which promotion drives the highest sales and should be launched nationwide.

---

## 📊 Dataset Description
The analysis is based on the [Fast Food Marketing Campaign A/B Test Dataset](https://www.kaggle.com/datasets/chebotinaa/fast-food-marketing-campaign-ab-test) from Kaggle. 

The dataset contains **548 entries** representing 137 unique store locations:

* **MarketId:** In-house tag for market types.
* **AgeOfStores:** Range of 1–28 years (Mean: 8.5).
* **LocationID:** Unique identifier for each store.
* **Promotion:** The specific campaign tested (1, 2, or 3).
* **Sales in Thousands:** The target metric (Mean: 53.5k).
* **Market Size:** Small, Medium, and Large.
* **Week:** Timeframe of the test (Weeks 1–4).

---

## 🛠️ Methodology
The project followed a structured data science approach:

1.  **Sanity Check:** Examined numerical distributions and categorical counts. Verified that there were no missing values.
2.  **Exploratory Data Analysis (EDA):** Visualized sales distributions across promotions, market sizes, and store ages to check for underlying biases.
3.  **Hypothesis Testing:**
    * **Null Hypothesis ($H_0$):** There is no significant difference in sales between promotions.
    * **Alternative Hypothesis ($H_a$):** There is a significant difference in sales between promotions.
    * **Decision Rule:** Reject $H_0$ if $p < 0.05$.

---

## 🔬 A/B Testing Results

We used **T-Values** (size of difference) and **P-Values** (probability of random chance) to compare the promotions.

| Comparison | T-Value | P-Value | Decision | Conclusion |
| :--- | :--- | :--- | :--- | :--- |
| **1 vs. 2** | `6.4275` | `< 0.001` | **Reject $H_0$** | Promotion 1 is significantly superior. |
| **1 vs. 3** | `1.5560` | `0.1206` | **Fail to Reject $H_0$** | Statistically equivalent. |
| **2 vs. 3** | `-4.8814` | `< 0.001` | **Reject $H_0$** | Promotion 3 is significantly superior. |

### Key Findings:
* **Promotion 1 vs. 2:** With a P-value near zero, Promotion 1 is a clear winner over Promotion 2.
* **Promotion 1 vs. 3:** Although Promotion 1 had higher raw sales, the difference was not statistically significant ($p > 0.05$). They are considered equally effective.
* **Promotion 2 vs. 3:** Promotion 2 is the clear underperformer, showing significantly lower sales than Group 3.

---

## 💡 Final Verdict & Recommendations

### **The Winners: Promotion 1 & 3**
### **The Loser: Promotion 2**

### **Business Recommendations:**
1.  **Terminate Promotion 2:** Discontinue this campaign immediately as it underperforms across all metrics.
2.  **Evaluate ROI:** Since Promotions 1 and 3 are statistically tied, the choice should be based on **cost-efficiency**. If Promotion 3 is cheaper to produce, it is the overall business winner.
3.  **Secondary Factors:** If costs are equal, choose based on operational ease or qualitative customer feedback.
4.  **Rollout:** Deploy the chosen winner (1 or 3) across all markets to maximize revenue.

---
**Tech Stack:** Python, Pandas, Scipy (Stats), Matplotlib, Seaborn.

---
**Installation and Usage:** Before running the notebook, make sure to install all necessary packages using pip.
