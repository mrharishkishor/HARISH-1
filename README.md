# Smart Expense Tracker

Record everyday spending and stay on top of your budget.

## Features
Add and delete expenses; category and text filters; total and average in Indian rupees; newest date first; browser persistence and JSON export.

## Run locally
1. Clone this repository or download ZIP.
2. Open `index.html` in a modern browser, or run `python3 -m http.server 8000` and visit http://localhost:8000.
3. Add records and use search, filter, and export.

## Tech stack
HTML5, CSS3, vanilla JavaScript, localStorage. No external packages, server or account needed.

## Architecture
`index.html` → `app.js` (UI/storage) → `model.js` (validation and business logic). `style.css` handles responsive layout.

## Tests
Run `node test.js` using Node.js 18+. Manual checks: add valid record, reject invalid input, filter, delete, refresh to verify persistence, export JSON; check narrow screen layout.

## STRiDE project documentation
See [project report](docs/PROJECT.md), including problem statement, methodology, outcomes, limitations and future scope.

## Limitations
Data is stored in the current browser only; clearing site data deletes it. Export is a backup snapshot, not an import/sync feature. No production security or multi-user access.
