# Infosys Equity Valuation (DCF)

A five-year discounted cash flow (DCF) valuation of Infosys Ltd, built in Excel, with a written report.

## Key result

| Item | Value |
|---|---|
| Intrinsic value per share | Rs [X] |
| Market price on [date] | Rs [Y] |
| Upside / (downside) | [Z]% |
| WACC | [W]% |
| Conclusion | Infosys appears [undervalued / fairly valued / overvalued] on these assumptions |

## What I did

1. Collected five years of financials (FY22 to FY26) from Screener.in and the Infosys annual report
2. Calculated growth, margin, return (ROE, ROCE) and leverage ratios, and compared them with TCS
3. Forecast five years of free cash flow (FY27 to FY31)
4. Estimated the cost of capital (WACC) using CAPM
5. Added a terminal value and discounted all cash flows to get value per share
6. Ran a sensitivity analysis on WACC and terminal growth

## Files

| File | What it is |
|---|---|
| `Infosys_DCF_Model.xlsx` | The full Excel model |
| `Infosys_DCF_Report.pdf` | The written report with analysis and conclusion |

## Model structure

The Excel file has these sheets: `Inputs`, `Historical`, `Ratios`, `Forecast`, `WACC`, `DCF`, `Sensitivity` and `TCS_Comparison`, plus the three source sheets from Screener.in (`Profit & Loss`, `Balance Sheet`, `Cash Flow`). Yellow cells are inputs you can change, and the results update automatically.

## Key assumptions

- Revenue growth: 9%, 8%, 7%, 6%, 5% for FY27 to FY31
- EBITDA margin: 23.8% (three-year average)
- Tax rate: 27.3% (five-year average)
- Equity risk premium: 6.0%
- Terminal growth: 4.0%
- Risk-free rate: [R]% (Indian 10-year government bond yield)
- Beta: [B] (Yahoo Finance, 5-year monthly)

## Limitations

- Capital expenditure is estimated from changes in fixed assets plus depreciation
- Working capital uses debtors only
- Terminal value makes up a large share of the total value, so the result is sensitive to WACC and terminal growth
- Based on historical data and my own forecasts, so actual results will differ

## Tools used

Microsoft Excel / Google Sheets. Data from Screener.in, Yahoo Finance and the Infosys annual report.

## About me

[Your name] | [Your degree or college] | [LinkedIn link]

## Disclaimer

This is an educational project and not investment advice.
