# Investment Growth Basic

A self-contained savings growth projection app. No dependencies, no CDNs, no build step.

## Features

- Sliders for initial amount, monthly contribution, annual growth rate, annual inflation, current age, retirement age and plan-to age — each with − / + step buttons
- Monthly compounding projection with GBP formatting
- Future £ / Today's £ toggle: a real-terms view that adjusts for inflation
- Area chart of total value vs contributions, with hover details
- Stacked bar chart of contributions and growth by age
- Safe monthly withdrawal estimate to a chosen plan age (76–100, default 95), with a note of current ONS UK life expectancy
- Optional UK State Pension toggle, included in the safe monthly withdrawal from age 68

## Run locally

Open `index.html` in any browser — double-clicking the file is enough. It works fully offline.

## Live demo

[https://oramm27.github.io/Investment-Growth-Basic/](https://oramm27.github.io/Investment-Growth-Basic/)

## How the projection works

- Each month: `value = value × (1 + annualRate/12) + monthlyContribution`
- The retirement age slider always stays at least one year above the current age, and the plan age always stays above the retirement age.
- The safe withdrawal is the maximum fixed monthly amount (rounded down to whole £) so the pot lasts until the chosen plan age, assuming growth continues at the same annual rate after retirement. The sidebar notes UK life expectancy at birth (79.4 years men, 83.3 women, ONS 2023–25) — planning past the average leaves margin for living longer.
- With the State Pension toggle enabled, the estimate uses the full new State Pension of £241.30 a week (2026–27), converted to £1,045.63 a month, from age 68. The displayed withdrawal is total monthly retirement income: the State Pension offsets withdrawals from the pot, and the pot must still last to the chosen plan age. Actual State Pension entitlement varies; see [GOV.UK](https://www.gov.uk/government/publications/your-new-state-pension-explained/your-state-pension-explained).
- Amounts are shown in future £ by default. The Today's £ view re-runs the projection at the real rate of return, `realRate = (1 + nominalRate) / (1 + inflation) − 1`, and assumes contributions rise with inflation — so the total contributed is the same in both views, and only growth and final value change. The safe withdrawal uses the same rate as the view it is shown in.

## Files

- `index.html` — the entire app
- `manifest.json` — app install metadata
- `sw.js` — offline cache; network-first so updates load on the next visit, falling back to the cache offline

## Disclaimer

Growth compounds monthly at a fixed rate. Projections only, not financial advice.
