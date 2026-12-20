# Tax Estimates

The numbers in the app are a **planning estimate**, not a tax return and not tax advice. This page explains exactly what is calculated so you can judge how far to trust it.

## The calculation

For the selected job (or all jobs) and year:

```
Mileage deduction = total miles × MILEAGE_RATE
Net profit        = income − expenses − mileage deduction      (never below $0)

SE tax            = net profit × SE_TAXABLE_FRACTION × SE_TAX_RATE
Federal tax       = net profit × FEDERAL_RATE
State tax         = net profit × STATE_RATE

Total estimated tax = SE tax + federal tax + state tax
Quarterly payment   = total estimated tax ÷ 4
```

## Worked example

Income $1,000, expenses $100, 100 miles at $0.76, with the default rates:

| Line | Calculation | Result |
|---|---|---|
| Mileage deduction | 100 × 0.76 | $76.00 |
| Net profit | 1,000 − 100 − 76 | $824.00 |
| SE tax | 824 × 0.9235 × 0.153 | $116.43 |
| Federal | 824 × 0.12 | $98.88 |
| State | 824 × 0.0425 | $35.02 |
| **Total** | | **$250.33** |
| Per quarter | 250.33 ÷ 4 | $62.58 |

## The quarterly-payment banner

The banner says quarterly payments are "likely required" when the **total estimated tax is $1,000 or more**.

This is a simplified rule of thumb. The IRS threshold is based on the tax you expect to owe *after* withholding and credits. The app doesn't know about withholding from a day job, credits, or prior-year payments, so treat the banner as a prompt to check, not a ruling.

## What the estimate leaves out

- **Flat rates.** Federal and state tax use one flat rate each, not tax brackets. Set `FEDERAL_RATE` to your marginal bracket (see [[Configuration]]).
- **No deduction for half of SE tax**, no qualified business income (QBI) deduction, and no standard or itemized deduction.
- **Withholding and credits** are not considered.
- **One mileage rate** applies to everything, including past years (see [[Configuration]]).
- **Net profit is floored at $0.** A loss in one job doesn't reduce tax elsewhere on a per-job tab. On the **All Jobs** tab, losses and gains net together before the floor is applied.

## Per-job tabs vs All Jobs

Each job tab calculates tax as if that job were your only income. Because SE tax is figured on your combined income, the **All Jobs** tab is the figure to use for deciding what you owe. Per-job tabs are useful for seeing which job earns what.

## Before you file or pay

Use the PDF report as your record, and check the totals with a tax professional or current IRS guidance. Rates and thresholds change.
