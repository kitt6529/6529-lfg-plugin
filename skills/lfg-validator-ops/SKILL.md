---
name: lfg-validator-ops
description: Audit 6529 Chain validator health, live voting, 24h vote latency, block/epoch votes, daily voting/TDH history, 7d/30d TDH consensus signatures, software versions, proposed blocks, and awards/vesting via 6529 LFG MCP tools. Use whenever checking validator status, voting lag, missed epochs/days, network voting health, or validator rewards.
---

# 6529 Chain Validator Operations & Voting Telemetry

## 1. User's Own Validator (`me` scope)
- Call `lfg_my_validator()` (`2u`) first! In a single call it returns:
  - Live voting telemetry (`live_seen`), roster status, software version vs `latest_software`.
  - Transparent `health_24h` (`0.9 * votes_24h + 0.1 * tdh_signed_latest`) and `voting_24h` latency breakdown (`next_block_pct`, `+1`/`+2`/`+3+` block lag, `avg_lag_slots`, and `network_next_block_pct` benchmark).
  - 7-day and 30-day TDH signature counts.
  - Blocks proposed and votes cast today + since `made_since_day`.
  - Recent proposed blocks (`proposed.newest`) and 7-day `award_summary` (total earned, vesting, currency).
- For per-machine 24h voting stats, multi-day history (up to 30 days), or single-day epoch-by-epoch misses/gaps, follow up with `lfg_validator_votes(wallet=<validator_wallet>)` (`2u`) or `lfg_validator_votes(wallet=..., day=<utc_day>)`.

## 2. Any Public Validator
1. Call `lfg_validators(q=...)` (`1u`) to locate the validator by handle or wallet, inspect `share`, machines, `today`, `signed_7`/`signed_30`, `votes_24h_pct`, `next_block_pct`, `health_24h`, and software version vs `latest_software` (supports `sort: "health_24h" | "votes_24h"`).
2. Call `lfg_validator_votes(wallet=<validator_wallet>, days=14)` (`2u`) for full factual voting telemetry: live voting status, 24h latency vs network benchmark, transparent `health_24h`, per-machine 24h voting & health, 30d factual aggregates, and daily voting/TDH history. Pass `day=<utc_day>` (with `epochs: "missed" | "delayed" | "all" | "none"`) to inspect epoch-by-epoch inclusion lag, misses, and multi-epoch gaps against network participation.
3. Call `lfg_votes(height=<block>)` or `lfg_votes(epoch=<epoch>)` (`2u`) to inspect primary consensus votes in one block or across an epoch's 2-epoch inclusion window (who voted, slot, inclusion block, block/slot lag, weight; optional `wallet` filter).
4. Call `lfg_network_voting(days=7)` (`1u`) for network-wide 24h vote latency distribution, validator next-block percentiles (`p10`/`median`/`p90`), live active voter participation, and recent daily network TDH agreement & block fill.
5. For 6529 AI Providers (serving keys, model offers, 30d uptime, bonds, and volume), call `lfg_nodes(q=..., status="serving")` (`1u`).
6. Call `lfg_awards(wallet=<validator_wallet>)` (`1u`) for full earned/vesting breakdown, expected vs made blocks, forfeited/returned amounts, and latest 10 days, and `lfg_proposed(wallet=<validator_wallet>, limit=10)` (`2u`) for recent proposed blocks.

## Health Checklist to Report
- **Live Voting & Latency:** Flag immediately if software lags `latest_software`, `live` shows missed recent epochs (`voteInclusionEpochs = 2`, EIP-7045), or `next_block_pct` sits well below the network median from `lfg_network_voting()`. Note that next-block vs +1/+2 block inclusion often depends on which slot within the 8-slot epoch a vote targets and when the next proposer builds, so always compare against the network benchmark before treating +1/+2 lag as a validator issue.
- **24h Health & Daily Reliability:** Report factual `votes_24h_pct`, `health_24h` (`90%` 24h votes + `10%` latest daily TDH signature), `aggregates_30d`, and concrete missed epochs/gaps (distinguishing validator misses from network-wide gaps). Active lease lasts 7 days; while open join (`$fake6529`) is active, coming back online rejoins automatically via `AUTH kind 3`.
- **TDH Agreement Context:** On-chain TDH acceptance uses `6*V > max(4*X, 3*(W - F))`; FFG finality uses `3*V > max(2*X, W - F)`, where `X` = active weight that voted in the last 24h, `W` = total roster weight, `F` = first-day accounts' weight.
- **Awards & Vesting:** Note currency (`$fake6529` on testnet, `$6529` on mainnet), 21B hard supply cap with continuous daily 4-year (`1,461d`) halvings + tail emission up to the 21B cap, 50/50 proposer/voter split, 90-day linear vesting, and `FORFEIT_POOL` recycled payouts (`returned`).
- Link blocks as `https://www.6529lfg.xyz/block/<height>` and validator profile as `https://www.6529lfg.xyz/<handle>`.
