# Marketing Budget Allocation Simulator & Excel Spend Optimizer

<img width="1343" height="790" alt="Marketing Budget Allocation Simulator Dashboard" src="https://github.com/user-attachments/assets/7b98054f-65f9-4459-affa-4a9e63d33697" />

![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Format: Excel (.xlsx) + Browser Trial](https://img.shields.io/badge/Format-Excel%20(.xlsx)%20%2B%20Browser%20Trial-green.svg)
![Tool Type: Marketing Decision Support](https://img.shields.io/badge/Tool-Marketing%20Decision%20Support-orange.svg)

**Marketing Budget Allocation Simulator & Excel Spend Optimizer** is a cross-channel ad spend planning workbook (`.xlsx`) and interactive browser trial experience built for small business owners, lean marketing teams, marketing managers, and independent consultants. Instead of dividing limited budgets across Google Ads, Meta, SEO, email, and referrals using flat historical averages, this toolkit applies four practical portfolio allocation principles—**piecewise diminishing returns (marginal ROAS decay), platform concentration risk (HHI), Monte Carlo revenue volatility simulation, and sales/operational capacity limits**—inside a repeatable Excel decision model.

No finance degree, custom macros, or monthly SaaS subscription required.

> **Try the workflow:** [Open the interactive browser trial](https://hyvoid.github.io/Marketing-Budget-Allocation/) — Explore a representative budget reallocation workflow in your browser (no signup required). This trial demonstrates how diminishing returns and risk shift channel splits; it does not include the full multi-month data model, custom constraints, or reporting capabilities of the Excel workbook.
>
> **Use the Excel workbook:** [Get the Marketing Budget Allocation Excel Template (.xlsx)](https://www.theseusworkshop.com/l/owwsv?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=marketing-budget-allocation) — Obtain the complete, unlocked 12-sheet Excel allocation model for offline planning and monthly reuse *(one-time purchase, backed by a 30-day money-back guarantee)*.

---

## Browser Trial Experience vs. Full Excel Workbook at a Glance

This repository covers one marketing budget allocation product with two ways to engage: a **GitHub Pages Browser Trial Experience** to see how the decision logic works on sample scenarios, and the **Full Excel Allocation Workbook (`.xlsx`)** for running the complete optimization, Monte Carlo simulation, constraint management, and executive reporting workflow on your own business data.

| Capability / Component | Browser Trial Experience (GitHub Pages) | Full Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring how diminishing returns and risk shift channel allocations | Running complete monthly/quarterly budget optimization on real business data |
| **Privacy & Offline Use** | Runs in browser on sample/session inputs; no persistent local workbook | Runs 100% locally in Microsoft Excel; your historical data stays private offline |
| **Save & Reuse Monthly / Quarterly** | Session-only exploration | Reusable unlocked `.xlsx` workbook built for recurring planning cycles |
| **Diminishing Returns (Marginal ROAS Curves)** | Representative workflow with guided assumptions | **Included** (`04_Marginal_Curves` + `08_Optimization_Solver` piecewise tiers) |
| **Platform Concentration Risk (HHI Index)** | Representative risk preview | **Included** (`07_Risk_Engine` automated HHI calculation & threshold alerts) |
| **Revenue Volatility (Monte Carlo Simulation)** | Simplified illustration | **Included** (`09_Simulation_Engine`, configurable 100–5,000 runs) |
| **Multi-Month Historical Channel Data Input** | — | **Included** (`02_Historical_Data`, 12+ months + `06_Benchmark_Engine`) |
| **Channel Min/Max Caps, Team Capacity & Lead Targets** | Limited what-if inputs | **Included** (`03_Constraints` budget, channel bounds & job capacity limits) |
| **Side-by-Side Scenario Comparison & Executive Reports** | — | **Included** (`05_Scenario_Inputs`, `10_Executive_Summary`, `11_Scenario_Comparison`, `12_Portfolio_Report`) |
| **Access & Commercial Terms** | Free browser walkthrough (no signup) | One-time purchase, unlocked `.xlsx`, ongoing refinements & 30-day money-back guarantee |

- **Start with the guided walkthrough:** [Launch the Interactive Browser Trial](https://hyvoid.github.io/Marketing-Budget-Allocation/)
- **Plan your actual marketing budget in Excel:** [Get the Full Excel Allocation Workbook](https://www.theseusworkshop.com/l/owwsv?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=marketing-budget-allocation)

---

## What It Helps You Track

This toolkit connects historical campaign metrics, budget constraints, and team capacity into auditable allocation decisions. *(Note: Multi-month historical tracking, custom constraint caps, full Monte Carlo iterations, and executive reports are available in the Excel workbook; the browser trial demonstrates a representative subset of this logic.)*

| Marketing Planning Question / Problem | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **Where should the next marketing dollar go?** | Models piecewise marginal ROAS curves (`04_Marginal_Curves`) rather than assuming flat average returns as spend scales. | Identifies saturated channels to trim and under-funded channels with stronger marginal return. |
| **Are we over-dependent on a single ad platform?** | Computes the Herfindahl-Hirschman Index (`HHI`) across channel spend shares in `07_Risk_Engine`. | Flags high concentration risk (e.g., `HHI > 0.30`) before an algorithm shift or CPC spike disrupts leads. |
| **What are the real odds of missing our revenue target?** | Runs configurable Monte Carlo simulations (`09_Simulation_Engine`) using historical channel ROAS volatility. | Quantifies mean revenue, standard deviation, upside odds, and downside cash-flow risk. |
| **Will our ad plan overwhelm sales or fulfillment?** | Checks projected leads and booked jobs against real-world job capacity and lead targets (`03_Constraints`). | Keeps paid demand aligned with what your team can actually close and fulfill. |
| **Which quarterly or monthly budget mix performs best?** | Evaluates alternative spend splits and constraints side by side (`05_Scenario_Inputs`, `11_Scenario_Comparison`). | Produces a clear, defensible reallocation plan for owners, teams, or clients (`10_Executive_Summary`). |
| **How have channels actually performed over time?** | Consolidates 12+ months of spend, revenue, leads, and booked jobs by channel (`02_Historical_Data`, `06_Benchmark_Engine`). | Establishes clean baseline ROAS, volatility, and portfolio roles (`12_Portfolio_Report`). |

---

## Quick Start Workflow

The complete workflow below describes how to run a recurring marketing budget allocation cycle in the **Excel workbook**—no coding, macros, or advanced spreadsheet engineering required:

1. **Enter Historical Performance & Global Settings (`01_Settings`, `02_Historical_Data`):** Set global simulation parameters and plug in your past monthly ad spend, revenue, leads, and booked jobs across channels (such as Google Ads, Meta, SEO, Email, and Referrals). `06_Benchmark_Engine` automatically builds your baseline performance metrics.
2. **Define Real-World Limits & Return Curves (`03_Constraints`, `04_Marginal_Curves`):** Enter your total budget cap, minimum/maximum spend per channel, minimum lead target, maximum booked-job capacity, and marginal ROAS tiers as spend increases.
3. **Run Optimization, Risk & Volatility Checks (`07_Risk_Engine`, `08_Optimization_Solver`, `09_Simulation_Engine`):** Review HHI platform concentration alerts, generate the optimized channel reallocation under your constraints, and stress-test revenue outcomes across Monte Carlo iterations.
4. **Compare Scenarios, Act & Reuse Monthly (`05_Scenario_Inputs`, `10_Executive_Summary`, `11_Scenario_Comparison`, `12_Portfolio_Report`):** Compare your current plan against alternative budget splits side by side, review the executive summary, apply the reallocation, and refresh the workbook monthly or quarterly as new campaign results arrive.

> **Browser Trial vs. Excel Workbook Scope:** In the [GitHub Pages browser trial](https://hyvoid.github.io/Marketing-Budget-Allocation/), you can experiment with Steps 2 and 3 on a representative scenario to see how diminishing returns and concentration risk affect budget splits. Saving multi-month historical records, customizing all channel and operational constraints, running full Monte Carlo ranges, and generating side-by-side executive reports take place in the Excel workbook.

---

## The Business Logic & Methodology

### The Industry Logic Behind Marketing Budget Allocation (and 4 Costly Blind Spots)

> Historical average ROAS tells you what your *past* dollars earned—not what your *next* dollar will return. Sound budget allocation optimizes marginal return under platform risk, volatility, and team capacity constraints, rather than scaling channels in a straight line.

Most small businesses and growing teams plan ad spend using simple historical averages: *"Google Ads delivered a 4.0 ROAS last quarter, so let's double the budget there."* In practice, digital channels do not scale linearly. Four recurring blind spots routinely undermine average-based marketing plans:

#### 1. The "Double Spend = Double Sales" Trap (Diminishing Returns / ROAS Decay)
- **What happens in practice:** A team sees a strong historical ROAS in Google Search or Meta Ads and shifts most of the next quarter's budget into that channel.
- **Why the common approach fails:** Ad platforms capture the highest-intent, easiest-to-convert buyers first. Additional spend reaches colder audiences at higher CPCs and lower conversion rates. Average ROAS stays deceptively high while marginal ROAS drops.
- **Consequence:** Extra spend generates far less incremental revenue than projected, quietly starving under-funded channels with higher next-dollar returns.
- **How this workbook addresses it:** `04_Marginal_Curves` and `08_Optimization_Solver` model piecewise marginal return tiers per channel so budget shifts toward the strongest next-dollar return.

*Illustrative example comparing a flat-average plan against a next-dollar reallocation:*

| Marketing Channel | Past Average ROAS | Current Budget | Standard Guesswork Plan | Smarter Reallocation (Next-Dollar View) |
| :--- | ---: | ---: | :--- | :--- |
| Google Search Ads | 4.0 | $60,000 | Push even harder | **$45,000** *(past saturation point)* |
| Organic SEO | 3.8 | $20,000 | Keep as is | **$35,000** *(stronger marginal return)* |
| Partner Referral | 5.5 | $0 | Ignore (too little data) | **$10,000** *(high-upside test budget)* |

#### 2. The "All Eggs in One Basket" Trap (Platform Concentration Risk)
- **What happens in practice:** Putting 70%–80% of total spend into one high-performing channel feels efficient while performance holds steady.
- **Why the common approach fails:** Single-metric ROAS rankings ignore structural dependency on one ad network or algorithm.
- **Consequence:** A sudden CPC surge, policy change, algorithm update, or account restriction can cut off pipeline and cash flow overnight.
- **How this workbook addresses it:** `07_Risk_Engine` measures portfolio concentration using the Herfindahl-Hirschman Index (`HHI`) and raises clear alerts when dependency crosses defined thresholds (such as `HHI > 0.30`).

#### 3. The "Best-Case Forecast" Trap (Ignoring Revenue Volatility)
- **What happens in practice:** A budget sheet presents one point estimate—such as *"Expected revenue: $368,000"*—and the team commits cash accordingly.
- **Why the common approach fails:** Ad auctions fluctuate, creative fatigues, and sales cycles stretch. Channels with similar average returns can carry very different volatility profiles.
- **Consequence:** Treating an average as a guarantee leaves businesses exposed to avoidable cash-flow shortfalls.
- **How this workbook addresses it:** `09_Simulation_Engine` runs Monte Carlo simulations across historical channel volatility so you can see both upside potential and the probability of falling below a critical revenue floor.

#### 4. The "Too Many Leads, Not Enough Hands" Trap (Operational Capacity Limits)
- **What happens in practice:** Marketing scales lead generation without tying targets to sales follow-up or service delivery limits.
- **Why the common approach fails:** Basic media plans optimize clicks or leads in isolation from downstream fulfillment bandwidth.
- **Consequence:** Paying to generate 200 inquiries when your team can only follow up with or fulfill 120 jobs wastes ad spend and hurts customer experience.
- **How this workbook addresses it:** `03_Constraints` binds budget allocation directly to your maximum booked-job capacity and minimum lead floor.

---

### Why Understanding Marginal Returns Is Easy — But Applying It Yourself Breaks Down

Understanding diminishing returns, concentration risk, volatility, and team limits in concept is straightforward. Applying all of them simultaneously to one monthly budget decision inside a DIY spreadsheet is where manual plans usually break down—because every factor interacts with the others:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Piecewise Marginal ROAS Tiers** | Teams apply a single average ROAS multiplier across all spend levels, or build fragile nested `IF` chains that break when tiers change. | `04_Marginal_Curves` + dynamic `LET`/`MAP`/`LAMBDA` formulas compute tiered incremental revenue automatically as spend moves. |
| **Total Budget & Channel Min/Max Caps** | Trimming a saturated channel accidentally pushes another channel past its sweet spot or breaks the total budget sum. | `03_Constraints` and `08_Optimization_Solver` enforce total budget equality alongside per-channel floor and ceiling bounds. |
| **Platform Concentration (HHI)** | Diversifying spend by gut feel either under-diversifies risk or cuts productive spend without a consistent threshold. | `07_Risk_Engine` calculates `SUMSQ()` concentration scores dynamically and flags high-dependency allocations. |
| **Sales & Fulfillment Capacity** | Lead targets and booked-job ceilings are tracked in separate notes, causing marketing spend to outrun team capacity. | `03_Constraints` links projected lead/job output directly to operational capacity caps and flags over-capacity plans. |
| **Channel Volatility & Downside Risk** | Static spreadsheets show only one average forecast, hiding how unstable channels increase downside cash-flow risk. | `09_Simulation_Engine` models `NORM.INV(RAND(), ...)` distributions across 100–5,000 iterations to report downside probabilities. |
| **Multi-Scenario Trade-Offs** | Comparing conservative, balanced, and aggressive plans requires duplicating tabs manually, creating version drift and broken links. | `05_Scenario_Inputs` and `11_Scenario_Comparison` evaluate alternative budget mixes side by side from one shared calculation engine. |

---

### Everyday DIY Budget Spreadsheets vs. This Workbook

| Real-World Challenge | Common DIY / Manual Spreadsheet Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Reallocating monthly/quarterly ad spend** | Multiplies new budgets by last quarter's average ROAS, overestimating returns on scaled channels. | Uses tiered marginal return curves (`04_Marginal_Curves`, `08_Optimization_Solver`) so reallocations reflect diminishing returns. |
| **Checking platform dependency** | Eyeballs channel percentages without a standardized risk metric or consistent warning threshold. | Automates HHI concentration scoring and risk signaling inside `07_Risk_Engine`. |
| **Presenting forecasts to owners or clients** | Reports a single expected revenue figure with no visibility into volatility or downside probability. | Combines expected revenue with Monte Carlo probability bands (`09_Simulation_Engine`) and clean summaries (`10_Executive_Summary`). |
| **Aligning marketing with team capacity** | Plans ad spend separately from sales follow-up or service delivery capacity. | Integrates lead minimums and max booked-job limits directly into `03_Constraints` validation checks. |
| **Refreshing data each month** | Requires copying formulas down, repairing `#REF!`/`#SPILL!` errors, and manually rebuilding summary charts. | Separates inputs (`01–05`), calculation engines (`06–09`), and outputs (`10–12`) with built-in input validation rules. |

---

## Who This Tool Is For & Supported Scenarios

### Intended Users
- **Small Business Owners & Solopreneurs:** Make limited marketing dollars work harder and evaluate whether scaling a paid channel will actually pay off.
- **Growing SMEs & Lean Marketing Teams:** Replace gut-feel budget debates with a structured, reusable Excel model that aligns ad spend with cash flow and team capacity.
- **Marketing Generalists & Newly Promoted Managers:** Walk into budget reviews with transparent marginal-return and risk analysis—even without a finance background.
- **Freelancers, Consultants & Small Agencies:** Audit a client's current channel mix quickly and present an objective, side-by-side reallocation plan.

### Supported Scenarios
- Monthly or quarterly cross-channel budget allocation across paid search, paid social, organic SEO, email, and referral programs.
- Diagnosing channel saturation when increasing ad spend no longer produces proportional sales growth.
- Stress-testing revenue downside before committing to a larger ad budget or entering a volatile season.
- Balancing lead generation spend against fixed sales, service, or fulfillment capacity.

### Out of Scope (Who This Is NOT For)
- Teams looking for a CRM or marketing automation suite (e.g., HubSpot, Marketo).
- Multi-touch pixel tracking or ad-attribution software (e.g., Northbeam, TripleWhale).
- Automated real-time ad bidding or media-buying execution platforms.

---

## Technical Details

Want to inspect the 12-sheet workbook architecture, review the exact Excel formulas, trace the data flow, or check the worked numerical example? Expand the technical reference below.

<details>
<summary><strong>Click to expand workbook architecture, formulas, data flow, worked example & validation rules</strong></summary>

### Browser Trial vs. Full Workbook Architecture Note

- **GitHub Pages Browser Trial:** A lightweight client-side web demonstration designed to illustrate diminishing returns, risk trade-offs, and interactive what-if reallocation logic on sample data. It does not implement the full 12-sheet Excel data model, persistent historical storage, or full scenario/portfolio reporting suite.
- **Full Excel Workbook (`.xlsx`):** A 12-worksheet layered model built for modern Excel (Microsoft 365 / Excel 2021+), separating user inputs, dynamic calculation engines, and executive outputs.

### Workbook Architecture

| Layer  | Worksheet              | Purpose                                       |
| ------ | ---------------------- | --------------------------------------------- |
| Input  | `01_Settings`            | Global simulation and optimization parameters |
| Input  | `02_Historical_Data`     | Historical channel performance                |
| Input  | `03_Constraints`         | Budget and operational constraints            |
| Input  | `04_Marginal_Curves`     | Diminishing return functions                  |
| Input  | `05_Scenario_Inputs`     | Alternative scenario definitions              |
| Engine | `06_Benchmark_Engine`    | Baseline performance metrics                  |
| Engine | `07_Risk_Engine`         | Volatility and concentration analysis         |
| Engine | `08_Optimization_Solver` | Portfolio optimization                        |
| Engine | `09_Simulation_Engine`   | Monte Carlo simulation                        |
| Output | `10_Executive_Summary`   | Executive recommendations                     |
| Output | `11_Scenario_Comparison` | Scenario comparison                           |
| Output | `12_Portfolio_Report`    | Portfolio classification                      |

### Data Flow

```text
01_Settings
    ↓
02_Historical_Data
    ↓
06_Benchmark_Engine
    ↓
07_Risk_Engine
    ↓
04_Marginal_Curves
    ↓
08_Optimization_Solver
    ↓
09_Simulation_Engine (Monte Carlo)
    ↓
10_Executive_Summary / 11_Scenario_Comparison / 12_Portfolio_Report
```

---

### Core Calculation Mechanics & Formula Implementation

#### 1. Piecewise Marginal Returns (ROAS Decay)

Naive linear assumption:
```text
Google Ads ROAS = 4.0
Increase budget from $60k to $100k -> Assumed revenue = $400k
```

Reality with diminishing marginal returns:

| Spend | Assumed Linear Revenue | Actual Marginal Revenue |
| ----- | ---------------------: | ----------------------: |
| $60k  |                  $240k |                   $240k |
| $100k |                  $400k |                   $320k |

Excel formula implementation:

```excel
=LET(
target_channel,A2,
allocated_budget,B2,
tier_starts,FILTER(...),
tier_ends,FILTER(...),
m_roas,FILTER(...),
segments,
MAP(
tier_starts,
tier_ends,
m_roas,
LAMBDA(s,e,r,
MIN(MAX(allocated_budget-s,0),e-s)*r
)),
SUM(segments))
```

---

#### 2. Channel Concentration Risk (HHI)

| Allocation Split | HHI Score | Risk Signal                         |
| ---------------- | --------: | ----------------------------------- |
| 60/20/20         |      0.44 | High dependency alert (HHI > 0.30)  |
| 45/35/10/10      |      0.34 | Diversified, lower platform risk    |

Excel formula implementation:

```excel
=SUMSQ(Recommended_Allocation_Pct_Range)
```

---

#### 3. Revenue Volatility (Monte Carlo Simulation)

Instead of stopping at `"Expected revenue = $368,000"`, `09_Simulation_Engine` models historical volatility across 1,000+ iterations:

| Metric             | Value |
| ------------------ | ----: |
| Mean Revenue       | $368k |
| Standard Deviation |  $82k |
| P(Revenue > $400k) |   37% |
| P(Revenue < $250k) |   18% |

Decision insight shifts from *"We expect $368k"* to *"There is an 18% chance of falling below $250k—let's protect our downside."*

Excel formula implementation:

```excel
=NORM.INV(
RAND(),
Mean_ROAS,
Volatility
)
```

---

### Full Worked Example (Service Business, $100k Budget)

**Starting Point:**

| Channel    | Current Budget | Mean ROAS | Volatility |
| ---------- | -------------: | --------: | ---------: |
| Google Ads |        $60,000 |      3.68 |       0.12 |
| SEO        |        $20,000 |      4.10 |       0.08 |
| Facebook   |        $20,000 |      2.10 |       0.45 |
| Referral   |             $0 |      5.50 |       0.60 |

**Business Constraints:** Total budget = $100,000 | Max booked jobs (capacity) = 120 | Minimum lead target = 350.

**Optimized Reallocation:**

| Channel    | Recommended Budget |
| ---------- | -----------------: |
| Google Ads |            $45,000 |
| SEO        |            $35,000 |
| Facebook   |            $10,000 |
| Referral   |            $10,000 |

**Outcome:**
- Expected revenue rises from **$320k to $368k** (+$48k with the exact same total spend).
- Platform concentration risk drops by **22%**.
- Expected booked jobs stay safely inside the 120-job operational capacity limit.
- Downside revenue risk stays within acceptable cash-flow boundaries.

---

### Formula Reference

- **Benchmark Engine:** `SORT()`, `UNIQUE()`, `FILTER()`, `SUMIFS()`
- **Risk Engine:** `STDEV.S()`, `SUMSQ()`
- **Simulation Engine:** `SEQUENCE()`, `NORM.INV()`, `RAND()`, `SUMPRODUCT()`, `COUNTIF()`
- **Optimization Engine:** `LET()`, `FILTER()`, `MAP()`, `LAMBDA()`, `MIN()`, `MAX()`, `SUM()`

### Built-in Data Validation Rules

| Field             | Rule                        | Behavior             |
| ----------------- | --------------------------- | -------------------- |
| Historical months | Minimum 12 months           | Validation check     |
| Spend             | Must be 0 or greater        | Rejects negative     |
| Revenue           | Must be 0 or greater        | Rejects negative     |
| Booked jobs       | Must not exceed leads       | Warning flag         |
| Budget allocation | Must equal total budget     | Solver check         |
| Channel limits    | Within min/max bounds       | Constraint check     |
| Marginal tiers    | Continuous spend intervals  | Calculation check    |
| Simulation count  | 100 to 5,000 runs           | Input validation     |
| Dynamic arrays    | Clear output spill ranges   | `#SPILL!` safeguard  |

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the browser trial or Excel workbook, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask about channel inputs, marginal ROAS, budget saturation, concentration risk, or capacity limits](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest additional channels, planning constraints, or decision views](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the marketing budget simulator issue form](https://github.com/HyVoid/Marketing-Budget-Allocation-Simulator/issues/new?template=bug-report.yml)
- **Product updates & changelog:** [Follow ongoing improvements and maintenance notes](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy reminder: Share anonymized or sample numbers only. Never upload ad-account credentials, customer lists, confidential campaign reports, or platform API tokens.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Marketing Budget Allocation Excel Template](https://www.theseusworkshop.com/l/owwsv?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=marketing-budget-allocation)
- **Browse all toolkits:** [Theseus Workshop](https://www.theseusworkshop.com/)

### Companion Tools

Explore related marketing decision tools that support adjacent stages of campaign auditing, reporting, and attribution:

- **[Marketing-Audit-Decision-Console](https://github.com/HyVoid/Marketing-Audit-Decision-Console)** — Audit marketing channel performance by reconciling ad spend with actual revenue attribution to decide what to fix first.
- **[Paid-Media-Data-Hub](https://github.com/HyVoid/Paid-Media-Data-Hub)** — Convert raw, messy paid media platform exports into standardized, decision-ready performance summaries.
- **[tiktok-marketing-roi-calculator](https://github.com/HyVoid/tiktok-marketing-roi-calculator)** — Benchmark TikTok campaign ROI and evaluate monthly agency actions against actual performance data.
- **[Membership-Engagement-Analytics-Workspace](https://github.com/HyVoid/Membership-Engagement-Analytics-Workspace)** — Identify churn risk and engagement drop-offs early across member participation history.
- **[crm-shopify-marketing-attribution-excel](https://github.com/HyVoid/crm-shopify-marketing-attribution-excel)** — Connect acquisition channels to CRM sales progression and Shopify revenue to see which spend drives real profit.
- **[igaming-affiliate-ftd-analyzer-excel](https://github.com/HyVoid/igaming-affiliate-ftd-analyzer-excel)** — Evaluate early depositor cohorts across affiliate traffic sources to decide what to scale, hold, review, or cut.

---

## License

The repository source code, documentation, and browser trial experience are licensed under the **Apache License 2.0**. See the `LICENSE` file for details.

The complete commercial Excel workbook (`.xlsx`) distributed through Theseus Workshop is governed by its applicable commercial purchase terms rather than the repository's Apache 2.0 license.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your marketing budget planning clearer, smoother, and more rewarding.
