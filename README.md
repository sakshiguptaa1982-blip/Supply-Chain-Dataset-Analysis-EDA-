# Supply Chain Dataset Analysis (EDA)

## Problem statement
Using data on 100 products (haircare, skincare, cosmetics), analyse how suppliers, manufacturing, inventory
and logistics affect cost, quality and revenue, and recommend business actions.

**Approach:** data quality checks, feature engineering, univariate, bivariate, multivariate and lead-time
analysis, 11 hypothesis tests with Holm correction, then recommendations rated by strength of evidence.

## Summary of findings
- **Supplier quality:** 12 of Supplier 4's 18 SKUs failed inspection and none passed. Inspection result depends
  on supplier (adjusted p ≈ 0.02). This is the only planned test that survives correction.
- **Inspection backlog:** only 23% of SKUs passed, 36% failed and 41% are pending.
- **Pricing (needs verification):** if price and manufacturing cost are both per unit, 44 SKUs are priced below
  cost, including 22 of the 25 most costly to make.
- **Inventory:** stock does not follow sales (rho = 0.06). SKU4, SKU33, SKU34, SKU47 and SKU78 sold over 500
  units but hold fewer than 10.
- **Logistics (suggestive):** Road averages 4.7 shipping days against 7.1 for Sea (p = 0.08 after correction).
- **Revenue:** skincare earns 42%. The top 20 SKUs earn 32%, so revenue is not concentrated in a few products.
- **Data caveat:** recorded revenue does not match price × units sold (correlation 0.07), there are no dates,
  and cost units are not stated.

## Recommendations
1. Confirm cost units, then review prices.
2. Restock the five at-risk SKUs and set demand-based reorder points.
3. Audit Supplier 4 and review the inspection criteria.
4. Clear pending inspections and set a time limit for results.
5. Improve data capture (dates, units, revenue reconciliation).
6. Trial Road transport for urgent orders.
7. Monitor manufacturing time on large batches.

## Repository contents
| File | Description |
|---|---|
| `supply_chain_eda.ipynb` | Full analysis with code, charts and explanations |
| `data/supply_chain_data.csv` | Original dataset, unchanged |
| `requirements.txt` | Python packages needed |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook supply_chain_eda.ipynb
```
Then choose **Run All**. The permutation test takes a little while.

## Assumptions
Defect rate above 4% is "critical", stock below 10 units is "low", and more than 500 units sold is "high
demand". The dataset gives no official limits.
