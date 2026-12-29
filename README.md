# 6529 LFG Plugin & MCP Bundle

Read-only **6529 Chain**, **Identity**, **Validator**, **Main Stage**, and **6529 NFT Market** intelligence for **Google Antigravity**, **Claude Code**, and any MCP-compatible AI client — powered by the hosted **6529 LFG MCP Server** (`https://mcp.6529lfg.xyz/mcp`) over **OAuth 2.1 + PKCE**.

> Strictly **read-only**. Cannot submit transactions, sign messages, claim awards, touch private keys, or modify settings.

---

## Install

### 1. Google Antigravity (full plugin: MCP + 4 Skills + Rules + Interactive Cards)

Install from GitHub:

```bash
agy plugin install https://github.com/kitt6529/6529-lfg-plugin.git
```

Or clone directly into your Antigravity plugins folder:

```bash
# macOS / Linux
git clone https://github.com/kitt6529/6529-lfg-plugin.git ~/.gemini/config/plugins/6529-lfg

# Windows (PowerShell)
git clone https://github.com/kitt6529/6529-lfg-plugin.git "$env:USERPROFILE\.gemini\config\plugins\6529-lfg"
```

Then open **Plugins → 6529 LFG → Accounts** (or click **Sign in** on the plugin card in chat) and approve read-only OAuth 2.1 access on [www.6529lfg.xyz](https://www.6529lfg.xyz). Toggle **Personal `me` tools** only if you want queries about your own linked public wallets, validator health, and active OpenSea offers.

---

### 2. Claude Code (full plugin: MCP + 4 Skills)

Inside Claude Code:

```text
/plugin marketplace add kitt6529/6529-lfg-plugin
/plugin install 6529-lfg@6529-lfg
```

Or via CLI:

```bash
claude plugin marketplace add kitt6529/6529-lfg-plugin
claude plugin install 6529-lfg@6529-lfg
```

---

### 3. Claude.ai, ChatGPT, Cursor & Other MCP Clients (MCP Server only)

All **32 read-only tools**, **4 prompt templates**, **`lfg://guide/6529`**, and **interactive SEP-1865 MCP App cards (`ui://lfg/card.html`)** are served directly by the remote MCP endpoint — no plugin install required:

- **OAuth 2.1 Remote MCP URL:** `https://mcp.6529lfg.xyz/mcp`
- **API Key (scripts / Cursor / Claude Code):** generate a key and copy client snippets at [www.6529lfg.xyz/account/api](https://www.6529lfg.xyz/account/api).

---

## What the Plugin Includes

### Remote MCP Server (`https://mcp.6529lfg.xyz/mcp`)
- **32 Read-Only Tools across 5 Domains (29 public + 3 `me`):**
  - **Chain & Forensics:** `lfg_overview`, `lfg_blocks`, `lfg_block`, `lfg_votes`, `lfg_tx`, `lfg_transactions`, `lfg_activity`, `lfg_chain_feed`, `lfg_days`, `lfg_day`
  - **Identities, Briefs & TAP Wallets:** `lfg_identities`, `lfg_profile`, `lfg_briefs`, `lfg_raters`, `lfg_wallet_summary`, `lfg_wallets_report`
  - **Validators, Voting & AI Nodes:** `lfg_validators`, `lfg_validator_votes`, `lfg_network_voting`, `lfg_nodes`, `lfg_proposed`, `lfg_made`, `lfg_awards`
  - **NFT Market & Main Stage:** `lfg_nft_prices`, `lfg_nft_offers`, `lfg_nft_sales`, `lfg_nft_card_stats`, `lfg_mainstage_round`, `lfg_mainstage_votes`
  - **Personal (`me` opt-in):** `lfg_my_overview`, `lfg_my_validator`, `lfg_my_offers`
- **Interactive MCP App (`ui://lfg/card.html`):** Live visual inline cards + Explorer for Chain, My 6529, Validator, My Offers, TAP Wallets, NFT Market, and Main Stage — including a live session strip showing your auth method, scopes, remaining daily quota, and a 1-click **Manage / Disconnect** link.
- **Resources & Prompts:** `lfg://guide/6529`, `lfg://me/quota`, `validator_health_check`, `identity_dossier`, `mainstage_round_brief`, `daily_chain_digest`.

### 4 Domain Skills (`skills/`)
| Skill | Purpose |
| :--- | :--- |
| `lfg-identity-wallets` | Identity dossiers, Rep/NIC ratings, L1 vs chain consolidation & TAP wallet roles |
| `lfg-validator-ops` | Live voting telemetry, 24h health, 7d/30d TDH signatures, versions & awards |
| `lfg-nft-mainstage` | NFT floors, card mint cohorts & retention, OpenSea offer books, ETH/WETH sales, personal offers & Main Stage voting |
| `lfg-chain-forensics` | Blocks, transactions, RS19 `OPS` codes, canonical `/v1/feed` & cross-chain Layer 3 Activity |

### Always-On Agent Rules (`rules/AGENTS.md`)
- Keeps agents quota-conscious (prefers cheap `1u` cached tools before `3u–5u` calls; never auto-retries on limit errors).
- Enforces accurate 18-decimal token math (`1e18`), Unix ms timestamps, and canonical `https://www.6529lfg.xyz/...` links.

---

## Privacy, Revocation & Quotas

- **Read-only by design:** No write operations exist on the MCP server.
- **Optional `me` scope:** Reads only your publicly linked 6529 wallet addresses (never exposes emails, sessions, or login credentials).
- **Manage or disconnect anytime:** Revoke OAuth grants, change scopes, or rotate API keys at [www.6529lfg.xyz/account/api](https://www.6529lfg.xyz/account/api).
- **Free tier quotas:** **20 units/min** and **300 units/day** shared across OAuth connections and API keys (`lfg://me/quota` and discovery cost `0u`).
  *Note: These are initial starting limits and may be tuned based on real-world usage.*
