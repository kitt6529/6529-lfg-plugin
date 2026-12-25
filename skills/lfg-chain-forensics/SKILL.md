---
name: lfg-chain-forensics
description: Investigate 6529 Chain blocks, transactions, Rule Set 19 operation codes (0x01xx–0x15xx, 199 codes / 213 op versions), canonical finalized /v1/feed state writes (with optional family filtering), and unified Layer 3 cross-chain Activity (6529 Chain + Ethereum 6529 NFTs) using 6529 LFG MCP tools.
---

# 6529 Chain & Cross-Chain Activity Forensics

## Tool Selection (Cheapest First)
1. **Live Chain Pulse (`1u`):** Start with `lfg_overview()` for current head, finalized height, slot, epoch, UTC day, currency, and health verdict.
2. **Blocks (`1u`–`2u`):** Use `lfg_blocks(limit=15, before=...)` (`2u`) to scan recent blocks or `lfg_block(height=...)` (`1u`) for one block's maker, finality, and full transactions.
3. **Single Canonical Tx (`1u`):** When given a 32-byte tx hash (`0x` + 64 hex), call `lfg_tx(id=...)` (`1u`) directly from LFG's canonical finalized `/v1` archive.
4. **Filtered 6529 Chain Txs (`3u`):** Use `lfg_transactions(...)` with semantic `type` names (`transfer`, `rep`, `nic`, `ratings`, `fund`, `vote`, `entry`, `claim`, `delegation`, `profile`, `handle`, `consolidation`, `nft`, `asset`, `market`, `ai`, `champion`, `champions`, `defi`, `pool`, `bridge`, `escrow`, `stream`, `mixed`) or exact hex op codes (`0x0901`, `0x0701`, `0x0702`, `0x1103`, `0x1421`), plus `who`, `from`, `to`, `status`, `since`/`until` (unix ms), and `before` (exact cursor from `next`).
5. **Cross-Chain Layer 3 Activity (`5u`):** Use `lfg_activity(...)` when you need **both** 6529 Chain transactions and Ethereum L1 6529 NFT mints/sales/transfers in one timeline (`chain: "all" | "6529" | "eth"`, `wallet`, `who`, `type`, `before`).
6. **Canonical State-Write Feed (`5u`):** Use `lfg_chain_feed(from="height" | "height:seq", families="0x0104,0x0701" | "ratings,profiles", limit=...)` (`5u`) to audit exact finalized state mutations (named groups: `ratings`, `membership`, `profiles`, `handles`, `delegations`, `import`, `grants`; or hex families such as `0x0101 Principal`, `0x0109 AccountPolicy`, `0x0603 Entry`, `0x0701 Rating`, `0x1201 ModelEntry`, `0x1202 Provider` — note `0x0F06 MAIN_STAGE` is a state singleton read via `/v1/state`, not emitted on `/v1/feed`). Always advance using the returned `next` cursor.

## Decoding Tips
- Read `lfg://guide/6529` (`0u`) for the full table of 6529 Chain `OPS` codes.
- Raw `amount` / `fee` values are 18-decimal integer strings: divide by `1e18` to display human-readable `$fake6529` / `$6529`.
- Always link blocks (`https://www.6529lfg.xyz/block/<height>`) and transactions (`https://www.6529lfg.xyz/tx/<hash>`).
