---
name: lfg-nft-mainstage
description: Analyze 6529 NFT market prices (The Memes, 6529 Gradient, NextGen, Meme Lab), OpenSea offer books vs floors, ETH/WETH secondary sales, active offers on the user's own held NFTs, and 6529 Main Stage competition rounds via 6529 LFG MCP tools.
---

# 6529 NFT Market & Main Stage Analysis

## 1. NFT Prices, Offer Depth & Sales
- **Floors & single-card lookup:** Call `lfg_nft_prices(collection="all"|"memes"|"grad"|"nextgen", token_id=...)` (`1u`).
  - Supports **Gradient #0..#100** (`token_id: 0` is valid!) and **NextGen** (`token_id >= 10_000_000_000`, eligible for TDH from first mint day). **Meme Lab** is traded on OpenSea but does **not** earn TDH.
  - Note: individual card `floor_eth` reflects active listings only (`null` = not listed); `top_offer_eth` and `last_sale_eth` come from OpenSea.
- **OpenSea offers book:** Call `lfg_nft_offers(collection=..., token_id=..., wallet=..., limit=20)` (`2u`) to compare collection-wide bids and item offers (with resolved bidder handles).
- **Recent secondary sales:** Call `lfg_nft_sales(collection=..., token_id=..., wallet=..., limit=20)` (`2u`) for the latest ~80 global sales (last 7 days), distinguishing **ETH** listing buys from **WETH** accepted offers, plus 14-day volume/count trends. For older wallet-specific Ethereum NFT history beyond 7 days, switch to `lfg_activity(wallet=..., chain="eth")` (`5u`).

## 2. Offers on User's Own NFTs (`me` scope)
- Call `lfg_my_offers(limit=20)` (`4u`) to match active OpenSea item offers against the user's held Memes, Gradients, Meme Lab, and NextGen tokens. Note: scans the first 2 linked wallets per call (`wallets_checked` / `wallets_total`; check `wallets_note` if more wallets are linked).
- Highlight offers at **`>= 90%` of floor** (`pct_of_floor`) as high-liquidity exit opportunities, along with bidder handle and expiry countdown.

## 3. Main Stage Rounds & Voting
1. Call `lfg_mainstage_round(limit=15)` (`1u`) to inspect whether Main Stage is active on-chain (`on_chain: true`, discovered canonically via the `0x0F06 MAIN_STAGE` state singleton — stored in canonical state rather than emitted on `/v1/feed`), current leaderboard entries (title, author, votes, voters, rank), and active creators.
2. When `on_chain` is `true` and 32-byte `entry` IDs (`0x` + 64 hex) exist, call `lfg_mainstage_votes(entry=..., mode="voters"|"logs", limit=20)` (`2u`) to analyze voter concentration or recent vote momentum.
3. If `on_chain` is `false`, state clearly that on-chain governance is not active at the current height yet and summarize active Main Stage creators instead.
