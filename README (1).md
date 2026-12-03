# ATN — Arthur Trading Network (Full-Stack Project Package)

This package combines your **ATN Frontend Portal** (`public/index.html`) with a **Node.js / Express + PostgreSQL Ledger Backend** (`server.js` and `db/schema.sql`) engineered to address launch-critical security, accounting, and payment requirements.

## Project Structure

```text
atn-project/
├── public/
│   └── index.html          # Your complete ATN Investor & Admin web portal
├── db/
│   └── schema.sql          # PostgreSQL schema (users, pool_state, investor_positions, deposits, withdrawals, ledger_entries, audit_logs)
├── scripts/
│   └── init-db.js          # Database schema initializer + Super Admin bootstrap
├── server.js               # Express API with JWT auth, RBAC, rate limiting, atomic NAV unit math & webhook verification
├── package.json            # Production dependencies
├── .env.example            # Environment variable template
└── README.md               # Setup & deployment guide
```

## Quick Start

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Update `DATABASE_URL`, `JWT_SECRET` (64+ random characters), and your payment gateway secrets in `.env`.

3. **Initialize PostgreSQL database**
   ```bash
   npm run db:init
   ```

4. **Start the server**
   ```bash
   npm start
   ```
   Open `http://localhost:4000` (health check at `http://localhost:4000/api/health`).

## Key Production Safeguards Included

- **Proportional NAV Unit Accounting:** Deposits mint pool units at the active `unit_price_ugx`; trading P&L updates `unit_price_ugx` across all active units proportionally; withdrawals burn units at current `unit_price_ugx` so remaining investors are never diluted or artificially credited.
- **Duplicate Reference Protection:** `payment_ref` and `gateway_tx_id` have `UNIQUE` database constraints and row-level locks (`SELECT ... FOR UPDATE`).
- **Two-Step Withdrawal Lifecycle:** Separate `APPROVED` and `PAID` endpoints with audit logging on every state transition.
- **Security Hardening:** `bcrypt` password hashing, JWT role-based access control (`INVESTOR`, `SUPPORT`, `FINANCE`, `TRADER`, `SUPER_ADMIN`), `helmet` headers, rate limiting, and HMAC webhook signature verification.
