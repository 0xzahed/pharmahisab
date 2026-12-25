# PharmaHisab

Stock, expiry dates and customer credit (বাকি) for small pharmacies, in one dashboard.

## Features

- Medicine list with company, stock, buy price and sell price
- Stock in and out with a movement ledger. Stock cannot go below zero
- Alerts for low stock, expired medicine and medicine expiring within 90 days
- Customer credit ledger with dues, payments and running balance in ৳

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/pharmahisab.git
cd pharmahisab
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/pharmahisab
```

Without `MONGODB_URI` the app keeps data in memory, so it resets when the server restarts.

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/medicines` | GET, POST, PATCH, DELETE | Manage medicines |
| `/api/medicines/stock` | POST | Record stock in or out |
| `/api/alerts` | GET | Low stock, expired and expiring items |
| `/api/dues` | GET, POST | Credit customers |
| `/api/dues/txn` | POST | Record a due or a payment |
| `/api/seed` | POST | Add demo data |

## Project structure

```text
app/       dashboard page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Mongoose.
