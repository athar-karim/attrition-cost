# Attrition and Replacement Cost

How quickly people leave, why, how long replacing them takes and what it really costs, built up line by line, with a raise simulator.

<p align="center">
  <a href="https://athar-karim.github.io/attrition-cost/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/People%20Analytics-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: People Analytics">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/attrition-cost/"><img src="https://athar-karim.github.io/img/attrition-cost.png" alt="Attrition and Replacement Cost live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/attrition-cost/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Turnover is often reported as a single rate, and its cost as a rule-of-thumb multiple of salary. Neither shows which groups leave, why they go, how long a seat stays empty or what the replacement really costs once hiring time and ramp-up are counted. This model builds the cost of each leaver from its parts and lets you test whether a targeted raise would cost less than the attrition it prevents.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Turnover** | Monthly turnover rate, joiners and leavers per month, and a year-by-year view. |
| **Who Leaves** | Leavers by experience band and department, plus how much of a retention bonus lock-in term was left at exit. |
| **Why They Leave** | Leaving categories on a primary-reason or weighted multi-reason basis, the pay gap by department on fixed or total pay, and where pay-motivated leavers went. |
| **Time to Hire and Replacement Level** | Months to hire by department and replacement level, with the clock starting at requisition or at the leaver's last day, and leaver band against replacement band. |
| **Pay and Productivity** | The hire mix in the window and the pay and productivity effect of replacing a leaver. |
| **Cost to Replace One Leaver** | Two costing methods (one monthly cost or stage-timed) under low, mid and high ramp scenarios, by replacement level. |
| **Roll-Up by Department and Team** | Total replacement cost grouped by department or team, costed per unit or per leaver. |
| **Raise Simulator** | Raises by matrix rule or picked per cell, and the share of pay-motivated leavers kept, against the cost of the raise. |
| **Resigned and Serving Notice** | People currently serving notice and the cost already on its way. |

**Screens in the Demo:** Turnover · Who Leaves · Why They Leave · Time to Hire and Replacement Level · Pay and Productivity · Cost to Replace · Roll-Up · Raise Simulator · About This Demo

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Monthly Turnover Rate** | Monthly turnover rate, with joiners and leavers per month and a year-by-year view; the demo offers a choice between turnover measures. |
| **Months to Hire** | Time to fill a replacement by department and replacement level, with the clock starting at requisition or at the leaver's last day. |
| **Cost to Replace One Leaver** | Replacement cost under two costing methods (one monthly cost or stage-timed) and low, mid and high ramp scenarios. |
| **Total Replacement Cost** | Replacement cost rolled up by department or team, costed per unit or per leaver. |
| **Retention Bonus Lock-In Left at Exit** | How much of a retention bonus lock-in term was left when a leaver exited. |
| **Share of Pay-Motivated Leavers Kept** | In the raise simulator, the share of pay-motivated leavers a raise would keep, set against the cost of the raise. |

## How It Works

```text
attrition-cost/
├── index.html         # the whole demo: synthetic data, calculation logic, charts and interface
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **One self-contained file.** All data, logic and charts live in `index.html`; there are no external scripts, packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/attrition-cost.git
cd attrition-cost
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html`, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** Designed and built by hand in Excel (no AI); browser demo adapted to run on synthetic data. The original attrition-costing method was built by hand in Excel and PowerPoint in 2023.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
