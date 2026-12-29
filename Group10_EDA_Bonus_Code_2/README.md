# Group 10 - Bonus Code 2 (Deliverable 2)

Data Mining, NOVA IMS, 2026-27. Bonus submission for Deliverable 2.

This folder contains two bonus analyses for Deliverable 2. They are not part of the main notebook `notebooks/Group10_Clustering_Code.ipynb`.

| File | Content |
|---|---|
| `Group10_Bonus_1_Financial_Impact_Modeling.ipynb` | Option 1: CLV estimates, ROI per segment, cost-benefit analysis, sensitivity and 12-month investment timeline. |
| `Group10_Bonus_2_Fuzzy_Clustering.ipynb` | Option 2: fuzzy c-means with membership degrees, hard vs soft comparison, customer overlap and uncertainty for business recommendations. |
| `Group10_Bonus_1_Financial_Impact_Modeling_Report.pdf` | Two-page report for Option 1: Financial Impact Modeling. |
| `Group10_Bonus_2_Advanced_Clustering_Techniques_Report.pdf` | Two-page report for Option 2: Implementation and discussion of advanced clustering techniques. |
| `bonus_members.csv` | Prepared member data: cleaned member variables, scaled features, final labels and the Section 10.2 UMAP coordinates exported from the main notebook. |
| `requirements.txt` | Python packages needed to run the two notebooks. |

## Data

`bonus_members.csv` has 13,061 rows, one per clustered member of the main notebook (`notebooks/Group10_Clustering_Code.ipynb`), with:

- original variables used in the analysis (`monthly_value`, `lifetime_value`, `attendance_rate`, ...);
- scaled features `z_membership_months`, `z_monthly_value`, `z_attendance_rate`, `z_usage_revenue`, `z_days_since_last_visit` (the main notebook's `X`);
- final labels `value_cluster` (Value DBSCAN, Section 7.1) and `behaviour_cluster` (Behaviour HDBSCAN, Section 8.2), plus `behaviour_probability`;
- `umap_1`, `umap_2`: 2D UMAP coordinates of the Behaviour features (Section 10.2, `n_neighbors = 15`, `min_dist = 0.1`, `random_state = 42`), used only for plots.

The file was exported from the main notebook so the bonus notebooks run independently. The main notebook is unchanged.

## How to run

Use the same environment as the main project (Python 3.11). To install only what the bonus notebooks need:

```bash
pip install -r requirements.txt
jupyter notebook Group10_Bonus_1_Financial_Impact_Modeling.ipynb
jupyter notebook Group10_Bonus_2_Fuzzy_Clustering.ipynb
```

Run the notebooks from this folder so that `pd.read_csv("bonus_members.csv")` finds the data file. Both notebooks are executed with outputs saved.

## Summary

Option 1 (Financial Impact Modeling) estimates 12-month CLV, ROI per segment, sensitivity and a quarterly and monthly timeline. In the base case, the programme costs about 230,000 EUR, brings a gross gain of about 652,000 EUR and gives a net benefit of about 422,000 EUR (ROI 184%, payback in month 5). Costs and lifts are planning assumptions.

Option 2 (Fuzzy Clustering Implementation) runs fuzzy c-means on the Behaviour features (`c = 6`, `m = 2`). It gives FPC 0.641 and 97.3% agreement with HDBSCAN on clustered members (ARI 0.936). About 11.1% of members are uncertain, and the strong overlaps sit on four segment boundaries. Fuzzy c-means on the Value features (`c = 2`) does not recover the small premium group (ARI 0.010).
