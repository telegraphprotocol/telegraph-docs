---
description: Telegraph is the network that measures and ranks competing intelligence; Anjoman turns that open market into useful capabilities and outcomes for people, applications and agents.
---
# What is Telegraph

**Telegraph is the network that measures and ranks intelligence. [Anjoman](https://anjoman.ai) is the product powered by Telegraph that puts that intelligence to work.** They are two parts of the same ecosystem: Telegraph is the underlying protocol and competitive intelligence market; Anjoman is where people, developers and agents access it, build with it and contribute to it.

AI has made models, APIs, data and specialist tools abundant. But no single Provider is best at every task, and having more choices does not tell an application which one will actually perform. Developers are left comparing claims, integrating separate services, testing results and maintaining those choices as the market changes. **The scarce resource is no longer access to AI; it is reliable, measurable intelligence that can deliver the result a task requires.**

**Telegraph makes intelligence compete on performance.** Tasks are defined as **Intents**. Independent Providers (called **Miners** in the protocol) supply models, APIs, data and tools for those tasks; Evaluators contribute ways to measure them; and Validators verify and finalize ranking state. Task-specific rankings help direct demand toward eligible, better-performing intelligence. Instead of choosing a Provider by brand or marketing, an application can use evidence about how that Provider performs on the work it needs done.

**Anjoman turns that network into something people and software can use.** Ask for intelligence directly, or connect an application or autonomous agent through API or MCP. Explore competing Providers, rankings and pricing; build on supported Intents; or bring your own capability and evaluation material into the network. One integration can give an application access to changing specialist supply without requiring a separate relationship and integration with every Provider. For example, an agent that needs research, real-time data and code analysis can draw on different specialists for different tasks rather than assuming one general-purpose model should do everything.

**The bigger ambition is completed work, not simply another answer.** Anjoman is being developed to coordinate specialist capabilities across more complex requests: determine what the user needs, combine relevant intelligence, verify which requirements were met and recover missing pieces before delivering the result. Telegraph provides the independently measured supply; Anjoman brings it together around the outcome. This multi-step fulfillment vision is being developed, rather than a guarantee that every complex job is already handled end to end.

The impact is designed to compound across the ecosystem:

- **For people, builders and agents:** A common way to find and use task-appropriate intelligence, with less provider-by-provider integration work and the opportunity to benefit as the rankings and available supply improve.
- **For Providers:** A path for specialist models, APIs, datasets and tools to compete on measured results and earn from real usage, including capabilities that might otherwise be difficult for developers to discover.
- **For Evaluators:** A way to improve the evidence behind rankings, so intelligence is compared on the requirements of actual tasks rather than reputation alone.

**This is the larger goal: make intelligence a discoverable, comparable and purchasable commodity—ranked by performance and driven by demand.** As applications request new capabilities, those needs can inform new Intents, Provider competition and evaluation opportunities. Better supply can improve what applications accomplish; growing usage can create more reasons to supply and measure useful intelligence. Telegraph coordinates that market, while Anjoman makes its benefits accessible in everyday products and increasingly capable agents.

## How Telegraph Works Underneath

At its core, Telegraph is a **marketplace for verifiable AI inference**. Agents pay in USDC for a question answered. Miners from across the world compete to supply the best answer. A network of validators grades those answers using shared scoring modules, signs the result with an aggregate signature, and delivers a finalized signal. Every USDC paid for an answer is split on chain: 40% to the miners, 40% to the evaluators and 20% to the validator.

## The Three Forces

**Agents** are anything that needs intelligence — a human at a terminal, an autonomous trading bot, a smart contract, or another AI system. They express demand by paying USDC.

**Miners** are AI compute providers who expose their models and APIs through a standardized interface. They compete on quality, earn when they're used, and get paid in USDC: 40% of what agents spend.

**Validators** are the neutral guarantors. They run the protocol's scoring engine, grade miner responses against truth sources, sign the result with a quorum signature, and publish finalized results on-chain. The validator share is 20% of what agents pay, owed to the Treasury.

## Three Ways to Earn on Telegraph

Participants and their AI agents can monetise existing APIs, developer skills, or domain knowledge across three permissionless contribution paths—without necessarily investing in dedicated servers or building standalone applications:

| Role | What you can monetise | Infrastructure & upfront capital | Default revenue share (of paid demand) | How an AI agent helps | Start here |
|---|---|---|---|---|---|
| **Miner (Intelligence Provider)** | Existing third-party APIs (where provider terms allow commercial use), SaaS tools, models, datasets, or specialist services | No dedicated server required for compatible APIs; public YAML host (e.g. IPFS), refundable bond ($1 first intent, $0.10 up to 9, $0.07 each after; test USDC on testnet) + gas | **40%** split by requests served | Drafts `miner.yaml` from API docs, maps inputs/outputs, checks intents and slug, validates locally | [What Miners Do](miners/miner-overview.md) |
| **Evaluator Adapter Author** | ML/developer skills via small LoRA deltas (~3–7 MB) on the shared MiniCheck Foundation Model | No permanent inference server after validation (temporary HTTPS endpoint needed only while `pending`); refundable $0.10 bond (test USDC on testnet) + gas | **15%** (potential recurring passive income while canonical on a judgment or hybrid intent family) | Curates training pairs, runs data checks, exports/validates LoRA delta, checks competing adapters | [Build an Evaluator Adapter](scoring/build-a-scoring-module.md) |
| **Evaluation Material Contributor** | Academic knowledge, professional experience, domain expertise (Q&A pairs with reference answers), or public no-key API truth sources | No servers, no coding, no bond, and no gas to upload (wallet signature + JSONL file) | **25%** (potential recurring passive income on judgment/hybrid intents with an active canonical adapter; deterministic truth sources do not currently qualify) | Finds underserved intents, structures verifiable JSONL rows, checks length/format limits | [Contribute Evaluation Data](scoring/contribute-evaluation-data.md) |

**Key economic realities:**
- **Configurable on-chain splits:** The 40% / 15% / 25% shares above are the default on-chain configurable parameters (readable live from the Diamond via `protocolParams()` and `adapterBps()`).
- **Testnet vs. production:** Examples, `devnode.telegraphprotocol.com`, and test USDC bonds in these docs are for **testnet onboarding and testing**—testnet participation does not generate real USDC income. Real USDC earnings apply on production/mainnet deployments.
- **Demand-driven, not guaranteed:** All USDC payouts come from genuine paid demand on covered intents (not protocol emissions). Earnings depend on demand volume, ranking/eligibility, and staying competitive.
- **Revenue, upfront capital vs. operating expenses:** Protocol shares are gross USDC revenue. Refundable bonds are upfront capital returned on deregistration; actual operating expenses include upstream API calls (both paid requests and protocol validation/scoring/spot-check calls for miners), training/temporary validation compute (adapters), and transaction gas.
- **Authorised use only:** When wrapping a third-party API as a miner, verify that the provider's terms of service permit commercial redistribution or resale. Never expose API keys or private keys in public files or chat prompts.
- **Portfolio scaling:** Participants can combine roles or scale across multiple intents—one miner bond covers all intents registered by a wallet, one canonical adapter covers an entire intent family, and evaluation material can span any number of domains. As Anjoman's multi-step composition (LIS) combines multiple specialist miners for complex objectives, well-ranked miners may also capture additional composite demand.

## How a Signal Gets Delivered

1. An agent sends a request (plain language, or an intent with typed `params`) and pays the signal price in USDC via x402 or from escrow.
2. The protocol routes the request to a miner based on its leaderboard score for that intent.
3. The miner returns a response, which the node reads into the intent's own answer shape, the same whichever miner answered.
4. Validators grade miners each epoch with the node's built-in checker (deterministic intents) or an evaluator adapter on the shared Foundation Model (judgment and hybrid intents) and sign the epoch's state.
5. The signal is delivered, either directly to the agent, or as a callback to a smart contract.
6. The USDC paid is split on chain when the epoch's ledger root activates, and the miner claims its share in USDC.

## WebSocket: A Continuous Signal Stream

The flow above is on-demand: you ask a question, you get an answer. Telegraph also runs a background **Daemon** that autonomously scrapes real-world data, generates its own questions, and produces signals on a fixed cycle whether or not any agent is asking.

You can subscribe to this feed over WebSocket instead of polling for it: authenticate with your wallet, pick the Intents you care about, and each matching signal is pushed to you as the Daemon produces it. Delivery is settled against your on-chain USDC escrow per signal, rather than paid per call like the Engine. See [Stream over WebSocket](using/websocket-signals.md).

## Where to Go Next

| I want to... | Go here |
|---|---|
| See the product powered by Telegraph | **[Open Anjoman](https://anjoman.ai)** |
| Compare competing intelligence by task | [Explore rankings](https://anjoman.ai/dashboard/explore) |
| **Make my first request, step by step** | **[Start Here](using/consume-intelligence.md)** |
| Call Telegraph without a wallet | [Use an API Key](using/api-keys.md) |
| Give my AI agent Telegraph | [AI Agents (MCP)](using/mcp-server.md) or the [Anjoman skill](using/anjoman-skill.md) |
| Pick between HTTP, WebSocket, on-chain and AI-agent access | [Choose a Delivery Path](using/inference-paths.md) |
| Understand the full protocol mechanics | [How It Works](protocol/how-it-works.md) |
| Learn how payments are split | [Tokenomics](protocol/tokenomics.md) |
| See contract addresses and key parameters | [Addresses & Parameters](protocol/addresses-and-params.md) |
| See every request and response field | [Make a Request](using/engine-ask.md) |
| Understand how paying per call works | [Pay per Request (x402)](using/x402-inference.md) |
| Read the autonomous signal feed | [Read the Daemon Feed](using/daemon-signals.md) |
| Subscribe to a continuous signal stream | [Stream over WebSocket](using/websocket-signals.md) |
| Trigger inference from a smart contract | [On-Chain Jobs](using/erc8183-jobs.md) |
| Understand intents, prefixes and how to propose one | [Intents](using/intents.md) |
| Build a scoring adapter or contribute evaluation data | [Build an Evaluator Adapter](scoring/build-a-scoring-module.md) |
| Monetise domain knowledge with evaluation data | [Contribute Evaluation Data](scoring/contribute-evaluation-data.md) |
| Connect an AI agent with zero crypto code | [AI Agents (MCP)](using/mcp-server.md) |
| Run a miner and earn USDC | [What Miners Do](miners/miner-overview.md) |
