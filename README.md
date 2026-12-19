# oibsip-dataanalytics-l1-task2-customersegmentation-snehaR
Customer segmentation on the UCI Online Retail dataset using RFM analysis and K-Means clustering, identifying four customer segments with targeted marketing recommendations.

# Customer Segmentation Analysis (RFM + K-Means)

**Internship:** Oasis Infobyte (OIBSIP) | **Track:** Data Analytics | **Level 1, Task 2**
**Author:** Sneha R

## Objective
Segment an e-commerce company's customers by purchasing behaviour using RFM
analysis and K-Means clustering, so that marketing can be targeted to each group.

## Dataset
- **Name:** Online Retail (UCI Machine Learning Repository)
- **Link:** https://archive.ics.uci.edu/dataset/352/online-retail
- **Citation:** Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning
  Repository. https://doi.org/10.24432/C5BW33
- **License:** CC BY 4.0
- **Content:** transactions of a UK-based online retailer from 01/12/2010 to
  09/12/2011 (541,909 rows, 8 columns)
- The data is not stored in this repo. The notebook downloads it automatically
  using the `ucimlrepo` package.

## Tech Stack
Python, pandas, numpy, scikit-learn (KMeans, StandardScaler), matplotlib,
seaborn, Jupyter Notebook (Google Colab)

## Approach
1. **Cleaning:** removed 135,080 rows with no CustomerID, 5,225 duplicates,
   8,872 cancellations (invoices starting with "C") and 40 rows with a
   non-positive quantity or price. This left 392,692 rows and 4,338 customers.
2. **Descriptive statistics:**
   - Average purchase value: 479.56 per order (median 302.57)
   - Average purchase frequency: 4.27 orders per customer
   - Customer lifetime value (average spend per customer): 2,048.69
     (median 668.57, about 167 per customer per month)
3. **Feature selection (RFM):** Recency (days since last purchase), Frequency
   (number of orders) and Monetary (total spend).
4. **Standardisation:** all three features are right-skewed (skewness 1.25,
   12.07 and 19.34), so a log transform was applied before StandardScaler.
5. **Choosing K:** elbow method cross-checked with silhouette score. K = 4 was
   chosen. Inertia falls from 4,869 (K=3) to 3,939 (K=4) and the curve flattens
   gradually afterwards. K = 2 has the highest silhouette (0.43) but only
   splits customers into two broad groups, while K = 3 and K = 4 score the
   same (0.34) and K = 4 gives four distinct, actionable segments.
6. **K-Means clustering** and visualisation with three scatter plots
   (Recency vs Frequency, Frequency vs Monetary, Recency vs Monetary).
7. **Cluster profiling** and a bar chart of customers per segment.
8. **Marketing recommendations** for each segment.

## Results

| Segment | Customers | % of Customers | % of Revenue | Avg Recency (days) | Avg Orders | Avg Spend |
|---|---|---|---|---|---|---|
| Champions | 713 | 16.4% | 64.9% | 12.2 | 13.8 | 8,088 |
| At-Risk Loyalists | 1,166 | 26.9% | 23.6% | 71.6 | 4.1 | 1,802 |
| Active Regulars | 837 | 19.3% | 5.2% | 17.7 | 2.2 | 557 |
| Lost / Hibernating | 1,622 | 37.4% | 6.2% | 181.5 | 1.3 | 341 |

**Key insight:** Champions are only 16.4% of customers but generate 64.9% of
revenue. The largest segment, Lost / Hibernating (37.4% of customers), generates
only 6.2% of revenue.

## Marketing Recommendations
- **Champions:** reward and retain with a VIP programme, early access and
  referral incentives. Do not discount, since they already buy.
- **At-Risk Loyalists:** send personalised "we miss you" offers on products
  they bought before. This group holds the most recoverable revenue.
- **Active Regulars:** cross-sell and bundle offers, plus a free-shipping
  threshold above their average order, to raise order value.
- **Lost / Hibernating:** run one low-cost automated reactivation campaign,
  then stop spending budget on those who do not respond.

## Limitations
RFM uses only transaction behaviour (no demographics), the data covers about
one year, many customers may be wholesalers whose behaviour differs from retail
shoppers, and K-Means depends on the chosen K and assumes roughly spherical
clusters.

## How to Run
1. Open `DataAnalytics_L1_Task2_CustomerSegmentation.ipynb` in Google Colab
   or Jupyter
2. Run all cells (the dataset downloads automatically, so an internet
   connection is required)

## Files
- `DataAnalytics_L1_Task2_CustomerSegmentation.ipynb`: full analysis
- `customer_segments.csv`: each customer with RFM values and segment
- `screenshots/`: key charts
