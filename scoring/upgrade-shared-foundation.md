---
description: Move existing adapter work and nodes to the supported 512-token MiniCheck foundation, the fine-tuned one that judges against a reference.
---

# Upgrading to the Shared Foundation Model

The supported participant workflow uses **MiniCheck-DeBERTa-v3-Large, fine-tuned to judge an answer against a reference**, **512 tokens**, and `lora-v2` safetensors deltas. Download the [fine-tuned MiniCheck 512 release](https://github.com/telegraphprotocol/telegraph-foundation/releases/tag/minicheck-deberta-v3-large-512-with-ref-v1-with-training-base) and follow [Train an Evaluator Adapter](train-a-scoring-adapter.md). The files and hashes are on [Supported Scoring Model](current-models.md).

This release replaces the earlier `minicheck-deberta-v3-large-512-v1`. The two have different identities, so nothing built for one works on the other.

## Adapter authors

- An adapter built for the **earlier MiniCheck release** (identity `675c4647…`) is incompatible with this foundation. Train and export a new delta against the new `foundation.json`, then validate and smoke-score the actual file with the kit. Changing metadata cannot convert an old package.
- Older ModernBERT checkpoints and `lora-v1` packages are also incompatible.
- The node judges every answer together with its **reference answer** (see [the judge input](current-models.md#compatibility)). Train your adapter on the same input.
- The first time a validator starts on this foundation, every adapter built for the old one is marked `superseded` with a reason starting `foundation_updated`. It is never rolled back to. See [rejection reasons](build-a-scoring-module.md#rejection-reasons-for-evaluator-adapters).
- **The foundation is the first opponent.** Until an adapter wins an intent, the intent is ranked by the foundation's own score. Your adapter has to beat that, or the adapter already live on the intent, by at least 2 pairs on the same hidden sample. See [Stage 2](build-a-scoring-module.md#stage-2-for-model-adapters-competition-on-the-hidden-evaluation-pool).

## Runnable executor operators

Build the current kit's `cmd/adapterexec`. Run your exported delta with the exact released manifest, model files and engine. Follow the training guide's environment block and batch endpoint instructions. Verify the complete batch on your deployment hardware before registering.

## Node operators

| Setting | Value |
|---|---|
| `FOUNDATION_MODEL_PATH` | path to `foundation.json` |
| `FOUNDATION_MODEL_HASH` | SHA-256 of those manifest bytes: `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726` |
| `FOUNDATION_MODEL_VERSION` | `minicheck-deberta-v3-large` |
| `FOUNDATION_ENGINE_WASM_PATH` / `FOUNDATION_ENGINE_WASM_HASH` | the engine file and its SHA-256 (`7927d9c8…`, unchanged) |
| `FOUNDATION_LANES` | scoring lanes; one foundation environment holds about 4, and more can crash the engine |
| `TOKENIZER_JSON` / `TOKENIZER_SHA256` | leave unset: the node follows the manifest |

Keep the manifest, graph, external weights, head and tokenizer together. Verify the release's `SHA256SUMS` and use the compatible engine. The runtime holds one shared weight set. The retired `FOUNDATION_POOL_SIZE` and `FOUNDATION_INTERRUPT` settings must be removed, and so must `RANKING_JUDGE_SEND_REFERENCE` and `EVALPOOL_REPLACEMENT_MARGIN`, which are no longer read.

**What changes at the first start on this foundation**

- Every adapter built for the old foundation becomes `superseded` (`foundation_updated`). A node on an older binary refuses this manifest, because of its `head` entry.
- The foundation's own score becomes the **generic fallback**. Every judgment intent with no adapter of its own or its family's is ranked by the foundation itself (`served_by: generic`), so no adapter has to be registered for an intent to be ranked. It is on by default (`GENERIC_ADAPTER_FALLBACK`). It needs `head.safetensors`: a foundation without a head file starts, but has no fallback, and a new adapter on an intent with no live adapter waits (`no_baseline`).
- A new adapter competes against the foundation, or against the adapter already live. It must win at least `EVALPOOL_REPLACEMENT_MARGIN_PAIRS` (default 2) more pairs than that opponent. `EVALPOOL_COMPETITION_MIN_WINRATE` (default off) can add an absolute floor.

These competition settings and `GENERIC_ADAPTER_FALLBACK` are protocol parameters. Every validator must use the same values: the node does not check them across validators.

A foundation change requires matching adapters and compatibility revalidation. Preserve rollback artifacts and verify actual completed model rankings after an operator-authorized upgrade. This documentation update does not itself change the running node.

## Miners and evaluation-data contributors

You do not need to build an evaluator to contribute miner answers or evaluation data. Continue using the documented request and evaluation-data APIs.

Evaluation data has a **new row format**: a `preference_pair` row now needs a reference answer, `truth`, besides `chosen` and `rejected`. See [Contribute Evaluation Data](contribute-evaluation-data.md#what-a-row-looks-like).
