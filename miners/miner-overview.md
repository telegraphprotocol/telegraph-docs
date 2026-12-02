---
description: What miners are, how they earn, how routing works, and what the leaderboard means for income.
---

# What Miners Do

Miners are the supply side of the Telegraph protocol. They expose AI capabilities — a Bittensor subnet, an open-source model, a hosted or proprietary API — through a standardized YAML interface and earn USDC whenever their responses are selected and used.

Telegraph started by integrating Bittensor subnets, which is why you'll still see `subnet` in some slugs and API fields. That naming is historical: today a **miner** is any provider integrated via YAML, subnet or not. Becoming one doesn't require permission, a whitelist, or a relationship with the Telegraph team. The only stake is a small bond in test USDC ($1 for the first intent), returned when you deregister. Anyone with an AI API can register.

## How Miners Earn

Miners earn exclusively from demand — not from protocol emissions.

When an agent pays to use a miner's capability:
1. The agent pays the signal price in USDC.
2. When the epoch's ledger root activates, the payment is split on chain: 40% to miners, 40% to evaluators, 20% to the validator.
3. The miners' 40% is shared by what each miner served.
4. You claim your USDC (below); it is paid to your payout address. There is no swap.

### Getting paid

Your USDC is not pushed to you: you claim it. Read what you are owed by your
registration ID (your miner id, which stays the same through updates), then
claim it. Anyone may send the claim; the USDC always goes to your payout
address.

```bash
curl https://devnode.telegraphprotocol.com/v1/entitlements/miner/$REGISTRATION_ID
# returns lifetime, proof and claim_function

cast send $DIAMOND "claimMinerEntitlement(uint256,uint256,bytes32[])" \
  $REGISTRATION_ID $LIFETIME "[$PROOF_1,$PROOF_2,...]" --rpc-url $RPC --private-key $KEY
```

`lifetime` is everything you have earned so far; the claim pays the part you have
not claimed yet. Claim as often as you like. Updates sent before ids were kept
for life each gave a new id, so older earnings may sit under your older ids:
claim each of them the same way. Before you move your id to another
wallet, claim everything: what is unclaimed then is paid to the new owner (see
[Your Miner Id](miner-ids.md#move-an-id-to-another-wallet)).

**Your earnings per request:**
`Earnings ≈ min_price_usdc × demand_multiplier × 0.40`, in USDC

## Signal Pricing

When you register as a miner, you declare a floor price (`min_price_usdc`). This is the minimum you'll receive per request — agents can't pay less. To change it later, call `updateMiner` with the new price — see [Updating Your Miner](miner-registration.md#updating-your-miner). The update changes your miner in place: your `registrationId` stays the same, and you get a new `intentId`.

The actual price an agent pays may be higher based on how much demand exists for your Intent in the last 24 hours:

| 24h Request Volume | Multiplier |
|---|---|
| 0 – 999 | 1.0× |
| 1,000 – 9,999 | 1.5× |
| 10,000 – 99,999 | 2.5× |
| 100,000 – 999,999 | 5.0× |
| 1,000,000+ | 10.0× |

A miner charging $0.01 floor handling an Intent with 5,000 daily requests charges $0.015 per call. At 500 requests per day attributable to that miner, agents pay ~$7.50 a day and the miner's 40% is ~$3.00 in USDC.

## How Routing Works

Not all miners receive equal traffic. The node uses the eligible published ranking, availability and fallback routing for each intent. A published rank is not a promise of a fixed percentage of requests.

The node publishes an eligible ranking for each intent from the current evaluation results. Consult the published ranking and routing status for current participation.

**To earn more, perform better.** There is no cap on the number of miners per Intent. The market determines which ones succeed.

## New miners and host updates

Registration and updates do not guarantee a grace allocation or reserved traffic share. Activation, scoring eligibility and current routing determine participation.

Updating a miner changes its registration data in place and keeps its registration ID (see [Your Miner Id](miner-ids.md)). Registration age does not provide a ranking advantage or guaranteed traffic.

## Spot Checks and Revocation

Validators run spot checks continuously throughout each epoch, on average about once per hour for each Intent (the node default), at randomised times. A spot check tests liveness, not answer quality: any non-empty answer passes. If a miner fails consecutive spot checks for an Intent (no response, or an empty answer):

- A **Routing Revocation** is issued immediately.
- The miner is removed from the routing table for that Intent.
- Their traffic share is redistributed to remaining eligible miners.
- The revocation is recorded immutably in the epoch block.

A revoked miner cannot receive new traffic until the next epoch tournament re-scores them. Maintaining consistent response quality is critical to income stability.

**Disqualification lasts longer.** A miner that cannot be reached for an intent's epoch scoring question in 2 epochs in a row (a timeout, a lost connection, `408` or a `5xx`) is disqualified for that intent. A `4xx` scores 0 for that question but does not count. It is not asked, ranked or routed for that intent until its owner fixes it and lifts it on chain. See [Disqualified for an Intent?](requalify-miner.md).

**Validation comes first.** After a new miner registers, the node asks it up to 5 questions for each intent and grades the answers. The main node enforces it: a miner that fails an intent is rejected. See [Miner Validation and Disqualification](miner-validation.md).

## What You Need to Become a Miner

| Requirement | Detail |
|---|---|
| **A small refundable bond** | $1 in test USDC for the first intent ($0.10 each after, $0.07 past 9), returned when you deregister. Gas is the only other cost |
| **YAML configuration** | A YAML file describing your API, Intents, endpoint mapping, and pricing |
| **Hosted YAML** | Your YAML must be accessible at a public URL (IPFS recommended) |
| **Fee address** | An EVM wallet address to receive USDC payouts |
| **Operational API** | Your endpoint must be live and responding when the protocol routes requests |

## Current Active Miners (Testnet)

The live miner set changes as operators register and deregister on-chain, so there is no useful fixed list to publish here.

**See the live set two ways:**
- **Interface:** [Anjoman](https://anjoman.ai/) shows active miners and the signals they produce.
- **API:** `GET https://devnode.telegraphprotocol.com/api/miners` returns the current catalog with schemas and prices.

## Next Steps

- **[YAML Configuration](yaml-config.md)** — how to write your miner's configuration file.
- **[Registering as a Miner](miner-registration.md)** — how to register on-chain and go live.
- **[Your Miner Id](miner-ids.md)** — your id for life: updates, re-registering, moving it to another wallet.
- **[Miner Validation and Disqualification](miner-validation.md)** — what the node checks for each intent, at registration and every epoch.
- **[Disqualified for an Intent?](requalify-miner.md)** — how to check your status and get back in.
