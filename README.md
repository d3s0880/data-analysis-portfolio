# Premium Subscription A/B Test

## Project Overview

This project analyzes an A/B test conducted in a dating app.

The company changed the price of a premium subscription for new users from several countries and introduced two new payment systems. The goal was to determine whether the experiment improved subscription revenue and overall business performance.

## Business Objective

The analysis was designed to answer the main question:

- Was the experiment successful overall?

The evaluation required comparing the test group with two control groups and checking whether changes in revenue were supported by reliable user and payment data.

## Dataset

The project includes user and transaction data for three groups:

- `test`
- `control_1`
- `control_2`

### User data

The user-level datasets include:

- user ID
- age
- country
- gender
- app activity
- premium status
- attraction score
- number of profile views
- total revenue

### Transaction data

The transaction datasets include:

- user ID
- country
- registration date
- payment date
- revenue
- payment ID
- payment source
- product type

## Analysis Scope

The analysis includes:

- data quality checks
- validation of user and transaction records
- comparison of experiment groups
- subscription conversion analysis
- revenue analysis
- segmentation by country and user characteristics
- statistical testing of experiment results

## Tools

- Python
- pandas
- NumPy
- SciPy
- matplotlib
- Jupyter Notebook

## Project Files

- `analysis.ipynb` — full analysis
- `data/` — source datasets
- `README.md` — project description

## Experiment Results

The experiment did not provide sufficient evidence to roll out the new subscription price to all users.

### Group Metrics

| Group | Total Users | Paying Users | Conversion Rate | ARPU | ARPPU |
|---|---:|---:|---:|---:|---:|
| Test | 4,290 | 128 | 2.98% | 450 | 15,082 |
| Control 1 | 4,316 | 169 | 3.92% | 504 | 12,864 |
| Control 2 | 4,231 | 154 | 3.64% | 350 | 9,616 |

### Purchase Conversion

The test group had the lowest purchase conversion rate:

- Test: **2.98%**
- Control 1: **3.92%**
- Control 2: **3.64%**

For the key comparison between Test and Control 1:

- raw p-value: **0.0209**
- Holm-adjusted p-value: **0.0627**
- Bonferroni-adjusted p-value: **0.0627**

After correction for multiple comparisons, the difference was not statistically significant at the **0.05** level.

### ARPPU

The test group had the highest revenue per paying user:

- Test: **15,082**
- Control 1: **12,864**
- Control 2: **9,616**

Bootstrap confidence intervals for the median ARPPU difference:

- Test vs Control 1: **[1,469; 4,836]**
- Test vs Control 2: **[3,185; 6,376.5]**
- Control 1 vs Control 2: **[45.34; 3,445]**

All intervals were above zero, indicating statistically significant differences in median ARPPU.

### ARPU

Despite the higher ARPPU, the test group did not achieve the highest ARPU:

- Test: **450**
- Control 1: **504**
- Control 2: **350**

The 95% confidence intervals for mean ARPU differences all included zero:

- Test vs Control 1: **[-321.38; 152.19]**
- Test vs Control 2: **[-35.57; 248.64]**
- Control 1 vs Control 2: **[-19.81; 407.64]**

This indicates that the observed ARPU differences were not statistically significant.

A statistically significant ARPPU difference was also observed between Control 1 and Control 2. This may reflect baseline group imbalance, country mix differences, or the influence of a small number of high-value payers. Therefore, the ARPPU uplift in the test group should be interpreted with caution.


### Recommendation

**Do not roll out the new subscription price to the entire user base in its current form.**

The test increased revenue per paying user, but the lower conversion rate offset this effect. As a result, the experiment did not produce a statistically significant improvement in ARPU.
