---
name: lfg-validator-ops
description: Audit 6529 Chain validator health, live voting, 7d/30d TDH consensus signatures, Gold/Silver medal eligibility, software versions, proposed blocks, and awards/vesting via 6529 LFG MCP tools. Use whenever checking validator status, uptime, missed days, or validator rewards.
---

# 6529 Chain Validator Operations & Health Audit

## 1. User's Own Validator (`me` scope)
- Call `lfg_my_validator()` (`2u`) first! In a single call it returns:
  - Live voting telemetry (`live_seen`), roster status, software version vs `latest_software`.
  - 7-day and 30-day TDH signature counts.
  - Blocks proposed and votes cast today + since `made_since_day`.
  - Recent proposed blocks (`proposed.newest`) and 7-day `award_summary` (total earned, vesting, currency).

## 2. Any Public Validator
1. Call `lfg_validators()` (`1u`) to locate the validator by handle or wallet, inspect `weight_share`, machines, `signed_7`/`signed_30`, and software version vs `latest_software`.
2. For 6529 AI Providers (serving keys, model offers, uptime, and AI Provider Gold/Silver medals), call `lfg_nodes(q=..., status="serving")` (`1u`).
3. Call `lfg_awards(wallet=<validator_wallet>)` (`1u`) for full earned/vesting breakdown, expected vs made blocks, forfeited/returned amounts, and latest 10 days.
4. Call `lfg_proposed(wallet=<validator_wallet>, limit=10)` (`2u`) to inspect recent proposed blocks (height, slot, votes, finality).
5. For network-wide context on a missed day, call `lfg_days(limit=10)` (`1u`) or `lfg_day(day=<utc_day>)` (`1u`) to check whether the chain had Strong (`> 2/3`), Majority (`> 1/2`), or Weak TDH agreement (on-chain acceptance uses `6*V > max(4*X, 3*(W - F))`; FFG finality uses `3*V > max(2*X, W - F)`, where `X` = active weight that voted in the last 24h, `W` = total roster weight, `F` = first-day accounts' weight).

## Health Checklist to Report
- **Live Voting & Software:** Flag immediately if software lags `latest_software`, violates `min_supported` / `update_by_unix` horizon, or `live_seen` shows missed recent epochs (`voteInclusionEpochs = 2`).
- **30-Day Medals (LFG score from on-chain data):** Gold requires `>= 99%` on-chain TDH attestation and `>= 99%` block votes; Silver requires `>= 90%` on both (no Bronze medal). Active lease lasts 7 days; while open join (`$fake6529`) is active, coming back online rejoins automatically via `AUTH kind 3`.
- **Awards & Vesting:** Note currency (`$fake6529` on testnet, `$6529` on mainnet), 21B hard supply cap with continuous daily 4-year (`1,461d`) halvings + tail emission up to the 21B cap, 50/50 proposer/voter split, 90-day linear vesting, and `FORFEIT_POOL` recycled payouts (`returned`).
- Link blocks as `https://www.6529lfg.xyz/block/<height>` and validator profile as `https://www.6529lfg.xyz/<handle>`.
