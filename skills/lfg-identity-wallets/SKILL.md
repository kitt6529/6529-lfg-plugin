---
name: lfg-identity-wallets
description: Audit 6529 identities, profiles, Rep/NIC ratings, TDH scores, wallet consolidations, and Three Address Protocol (TAP) roles using 6529 LFG MCP tools. Use when the user asks about a 6529 collector, handle, wallet consolidation, delegations, TAP setup, or their own linked 6529 portfolio.
---

# 6529 Identity, Consolidation & TAP Wallet Audit

Use this workflow to build accurate, quota-efficient dossiers on any 6529 collector or the user's own linked account.

## 1. Personal Portfolio (`me` scope)
- When the user asks about **their own** identity, TDH, NFT portfolio floor, or linked wallets, call `lfg_my_overview` (`2u`) first. It resolves all linked public wallets, level, TDH + daily `tdh_rate`, Rep, NIC, combined floor across The Memes / Gradients / NextGen, and active validator status in one call and renders an interactive card.
- If `SCOPE_REQUIRED` is returned, explain that personal tools require the opt-in `me` scope and link to `https://www.6529lfg.xyz/account/api` (or ask for a public handle/wallet to inspect publicly).

## 2. Public Identity Lookup
1. Resolve handle, wallet, or 32-byte principal with `lfg_identities(q="<query>", exact=true|false, ranks=true)` (`2u`).
   - Extract `principal` (`0x` + 64 hex), `handle`, `wallets[]`, `level`, `tdh`, `tdh_rate`, `rep`, `nic`, and NFT counts (`memes`, `gradients`, `nextgen`).
2. For profile bio, links, classification, statements, and Rep categories, call `lfg_profile(principal=...)` (`1u`).
3. For curated AI profile briefs/signals on tracked profiles (e.g., `punk6529`), call `lfg_briefs(handle="punk6529", topic=..., lang="en"|"cs")` (`1u`, or omit `handle` to list tracked profiles).
4. For who rated them (or who they rated), call `lfg_raters(principal=..., direction="received" | "given", limit=15)` (`2u`).

## 3. TAP Consolidation & Wallet Roles
- Distinguish **Ethereum L1 consolidation** (up to 3 wallets linked for TDH, or 4 when bilateral links were registered on or after 15 Oct 2026 00:00 UTC) from **6529 Chain identity** (up to 16 bound wallets under one 32-byte `principal`). On-chain **Level** = `LEVEL(REP + TDH)` (no xTDH; +4% floored recurrence above L100 up to L1910).
- Call `lfg_wallets_report(wallet=<primary_wallet>)` (`5u`) only when the user asks about consolidation health, TAP roles, delegations, or ETH balances across consolidated wallets.
- Interpret TAP roles cleanly:
  - **Vault:** Cold storage holding NFTs/TDH (registers Delegation Manager `998`).
  - **Transaction:** Hotter delegation manager (`uc: 998`) acting for the vault.
  - **Social:** Minting/validator/hot wallet (`uc: 2` / `1`, should ideally hold 0 high-value NFTs).
  - **Old:** Legacy consolidated wallets retained for TDH.
- For aggregated 6529 Chain tx stats across up to 20 wallets/principals, use `lfg_wallet_summary(wallets=...)` (`3u`).

## Output Format
- Link the profile: `https://www.6529lfg.xyz/<handle>`.
- Present key metrics cleanly: Level, TDH (`+tdh_rate/day`), Rep, NIC, NFT holdings, and concrete TAP improvement tips if `tap_ready` is missing.
