---
description: Pay per intelligence request using the x402 HTTP payment standard — no API key, no account, just USDC.
---

# Pay per Request (x402)

x402 is an HTTP-native payment protocol. Your client makes a request, gets a payment challenge back if it hasn't paid, completes the payment, and retries. The node verifies the payment before calling the miner. The whole exchange happens inside a normal HTTP request cycle — no separate checkout, no account, no API key.

This page covers payment. For request and result shapes, see [Make a Request](engine-ask.md).

> **Paying more than occasionally?** The same endpoints accept a second scheme, `escrow`: fund once, then skip the facilitator round trip and the per-request on-chain settlement entirely. Same header, same envelope, one different string. See [Pay from Escrow](escrow-inference.md).

## What You Need

- USDC on a network the node offers for x402. The testnet node offers two:
  - **Base Sepolia**: Circle's test USDC (`0x036CbD53842c5426634e7929541eC2318f3dCF7e`), free from the [Circle faucet](https://faucet.circle.com).
  - **Solana Devnet**: Circle's devnet USDC (`4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`), from the same faucet.

  There is **no x402 on Ethereum Sepolia**: the node's facilitator does not support it. To pay on Ethereum Sepolia, use [escrow](escrow-inference.md): deposit test USDC on the Diamond once, then sign for each call. x402 payments go to a Telegraph wallet, not the Diamond. See [Payment Networks](#payment-networks) for what that changes. A [multi-miner ask](engine-ask.md#multi-miner-asks-max_budget_usdc) (`max_budget_usdc`) must be paid from escrow.
- An x402 client library to sign the payment — the [`@x402/*` packages](https://github.com/x402-foundation/x402) (`@x402/fetch`, `@x402/core`, `@x402/evm`) are what the [Telegraph MCP server](mcp-server.md) uses. Install them in a new folder:
  ```bash
  mkdir telegraph-x402 && cd telegraph-x402
  npm init -y
  npm install @x402/fetch @x402/evm viem
  ```
- **Node.js 20 or newer** if you're using those packages. They sign with the WebCrypto API, which Node 18 doesn't expose — on Node 18 payments fail with `Failed to create payment payload: Crypto API not available`.
- The URL of a Telegraph node.

**Live testnet node:** `https://devnode.telegraphprotocol.com`

## Step 1: Discover Available Miners

Before sending a request, check which miners are live and what their schemas look like:

```
GET /api/miners
```

This returns a JSON array of every registered miner with its endpoints, input/output schemas, supported Intents, and minimum prices. The set of live miners changes as operators register and deregister on-chain, so treat this endpoint as the source of truth rather than any list written down elsewhere.

Filter server-side instead of fetching the whole catalog: `GET /api/miners?intent=WEATHER_CHECK_TEMPERATURE` returns only miners that support that Intent. `status` and `limit` are also supported query params.

You can also browse the live miner set and their output on [Anjoman](https://anjoman.ai/).

> Each miner has a numeric `id`, its on-chain registration id — that's the value you put in the request path. It stays the same for the miner's life. Do not use the `id:` line of a miner's YAML: it is refused with `400 retired_miner_id`. The `bittensor-` prefix on some slugs is historical — every provider is a **miner**, whether it's a Bittensor subnet, a hosted model, or a private API.

## Step 2: Make a Request — Receive the 402

Send a request to the Engine. Without a payment header you get an HTTP 402 back:

```bash
curl -i -X POST https://devnode.telegraphprotocol.com/engine/v1/ask \
  -H "Content-Type: application/json" \
  -d '{"intent":"CRYPTO_PRICE_USD","params":{"symbol":"BTC"}}'
```

The same flow applies to a direct request, `POST /engine/v1/ask/{minerId}`.

**Response (402 Payment Required):**
```
HTTP/1.1 402 Payment Required
PAYMENT-REQUIRED: eyJ4NDAyVmVyc2lvbiI6Mi...  ← base64-encoded challenge
Content-Type: application/json
```

Decode the `PAYMENT-REQUIRED` header (base64 → JSON) to see the payment options:

```json
{
  "x402Version": 2,
  "error": "Payment required",
  "resource": {
    "url": "https://devnode.telegraphprotocol.com/engine/v1/ask",
    "description": "Payment required for LLM-routed inference.",
    "mimeType": "application/json"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:84532",
      "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
      "amount": "10000",
      "payTo": "0xC0A3FB6d3F1f4B54617d29ffbdA4663Af5F96e2e",
      "maxTimeoutSeconds": 60,
      "extra": { "name": "USDC", "version": "2" }
    },
    {
      "scheme": "exact",
      "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1",
      "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",
      "amount": "10000",
      "payTo": "G53EbeTZSNsAn7bj6iMFUQnq3zpDdEbHhKkPRywo8bix",
      "maxTimeoutSeconds": 60,
      "extra": { "feePayer": "2wKupLR9q6wXYppw8Gr2NvWxKBUqm4PPJKkQfoxHDBg4" }
    },
    { "scheme": "escrow", "...": "see Pay from Escrow" }
  ]
}
```

To decode it from a terminal:

```bash
curl -s -D - -o /dev/null -X POST https://devnode.telegraphprotocol.com/engine/v1/ask \
  -H "Content-Type: application/json" \
  -d '{"intent":"CRYPTO_PRICE_USD","params":{"symbol":"BTC"}}' \
  | grep -i '^payment-required' | cut -d' ' -f2 | tr -d '\r' | base64 -d | jq .
```

The `amount` field is in 6-decimal USDC units — `10000` = $0.01. Different miners charge different amounts. An ask with `max_budget_usdc` is quoted its budget instead (`260000` for the largest budget the testnet node takes). Only the `escrow` entry can pay a budget.

There is one `exact` entry per network: Base Sepolia and Solana Devnet on the testnet node. Pay on whichever you hold USDC on. Each entry's `extra` object holds what the signature needs: `{"name": "USDC", "version": "2"}` for Circle's USDC on Base Sepolia, and the `feePayer` for Solana. The SDK reads it for you. The last entry, `escrow`, is the other way to pay; see [Pay from Escrow](escrow-inference.md).

Read the networks from the `accepts` array of the `402` you get. Do not hard-code them: a node can offer other networks than the ones on this page.

The response **body** carries a shorter summary of the same options, meant for humans reading a failed call:

```json
{
  "error": "payment required",
  "accepts": [
    {
      "scheme": "exact",
      "price": "$0.01",
      "network": "eip155:84532",
      "payTo": "0xC0A3FB6d3F1f4B54617d29ffbdA4663Af5F96e2e"
    },
    { "scheme": "exact", "...": "Solana Devnet" },
    { "scheme": "escrow", "...": "..." }
  ]
}
```

It quotes `price` as a dollar string and omits `asset`, `amount` and `maxTimeoutSeconds`, so build your payment from the decoded header — the body alone doesn't carry enough to sign with.

Always read `payTo` from the challenge you received. Never hardcode a receiving address — it is set per node and changes.

> Keep using the URL you requested. `resource.url` names the same URL, but don't rebuild requests from it.

## Step 3: Complete the Payment

Hand the decoded challenge and your wallet to an x402 client. It picks a network from `accepts[]`, signs a transfer of `amount` of the `asset` token to `payTo`, and returns the base64 payload for the retry header.

Save this as `ask.mjs` and run it with `EVM_PRIVATE_KEY=0x... node ask.mjs`:

```js
import { wrapFetchWithPaymentFromConfig } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm";
import { privateKeyToAccount } from "viem/accounts";

const account = privateKeyToAccount(process.env.EVM_PRIVATE_KEY);

const fetchWithPayment = wrapFetchWithPaymentFromConfig(fetch, {
  // Pay with Circle's test USDC on Base Sepolia.
  schemes: [{ network: "eip155:84532", client: new ExactEvmScheme(account) }],
  // Caps each payment at 50000 = $0.05.
  spendControls: {
    allowedAssets: [{
      network: "eip155:84532",
      asset: "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
      maxAmountPerPayment: "50000",
    }],
  },
});

// Handles the 402, signs, and retries — you just make the call.
const res = await fetchWithPayment("https://devnode.telegraphprotocol.com/engine/v1/ask", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  // No max_budget_usdc: x402 pays one call. A budget needs escrow.
  body: JSON.stringify({ intent: "CRYPTO_PRICE_USD", params: { symbol: "BTC" } }),
});
console.log(res.status, await res.json());

// Your receipt for this call (see "Your receipt" below).
const receipt = res.headers.get("x-telegraph-receipt");
if (receipt) console.log(JSON.parse(Buffer.from(receipt, "base64").toString()));
```

To pay on **Solana Devnet** instead, use the Solana exact scheme from `@x402/svm` with a Solana keypair and the network `solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1`.

You should see `200` and the answer (see [Step 5](#step-5-receive-the-response)), then the receipt. Each run pays one call, $0.01, from your Base Sepolia USDC. One miner answers; nothing is filled in from the next ranked miners. Do not add `max_budget_usdc` to an x402 ask. The node refuses it with `400 invalid request body` (`max_budget_usdc needs escrow (scheme "escrow") or x402 paid to the diamond: the unused budget cannot be credited back on this network; nothing was charged`) before any payment. For a multi-miner ask, pay from [escrow](escrow-inference.md).

Use a library rather than hand-rolling the payload. The signature is EIP-712 typed data over the token's own domain, not a plain `transfer` call. A payload that is not valid base64 JSON gets `400 {"error":"Invalid payment"}`; a payload that does not verify gets a bare `402`, indistinguishable from having sent no payment at all. The quickest working setup is the [MCP server](mcp-server.md), which bundles this client and pays for you.

## Step 4: Retry with Payment Header

Retry the exact same request with the `PAYMENT-SIGNATURE` header containing the base64-encoded payment proof:

```
POST /engine/v1/ask
Content-Type: application/json
PAYMENT-SIGNATURE: <base64-encoded-payment-payload>

{"intent":"CRYPTO_PRICE_USD","params":{"symbol":"BTC"}}
```

The node forwards the payment proof to its x402 facilitator (`https://facilitator.payai.network` on the testnet) for verification. On success, the miner is called.

## Step 5: Receive the Response

On `POST /engine/v1/ask`, `result` is read into the Intent's shape; see [Make a Request](engine-ask.md#the-answers-shape). On the direct path with a native body, the miner's raw output comes back inside `result` (with `result_shape: "raw"`).

```json
{
  "miner_id": "4664",
  "miner_name": "Cp Coinbase",
  "endpoint": "/query",
  "result": { "price_usd": 77648.845 },
  "result_shape": "intent",
  "format_version": 1,
  "field_status": { "price_usd": "ok" },
  "input": { "symbol": "BTC" },
  "input_schema_version": 3,
  "cost_usd": 0.01,
  "duration_ms": 376,
  "intent": "CRYPTO_PRICE_USD",
  "signal_hash": "0x43b4fed353eb4f1726102ec7f440cb17d02ea90e4999994e11e555b667d07455"
}
```

Keep the `signal_hash`. It's how you look the call up afterwards — see [Verifying a call](#verifying-a-call).

The response also carries a settlement header:
```
PAYMENT-RESPONSE: <settlement-proof>
X-TELEGRAPH-RECEIPT: <base64 JSON — see below>
```

Keep this if you need to audit or dispute the payment later.

## When a Paid Request Fails

Requests that fail the input checks (`400 invalid_params`, `400 invalid request body` before payment, `404 miner_not_found` on the canonical direct form) are refused before you pay.

Once you send a valid payment, it settles on chain **before** the miner is called. If the request then fails (the miner is down, times out or answers an error status), the node returns an error status.

An x402 payment goes to a Telegraph wallet on Base Sepolia or Solana Devnet, not to the Diamond. So a failed request's payment is **not** credited to your escrow balance. It is recorded with its transaction hash; ask the team for a refund.

One case is billed: a miner that answers `200` with an error message inside its answer counts as delivered. Read `result` and `field_status` before you trust an answer.

## Verifying a call

Every paid call is recorded as a **signal** — a hash committing to the request and the response together. Look one up by its hash:

```
GET /engine/v1/signal/{signal_hash}
```

The response includes the signal, the result behind it, and the payload the hash was computed over, so you can re-derive the hash yourself rather than taking the node's word for it.

The hash is the `keccak256` of `payload` written as compact JSON with its keys
sorted, `wallet_address` in lower case, and `<`, `>` and `&` escaped as
`<`, `>` and `&`. With `jq` 1.7 or newer and `cast`:

```bash
H=0xYOUR_SIGNAL_HASH
curl -s "https://devnode.telegraphprotocol.com/engine/v1/signal/$H" > signal.json
jq -cjS '.payload | if .wallet_address then .wallet_address |= ascii_downcase else . end' signal.json \
  | sed -e 's/</\\u003c/g' -e 's/>/\\u003e/g' -e 's/&/\\u0026/g' \
  | cast keccak
```

It prints the same hash. The payload shows `wallet_address` in mixed case, but
the hash covers it in lower case. `verification.verified` is the node's own
check; it is `false` for some failed requests, and those do not re-derive.

### Your receipt

Alongside x402's own `PAYMENT-RESPONSE`, a served request returns
`X-TELEGRAPH-RECEIPT` (base64 JSON). The two answer different questions:
`PAYMENT-RESPONSE` says your payment settled; the Telegraph receipt says what
that payment bought.

```json
{
  "receipt_hash": "0xfbb435e634fc2b7ca11494536b6a8e5d41cda8a06eca8682544714c957f38d54",
  "rail": "x402",
  "payer": "0xyourwallet…",
  "miner": "4664",
  "intent": "CRYPTO_PRICE_USD",
  "amount_uusdc": "10000",
  "epoch_id": 0,
  "settlement": "onchain",
  "chain": "eip155:84532",
  "tx_hash": "0x10668c88…",
  "timestamp": 1796193774
}
```

`miner` is the miner's on-chain **registration id**, the same number as `miner_id` in the response body and the id you put in `/engine/v1/ask/{minerId}`. A reply from before the node named miners by registration id shows the miner's old YAML id in `miner_id` while its receipt shows the registration id: it is the same miner.

`receipt_hash` identifies **your specific call**, permanently. `tx_hash` does
not, and the difference matters more here than on any other rail: the facilitator
batches concurrent payments from one wallet into a single settlement transaction
— measured on the live network, 40 payments shared 25 transactions, one covering
four separate `/v1/ask` calls 0.3 seconds apart. If you are reconciling calls to
charges, key on `receipt_hash`.

It is the same object, field for field, that the
[escrow](escrow-inference.md) and [WebSocket](websocket-signals.md) rails return,
so you can handle all three identically.

Only a delivered `200` carries one. A payment that settled but whose request then
failed bills you no consumption, so there is nothing to receipt. See
[When a Paid Request Fails](#when-a-paid-request-fails) for what happens to the payment.

`epoch_id` is `0` on an x402 receipt: the payment is not on the Diamond's books,
so no epoch charges it.

## Payment Networks

The testnet node offers x402 on these networks:

| Network | CAIP-2 Identifier | USDC Contract | Paid to |
|---|---|---|---|
| Base Sepolia (testnet) | `eip155:84532` | `0x036CbD53842c5426634e7929541eC2318f3dCF7e` (Circle) | The Telegraph Treasury, `0xC0A3FB6d3F1f4B54617d29ffbdA4663Af5F96e2e` |
| Solana Devnet | `solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` | `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU` (Circle) | A Telegraph wallet on Solana |

There is **no x402 on Ethereum Sepolia**. The node's facilitator (`https://facilitator.payai.network`) does not support it. To pay on Ethereum Sepolia, use [escrow](escrow-inference.md) (`"scheme": "escrow"`, network `eip155:11155111`). You deposit test USDC on the Diamond once, then sign for each call.

An x402 payment is recorded, but it stays off the Diamond's books. You get the same answer and a receipt. What changes:

- The receipt says `"epoch_id": 0`.
- A failed request's payment is not credited to your escrow (see [When a Paid Request Fails](#when-a-paid-request-fails)).
- An ask with `max_budget_usdc` is refused with `400` before the payment settles, and nothing is charged. Its unused part could not be credited back. Pay budgeted asks from escrow.

Read the networks from the `accepts` array of the `402` you get. Do not hard-code them: a node can offer other networks than this table.

## Dynamic Pricing

The price per request isn't fixed. It's the miner's declared floor price multiplied by a demand multiplier based on 24-hour request volume for that Intent. A miner with a $0.01 floor seeing 2,000 requests per day charges $0.015 at the 1.5× tier. See the full [demand multiplier tiers](../protocol/addresses-and-params.md#demand-multiplier-tiers).

A miner's floor price is the `min_price_usdc` field of its `/api/miners` entry, in the same 6-decimal units as the challenge — `10000` means $0.01. The amount actually charged — floor × current multiplier — is the `amount` field of the 402 challenge.

## Endpoints That Don't Require Payment (Discovery)

Intelligence requests are paid. Discovery and health endpoints are always open:

| Endpoint | Purpose |
|---|---|
| `GET /api/miners` | The live miner catalog with schemas and prices. Supports `?intent=`, `?status=`, `&limit=` filters. |
| `GET /miner-dispatcher/openapi.json` | Machine-readable OpenAPI spec of all miner endpoints. |
| `GET /miner-dispatcher/openapi.yaml` | The same spec in YAML. |

Use these to explore the network and build your request before paying for a single call.
