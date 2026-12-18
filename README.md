# msrp

**The window sticker for Solana coins.** Paste a coin address and MSRP reads the blockchain to show who made the coin, who funded the people who made it, what else they launched, and how much of the coin independent wallets really hold.

It's read-only. There's no wallet connection, no sign-up and no keys, and it's not financial advice.

![A sticker for a pump.fun coin: $2 of its $1.39K market cap held by independent wallets, a 3-of-5 rating and four flags](docs/screenshots/real-sticker-desktop.png)

## What a sticker shows
- **The big number (sticker price):** the part of the market cap held by wallets with no detected link to the creator or to each other.
- **Rating:** five dots. It measures how open the ownership is, not where the price goes.
- **Creator:** the wallet that made the coin, the wallet that funded it, and how long before launch.
- **Family:** other wallets the same funder paid, the coins they launched, and how often the creator sold within 30 minutes.
- **Holders:** linked / pools / independent / untraced.
- **Flags:** up to four, such as `launch & sell`, `linked 48%` or `authorities off`. Everything else is under **details**.

## How it works
Many meme coins come from launch factories: fund a fresh wallet, launch with a dev buy, sell fast, sweep the SOL back. MSRP runs that playbook backwards. It follows the creator's funding, finds the other wallets the same funder paid and the coins they launched, and checks the top holders for shared funders and same-block bundle buys. Each sticker stays inside a fixed budget of blockchain requests so it runs on Cloudflare's free plan. See [docs/CONCEPT.md](docs/CONCEPT.md).

## Docs
- Put it online: [docs/MY_ACTIONS.md](docs/MY_ACTIONS.md) (one-time Cloudflare connection, a free Helius key, a free database).
- How it makes money: [docs/MONEY.md](docs/MONEY.md).
- What's done and every decision made: [docs/PROGRESS.md](docs/PROGRESS.md).
- What could come next: [NEXT_STEPS.md](NEXT_STEPS.md).
- Design rules: [docs/DESIGN.md](docs/DESIGN.md).

## For developers
```bash
npm ci
npm run check      # typecheck, lint, tests, Cloudflare dry-run
npm run dev        # local site on http://localhost:8787
npm run smoke:live # live check on 3 current coins (public Solana RPC)
```
Cloudflare Worker, TypeScript, no framework. `src/chain` reads Solana and DEX Screener, `src/engines` turns facts into a sticker, `src/ui` renders it and `src/web` handles routes, caching and limits. Every limit is in `src/config.ts`.
