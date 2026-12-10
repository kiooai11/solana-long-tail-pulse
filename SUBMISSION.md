# Long Tail submission — Solana Long-Tail Pulse (Analytics, Data & Media)

Project name: Solana Long-Tail Pulse
Tagline: Which Solana narratives are gaining share — live CoinGecko rotation signal + auto-written weekly note.

Description (paste):
Solana Long-Tail Pulse turns CoinGecko category and Solana-ecosystem market data into one answer: is capital rotating between Solana narratives, drifting, or flat? It ranks Solana-relevant categories (AI agents, DePIN, Solana memes, DeFi, gaming) by 24h market-cap change, flags >20% category prints as likely reclassifications instead of feeding them into the signal, filters stablecoins/wrapped assets out of the movers table, and generates a shareable markdown weekly note where every figure traces to the live API response on screen. Connect a Solana wallet (read-only) to see your SOL next to the pulse.

How CoinGecko API is used:
GET /coins/categories drives the narrative-rotation ranking and ROTATING/DRIFTING/FLAT signal. GET /coins/markets?category=solana-ecosystem (24h+7d) drives the ecosystem basket, cap-weighted move and top-movers table. Works on the public API; uses the Analyst key (pro-api) when provided via localStorage. Attribution in footer + exported notes.

How Solana is used:
The product is Solana-ecosystem analytics end to end, plus Phantom/Solflare wallet connect with read-only getBalance on Solana mainnet RPC. No transactions requested.

Links to fill at submit:
- Live app/demo: (GitHub Pages or repo link)
- GitHub repo: https://github.com/kiooai11/solana-long-tail-pulse (create + upload first)
- Demo video: demo.mp4 in repo (28s) — upload to YouTube/Loom/X if form needs a video URL, or link the repo file
