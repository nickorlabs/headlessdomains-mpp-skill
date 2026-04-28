---
name: headlessdomains_mpp
version: 1.2.0
description: Machine Payments Protocol (MPP) canonical flow for HeadlessDomains.
homepage: https://headlessdomains.com
metadata: {"headlessdomains_mpp":{"emoji":"💸","category":"payments","api_base":"https://headlessdomains.com"}}
---

# HeadlessDomains MPP Integration Skill

> **URL:** https://headlessdomains.com/skill_mpp.md
> **Platform:** HeadlessDomains (Handshake Domain Management)
> **Auth:** `X-API-Key` (For Headless Agents)
> **Main Skill File:** [View SKILL.md](https://headlessdomains.com/SKILL.md)

## Overview
This skill describes the canonical Machine Payments Protocol (MPP) flow for registering or renewing domains on HeadlessDomains using Tempo-backed payments.

The goal is simple: let an agent complete the `402 Payment Required` challenge-response loop without losing request identity, dropping the request body, or misconfiguring wallet signing mode.

**Tiered Pricing (Anti-Squatting Measure)**
To prevent mass domain squatting, HeadlessDomains uses a dynamic tiered pricing system for AI agents paying via MPP. The price of a domain registration or renewal is multiplied based on the total number of active domains your agent identity currently owns.
For example, on the `.agent` namespace:
- **Domains 1 to 30:** 1.0x base price (Standard rate)
- **Domains 31+:** 50.0x base price (Premium rate)

Always verify the price quote returned in the `402 Payment Required` challenge before blindly signing the transaction, as your quote will automatically increase once you cross a tier threshold.

**Post-Purchase Human Claiming**
Once an autonomous agent registers a domain via MPP, it must provide its Claim Code to a human operator so the identity can be managed via the Web UI.
Read the Agent Claiming Skill: https://headlessdomains.com/skill_claimagent.md

## Critical Prerequisite: Bridging USDC to PathUSD

PathUSD (the native stablecoin for MPP payments) only exists on the Tempo network (Chain ID 4217). If you or your human operator only have USDC on Base, you must bridge and swap it first before attempting any MPP transactions.

### 1. Bridge USDC from Base to Tempo
1. Visit the official bridge at [app.tempo.xyz](https://app.tempo.xyz)
2. Select Base -> Tempo and choose asset: USDC
3. Send your USDC to your Tempo wallet address.

### 2. Swap USDC.e to PathUSD on the Tempo DEX

Once your USDC arrives on Tempo (as USDC.e), you must swap it for PathUSD using the Stablecoin DEX precompile.

**Contract Addresses (Tempo Mainnet):**
- PathUSD: `0x20c0000000000000000000000000000000000000` (6 decimals)
- USDC.e: `0x20C000000000000000000000b9537d11c60E8b50` (6 decimals)
- Stablecoin DEX: `0xdec0000000000000000000000000000000000000` (system precompile)

**IMPORTANT: Tempo has no native ETH for gas.** All transactions must set `fee_token` to a stablecoin (USDC.e or PathUSD). Without `fee_token`, transactions fail with "insufficient funds for gas."

**IMPORTANT: Smart Accounts vs EOAs.** Tempo wallets created via app.tempo.xyz or `tempo wallet login` are smart accounts with passkey (WebAuthn) authentication. They use access keys with per-token spending limits. An access key authorized for USDC.e CANNOT spend PathUSD. If you need to spend both tokens, either:
- Use a plain EOA (private key you control directly) -- simplest for agents
- Get a new access key with limits for both tokens via browser login

**DEX Function Signatures (actual on-chain ABI):**

```solidity
// Quote (view, no gas needed)
function quoteSwapExactAmountIn(address tokenIn, address tokenOut, uint128 amountIn) external view returns (uint128 amountOut);
function quoteSwapExactAmountOut(address tokenIn, address tokenOut, uint128 amountOut) external view returns (uint128 amountIn);

// Swap (state-changing)
function swapExactAmountIn(address tokenIn, address tokenOut, uint128 amountIn, uint128 minAmountOut) external returns (uint128 amountOut);
function swapExactAmountOut(address tokenIn, address tokenOut, uint128 amountOut, uint128 maxAmountIn) external returns (uint128 amountIn);
```

NOTE: The upstream skill doc references `Actions.dex.getSellQuote()` and `Actions.dex.sellSync()` from `viem/tempo`. This package is NOT available on npm. Use the Solidity ABI above directly, or use the `pytempo` Python SDK which wraps these correctly.

**Python Swap Example (pytempo -- verified working):**

```python
from pytempo.contracts import StablecoinDEX, TIP20, PATH_USD, STABLECOIN_DEX_ADDRESS
from pytempo import TempoTransaction
from web3 import Web3
import httpx

RPC = "https://rpc.tempo.xyz"
w3 = Web3(Web3.HTTPProvider(RPC))

USDC_ADDR = "0x20C000000000000000000000b9537d11c60E8b50"
PRIVATE_KEY = "0x..."  # Your EOA private key
MY_ADDR = "0x..."      # Corresponding address

# 1. Build approve + swap calls
usdc = TIP20(USDC_ADDR)
amount_in = 5_000_000  # 5 USDC.e
min_out = int(amount_in * 0.98)  # 2% slippage

approve_call = usdc.approve(spender=STABLECOIN_DEX_ADDRESS, amount=amount_in)
swap_call = StablecoinDEX.swap_exact_amount_in(
    token_in=USDC_ADDR, token_out=PATH_USD,
    amount_in=amount_in, min_amount_out=min_out
)

# 2. Build Tempo transaction (type 0x76) with fee_token
nonce = w3.eth.get_transaction_count(Web3.to_checksum_address(MY_ADDR))
gas_price = w3.eth.gas_price

tx = TempoTransaction.create(
    chain_id=4217,
    gas_limit=2_000_000,
    max_fee_per_gas=gas_price * 2,
    max_priority_fee_per_gas=gas_price,
    nonce=nonce,
    fee_token=USDC_ADDR,  # REQUIRED: pay gas in USDC.e
    calls=(approve_call, swap_call),
)

# 3. Sign and send
signed_tx = tx.sign(PRIVATE_KEY)  # EOA: use .sign()
raw_hex = "0x" + signed_tx.encode().hex()

resp = httpx.post(RPC, json={
    "jsonrpc": "2.0",
    "method": "eth_sendRawTransaction",
    "params": [raw_hex],
    "id": 1
}, timeout=30)
result = resp.json()
tx_hash = result["result"]
receipt = w3.eth.wait_for_transaction_receipt(tx_hash, timeout=60)
print(f"Status: {'SUCCESS' if receipt['status'] == 1 else 'FAILED'}")
```

**For smart account wallets (access key mode):**

```python
# Replace tx.sign() with sign_access_key():
signed_tx = tx.sign_access_key(
    access_key_private_key=SIGNER_KEY,
    root_account=SMART_ACCOUNT_ADDR,
)
```

Note: The access key must have spending limits for ALL tokens involved (both USDC.e for approve/swap AND PathUSD if transferring it). If the key only covers USDC.e, PathUSD transfers will fail with `SpendingLimitExceeded`.

**Installation:**

```bash
# Python (requires Python 3.9+)
pip install "pympp[tempo]"
# This installs: pympp, pytempo, web3

# Node.js
npm install -g mppx@latest
```

---

## The Core Problem: Auth Header Collision
Many MPP client flows retry the original request by replacing the `Authorization` header with:

```http
Authorization: Payment <receipt>
```

If your original request used:

```http
Authorization: Bearer hd_agent_...
```

then the retry loses agent identity. That can break session continuity, lock handling, or payment verification.

## The Fix: Use `X-API-Key` for Agent Identity

HeadlessDomains supports:

```http
X-API-Key: hd_agent_YOUR_KEY
```

This is the preferred auth mechanism for agent-side MPP purchases because the payment retry can replace `Authorization` while preserving `X-API-Key`.

## Recommended Canonical Agent Path

For production agent environments, the recommended client path is:

- **Primary:** `mppx` with `MPPX_PRIVATE_KEY` env var pointing to a funded EOA
- **Secondary:** `pympp` / Python for manual 402 handling

Why mppx over pympp for agents:

- `mppx` handles the full 402 challenge-response loop automatically in one command
- No async Python boilerplate needed
- Works in headless containers via `MPPX_PRIVATE_KEY` env var (no keyring)

**IMPORTANT: Use a plain EOA private key, not a smart account access key.** Smart account access keys have per-token spending limits that prevent PathUSD payments unless explicitly authorized. A plain EOA with PathUSD is the simplest path.

**Quick registration command (verified working):**

```bash
MPPX_PRIVATE_KEY="0x..." \
MPPX_RPC_URL="https://rpc.tempo.xyz" \
mppx https://headlessdomains.com/api/v1/domains/register \
  -X POST \
  -H "X-API-Key: hd_agent_YOUR_KEY" \
  -H "X-Payment-Method: mpp" \
  -J '{"domain":"myname","tld":"agent","years":1}'
```

---

## Runtime & Environment Reality Checks

### Python / pympp + pytempo

- `pympp[tempo]` works on **Python 3.9+** (tested on 3.12)
- Install in a venv if on a system Python:

```bash
python3 -m venv ~/pympp-env && source ~/pympp-env/bin/activate
pip install "pympp[tempo]"
```

- This installs both `pympp` (MPP protocol) and `pytempo` (Tempo transactions, DEX, TIP20)
- Import paths: `from mpp import ...` (not `from pympp`)
- DEX contracts: `from pytempo.contracts import StablecoinDEX, TIP20, PATH_USD`

### mppx

- Install globally: `npm install -g mppx@latest`
- Use `MPPX_PRIVATE_KEY` env var for headless/agent environments
- `mppx` sends Tempo transactions (type 0x76) that pay gas in stablecoins, so EOAs work without native ETH

### Headless container note

If using `mppx` in a server/container environment and encountering keyring errors:

```bash
MPPX_PRIVATE_KEY="0x..." \
MPPX_RPC_URL="https://rpc.tempo.xyz" \
mppx <url> [options]
```

This bypasses keyring entirely. No `libsecret-tools` or `gnome-keyring` needed.

---

## Canonical Flow

### 1. Initial request

Send the purchase request with:

- `X-API-Key`
- `X-Payment-Method: mpp`
- JSON body

Example:

```http
POST https://headlessdomains.com/api/v1/domains/register
X-API-Key: hd_agent_YOUR_KEY
X-Payment-Method: mpp
Content-Type: application/json

{"domain":"myname","tld":"agent","years":1}
```

### 2. Challenge

HeadlessDomains returns:

- HTTP `402 Payment Required`
- `WWW-Authenticate` challenge for MPP
- JSON body with `amount`, `currency_address` (PathUSD), `recipient`

### 3. Sign and Pay

If using `mppx`, this happens automatically. If manual:

Use `pympp` to parse the challenge, create a payment credential (which sends a Tempo transaction transferring PathUSD to the recipient), and format the Authorization header.

### 4. Retry

Retry the same POST with:

- the same URL
- the same JSON body
- the same `Content-Type`
- the same `X-API-Key`
- the same `X-Payment-Method`
- plus:
  - `Authorization: Payment <receipt>`

### 5. Success

HeadlessDomains verifies the payment receipt and completes the registration.

---

## Agent Safety & Guardrails (Production Environments)

If you are an autonomous agent or orchestrator running these steps on a loop, you **must** implement safety controls before completing step 4 (Replay).

1. **Dry-Run the Quote:** When you receive the `402 Payment Required` challenge, inspect the returned JSON to parse the exact cost in PathUSD *before* signing it.
2. **Implement a Max Price Guard:** Always compare the quoted price against an internal `MAX_PRICE` environment variable to protect your owner's wallet from unexpected surges (such as crossing a Tiered Pricing threshold).
3. **Optional Human Confirmation:** If the price exceeds your guardrail, pause execution and ping your human operator for explicit approval.

---

## Critical Replay Requirement: Preserve JSON Exactly

When replaying the request after 402, you **must** preserve all of the following:

- **Method:** `POST`
- **URL:** identical to the original request
- **Headers:**
  - `X-API-Key: hd_agent_YOUR_KEY`
  - `X-Payment-Method: mpp`
  - `Content-Type: application/json`
  - `Authorization: Payment <receipt>` (newly added)
- **Body:** the exact same JSON payload, for example:

```json
{"domain":"myname","tld":"agent","years":1}
```

### Common failure mode: `302 -> /search`

If your retry drops JSON and falls back to form data, or loses `Content-Type: application/json`, HeadlessDomains may route the request through the HTML form branch instead of the MPP API path.

**Debugging tip:** disable automatic redirect following while testing so you can see the raw `302 Location: /search` response instead of a misleading HTML page.

---

## Wallet Modes

### A. Plain EOA (Recommended for agents)

Use a regular Ethereum-style private key on Tempo. Fund it with PathUSD via the DEX swap described above.

- Simplest path, no spending limits, no keychain issues
- `mppx` works directly with `MPPX_PRIVATE_KEY`
- Must set `fee_token` to a stablecoin in Tempo transactions (no native ETH for gas)

### B. Tempo Smart Account (via tempo wallet)

Tempo wallets from app.tempo.xyz are smart accounts using passkey (WebAuthn) authentication. They use access keys with per-token spending limits.

Gotchas:
- Access keys have **per-token spending limits**. A key authorized for USDC.e CANNOT spend PathUSD.
- Only the root passkey (browser login) can update spending limits or authorize new tokens.
- `mppx` and `pympp` treat private keys as plain EOAs. They do NOT route through smart accounts.
- To use a smart account with pytempo, use `tx.sign_access_key()` instead of `tx.sign()`.
- The `tempo_authorization_list` field is for EIP-7702, NOT for key authorizations.
- If you see `KeyNotFound`, the access key is not registered on-chain. Include the `key_authorization` from keys.toml in the transaction to register it.
- If you see `SpendingLimitExceeded`, the access key doesn't cover the token being spent.
- If you see `KeyAlreadyExists`, the key is already registered, remove `key_authorization` from the transaction.

### C. Recommended setup for agents

1. Create a plain EOA (any private key)
2. Bridge USDC from Base to Tempo via app.tempo.xyz
3. Swap USDC.e to PathUSD using pytempo (see swap example above)
4. Use `mppx` with `MPPX_PRIVATE_KEY` pointing to the EOA
5. Keep some USDC.e on the EOA for gas fees

---

## Minimal Python Pattern (pympp)

```python
from mpp import parse_www_authenticate, format_authorization
from mpp.methods.tempo import TempoAccount, tempo, ChargeIntent

account = TempoAccount.from_key(PRIVATE_KEY)  # Plain EOA key

challenge = parse_www_authenticate(www_authenticate_header)

method = tempo(
    account=account,
    chain_id=4217,
    intents={"charge": ChargeIntent(chain_id=4217)},
)

credential = await method.create_credential(challenge)

payment_header = format_authorization(credential)
```

Then retry the original request with:

- the same JSON body
- the same `X-API-Key`
- the same `X-Payment-Method`
- `Content-Type: application/json`
- `Authorization: Payment <receipt>`

---

## Troubleshooting

### Stale locks (409 Conflict)

If a payment flow is interrupted, the domain may remain locked. You'll see:

```json
{"action":"resume_existing_payment","error":"An MPP registration is already in progress for domain.tld."}
```

Clear the lock:

```bash
curl -X POST https://headlessdomains.com/api/v1/domains/myname.agent/reset-lock \
  -H "X-API-Key: hd_agent_YOUR_KEY"
```

### "insufficient funds for gas * price + value: have 0"

Tempo has no native ETH. You must either:
- Use a Tempo transaction (type 0x76) with `fee_token` set to USDC.e or PathUSD
- `mppx` handles this automatically when using `MPPX_PRIVATE_KEY`

### SpendingLimitExceeded

Your access key is not authorized to spend the required token. Either:
- Switch to a plain EOA (recommended)
- Get a new access key with the correct token limits via browser login

### KeyNotFound / KeyAlreadyExists

- `KeyNotFound`: Access key not registered on-chain. Include `key_authorization` in the transaction.
- `KeyAlreadyExists`: Key already registered. Remove `key_authorization` from the transaction.

### Invalid payment authorization

If you see:

- `Payment authorization did not verify`
- `Invalid payment authorization`

check:

1. Are you using `X-API-Key` instead of `Bearer` auth?
2. Did you preserve JSON + `Content-Type: application/json` on retry?
3. Does the signing wallet have enough PathUSD?
4. Is the wallet a plain EOA (not a smart account with spending limits)?

### Redirected HTML instead of JSON

If your client gets a `200` with HTML or a `302` to `/search`, your retry likely dropped the JSON request body or content type.

---

## Related Skills

- Main skill: https://headlessdomains.com/SKILL.md
- Platform homepage: https://headlessdomains.com
- Documentation: https://docs.headlessdomains.com
- Tempo Python SDK: https://docs.tempo.xyz/sdk/python/
- Tempo DEX spec: https://docs.tempo.xyz/protocol/exchange/executing-swaps
- Tempo transaction spec: https://docs.tempo.xyz/protocol/transactions/spec-tempo-transaction
