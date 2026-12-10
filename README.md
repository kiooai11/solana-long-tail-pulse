# Solana Long-Tail Pulse

**Narrative rotation tracker for Solana** — which sectors (AI agents, DePIN, Solana memes, DeFi, gaming…) are gaining share in the last 24h, which top Solana-ecosystem tokens are carrying the move, and an auto-written weekly note you can paste into a newsletter or X thread.

Built during the **Long Tail hackathon** (CoinGecko × Superteam, 1–15 Dec 2026), Analytics, Data & Media track.

![Dashboard](assets/screenshot-dashboard.png)

## Run it (30 seconds)

No build step, no backend:

```bash
cd web && python3 -m http.server 8000
# open http://localhost:8000
```

It works immediately against the public CoinGecko API. With a hackathon Analyst key you get higher limits: open the browser console on the page and run `localStorage.setItem('cg_key','YOUR_KEY')`, then refresh. The key stays in your browser — it is never committed or sent anywhere except CoinGecko. See `.env.example`.

## What it does

1. **Narrative rotation** — Solana-relevant CoinGecko categories ranked by 24h market-cap change, with momentum bars. Categories moving >20% in 24h are flagged as likely reclassifications and excluded from the signal (we caught RWA printing +75% this way during development — the tool says so instead of lying with it).
2. **Rotation signal** — ROTATING / DRIFTING / FLAT from the leader–laggard spread, with the reasoning in plain words.
3. **Top movers** — Solana-ecosystem coins (top 50 by market cap) sorted by absolute 7-day move. Stablecoins and wrapped/bridged assets are filtered out so USDT doesn't "win" the movers table.
4. **Auto-written weekly note** — a markdown recap generated from the exact numbers on screen; copy or download in one click.
5. **Wallet pulse** — connect Phantom/Solflare (read-only) to see your SOL balance next to the market signal. No transaction is ever requested.

## How CoinGecko API is used

- `GET /coins/categories` — category market caps + 24h change drive the rotation ranking and signal.
- `GET /coins/markets?category=solana-ecosystem&price_change_percentage=24h,7d` — ecosystem basket, cap-weighted move, and movers table.
- Public API by default; Analyst key (pro-api + `x-cg-pro-api-key`) when provided. Data attributed in the page footer and in every exported note, per the CoinGecko attribution guide.

## How Solana is used

- The entire product is Solana-ecosystem analytics (CoinGecko `solana-ecosystem` category + Solana-relevant narratives).
- Solana wallet connect (Phantom/Solflare via `window.solana`) with a read-only `getBalance` call to Solana mainnet RPC.

## Demo

`demo.mp4` (28s) walks the four screens with live 10 Dec 2026 data. Screenshots in `assets/`.

## Honest limitations

- Public API rate limits can briefly block refreshes; the page says so and recovers.
- Category membership is CoinGecko's; bridged assets appear in the ecosystem basket, hence the stable/wrapped filter.
- Not financial advice.
