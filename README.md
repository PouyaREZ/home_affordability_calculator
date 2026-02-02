# Home Affordability Calculator

A comprehensive, client-side home affordability calculator that helps you determine the maximum home price you can afford based on your financial situation.

**[Try it live](https://pouyarez.github.io/home_affordability_calculator/)**

## Features

- **Income-based calculation** - Supports both cash income and RSU/stock compensation
- **Credit score adjustments** - Mortgage rate estimates based on your credit score
- **State-specific costs** - Property tax rates and insurance estimates for all 50 states + DC
- **Complete cost breakdown**:
  - Principal & Interest
  - Property Tax
  - PMI (Private Mortgage Insurance)
  - Home Insurance
  - HOA Fees
  - Maintenance Reserve
  - Utilities
- **Closing costs estimate** - Calculates total cash needed at closing
- **Tax benefit analysis** - Estimates mortgage interest and SALT deductions vs standard deduction
- **DTI enforcement** - Caps home price to keep debt-to-income ratio within your specified limit (default 43% for qualified mortgages)
- **No server required** - Runs entirely in the browser

## Usage

Simply open `index.html` in any modern web browser. No installation or server required.

Or visit the [GitHub Pages deployment](https://pouyarez.github.io/home_affordability_calculator/).

## Calculations

### Mortgage Rate Estimation
Based on:
- Base rate for 30-year fixed (~6.75%)
- Loan term adjustments (15-year: -0.625%, 20-year: -0.375%)
- Credit score adjustments (-0.25% to +2.0%)
- Down payment adjustments (-0.125% to +0.5%)

### DTI (Debt-to-Income) Ratio
Calculated using PITI + HOA (Principal, Interest, Taxes, Insurance + HOA fees) divided by gross monthly income. The calculator enforces your specified maximum DTI (default 43%, the qualified mortgage limit).

### Tax Benefits
- Calculates first-year mortgage interest
- Applies SALT cap of $40,000 (2025 law)
- Compares itemized deductions to standard deduction
- Shows monthly tax savings if itemizing is beneficial

## Disclaimers

- This is an **estimate only**. Actual costs may vary.
- Mortgage rates change daily - check current rates with lenders.
- Tax calculations are simplified - consult a tax professional.
- Does not account for all closing costs or fees.
- Consult a mortgage professional for accurate quotes.

## License

MIT License - see [LICENSE](LICENSE) file for details.
