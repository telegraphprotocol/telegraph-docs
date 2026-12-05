---
description: Live contract addresses on the Ethereum Sepolia testnet and the full protocol parameter table.
---

# Addresses & Parameters

## Testnet: Ethereum Sepolia (Chain ID 11155111)

These are the live contract addresses on Ethereum Sepolia as verified on-chain.

| Contract | Address |
|---|---|
| **Diamond (Port)** | `0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b` (deployed at block 12151179) |
| **USDC (test token)** | `0xcc194e1a843B658526D0D5C431f670028582Ae17`: anyone can mint it (`mint(address to, uint256 amount)`), or claim it from the [Anjoman faucet](https://anjoman.ai/dashboard/faucet) |
| **Treasury** | `0xC0A3FB6d3F1f4B54617d29ffbdA4663Af5F96e2e`, also the Diamond's owner |
| **x402 payment receiver (EVM)** | The Treasury, `0xC0A3FB6d3F1f4B54617d29ffbdA4663Af5F96e2e`, on Base Sepolia (`eip155:84532`). There is no x402 on Ethereum Sepolia; pay there with [escrow](../using/escrow-inference.md) |

> **Every call goes to the Diamond.** Escrow, jobs, miner and adapter registration, intents and rewards are all functions on the one Diamond address above. If a call reverts with an unknown selector, you are pointing at an old address.

> **New Diamond, 17 November 2026.** It replaces `0x3624EB012B5E998BB57B6bE6C9Cfc9c4bc5eb99b`, which is retired. No node watches the old Diamond, so a registration (miner, adapter or intent) sent there is never seen or scored. It uses the same test USDC. Balances on the old Diamond do not carry over: deposit again on the new one.

> **MACHINA on this Diamond.** It has no MACHINA token set (`machinaToken()` returns the zero address) and its bonds (miner, adapter and intent proposal) are paid in test USDC at face value, so the MACHINA token, pool and EmissionMinter rows are removed from the table.

> Escrow payments go to the Diamond. x402 payments go to the Treasury on Base
> Sepolia, or to a Telegraph wallet on Solana Devnet. Do not hard-code either:
> every `402` response carries the address to pay in `accepts[].payTo`, and that
> is the value your client should use.

Every address above is readable from the Diamond itself, which is the source of truth if this table ever drifts:

```bash
export DIAMOND=0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b
export RPC=https://ethereum-sepolia-rpc.publicnode.com
cast call $DIAMOND "usdcToken()(address)"    --rpc-url $RPC   # escrow, jobs and settlement token
cast call $DIAMOND "machinaToken()(address)" --rpc-url $RPC   # what miners are actually paid in
cast call $DIAMOND "getTreasury()(address)"  --rpc-url $RPC
```

### Getting test tokens

You need two things on the testnet: Sepolia ETH for gas, and test USDC.

**Sepolia ETH.** Use a public Sepolia faucet. Most ask you to sign in, solve a
captcha or hold a little mainnet ETH. One transaction here costs well under
0.001 ETH, so 0.01 ETH is enough for everything on these pages.

**Test USDC.** The Diamond takes the test USDC `0xcc194e1a843B658526D0D5C431f670028582Ae17` (6 decimals). Claim it from the [Anjoman faucet](https://anjoman.ai/dashboard/faucet) (sign in), or mint it yourself, since anyone can:

```bash
export KEY=0xYOUR_TESTNET_PRIVATE_KEY
export YOUR_ADDRESS=$(cast wallet address --private-key $KEY)
export RPC=https://ethereum-sepolia-rpc.publicnode.com
export USDC=0xcc194e1a843B658526D0D5C431f670028582Ae17
cast send $USDC "mint(address,uint256)" $YOUR_ADDRESS 10000000 --rpc-url $RPC --private-key $KEY   # 10 USDC
cast call $USDC "balanceOf(address)(uint256)" $YOUR_ADDRESS --rpc-url $RPC   # 10000000 is 10 USDC
```

**MACHINA.** Not needed on this Diamond: bonds are paid in USDC.

Read the current bond amounts from the Diamond (`minerBondParams()`, `entityBonds()`, `intentProposalParams()`) rather than assuming them. For example, the adapter bond in USDC base units is the third value of:

```bash
export DIAMOND=0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b
cast call $DIAMOND "entityBonds()(uint64,uint64,uint256,uint256)" --rpc-url $RPC
# 100000 [1e5]       adapter bond in USD (6 decimals)
# 1000000 [1e6]      contributor bond in USD
# 100000 [1e5]       adapter bond in USDC base units ($0.10)
# 1000000 [1e6]      contributor bond in USDC base units ($1)
```

The miner bond, in USD with 6 decimals, paid in test USDC at face value. It has been set since 17 November 2026 (it was 0 before):

```bash
cast call $DIAMOND "minerBondParams()(uint256,uint256,uint256,uint256,uint256)" --rpc-url $RPC
# 1000000 [1e6]      first intent ($1)
# 100000 [1e5]       each further intent, up to the count below ($0.10)
# 70000 [7e4]        each intent after that ($0.07)
# 9                  the count where the second rate ends
# 172800 [1.728e5]   withdrawal delay in seconds (2 days)
```

A miner has one bond for all its registrations. A registration or update takes only what that bond is short of: `quoteMinerBond(n)` prices `n` intents, and `minerBondOf(address)` shows the intents, USD and USDC a miner's bond holds. See [What the bond costs](../miners/miner-registration.md#what-the-bond-costs).

A released bond is withdrawn with `withdrawMinerBond()` 2 days after the latest release to that wallet. Each new release restarts the 2 days for everything released to the wallet and not yet withdrawn. `releasedMinerBond(address)` shows the amount and when it unlocks.

### Network Configuration

| Parameter | Value |
|---|---|
| Chain | Ethereum Sepolia |
| Chain ID | 11155111 |
| Canonical mainnet | Ethereum |
| RPC (public, no key) | `https://ethereum-sepolia-rpc.publicnode.com` |
| RPC (Alchemy) | `https://eth-sepolia.g.alchemy.com/v2/<YOUR_KEY>` |
| WSS (Alchemy) | `wss://eth-sepolia.g.alchemy.com/v2/<YOUR_KEY>` |

### Node Endpoints (Live Testnet Node)

| Service | URL |
|---|---|
| **HTTP API** | `https://devnode.telegraphprotocol.com` |
| **WebSocket** | `wss://devnode.telegraphprotocol.com/engine/ws` |
| **x402 Facilitator** | `https://facilitator.payai.network` |

Engine and Daemon are the same node, reached via `/engine` and `/daemon` path prefixes on the HTTP API base above (e.g. `https://devnode.telegraphprotocol.com/engine/v1/ask`) — not separate services.

### Active Miners (Testnet)

The live miner set changes as operators register and deregister on-chain, so there is no useful static list here. Read the current catalogue — with each miner's id (its on-chain registration id), endpoints, schemas, declared intents and floor price:

```bash
curl https://devnode.telegraphprotocol.com/api/miners
```

Each entry lists the intents the miner serves (for example `WEATHER_CHECK_TEMPERATURE`, `FX_NOW_EUR`, `CODE_REVIEW_GENERAL`). To see which miners serve one intent, and how they rank:

```bash
curl https://devnode.telegraphprotocol.com/engine/v1/intents/FX_NOW_EUR/miners
curl https://devnode.telegraphprotocol.com/leaderboard/miners
```

---

## Genesis Protocol Parameters

These parameters define the protocol's behaviour at launch. Governance-adjustable parameters can be changed by a 43/64 Validator majority after the active validator set reaches 43.

### Tokenomics

| Parameter | Value |
|---|---|
| Maximum MACHINA supply | 21,000,000 |
| Genesis daily emission | 7,200 MACHINA |
| Halving interval | 4 years (1,461 days) |
| Revenue split (paid USDC) | 40% miners, 40% evaluators, 20% validator. Owner-set protocol parameters, readable with `protocolParams()` |
| Evaluator share per intent | 15% of the total to its adapter, the other 25% to its evaluation material |
| Validator share | Owed to the Treasury (`protocolFeesOwed()`) |
| Protocol fee | None on a paid request. 2% of one call is kept only when a job fails as an invalid request |
| Miner pay | USDC, claimed with `claimMinerEntitlement`. No swap |
| Minimum signal floor price | 0.01 USDC (10,000 in 6-decimal) |

### Validator & Consensus

| Parameter | Value |
|---|---|
| Active Validator cap | 64 |
| BFT finalization threshold (τ) | 43 / 64 |
| Reduced consensus threshold (τ_reduced) | 33 / 64 (activates after 3 failed rounds) |
| Minimum Validator stake | Set in USD, paid in MACHINA at the pool price (`protocolParams()`) |
| Unbonding period | 21 days |
| Epoch duration | 3 hours on the testnet. The mainnet value will be announced |
| Commit phase timeout | 45 seconds |
| Reveal phase timeout | 45 seconds |
| Leader failover timeout | 90 seconds |

### Scoring & Penalties

| Parameter | Value |
|---|---|
| Consensus deviation threshold (δ_c) | 0.15 scoring units |
| Scoring module replacement margin | Challenger must win at least 2 more pairs than its opponent (the live Canonical, or the foundation's own score when the intent has none), on the same hidden sample, with every pair judged with its reference answer |
| Scoring module minimum win rate | None overall by default (a node can set an optional floor); 60% on each family child with ≥ 10 scored pairs |
| Minimum scored pairs per competition | 10 |
| Competition sample size | 30 hidden pairs per round |
| Shared Foundation Model | `minicheck-deberta-v3-large` (fine-tuned, with a head file), manifest SHA-256 `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726`, 512 tokens; the earlier release (`675c4647…`) is retired; [current model inventory](../scoring/current-models.md) |
| Evaluator adapter package | A safetensors LoRA delta, LoRA rank at most 16, at most 64 MiB (6.8 MB at rank 8) |
| Adapter remote check | 15 public pairs (up to 30 texts) at your runnable URL, at least 70% in the right order, within 30 minutes |
| Evaluation Pool minimum contributors | 3 per Intent (`min_submitters` in `GET /api/evalpool/status`) |
| Testing Cohort size | 10% of active Validators |
| Internal Audit Fee | 2% of epoch Validator emission pool |
| Spot check frequency | About once per Intent per hour on average (node default; a node operator can change it with `SPOT_CHECK_INTERVAL_SECONDS`) |
| Routing revocation trigger | Consecutive failed spot checks (no response or an empty answer) |
| Miner disqualification (per intent) | Not reachable by epoch scoring in 2 epochs in a row (timeout, connection error, `408` or `5xx`; a `4xx` scores 0 but does not count). Lasts until the owner calls `requalifyMiner` or sends an `updateMiner` ([how](../miners/requalify-miner.md)) |
| Category A ejection (continuous offline) | 7 days unbroken |
| Category A ejection (rolling missed) | >50% of rounds in 7 days |
| Category B fraud slash | 20% of stake → Treasury (permanent ban) |
| Category C strike window | 5 strikes in 30 days → ejection |
| Front-running penalty | 7-epoch emission forfeiture + liveness ejection |

### Miner

| Parameter | Value |
|---|---|
| Registration bond | $1 for the first intent, $0.10 for each further intent up to 9, then $0.07 each, across all of a miner's registrations. Paid in test USDC at face value (`minerBondParams()`, `quoteMinerBond(n)`) |
| New-miner grace allocation | No guaranteed grace period or reserved traffic share; activation, eligibility and current routing determine participation |
| Miner routing | Determined per intent by the eligible ranking, availability and fallback routing; no fixed public percentage is guaranteed |
| Miner id | The registration id, for life: `updateMiner` keeps it, `reregisterMiner` brings an ended id back, `offerMiner` / `acceptMiner` move an ended id to another wallet. Never reused; the slug stays reserved for it ([Your Miner Id](../miners/miner-ids.md)) |
| Deregistration | Immediate; the bond is released and can be withdrawn 2 days after the latest release to the wallet (`withdrawMinerBond()`). The id and its slug stay the owner's |
| Evaluator adapter registration bond | $0.10 in test USDC (`entityBonds()`); returned in full on deregistration, never slashed |
| Intent proposal bond | $1 in test USDC (`intentProposalParams()`); returned when the proposal is approved or rejected |

### Demand Multiplier Tiers

| 24h Request Volume | Multiplier |
|---|---|
| 0 – 999 | 1.0× |
| 1,000 – 9,999 | 1.5× |
| 10,000 – 99,999 | 2.5× |
| 100,000 – 999,999 | 5.0× |
| 1,000,000+ | 10.0× |

For **x402 pay-per-call inference**, the charged price is `min_price_usdc × multiplier`, where the multiplier is selected from the rolling 24-hour request volume for that Intent. A miner's effective price rises automatically with demand and returns to the floor when demand subsides.

**ERC-8183 jobs are priced differently.** A job does not use the miner's `min_price_usdc` at all — it uses a single protocol-wide `jobBasePrice`, scaled by the same multiplier table. Read it with `cast call $DIAMOND "getJobBasePrice()(uint256)"`; on testnet it is currently `1000000` (1 USDC per job).

### Jobs

| Parameter | Value |
|---|---|
| Job base price | 1 USDC (`getJobBasePrice()`), times the demand multiplier |
| Protocol fee | None on a resolved job: the whole price joins the epoch's revenue split |
| Callback gas | 300,000 gas for your callback contract. An owner-set protocol parameter: `jobCallbackGas`, the 4th value of `protocolParams()` |
| Cancel | After 1 hour, if no answer arrived (`cancelJob`); everything the job took is refunded to your escrow |

### Gas & Escrow

| Parameter | Value |
|---|---|
| Gas escrow multiplier (floor) | 2.0× estimated gas |
| Gas escrow multiplier (ceiling) | 5.0× |
| Escrow withdrawal wait | Until a ledger root built at least 30 minutes after the request is active (activation delay: 15 minutes on Sepolia), or 7 days (the fallback) |
| WebSocket minimum escrow | 1.00 USDC |
| Discovery Tier participation minimum | 95% of assigned rounds |

---

## Governance

Governance activates once the active Validator set reaches **43 Validators**.

Proposals require a **43/64 majority** (one vote per Validator regardless of stake size). Most parameters have a **14-day timelock** after passing; structural changes (Validator cap, epoch duration, BFT threshold) have a **30-day timelock**.

**Emergency veto**: 54/64 signatures cancel any proposal immediately. A vetoed proposal cannot be resubmitted for 90 days.

**Permanently immutable (cannot be changed by governance):**
- Maximum supply: 21,000,000 MACHINA
- Halving schedule
- Zero pre-mine guarantee
