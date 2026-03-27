---
name: trngle
description: "TRNGLE CLI skill for Canton Network testnet swaps — install, configure, quote, execute swaps, and inspect trade history. Use when: setting up TRNGLE CLI, getting swap quotes, executing CC/CBTC/USDCx swaps, checking trade status, fetching update IDs or trade CIDs from history, or debugging failed/expired trades. Trigger on: trngle, canton swap, DVP swap, quote CC, quote CBTC, trade history, trade ID, settlement."
---

# TRNGLE CLI — Development & Integration Guide

**Repo:** https://github.com/trngle-xyz/cli  
**Network:** Testnet only (mainnet coming soon)  
**Version:** v0.1.3  
**Model:** DVP — solver/operator intermediates every trade, calls `BatchSettle` at 10s intervals  

---

## Install & Setup

```bash
# Download latest release from https://github.com/trngle-xyz/cli/releases
# Place binary in PATH, then:
trngle
```

On first run, select **testnet** and enter API key: `testnet`

Config stored at: `~/.trngle/config.json`  
History DB: `~/.trngle/history.db`  
Local API (while TUI is running): `http://127.0.0.1:8080`

---

## TUI Commands

| Command | Description |
|---------|-------------|
| `balance` | Show CC, CBTC, USDCx balances |
| `quote <amt> <from> to <to>` | Get live quote + execute swap (30s TTL) |
| `trades` | List recent trades |
| `trades <id>` | Trade detail + event timeline |
| `status` | Connection status |
| `settings` | Open settings panel |

**Example:**
```
quote 100 CC to CBTC
```
Accept within **30 seconds** or the quote expires.

---

## Testnet Setup

- Need a Loop testnet wallet: https://testnet.cantonloop.com/
- Get testnet CC and CBTC from the Loop faucet or ask the TRNGLE team
- Party ID format: `<hex32>::<hex66>`

---

## History DB Schema

SQLite at `~/.trngle/history.db`

### `transactions` table
| Column | Description |
|--------|-------------|
| `id` | `tx-<timestamp>` |
| `type` | `trade` |
| `status` | `submitted`, `settled`, `expired` |
| `from_asset` | e.g. `CC` |
| `from_amount` | amount sent |
| `to_asset` | e.g. `CBTC` |
| `to_amount` | amount received |
| `rate` | exchange rate |
| `maker_id` | maker party ID |
| `quote_id` | `QT-XXXXXXXX` |
| `trade_id` | `TRADE-XXXXXXXX` |
| `trade_cid` | Canton contract ID (update ID) |
| `created_at` | ISO timestamp |
| `settled_at` | ISO timestamp (if settled) |

### `trade_events` table
| Column | Description |
|--------|-------------|
| `tx_id` | links to `transactions.id` |
| `event_type` | `trade_settled`, `trade_expired`, `maker_error` |
| `event_json` | full JSON payload |
| `created_at` | ISO timestamp |

**Fetch settled trades:**
```bash
sqlite3 ~/.trngle/history.db \
  "SELECT trade_id, trade_cid, from_amount, from_asset, to_amount, to_asset, settled_at \
   FROM transactions WHERE status='settled' ORDER BY settled_at DESC;"
```

---

## Trade Lifecycle

```
quote requested
    → submitted (taker sends assets)
    → maker allocates
    → BatchSettle called (every 10s)
    → settled ✓  |  expired ✗  |  maker_error ✗
```

**Common failure: `maker_error: Could not find allocation after allocate command`**  
→ Maker liquidity issue on testnet. Retry the swap.

---

## Local API (while TUI running)

```bash
curl http://127.0.0.1:8080/health
```

Endpoints follow `/api/v1/` prefix. The TUI must be running for local API to be live.

---

## Key IDs from Testnet Testing

| Item | Value |
|------|-------|
| Taker party (our wallet) | `f69fd96694586cea2ad896f22ba02d5e::1220f6e08a234172baf1438e6a57dad02a80c7a3e26b8c9e3e502766e62dc0416c89` |
| Maker/solver party | `01e52e48eecb7d0efacde81a831d6d62::12207c0a0c5a5eaf4d5e4d899844f270967d2cfd9a10f6c7a0e46b1d5f0844d9c072` |
| Settled trade ID | `TRADE-E12EF2FD` |
| Settled trade CID | `00693bb237ae139280003aeca72d18eb1d7898d19ea8d854572ffe678de8792757ca121220087485502aae5164b55cbffe565a87ec22eb9d2210381fc3a01958e3693e140b` |
