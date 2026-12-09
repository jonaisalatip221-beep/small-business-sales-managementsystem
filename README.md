# Small Business Sales Management System

A mobile-friendly web dashboard for a small business. It shows sales orders, revenue by category, best-selling products, and the USD to PHP exchange rate, with a switch to view revenue in dollars or pesos.

**Live app:** `<paste your Vercel link here>`

## APIs used

### 1. Fake Store API (products and orders)
Provides the starting product catalog (name, category, price, and rating count used as sample units sold). Revenue is calculated as price × units sold.

- Docs: https://fakestoreapi.com/docs
- Example request (products): https://fakestoreapi.com/products

### 2. Frankfurter API (exchange rates)
Provides daily USD to PHP rates, used for the 30-day rate chart and the PHP currency view.

- Docs: https://frankfurter.dev
- Example request: https://api.frankfurter.app/2026-11-09..2026-12-09?from=USD&to=PHP

Neither API needs an API key. If an API is unreachable, the app falls back to a backup source or built-in sample data and shows a notice instead of failing.

## Product management (CRUD)

The Products section lets you **create**, **read** (table and search), **update** (Edit), and **delete** (Confirm delete) products. All charts and totals update immediately. Changes are saved in the browser's localStorage, because the Fake Store API does not store new data. "Reload sample products" restores the API data.

## Charts

| Chart | Type | Data source |
|---|---|---|
| Revenue by category | Doughnut | Fake Store API + your product edits |
| Top 5 products by revenue | Horizontal bar | Fake Store API + your product edits |
| USD to PHP rate, last 30 days | Line | Frankfurter API |

## Run locally

Open `index.html` in a browser. There is no build step.

## Deploy on Vercel

1. Push `index.html` and `README.md` to a public GitHub repo.
2. In Vercel, choose Add New Project, import the repo, and click Deploy.
3. Open the Vercel link on your phone to confirm it works.

## Built with

HTML, CSS, JavaScript, and Chart.js 4.4.1.
