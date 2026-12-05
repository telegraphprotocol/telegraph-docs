---
description: How to approach an evaluator adapter bounty without inventing a separate publication process.
---

# Building an Adapter

An evaluator bounty asks for a scoring artifact or supporting evaluation work. The exact artifact, Intent or category, acceptance checks, and required evidence are defined by the Issue.

## Use the public build guides

- For an evaluator adapter, start with [Build an Evaluator Adapter](../scoring/build-a-scoring-module.md) and [Train an Evaluator Adapter](../scoring/train-a-scoring-adapter.md).
- Comparator modules are no longer accepted. A deterministic Intent is scored by the node's built-in checker and takes no adapter, so a bounty for one is not an adapter bounty. Check the Intent's class with `GET /engine/v1/intents/<intent>`, and register an adapter on the parent family (the prefix).

Use only public inputs you are entitled to use. Do not request or attempt to infer hidden qualification cases, private evaluator files, private model assets, source credentials, or current ranking diagnostics.

The current evaluator format is a MiniCheck `lora-v2` safetensors delta, not embedded full-model WASM. Check [Current Scoring Models](../scoring/current-models.md) before choosing a backbone or toolchain. The foundation is a fine-tuned MiniCheck that judges answers against a reference answer, and adapters built for the earlier release do not fit it.

## What to submit

Claim the bounty, build against its acceptance criteria, and submit a reproducible link with the evidence it requests. An evaluator artifact is not live merely because it builds, is hosted, or is mentioned in a GitHub comment. It must pass the relevant verification and promotion process.

If the issue’s required packaging or proof is unclear, ask in the Issue before training or exporting a model.
