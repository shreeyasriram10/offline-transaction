# OffPay AI (CheckMates Offline)

A browser-based prototype of an offline payment flow: users record "promise tokens" while disconnected, a rule-based risk check approves or blocks each payment, and pending tokens are marked as settled during a simulated bank sync.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

## Overview

OffPay AI explores how digital payments could keep working when connectivity drops, such as during disasters or in rural areas with patchy networks. Instead of moving money in real time, the sender creates a signed-looking IOU (a promise token) that is stored on the device and settled later, once the device is back online.

This is a front-end prototype. Accounts, transactions and trust scores live in the browser's `localStorage`. An optional Express server provides an in-memory mock API, and only emergency-mode payments call it from the UI. No real money moves and no bank is contacted.

## Problem

Card and UPI payments assume a live connection to a bank. When the network fails, people fall back to cash or informal credit with no record. The project asks: can a device record a payment intent offline, apply some risk limits locally, and reconcile it later?

## Features

Implemented in the UI:

- **Account sign-up and login** with an Account ID and a 4 to 6 digit PIN, stored in `localStorage` (prototype only, PINs are kept in plain text).
- **Trust score dashboard** with a circular meter, a Green / Yellow / Red zone (85+ / 50 to 84 / below 50), star rating and device profile (device ID and age).
- **Payment page** with Normal, Emergency and Lend modes, a live risk panel, a PIN-format check and a confirmation step.
- **Promise tokens**: each payment gets an ID (`PRO-<time>-<random>`), a device "signature", a timestamp and a 30-day expiry. The signature is a Base64 string of device ID plus time, not a cryptographic signature.
- **Transaction history** with status and zone filters, digital receipts (print or download) and statistics.
- **Sync** that marks pending tokens as synced after an animated multi-step progress bar, and marks tokens past their expiry as expired.
- **Trusted people list** for quick reuse of frequent receivers.
- **Points and stars**: points are added per payment and per sync; stars are derived from transaction count, volume and trust score.

Simulated or partial:

- **Device monitor** on the dashboard: the fingerprint scan is a timer with a random 90 percent success rate, the location check always succeeds after a delay, and the PIN check compares against the logged-in user's PIN. Each success raises the trust score.
- **Split payment** collects names and amounts in the UI but is not used when the payment is processed.
- **Lend mode** is a label on the transaction; there is no repayment tracking yet.
- **Emergency mode** posts to `http://localhost:3000/api/transactions/emergency`. If the server is not running, or the account exists only in the browser, the payment is saved locally as `offline_pending`.

### How the "AI" risk check works

The risk check is a hand-written rule set in `static/js/ai.js` (`makeAIDecision`), not a trained model. It starts at 85 percent "confidence" and adjusts it with fixed rules:

| Rule | Effect |
|------|--------|
| Amount of 10,000 or more | Yellow zone, confirmation required |
| Amount of 50,000 or more | Decision becomes WARN |
| Trust score below 50 and amount above 5,000 | BLOCK |
| PIN not 4 to 6 digits | BLOCK |
| Trust score 85 or more | Small confidence boost |

The server's `/api/analysis/ai-decision` endpoint uses a different rule: BLOCK if the amount is more than `trustScore x 1000`, REQUIRE_CONFIRMATION if it is more than `trustScore x 500`.

Trust score changes are also rule-based: new accounts start at 35, a payment sync adds 2 (3 in emergency mode), a successful fingerprint scan adds 5, and a PIN check adds 3. On login, accounts older than 7 days, with more than 5 transactions, or used on more than one device get a random score between 85 and 94.

## How it works

```mermaid
flowchart LR
    U[User] --> P[Payment page]
    P --> R["Rule-based risk check (ai.js)"]
    R -->|BLOCK| X[Alert shown]
    R -->|ALLOW / WARN| T[Promise token]
    T --> LS[(localStorage)]
    T -->|Emergency mode only| API["Express mock API (server.js)"]
    LS --> H[History page]
    H --> S[Simulated sync]
    S --> LS
```

## Tech stack

| Layer | Technology |
|-------|------------|
| Front end | HTML, CSS, vanilla JavaScript (no framework, no build step) |
| Storage | Browser `localStorage` and `sessionStorage` |
| Optional server | Node.js, Express 4, `cors`, `body-parser` |
| Hosting config | `vercel.json` (static routes for `/`, `/dashboard`, `/payment`, `/history`) |

## Getting started

### Prerequisites

- A modern browser
- Node.js 18 or later (only for the optional server and the test script, which uses the built-in `fetch`)

### Option 1: front end only

Open `index.html` in a browser, or serve the folder with any static server (for example VS Code Live Server). Create an account on the sign-up tab, then log in. Emergency-mode payments will fall back to offline storage because no API is running.

### Option 2: with the Express server

```bash
npm install
npm start          # runs node server.js on http://localhost:3000
```

The port can be changed with the `PORT` environment variable, but the front end and the test script call port 3000 directly. No other environment variables are used, so there is no `.env` file.

Open `http://localhost:3000`. The server serves the same HTML pages plus the mock API.

**Demo account:** `ACC001` / PIN `1234` exists only in the server's in-memory data. The login page checks `localStorage`, so in the browser you need to create your own account.

## API reference

All data is held in memory and resets when the server restarts.

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/auth/register` | Create a user (`name`, `accountID`, `pin`) |
| POST | `/api/auth/login` | Check `accountID` and `pin` |
| GET | `/api/transactions/:accountID` | List a user's transactions |
| POST | `/api/transactions/create` | Record a promise token |
| POST | `/api/transactions/emergency` | Record an emergency token (limit 100,000) |
| POST | `/api/transactions/sync` | Mark pending tokens as synced, add 5 to trust score |
| POST | `/api/analysis/trust` | Return trust score and LOW / MEDIUM / HIGH risk |
| POST | `/api/analysis/ai-decision` | Rule-based ALLOW / REQUIRE_CONFIRMATION / BLOCK |
| GET | `/api/stats/:accountID` | Totals, synced and pending counts |

Example:

```bash
curl -X POST http://localhost:3000/api/analysis/ai-decision \
  -H "Content-Type: application/json" \
  -d '{"accountID":"ACC001","amount":90000}'
```

## Testing

There is no automated test suite. `test-emergency.js` is a manual smoke test that posts a sample emergency transaction:

```bash
npm start            # in one terminal
node test-emergency.js   # in another; expects the server on port 3000
```

## Project structure

```
offline-transaction/
├── index.html          # login and sign-up
├── dashboard.html      # trust score, quick actions, device monitor
├── payment.html        # payment form, risk panel, promise token
├── history.html        # history, filters, receipts, sync
├── static/
│   ├── css/style.css
│   └── js/
│       ├── app.js        # shared state, auth, helpers
│       ├── ai.js         # rule-based risk check
│       ├── trust.js      # baseline trust helpers
│       ├── dashboard.js
│       ├── payment.js
│       └── history.js
├── server.js           # optional Express mock API
├── test-emergency.js   # manual API smoke test
├── START.js            # prints a project overview to the console
├── vercel.json
└── package.json
```

The many `*.md` files in the root are development notes written during the build and are not needed to run the project.

## Known limitations

- PINs and user records are stored unencrypted in `localStorage`; anyone with access to the browser can read or edit them, including the trust score.
- The payment form validates the PIN format but does not compare it with the account PIN.
- Trust zone thresholds differ between the front end (85 / 50) and the server (70 / 40).
- The emergency API URL is hard-coded to `localhost:3000`, so it does not work on a static deployment.

## Roadmap

- Replace the rule set with a model trained on transaction data, or keep the rules and make them configurable
- Real cryptographic signing of promise tokens (for example Web Crypto with a per-device key pair)
- Hash PINs and move accounts to the server with a persistent database
- Use one source of truth for trust thresholds
- Wire up split payments and lend-mode repayment tracking
- Add automated tests for the risk rules and API

## Author

Built by [Shreeya S](https://github.com/shreeyasriram10) with team CheckMates.

## License

License: not yet specified. (`package.json` lists MIT, but the repository has no LICENSE file.)
