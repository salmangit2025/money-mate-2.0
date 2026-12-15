# MoneyMate

Daily income & expense tracker: custom calendar and dropdowns, 12 currencies, combined income/expense pie chart,
category-coloured cash-flow chart, budgets, CSV export, light/dark themes, mobile-friendly layout.

## Run
Requires Node 18+. No npm install needed.

    node server.js

Open http://127.0.0.1:3000

## Files
- server.js          REST backend (plain Node, saves to data/db.json)
- index.html         Complete frontend (HTML + CSS + JS in one file)
- package.json

## API
GET /api/state | PUT /api/transactions | PUT /api/budgets | DELETE /api/data

Without the server (opened as a file or on a static host) the app saves to browser storage instead.
Environment variables: PORT (default 3000), HOST (default 127.0.0.1; use 0.0.0.0 to expose on your network).
