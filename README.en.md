[🇧🇷 Português](README.md) | 🇺🇸 English

# Finance Dashboard — cash flow by year, month and cost center

An interactive financial dashboard for a nonprofit educational institution, built as **a single static HTML file** (no build step). It shows credits, debits and balance by year, month and cost center, a forecast tab ("Previsto"), and exports a PDF report.

**[🔗 Live demo](https://andrescultori.github.io/dashboard-financeiro/)** — opens without login.

> ⚠️ **Everything here is fictional.** The "Instituto Horizonte" name and all figures are invented. This repository is a **generated copy** of a real production system: a script replaces the data layer with generated sample data and removes names, logos and keys.

![Annual overview](screenshots/dashboard-anual.png)

| Monthly report | Forecast |
|---|---|
| ![Monthly report](screenshots/relatorio-mensal.png) | ![Forecast](screenshots/previsto.png) |

## How the real system works

1. **Source:** the institution's financial ERP.
2. **Daily load:** a scheduled task in Claude reads the ERP through an MCP server (read-only tools), consolidates paid entries (last 45 days) and open items (forecast), and sends them to a Supabase Edge Function that stores and publishes them.
3. **Delivery:** the page holds no data. The numbers sit in Supabase and are only delivered after a Microsoft login, to e-mails on an allow-list (Row Level Security).
4. **Hosting:** static page, no server to maintain, near-zero running cost.

## What this demo contains

- The same `index.html` as production, except the Supabase client is replaced by a stub that returns generated data. "Sign out" and "Sign in with Microsoft" only toggle a demo session.
- Charts with Chart.js, a cost-center filter, forecast tab and PDF export, all running in the browser.

## Technical highlights

- Single self-contained file, Chart.js embedded, reduced-motion support.
- Access control done in the database (RLS), never in the front end.
- Automated tests (Playwright) with 100% fictional data run in the private source repository.
- The demo generator fails if any institution name, key or ERP reference remains in the output.

---
Developed by [André Scultori](https://github.com/andrescultori) · © 2026 · [GitHub](https://github.com/andrescultori/dashboard-financeiro)
