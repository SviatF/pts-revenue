# PTS Finance

Lightweight internal revenue, payroll and profitability dashboard for PTS Cooperation.

## Stack

- Vanilla HTML
- Vanilla CSS
- Vanilla JavaScript
- No framework
- No runtime dependencies
- No chart library
- No backend in V1
- Data stored in browser localStorage

This makes the site suitable for a static Cloudflare Pages deployment with practically no application-side CPU cost.

## Payroll model

For a project with:
- Revenue: $300
- Targetologist: $100 fixed
- Performance marketer: 30%
- Lead manager: 5% of full project revenue

The dashboard calculates:
- Performance base = $300 - $100 = $200
- Performance salary = $200 × 30% = $60
- Lead manager salary = $300 × 5% = $15
- Project payroll = $175
- Project contribution before agency-wide salaries = $125
- Agency net = $125 - any additional fixed monthly team rates
- Agency margin = Agency net / $300

## Features

- Monthly revenue / payroll / agency net overview
- Revenue vs agency net (after fixed team salaries) 12-month chart
- Project profitability table
- Automatic salary formulas
- Team assignments
- Individual salary history
- Payroll analytics by role
- Agency margin chart
- Profitability ranking
- Payment status: paid / pending / overdue
- Month closing with immutable monthly snapshots
- JSON backup export/import
- Responsive black/white UI

## Monthly snapshots

Current project settings are treated as live data. Press **Close month** to freeze that month's economics into snapshots. Once a month is closed, later changes to project fees or salary rates do not rewrite that historical month.

## Deploy to Cloudflare Pages

Use the repository as a static site.

- Build command: leave empty
- Build output directory: `.`

No Node runtime is required.

## Persistence note

V1 stores data locally in the browser. This is deliberate to keep hosting and CPU usage effectively zero.

For secure multi-device or multi-user sync later, add Cloudflare D1 / KV or another small datastore and protect the dashboard with Cloudflare Access.

## Fixed monthly salaries for every role

Team members (targetologists, performance marketers, lead managers, developers) may have
a **fixed monthly salary** in addition to their project-based earnings.

- Open **Team**, select any employee card, and use **Edit rate** to set their monthly base.
- The base salary is an agency-wide operating expense and is **not** automatically attributed to individual projects.
- Project salaries and commissions continue to use their existing project rules. To use a fixed-only payment model for a lead manager, set the relevant project lead-manager percentages to **0%**.
- An employee's total accrued salary = project earnings + fixed monthly salary.
- Base salary updates take effect from the selected month and do not rewrite prior month settings.
- Closing a month freezes its fixed salary total, per-person rates, and role subtotals.
- Old developer-only fixed salary records and closed monthly snapshots remain supported.

**Accounting:** The top-level **Agency net** is now the single financial result, calculated as
total project revenue minus project-level payroll and minus all agency-wide fixed monthly
salary rates (across every team role). Total payroll includes both components.
The three former operating-summary cards were removed from Overview. The same net
figure drives the main KPI, agency margin, history charts, cost breakdown, portfolio
summary and profit run-rate; fixed monthly rates are subtracted exactly once.
Individual project profit figures still show project contribution before overhead;
there is no arbitrary allocation of shared salaries across clients.

Other expenses such as rent, software subscriptions, and taxes are **not** included in
Agency net unless added to the financial model separately.


## Compact Projects view and recovery

Projects display responsive cards with the fee, project contribution before shared operating expenses, margin and assigned specialists' salaries. The summary KPIs and financial formulas are unchanged. Delete moves the entire project bundle (project, monthly terms and snapshots) to local trash, excluding it from active calculations. Restore the trash or recover missing project IDs with their terms and snapshots from an older JSON backup without replacing existing projects or team records. Data deleted before this update requires an old backup or browser copy. No server persistence was added.
