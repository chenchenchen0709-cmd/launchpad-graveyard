# Launchpad Graveyard

**What really happens to Solana tokens after launch.**

A live analytics dashboard for the Superteam × CoinGecko **Long Tail** hackathon
(Analytics, Data & Media track). It answers, with real numbers: of the tokens
launched on each Solana launchpad (pump.fun, Raydium LaunchLab, Meteora DBC,
PumpSwap, FluxBeam), how many are still trading after 1, 7 and 30 days?

- **Survival curves** — % of pools still alive (any trade in the last 24h) at
  day 1 / 7 / 30, split by launchpad, with sample sizes shown.
- **Graveyard stats** — dead-pool rate, median FDV decay since launch
  (OHLCV first-candle proxy), and how many "dead" pump.fun pools actually
  graduated to Raydium instead of dying.
- **Fresh launches feed** — newest Solana pools, live from GeckoTerminal,
  auto-refreshing every 60s.
- **Pool inspector** — click any pool for OHLCV candlestick charts (daily /
  hourly), reserve, volume and 24h change.
- **SOL Treasury Stress Test** — public companies' SOL holdings with an
  adjustable cost-basis simulator (unrealized P&L at the live SOL price).

## Setup

No build step, no dependencies. Serve the folder statically:

```bash
# from this directory
python3 -m http.server 8080
# open http://localhost:8080
```

Or open `index.html` directly — the dashboard reads `data/snapshot.json`
(relative path) and fetches the live feed from GeckoTerminal in the browser.

### Regenerate the snapshot

```bash
node ../data/fetch-cohort.mjs   # from the repo root; Node 22+, stdlib only
```

This pulls keyless GeckoTerminal + CoinGecko data (rate-limited to ~30
calls/min, takes ~5 minutes) and writes `data/snapshot.json`. Run it daily
to grow the fresh-pool ledger (`data/ledger.json`), which is what makes the
day-1/day-7 survival numbers unbiased over time.

### With a CoinGecko API key (optional, recommended)

Copy `.env.example` to `.env` and add your key:

```bash
cp .env.example .env   # then edit COINGECKO_API_KEY=
```

The key enables the CoinGecko onchain `megafilter` retrospective cohorts
(7d/30d) in `data/fetch-cohort.mjs`, replacing the keyless listing sample.
**Never commit `.env` or any real key.** The dashboard itself works fully
keyless.

## How CoinGecko API is used

CoinGecko data is the core of this product, not decoration:

| Need | Endpoint | Key |
|---|---|---|
| Fresh pools (live feed) | GeckoTerminal `GET /networks/solana/new_pools` | No |
| Pool listings by launchpad (cohorts) | GeckoTerminal `GET /networks/solana/dexes/{dex}/pools` | No |
| Pool OHLCV (inspector + FDV decay) | GeckoTerminal `GET /networks/solana/pools/{addr}/ohlcv/{day\|hour}` | No |
| Pool detail (inspector) | GeckoTerminal `GET /networks/solana/pools/{addr}` | No |
| Token pools (graduation check) | GeckoTerminal `GET /networks/solana/tokens/{mint}/pools` | No |
| SOL price + public treasuries | CoinGecko `GET /simple/price`, `/companies/public_treasury/solana` | No |
| Retrospective cohorts (when key lands) | CoinGecko onchain `megafilter` (sorted by `pool_created_at`) | Analyst key |

Every data view carries the attribution "Data by CoinGecko API".

## How Solana is used

All data is Solana onchain data: every pool, price and trade in the dashboard
is a Solana pool (`network id: solana` on GeckoTerminal / CoinGecko onchain).
The product studies Solana's launchpad economy itself — token survival on
pump.fun, Raydium LaunchLab, Meteora DBC, PumpSwap and FluxBeam — and the
treasury view tracks SOL held by public companies. No wallet connection is
needed: this is a read-only analytics product.

## Methodology — the short version

- **Alive** = the pool had at least one trade in the last 24h (h24 volume > 0
  or h24 transactions > 0). Reserve is *not* used: `reserve_in_usd` is
  null/0 for many brand-new pools.
- **Retrospective sample** = GeckoTerminal DEX listings, pages 1–10 per
  launchpad (keyless pagination caps at page 10). Listings are
  activity-ordered, so never-traded pools are under-represented: retrospective
  survival % is an **upper bound** — the true rate is lower.
- **Ledger** = each snapshot run appends that day's `new_pools` census
  (near-complete) and re-checks aged pools. Day-1/day-7 survival from the
  ledger is unbiased and accrues from the first run.
- **FDV decay** = OHLCV day candles on a subsample; launch price = first
  candle open, change = latest close vs first open.
- **Graduation** = a dead pump.fun pool whose token has a live pool on
  Raydium/PumpSwap counts as graduated, not dead.
- Full detail is on the dashboard itself (Methodology section) and in
  `data/fetch-cohort.mjs`.

## Screenshots

![Survival curves and KPIs](screenshots/01-overview.png)
![Fresh launches and pool inspector](screenshots/02-feed-inspector.png)
![SOL Treasury Stress Test](screenshots/03-treasuries.png)

## Submission

- Hackathon: Superteam × CoinGecko Long Tail, Analytics track — deadline
  Dec 15, 2026, 23:59 UTC. Results Dec 22.
- Live demo: GitHub Pages (this repo).
- Demo video: ≤ 3 min (link added at submission).
