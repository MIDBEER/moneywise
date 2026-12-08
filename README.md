<p align="center">
  <img src="docs/images/banner.png" alt="MoneyWise — personal finance in one dashboard" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/next-js-16-000000-7f4985.svg" alt="Next.js 16" />
  <img src="docs/images/badges/react-19-61dafb-a00f5f.svg" alt="React 19" />
  <img src="docs/images/badges/typescript-5-3178c6-501e40.svg" alt="TypeScript" />
  <img src="docs/images/badges/supabase-postgresql-3fcf8e-86e5a2.svg" alt="Supabase" />
  <img src="docs/images/badges/chart-js-4-ff6384-c46f55.svg" alt="Chart.js" />
  <img src="docs/images/badges/status-in-development-f59e0b-995214.svg" alt="Status: in development" />
</p>

MoneyWise is a personal finance web app for tracking money across bank accounts, cash, e-wallets and credit cards. It shows where the month's money went, keeps a yearly income and spending plan, and includes a planner for retirement, investing, debt payoff and emergency funds. The interface is in Thai and amounts are in Thai baht.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/dashboard.png" alt="Dashboard: monthly income, spending, savings rate, net worth, six-month trend and spending by category" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/transactions.png" alt="Transactions: quick add, search, filters and CSV import" /></td>
    <td width="50%"><img src="docs/images/simulation.png" alt="Financial planner: retirement, investing, debt payoff and emergency fund" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Screenshots use generated demo data.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| Dashboard | Income, spending, net balance and savings rate for the month; net worth; budget progress; six-month income vs spending chart; spending by category |
| Transactions | Income, expense and transfer records with categories and accounts; **Quick Add** parses a typed line such as `coffee 65` into a record; search, type filter and CSV import |
| Accounts | Bank, cash, e-wallet, credit and loan accounts with total assets, liabilities and net worth |
| Budget | Monthly budgets by category and a yearly plan table for income, spending and savings |
| Financial planner | Retirement savings, long-term investing with compound growth, debt payoff (avalanche or snowball) and emergency fund targets |
| Settings | One click to load sample data for a quick demo |

## Tech stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Data:** Supabase (PostgreSQL) through `@supabase/supabase-js`
- **UI:** Chart.js with `react-chartjs-2`, Framer Motion, Material Icons
- **State:** Zustand for UI state

## Architecture

The code keeps database access, business rules and pages in separate layers, so pages never call Supabase directly.

```mermaid
flowchart LR
    UI["Pages<br/>src/app/*"] --> SVC["Services<br/>src/services/*<br/>calculations and rules"]
    SVC --> DATA["Data layer<br/>src/data/*<br/>Supabase queries"]
    DATA --> DB[("Supabase<br/>PostgreSQL")]
    UI --> STORE["UI store<br/>Zustand"]
```

## Notes

MoneyWise is a single-user app and does not have sign-in yet; it runs against a private Supabase project.

## Roadmap

- [x] Dashboard, transactions, accounts, budget and financial planner
- [ ] Sign-in and per-user row-level security
- [ ] Investments, savings goals and debt tracking pages
- [ ] Analytics and reports pages

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
