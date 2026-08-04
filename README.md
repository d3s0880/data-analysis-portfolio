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
- `images/` — charts and visualizations
- `README.md` — project description

## Experiment Conclusion

The experiment did not provide sufficient evidence to roll out the new subscription price to all users.

- Purchase conversion did not increase significantly. After adjustment for multiple comparisons, the minimum p-value for the key comparison between the test group and Control 1 was 0.0627, above the significance level of 0.05.
- The median revenue per paying user increased significantly in the test group compared with both control groups.
- However, the increase in ARPPU did not lead to a statistically significant increase in ARPU because purchase conversion remained unchanged.

**Recommendation:** do not apply the new subscription price to the entire user base in its current form.
