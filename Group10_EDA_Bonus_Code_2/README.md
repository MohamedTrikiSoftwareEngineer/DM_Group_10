# Group 10 - Bonus Code 2 (Deliverable 2)

Two bonus analyses for Deliverable 2. Both use the seven final segments of the main notebook (`notebooks/Group10_Clustering_Code.ipynb`, Section 6.3).

| File | Content |
|---|---|
| `Group10_Bonus_1_Financial_Impact_Modeling.ipynb` | Option 1: how many members leave in one year, 12-month CLV, ROI of one action per segment, sensitivity and investment timeline |
| `Group10_Bonus_1_Financial_Impact_Modeling_Report.pdf` | Two-page report of Option 1 |
| `Group10_Bonus_2_Fuzzy_Clustering.ipynb` | Option 2: fuzzy c-means, comparison with the hard segments, overlap between segments and uncertainty in the recommendations |
| `Group10_Bonus_2_Advanced_Clustering_Techniques_Report.pdf` | Two-page report of Option 2 |
| `bonus_members.csv` | One row per member, exported from the main notebook |
| `requirements.txt` | Python packages of the two notebooks |

The `.html` files with the same names are the source of the two PDF reports.

## Main results

**Option 1.** Only 2,242 of the 13,061 members in the segments are still active, and only they enter the model. Their 12-month CLV is 5.09M EUR, and 0.67M EUR more is at risk because of members who leave. We recommend four actions in two stages: S2 and S3 in January, and S7 and the private offices that come often in April, only if the exits are as high as in 2023. With the exits of 2023 they cost 23,036 EUR and give a net benefit of 16,388 EUR (ROI of 71%). With the exits of 2022 we stop after the first stage, with 3,312 EUR. The costs, the margin of 60% and the 10% of members kept are planning assumptions.

**Option 2.** Fuzzy c-means (`c = 7`, `m = 2`) keeps 98.4% of the members in the same segment. 79% of the members have a clear segment, 13% are also close to another segment and 7% are not typical of their segment. Most of the overlap is around S3, and the private offices that come often are a group of their own.

## Data

`bonus_members.csv` has 13,061 rows, one per member of the final segmentation:

- **Member data after the cleaning**: dates, plan, tenure, monthly spend, value to date, attendance rate, usage revenue, recency and meeting-room hours.
- **`segment`**: final segment, from 1 to 7.
- **`office_profile`**: "Come little" or "Come often", only for the private offices (Section 6.3.5).
- **`z_...`**: the five scaled features that joined the two perspectives (Section 6.3.2). `z_monthly_value` is the monthly spend without the extras.

To create the file again, run the main notebook until Section 6.3.6 and then:

```python
columns = ["member_id", "membership_start", "membership_end", "is_active", "plan_tier", "membership_months", "monthly_value", "lifetime_value",
           "attendance_rate", "usage_revenue", "days_since_last_visit", "meeting_room_hours", "segment"]
bonus = df[columns].join(data_once.add_prefix("z_").round(6)).assign(office_profile=office_profile)
bonus.to_csv("../Group10_EDA_Bonus_Code_2/bonus_members.csv", index=False)
```

## How to run

Each notebook only needs `bonus_members.csv` in the same folder. They take less than one minute.

```bash
pip install -r requirements.txt
jupyter notebook
```
