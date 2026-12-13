# UpDn: a trading terminal for Bitcoin prediction markets

A case study of a live trading application I designed, built and operate: what problem it solves, how it is put together, and how I brought it back to life after the exchange it trades on changed its protocol twice.

![UpDn dashboard](docs/dashboard.png)

| | |
|---|---|
| **What** | A real-time terminal for Polymarket's 15-minute "Bitcoin Up or Down" contracts: live prices, a fair-value model, and one-click order execution |
| **My role** | Everything: problem framing, pricing model, architecture, code, deployment, operations |
| **Period** | January 2026 to today |
| **Status** | Live, in production. I am its only user, and so far it has placed only small test trades |
| **Stack** | Python (FastAPI) · TypeScript (Next.js, Node.js) · Rust · PostgreSQL (Supabase) · AWS · Vercel |
| **Web3** | Wallet-signed orders, funds in a smart-contract wallet, settlement on Polygon. An integration with Polymarket's contracts, not smart-contract development |
| **Size** | About 18,000 lines of Python, 10,500 of TypeScript and 2,500 of Rust, in 187 commits |
| **Code** | Private. It runs a live system and contains my pricing calibration |

## Why I built it

Every 15 minutes, Polymarket lists a contract that asks one question: will Bitcoin finish this quarter of an hour above or below the price it started at? Each side trades between 0 and 1 dollar and pays 1 dollar if it wins. In trading terms it is a very short-dated binary option.

I come from 12 years of trading, and three things bothered me about trading this contract on Polymarket's own website:

- **No view of fair value.** The site shows the market price. It says nothing about what the contract should be worth given where Bitcoin is, how volatile it is, and how much time is left.
- **Too slow for a 15-minute product.** Adjusting a position took several clicks and a mental calculation, while the price moved.
- **No trader's view of the position.** Average cost per side, profit if Up wins, profit if Down wins, what it costs to rebalance: all of it had to be worked out by hand.

So I built the screen I wanted to trade from.

## What it does

![BTC chart with volatility cones and the calibration strip](docs/cones.png)

**See the market**
- Live Bitcoin price and one-minute candles from Binance.
- Live order book and trade prints for both sides of the contract.
- The contract's exact settlement reference, a 60-second average price, followed second by second.

**Judge the price**
- A fair value for each side, updated continuously and drawn against the market price.
- Six kinds of volatility cone on the Bitcoin chart, showing where the price is likely to finish.
- Projected price paths, built by finding past contracts that looked like the current one.
- Empirical probabilities from over 40,000 past contracts: how often Bitcoin finished up, given its move so far, the minute, and how long it has spent above the opening price.

**Trade**
- Market orders in one click, and limit orders that join the best bid or ask.
- Calculated buttons that size themselves from the position and the order book: rebalance to a target combined cost, rebalance a losing side, take profit, buy the cheap side at the minimum size.
- Claim winnings and withdraw funds from the same screen.

**Keep track**
- Position per side with average cost, floating profit, and the result if either side wins.
- Trade history with fees, maker or taker status, and the button each trade came from.
- A calibration panel that scores the model against what actually happened.

![Fair value against market price](docs/fair-value.png)

## How it is built

```mermaid
flowchart TB
    subgraph DS[Data sources]
        B[Binance<br/>BTC price]
        P[Polymarket<br/>order book]
        D[Deribit<br/>implied volatility]
    end
    subgraph SRV[Server on AWS]
        O[Python backend<br/>FastAPI, WebSocket hub]
        FV[Fair-value service<br/>Rust]
        PR[Projection service<br/>Rust]
        OS[Order service<br/>Node.js]
    end
    DB[(PostgreSQL<br/>Supabase)]
    UI[Web app<br/>Next.js on Vercel]
    PM[Polymarket<br/>exchange]
    PV[Privy<br/>wallets and signing]

    B --> O
    P --> O
    D --> O
    O <--> FV
    O <--> PR
    O <--> DB
    O <-->|live state, 10 times a second| UI
    O -->|orders| OS
    OS --> PV
    OS --> PM
```

Four languages, each where it earns its place:

| Part | Language | Why |
|---|---|---|
| Backend | Python, FastAPI | Coordinates the data feeds, holds each user's session, and pushes one consolidated state to the screen over a WebSocket |
| Fair value and projections | Rust | The numerical work runs on every tick. Both services are optional: if one is down, a Python fallback takes over and the screen keeps working |
| Order service | TypeScript, Node.js | Polymarket's official SDK, with the signing method the app needs, exists only in TypeScript |
| Web app | TypeScript, Next.js, React | One dense trading screen, charts included |

Some design decisions I would defend in an interview:

- **Feeds push, nothing polls.** Every data source calls back when it has news. The backend merges them into one state object and sends it to the browser at most ten times a second.
- **Each user is isolated.** Every login gets its own session, position record and limits. Wallets are worked out from the verified login alone. Nothing the browser claims about wallets is trusted, because believing it would let one user trade with another's wallet.
- **The database is the record.** Orders are saved once per order and updated as they fill, so a restart, a retry or a duplicate message cannot create a second copy of a trade.

## The pricing side

The model answers one question, continuously: given where Bitcoin is relative to the opening price, its current volatility and the time left, what is the probability that it finishes above?

- **Fair value** comes from an option-pricing formula, fed with realised volatility from recent candles and implied volatility from the options market.
- **Volatility cones** come in six kinds: plain Gaussian, a calibrated version for fat tails, Student-t, regime-adjusted, purely empirical, and one derived from implied volatility. Seeing them together shows where the simple model is too confident.
- **Projections** use kernel density matching over the last 90 days of contracts to find the ones that most resemble the current one, and draw how those went on.
- **Calibration** is measured, not assumed. The app records its own forecasts every minute and scores them against outcomes with the Brier score, next to the market's own score for the same minutes.

The parameters and the calibration data are the part I keep private.

## The trading side

This is where most of the engineering care went, because mistakes here cost money.

```mermaid
sequenceDiagram
    participant U as Screen
    participant B as Backend
    participant S as Order service
    participant V as Privy
    participant M as Polymarket
    U->>B: Buy 20 Up
    B->>B: Check daily limits, size from the order book
    B->>S: Place order
    S->>V: Sign with the user's wallet
    V-->>S: Signature
    S->>M: Submit
    M-->>S: Filled 20 at 0.51
    S-->>B: Result
    B->>B: Save the fill, update the position
    B-->>U: New position and balance
```

- **One order at a time, and never a guess.** If the answer to an order is lost, through a timeout or a dropped connection, the order may still have filled. The user's next order waits while the account's trades are looked up, so the same purchase cannot be made twice.
- **Orders are sized from the book the user saw.** A buy spends the number of shares times the average price across the levels it will consume, so the user gets the shares they asked for.
- **Limit orders only rest.** "Join Bid" and "Join Ask" are sent post-only, so one that would trade immediately is refused with a plain message instead of quietly paying a taker fee.
- **Daily limits per user**, on order size, total buys and loss, checked before any order leaves the backend. Selling is never blocked. A second cap sits in the order service.
- **Private keys never reach my server.** They stay with the wallet provider. The server holds a key that lets it ask for a signature on a wallet whose owner has granted that permission.
- **Fees are checked against reality.** I confirmed the exchange's fee formula against real fills, to the sixth decimal, before trusting any profit figure on screen.

## The hard part: the exchange changed underneath the app

From late January to April 2026, UpDn placed my orders on the live market. Then Polymarket changed how orders are signed and where funds are held. In October it changed again, moving these markets to new contracts and a new kind of position token. Order placement in UpDn was hand-written against the old protocol. It stopped working, and a first attempt to patch it in May failed.

In December I came back to it with a time limit of one working day to find out whether it could be saved.

**1. Prove the smallest thing first.** Before touching the application, I wrote a short standalone script: Polymarket's official SDK, my wallet, one tiny order priced far from the market. Once a missing approval was set, the order was accepted. That one result showed the route was open and that the May approach, fixing my own signing code, had been the wrong fight.

**2. Choose the architecture on evidence.** The SDK's signing method existed only in TypeScript, and my backend is Python. I weighed three options:

| Option | For | Against | Decision |
|---|---|---|---|
| A small order service in Node.js next to the backend | Strategy, risk and pricing code stay untouched. The exchange maintains the hard part | One more service to run | **Chosen** |
| Rewrite my own signing code for the new protocol | No new service | It had already failed once, and would break again at the next protocol change | Rejected |
| Use the Python SDK by taking users' private keys out of the wallet provider | Stays in one language | I would hold users' keys. Unacceptable for security | Rejected |

**3. Find what else the protocol change had broken.** Getting an order through was only the start. Each next step exposed another assumption from the old protocol:

- The new markets needed a new set of on-chain approvals, which had to be found and set.
- Share balances and winnings had moved to a different contract, so the screen showed zero shares and nothing to claim.
- The fee formula had changed, and fees were now charged in dollars and no longer in shares.
- The exchange's order lookups came back empty for the new wallet type, so limit orders had to be followed through the account's fills instead.

**4. Use the opening to clean up.** With the old order path replaced, I removed what it had made unnecessary and split what had grown too large.

| | Before | After |
|---|---|---|
| Backend entry file | 7,578 lines | 306 lines, with routes split by area |
| Main screen component | 1,876 lines | 1,058 lines, with the button maths moved into separate pure functions |
| Lines changed in the migration | | About 31,800 removed, 10,200 added |
| Automated tests | 28 | 227 |
| Order placement | Hand-written signing | Official SDK behind a small service |

**Result.** A real order was filled and settled within two hours of starting. By the third day the new version was in production: market orders, limit orders, the calculated buttons, claims, withdrawals and first-time setup for a new account, each confirmed live before release.

## Engineering practice

- **227 automated tests**, 188 for the backend and 39 for the order service, covering order sizing, fills, lost answers, limits and the wallet logic. None of them needs the exchange or real keys.
- **Tests gate deployment.** A push to the main branch runs both suites and the type checker. Only if they pass are the changed services deployed to the server. The website deploys through Vercel.
- **Changes ship behind a switch.** The new order path was built next to the old one and turned on by a setting, so the old behaviour stayed available until the new one was proven.
- **A known way back.** The release note records the commit to roll back to.
- **Proof before claims.** Every step of the migration was checked against the exchange's own numbers: balances before and after, fees, fills.

![Trade history](docs/history.png)

## What it is not, yet

I would rather state the limits than have them found:

- **Test trades only, so far.** Every order placed through it has been a small test, on the live market with real funds. It behaves as designed: fills, fees and balances match the exchange's own figures.
- **It is a single-operator tool.** The code supports many users, but opening it to the public is a different project.
- **Location.** Polymarket restricts access by country. The app does not yet check where a user is, which is one reason it is not open.
- **Custody.** The server can ask for signatures on a user's wallet without a policy limiting what it may sign. Before anyone else's funds were involved, withdrawals would have to be signed in the user's own browser and the server restricted to trading actions.
- **Automation.** A rule-based strategy exists in the code and computes signals. It is not connected to order placement. Every trade is a manual decision.

## What this project shows

| Skill | Where to see it |
|---|---|
| Framing a problem from domain knowledge | A trader's view of a product that the exchange's own site does not give |
| Quantitative modelling | Fair value, six volatility cones, pattern-matched projections, measured calibration |
| Data engineering | Four live feeds merged into one state; a year of contract history driving the empirical tables |
| Full-stack development | Python, TypeScript and Rust services, a PostgreSQL database, a real-time web front end |
| Web3 integration | Embedded wallets, delegated order signing, on-chain approvals and claims on Polygon |
| Decisions under uncertainty | The December migration: smallest proof first, options weighed, a time limit set in advance |
| Operating a live system | Automated deployment gated by tests, feature switches, daily limits, a rollback point |
| Knowing the limits | Custody and location named as open, not glossed over |

## Contact

[vince@tuscanhill.io](mailto:vince@tuscanhill.io) · Open to roles and missions in Luxembourg, Malta or remote (EU).
