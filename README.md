# Synthetic Customer Churn Starter Dataset

This is a small synthetic tabular dataset for practicing binary classification on Kaggle.

The goal is to predict whether a customer churned based on simple customer attributes such as age, tenure, monthly charges, support tickets, contract type, and internet service type.

## Files

- `synthetic_customer_churn.csv` — synthetic customer-level data with 500 rows.

## Columns

| Column | Type | Description |
|---|---|---|
| `customer_id` | integer | Synthetic unique customer identifier. |
| `age` | integer | Customer age in years. |
| `tenure_months` | integer | Number of months the customer has stayed with the service. |
| `monthly_charges` | float | Monthly charge amount in arbitrary currency units. |
| `support_tickets` | integer | Number of recent support tickets. |
| `contract_type` | string | Contract category: month-to-month, one-year, or two-year. |
| `internet_service` | string | Internet service type: dsl, fiber, or none. |
| `churn` | integer | Target variable. `1` means churned, `0` means retained. |

## Suggested task

Build a binary classification model to predict `churn`.

Recommended starter workflow:

1. Load the CSV with pandas.
2. Split features and target.
3. One-hot encode categorical columns.
4. Train a simple baseline model.
5. Evaluate with cross-validation.

## Notes

This dataset is fully synthetic and intended for educational use. It should not be interpreted as real customer behavior.

## License

CC0 1.0 Universal.
