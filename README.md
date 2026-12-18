# EV Savings Calculator — based on the user's uploaded Google Sheets export

## Publish with GitHub Pages
1. Sign in to https://github.com and create a new **public** repository, e.g. `tt-ev-savings-calculator`.
2. Upload `index.html` to the repository root and commit.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then Save.
6. GitHub Pages will display the public website URL when deployment completes.

## Calculation logic carried over from the workbook
- Household tier dropdown uses the top of each band: 2,000 / 2,700 / 3,000 / 3,500 / 6,000 / 6,000 kWh.
- Actual two-month household use overrides the tier when greater than zero.
- If actual usage includes EV charging, subtract the estimated two-month EV energy to calculate household usage without EV, floored at zero.
- EV kWh/month = battery kWh × charging sessions per week × 4 × charge percentage × (1 + charging losses).
- Existing tariff is progressive: first 400 kWh at 0.26; next 600 kWh at 0.32; above 1,000 kWh at 0.37; customer charge 6 per two-month bill.
- Surcharge is progressive: first 2,000 kWh at 0; next 700 at 0.85; next 300 at 1.00; next 500 at 1.20; next 2,500 at 1.40; above 6,000 at 1.70.
- Incremental tariff and surcharge costs are calculated by comparing two-month bills with and without EV charging, then dividing by two.
- Before-surcharge savings = monthly fuel spend − incremental tariff cost.
- After-surcharge savings = monthly fuel spend − incremental tariff cost − incremental surcharge.
- Percentages are net savings divided by previous monthly fuel spend.
- Reduction in savings = before-surcharge savings percentage − after-surcharge savings percentage.

All calculations run locally in each visitor's browser. No accounts, database, analytics, or data collection.
