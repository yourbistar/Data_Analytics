# Capitation Reconciliation Dashboard (Synthetic Data)

A Power BI dashboard that compares expected and paid capitation across provider groups, flags payment exceptions for review, and tracks claims cost per member per month (PMPM).

> **All data is synthetic.** Provider groups, member counts, rates and amounts are invented for demonstration. No real patient, member, provider or employer data is used.

## How to run

**Update the `SourceFilePath` parameter before refreshing the report.**

1. Download the `.pbix` file and `Synthetic_Capitation_Sample.xlsx`.
2. Open the `.pbix` file in Power BI Desktop.
3. Go to **Home > Transform data > Edit parameters**.
4. Set `SourceFilePath` to the full path of the Excel file on your computer, without quotation marks.
5. Select **OK**, then **Apply changes** or **Refresh**.

![Dashboard screenshot](Cap_Recon_Dashboard_Screen_Print.png)

## Questions it answers

- Does paid capitation match expected capitation for each provider group and month?
- Which payments need review, and why?
- How does claims PMPM change over time and by service category?

## Results (January to December 2025)

| Metric | Value |
|---|---|
| Member months | 144,831 |
| Expected capitation | $5,723,789 |
| Paid capitation | $5,803,716 |
| Net payment variance | $79,927 |
| Claims PMPM | $33.95 |
| Claims to capitation | 84.7% |
| Payment exceptions | 4 |

## Exceptions found

These mismatches were planted in the data to test the reconciliation logic.

| Month | Provider group | Variance | Reason |
|---|---|---|---|
| Mar 2025 | Lakeside Health Group | -$3,485.00 | Retro terminations applied to payment |
| May 2025 | North Valley Medical | -$5,422.50 | Paid at prior-year rate |
| Aug 2025 | Summit Care Partners | $4,410.00 | Retro enrollments paid in this month |
| Oct 2025 | Harbor Family Clinics | $84,424.00 | Possible duplicate payment |

The net variance is positive mainly because the possible duplicate payment outweighs the underpayments.

## Data model

| Table | Grain |
|---|---|
| `Capitation` | One row per month and provider group |
| `Claims` | One row per month, provider group and service category |
| `DateDim` | One row per day |
| `ProviderDim` | One row per provider group |

`DateDim` and `ProviderDim` each have a one-to-many relationship to `Capitation` and `Claims`.

## Key logic

- Expected payment = member months × PMPM rate
- Variance = paid amount − expected payment
- A row is marked `Review` when the absolute variance is $0.01 or more
- Claims PMPM = paid claims ÷ member months

## Tools

Power BI, DAX, Excel

## Files

| File | Description |
|---|---|
| `Capitation Reconciliation Dashboard.pbix` | Power BI report |
| `Synthetic_Capitation_Sample.xlsx` | Source data |
| `Cap_Recon_Dashboard_Screen_Print.png` | Report screenshot |
