# BillBuddy: SaaS Startup Financial Model

A three-statement financial model for a **fictional** software startup,
built in Excel to practise startup financial modeling. It includes
scenarios, a dashboard, unit economics, runway, and a simple valuation
and cap table.

> All data is made up. This is a learning project, not financial advice.

!

## The company (fictional)

BillBuddy sells invoicing software to small businesses for $40 a month.
It starts with 60 customers and $150,000 of seed funding, and forecasts
24 months.

## What the model does

- Forecasts customers, revenue and gross profit with churn and new customers
- Builds an income statement, cash flow statement and balance sheet
  that balance in every month
- Switches between Base, Upside and Downside scenarios from one dropdown
- Calculates CAC, LTV, LTV:CAC, CAC payback, burn and runway
- Shows a dashboard with key numbers and charts
- Estimates an indicative valuation from a revenue multiple, and shows
  how a funding round dilutes ownership in a simple cap table
- Reports "All checks OK" when everything balances

## Scenarios

| Driver | Base | Upside | Downside |
|---|---|---|---|
| New customers per month | 15 | 25 | 10 |
| Monthly churn | 4% | 3% | 6% |
| Price per month | $40 | $45 | $35 |

## Key results (24 months, fictional)

| | Base | Upside | Downside |
|---|---|---|---|
| Revenue | about $171,000 | about $316,000 | about $95,000 |
| Net profit | about -$127,000 | about $2,000 | about -$193,000 |
| Closing cash, month 24 | about $31,000 | about $160,000 | about -$35,000 |
| LTV:CAC | 6.4 | 16.3 | 2.4 |
| CAC payback | 3.9 months | 2.1 months | 6.9 months |
| Cash-flow positive from | not within 24 months | month 12 | not within 24 months |
| Runs out of cash | never | never | month 19 |

**What it shows:** with the same starting cash, three changes (new
customers, churn and price) decide whether the business survives.

## Tabs

| Tab | Purpose |
|---|---|
| Read Me | How to use the model |
| Dashboard | Key numbers, charts and the master check |
| Summary | Key numbers for months 1, 6, 12 and 24 |
| Scenarios | Dropdown to switch between Base, Upside and Downside |
| Assumptions | Inputs, linked to the selected scenario |
| Setup | Opening balance sheet |
| Revenue | Customer and revenue schedule |
| IS | Income statement |
| CF | Cash flow statement |
| BS | Balance sheet with a check row |
| Metrics | CAC, LTV, burn, runway and status |
| Unit Economics | Unit economics walkthrough |
| Valuation | Revenue-multiple valuation and cap table (practice) |

## How to use

1. Open the Excel file and go to the **Scenarios** tab.
2. Pick Base, Upside or Downside in the yellow cell.
3. Edit the blue input cells on Scenarios, Assumptions and Setup only.
4. Read the results on the **Dashboard** and **Summary** tabs.
5. The Dashboard shows "All checks OK" when the model balances.

Colour code: blue font is a typed input, black is a formula, and green is
a link to another tab.

## Testing

- Check rows confirm the balance sheet balances in every month
- A master check on the Dashboard covers the key checks
- Tested by overwriting formulas, adding equipment purchases and new
  investor funding, and running all three scenarios
- Input validation blocks impossible values, such as zero churn

## Limitations

- No tax, no debt and no late customer payments
- Customers pay immediately
- Churn, price and costs are constant within each scenario
- CAC includes marketing only
- Depreciation is fixed and doesn't change with new equipment
- The valuation multiples and cap table shares are practice assumptions,
  not market data

## What I learned

Building this model improved my understanding of how financial tabs connect and how the numbers influence decision-making in a startup.

## Next steps

- Add a hiring plan and late-payment assumption
- Add sensitivity tables
- Automate reporting with Python

## About

Built in November 2026 as part of my journey into startup financial
modeling. I'm a finance student in Nairobi. [Your LinkedIn link]
