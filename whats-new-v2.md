---
description: What changed in the V2 release and what you need to change, by role. Start here if you built against the earlier version.
---

# What Changed in V2

This page lists what changed between the earlier release and V2, grouped by who you are. Each row says what it was, what it is now, and where to read the details.

## Everyone

| Before | Now | Details |
|---|---|---|
| Base Sepolia (chain ID 84532). | **Ethereum Sepolia** (chain ID `11155111`), with new contract addresses. Every call still goes to one Diamond. | [Addresses & Parameters](protocol/addresses-and-params.md) |
| Circle USDC on Base Sepolia; USDC on Solana Devnet. | A **test USDC on Ethereum Sepolia** (`0xcc194e1a843B658526D0D5C431f670028582Ae17`) that anyone can mint with `mint(address,uint256)`, or claim from the [Anjoman faucet](https://anjoman.ai/dashboard/faucet). x402 takes only Circle USDC on **Base Sepolia** and USDC on **Solana Devnet**, paid to a Telegraph wallet; there is no x402 on Ethereum Sepolia (pay there with escrow). See [Pay with x402](using/x402-inference.md#payment-networks). | [Addresses & Parameters](protocol/addresses-and-params.md) |
| Emissions: 60% Validators, 20% script authors, 20% Treasury. | **Paid in USDC: 40% miners, 40% Evaluators, 20% validator** (owed to the Treasury). Each intent's Evaluator share goes 15% of the total to its adapter and 25% to the evaluation material it used. | [Tokenomics](protocol/tokenomics.md) |

## If you call the API

| Before | Now | Details |
|---|---|---|
| `result` was the miner's raw JSON. A separate `parsed` object held extracted fields. | `result` is read into the **Intent's own shape**: the same keys, in the same order, whichever miner answered. `parsed` is gone. New fields: `result_shape`, `field_status`, `format_version`, `shape_error`. | [Make a Request](using/engine-ask.md#the-answers-shape) |
| Only a `query` on `/ask`. Native `method`/`endpoint`/`payload` on `/ask/{id}`. | You can also send **`intent` + `params`** on both, validated against the Intent's request schema **before any payment**. A bad request returns `400 invalid_params` and costs nothing. | [Canonical ask](using/engine-ask.md#canonical-ask-intent-params) |
| No way to see what an Intent expects or returns. | `GET /engine/v1/intents/{intent}` returns the request schema, the response format and the exact on-chain layout. | [Intents](using/intents.md#asking-with-an-intent) |
| Escrow withdrawals unlocked after 4 hours. | Request, then collect once a **ledger root** built at least 30 minutes after the request is active, with the proof the node gives (`GET /v1/ledger/proof/<address>`), or after **7 days** without it. | [Withdrawing](using/escrow-inference.md#withdrawing) |
| The escrow payment message had no chain in it. | It includes `Network: eip155:<chainId>`. Sign the template exactly as given. | [Escrow](using/escrow-inference.md#step-2-read-the-challenge) |
| New errors: none. | `429` when a client asks too many new questions a minute. `503 extraction_unavailable` and `503 no_compatible_miner`. | — |
| `/ask/{id}` took the `id:` from the miner's YAML, and a reply could name a miner by a different number than its receipt. | A miner has **one id, its on-chain registration id**, in every path, reply and receipt, for the miner's life. A YAML id gets `400 retired_miner_id` before payment, and a number that names two miners `409 ambiguous_miner_id`. | [Your Miner Id](miners/miner-ids.md#calling-a-miner-by-id) |

## If you build a smart contract

| Before | Now | Details |
|---|---|---|
| `outboundSubnetMessage` sent a request to one miner (gas only). | **Removed**, with `SubnetFacet`. Use a **job**. | [On-Chain Jobs](using/erc8183-jobs.md) |
| `createJob` only, paid from escrow. | Also `createJobCapped` (price limit), `createJobAndPay` (pay from your own USDC in the same call) and `createJobForMiner` (prefer one miner). | [On-Chain Jobs](using/erc8183-jobs.md#step-3-create-the-job) |
| A job's params and answer followed whichever miner served it (its YAML `on_chain` block). | Both are **fixed per Intent**, the same for every miner. Read the layout from `GET /engine/v1/intents/{intent}` (`onchain`). | [Step 2](using/erc8183-jobs.md#step-2-find-the-intent-id-and-its-layout) |
| `intentId` could be a miner's registration id. | `intentId` must be `keccak256` of a canonical **Intent** name. Use `createJobForMiner` to prefer a miner. | [Step 2](using/erc8183-jobs.md#step-2-find-the-intent-id-and-its-layout) |
| A failed miner call left the job `Funded` until you cancelled. The callback never fired. | The validator quorum **fails** the job: refund at once, `JobFailed` event, and your callback gets `success = false` with the reason. | [When a job fails](using/erc8183-jobs.md#when-a-job-fails) |
| `JobCreated` had four fields. | `JobCreated` carries the request (`miner` and `params`). | [Step 3](using/erc8183-jobs.md#step-3-create-the-job) |
| The callback got a small gas budget by accident. | A defined stipend (`jobCallbackGas`, 300,000 on the testnet). The owner sets it; read it from `protocolParams()`. | [Step 4](using/erc8183-jobs.md#step-4-implement-the-callback) |

## If you run a miner

| Before | Now | Details |
|---|---|---|
| You listed canonical intents such as `WEATHER_FORECAST`. | You list **intents**, never family prefixes. `WEATHER_FORECAST` is a prefix. List `WEATHER_FORECAST_LAHORE`, or a `_GENERAL` intent. | [Intents](using/intents.md#prefixes-and-intents) |
| Registration cost gas only. | A small **bond in test USDC**: $1 for the first intent, $0.10 each up to 9, then $0.07, across all your registrations. Approve the Diamond first. An update takes only what your bond is short of. It is returned when you deregister (withdraw it 2 days after the latest release). | [Registering as a Miner](miners/miner-registration.md#step-4-register-on-chain) |
| A registered miner went live as soon as its YAML loaded. | A new miner is first asked **up to 5 questions for each intent**, and the answers are graded. It goes live only if every intent passes (enforced on the main node since 30 November 2026). | [Miner Validation and Disqualification](miners/miner-validation.md) |
| A miner that stopped answering an intent lost its traffic only until the next epoch. | Not being reachable in **2 epochs in a row** (a timeout, a lost connection, `408` or a `5xx`; a `4xx` only scores 0) **disqualifies** it for that intent, until its owner calls `requalifyMiner` or sends an `updateMiner`. | [Disqualified for an Intent?](miners/requalify-miner.md) |
| To change anything you deregistered and registered again. | `updateMiner` (and the relayed `updateMinerFor`) changes your YAML, price, address or intents in one transaction, and keeps your miner id. | [Updating your miner](miners/miner-registration.md#updating-your-miner) |
| Your miner was known by the `id:` in its YAML, which had to be unique. Every update gave a new registration id, and a deregistered miner's slug was free for anyone. | Your miner id is its **registration id, for life**. The YAML `id` is optional and ignored. `reregisterMiner` brings an ended id back, `offerMiner` and `acceptMiner` move it to another wallet, and its slug stays reserved for it. | [Your Miner Id](miners/miner-ids.md) |
| The node's model read your whole answer. | You may declare an **`intent_mapping`**: paths and formulas that read each field exactly. | [Intent mapping](miners/yaml-config.md#intent-mapping-optional) |
| Jobs used your `on_chain.request` and `on_chain.fields` blocks. | Jobs no longer read them. The node builds your request from the Intent's inputs and reads your answer into the Intent's processed answer. | [YAML](miners/yaml-config.md#on-chain-jobs-and-the-on_chain-block) |

## If you want a new Intent

| Before | Now | Details |
|---|---|---|
| A flat list of 108 intents set at genesis, changed by the admin. | **Prefixes** (families) and **intents** under them. Anyone can **propose** an intent with a $1 test USDC bond (returned); the admin approves it. A deterministic or hybrid intent carries an on-chain spec. | [Proposing a new intent](using/intents.md#proposing-a-new-intent). Not part of a bounty: bounties use only [Intents that already exist](bounties/rules-and-rewards.md#only-intents-that-already-exist). |

## If you write scoring adapters or contribute data

| Before | Now | Details |
|---|---|---|
| MiniLM `rank_answer` modules, then Q32.32 packages, then full-model float `.wasm` adapters. | **MiniCheck `lora-v2` safetensors deltas** (attention deltas and a two-class head) on the validators' **shared WASM foundation**. ModernBERT `lora-v1` is retired. Every older format is refused (a full-model `.wasm` with `legacy_full_model`). | [Upgrading to the Shared Foundation Model](scoring/upgrade-shared-foundation.md) |
| `registerWasm(hash, url, intent, feeAddress)`, gas only. | `registerWasm(hash, url, prefix, feeAddress, runnableUrl)` with a **$0.10 test USDC bond** (returned on deregistration). You register on a **prefix** (a family) and supply a **runnable endpoint** the node checks first. | [Registering directly](scoring/build-a-scoring-module.md#registering-directly) |
| The earlier MiniCheck foundation judged an answer with no reference. A challenger needed the current module's win rate plus 2 points and 70% overall, and an intent with no adapter was not scored. | A **fine-tuned MiniCheck foundation** that judges every answer against a **reference answer**, with a head file. Intents with no adapter are ranked by the foundation's own score. A challenger must win **at least 2 more pairs** than the live adapter, or than the foundation when there is none. Adapters built for the earlier release are retired. | [Supported Scoring Model](scoring/current-models.md), [Competition](scoring/build-a-scoring-module.md#stage-2-for-model-adapters-competition-on-the-hidden-evaluation-pool) |
| Evaluation rows: `prompt`, `chosen`, `rejected`. | Evaluation rows also carry **`truth`**, a reference answer written by the contributor. A `preference_pair` without one is refused. You can replace your older row by uploading the same prompt again with a `truth`. | [Contribute Evaluation Data](scoring/contribute-evaluation-data.md#what-a-row-looks-like) |
