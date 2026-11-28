# Canopy Customer Segments

Pipeline that groups Canopy customers by purchasing behavior with k-means, describes each group, and explains the groups with a shallow decision tree. Apache Airflow orchestrates the pipeline in a GitHub Codespace.

## Repository

| Path | Contents |
|---|---|
| `data/canopy_customers.csv` | 1,500 customers, 7 prepared features |
| `src/segments.py` | Functions for scaling, clustering, profiles, and the surrogate tree |
| `dags/canopy_segments.py` | Airflow DAG |
| `notebooks/development.ipynb` | Environment check, function tests, and experiments |
| `output/` | Files the DAG writes |
| `docs/graph_view.png` | Screenshot of a successful run in the Graph view |
| `tools/package_submission.py` | Creates the submission zip |

## Start

1. Open a codespace on this repository: **Code > Codespaces > Create codespace on main**. The first build installs Airflow and Jupyter and takes several minutes.
2. Open `notebooks/development.ipynb` and run **Step 0: Verify the Environment**.
3. To run the pipeline, start Airflow with `bash start_airflow.sh`, open port 8080 from the **Ports** tab, unpause **canopy_segments**, and trigger the DAG.

## Submit

Commit and push all work, then run `python tools/package_submission.py` and submit `canopy_segments_submission.zip` with the repository link.

---

## Results

*Complete each section. Use the numbers in the output files.*

### Number of Clusters

Chosen k: 5

Justification (elbow method, silhouette score, and the meaning of the groups): 

Average distance to center decreased from 0.3151 at k = 4 to 0.2572 at k = 5, then improved only slightly to 0.2501 at k = 6 and 0.2449 at k = 7. This supports an elbow at k = 5. The silhouette score also peaked at k = 5 (0.5052), compared with 0.4445, 0.4311, and .3818 for k = 4, 6, and 7 respectively.

The five groups distinguish customers by return behavior, discount use, purchasing frequency and value, inactivity, and tenure.
 

### Cluster Descriptions

| Cluster | Customers | Description | Proposed name |
|---|---|---|---|
| 0|299 |Average 5.94 orders per year at $69.88 per order, purchases across 1.05 categories, and the highest return rate (25%). |High-return shoppers|
| 1 | 348 | Average 8.93 orders per year at $34.89 per order; 75% of orders use discounts, and purchases span 4.05 categories. | Discount-focused shoppers |
| 2 | 300 | Highest purchasing frequency (13.92 orders per year), highest average order value ($96.78), broadest category coverage (6.06), and a low return rate (4%). | Frequent high-value shoppers |
| 3 | 298 | Average only 2.02 orders per year and 307.76 days since the last order, despite 38.80 months of tenure. | Inactive established customers |
| 4 | 255 | Shortest average tenure (3.41 months), with 15.99 days since the last order and a 5% return rate. | New customers |



### Surrogate Tree

Chosen depth: 4

Justification (agreement with the clusters and readability of the rules):
Depth 3 agreed with k-means for 82.2% of customers and had 8 leaves.
Depth 4 increased agreement to 98.33% and had 13 leaves.
Mismatches decreased from 267 to 25 customers.

Depth 4 increases the number of rules from 8 to 13, but improves agreement from 82.2% to 98.33%. The added tenure checks help separate new customers from established customers, making the extra complexity useful and understandable.


### Tree Rules Compared with the Profiles

Which features does the tree use to separate the clusters? Do the rules agree with the cluster averages? Where does the tree disagree with the clusters, and which customers are those?

The depth-4 tree uses discount_share, days_since_last_order,
return_rate, tenure_months, avg_order_value, and orders_per_year. It does not use categories_purchased.

The rules broadly agree with the profiles: high discount use identifies discount-focused shoppers, long periods since the last order identify inactive customers, higher return rates distinguish high-return customers, and short tenure helps identify new customers.

The tree disagrees with k-means for 25 customers. Of the 10 disagreements in cluster 0, six customers with return rates of 0.09–0.11 are predicted as cluster 2, three with tenure of 1–4 months as cluster 4, and C11159, with 148 days since the last order, as cluster 3.

All 12 misclassified cluster-1 customers are predicted as cluster 2. Their discount shares of 0.33–0.56 place them on the tree’s lower-discount branch.

Cluster-4 customers C10608 and C10779 are predicted as cluster 2, while C11494 is predicted as cluster 0. Their tenures of 23, 14, and 15 months exceed cluster 4’s average of 3.41 months. All customers in k-means clusters 2 and 3 receive matching tree predictions.

