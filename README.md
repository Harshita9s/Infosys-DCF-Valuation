# Infosys Equity Valuation (DCF)

A five-year discounted cash flow (DCF) valuation of Infosys Ltd, built in Excel, with a written report and a benchmark against TCS.

## Key result

| Item | Value |
|---|---|
| Intrinsic value per share | Rs 963 |
| Market price (NSE close, 2 Dec 2026) | Rs 1,156 |
| Difference | -16.7% (price is about 20% above DCF value) |
| WACC | 11.68% |
| Terminal growth | 4.0% |
| Conclusion | Modestly overvalued on these assumptions |

## Key findings

- Infosys is a high-quality business: ROE of 31.7%, ROCE of 36.6% and almost no debt in FY26.
- Rupee depreciation flatters reported growth. FY26 revenue grew 9.6% in rupees but only 3.1% in constant currency, and FY27 guidance was cut to 1% to 2% in October 2026.
- The market price needs a WACC of about 10.3% (versus 11.68%) to be justified. Beta is the biggest swing factor: Rs 878 at beta 1.02 and Rs 1,376 at beta 0.54.
- Versus TCS: Infosys grew faster (9.6% vs 4.6% in rupees) but earns lower margins (EBIT margin 20.9% vs 25.0%) and lower returns (ROE 31.7% vs 45.9%).

## What I did

1. Collected five years of financials (FY22 to FY26) from Screener.in and the Infosys annual report
2. Calculated growth, margin, return and leverage ratios and compared them with TCS
3. Forecast five years of free cash flow (FY27 to FY31), modelling dollar growth and rupee depreciation separately, anchored to company guidance
4. Estimated the cost of capital using CAPM, with India country risk from Damodaran's data
5. Added a terminal value and discounted all cash flows to get value per share
6. Tested the result with sensitivity tables, beta and growth scenarios, and a reverse DCF

## Key assumptions

- Revenue growth: 8.9%, 5.5%, 6.0%, 5.5%, 5.0% (FY27 to FY31)
- EBITDA margin 23.8%, giving an EBIT margin of 20.9% (inside the 20% to 22% guidance)
- Tax rate 27.3% (five-year average)
- Risk-free rate 5.56% (7.31% government bond yield less 1.75% India default spread)
- Beta 0.90 and equity risk premium 6.92% (Damodaran, India, July 2026)
- Terminal growth 4.0%

## Files

| File | What it is |
|---|---|
| `Infosys_DCF_Report.pdf` | The 6-page written report |
| `Infosys_DCF_Model.xlsx` | The full Excel model (Inputs, Historical, Ratios, Forecast, WACC, DCF, Sensitivity, TCS_Comparison). Yellow cells are inputs |

## Limitations

- Capex is estimated from changes in fixed assets plus depreciation
- Working capital uses debtors only
- Terminal value is about 71% of enterprise value, so the result is sensitive to WACC and terminal growth
- Beta estimates differ by source (0.54 to 1.02)
- Based on public data and my own forecasts, so actual results will differ

## Tools used

Microsoft Excel / Google Sheets. Data from Screener.in, the Infosys and TCS financial statements, Damodaran's country risk data, and market data sites.

## About me

Harshita Singh | [your LinkedIn link]

## Disclaimer

This is an educational project and not investment advice.
