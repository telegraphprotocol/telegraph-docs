---
description: The supported 512-token MiniCheck foundation (fine-tuned to judge an answer against a reference) and the artifacts needed to build compatible evaluator adapters.
---

# Supported Scoring Model

The supported evaluator foundation is **MiniCheck-DeBERTa-v3-Large, fine-tuned to judge an answer against a reference answer**, with a **512-token maximum**. Adapter authors, validators and runnable executors must use the same released artifacts.

[Download the fine-tuned MiniCheck 512 release](https://github.com/telegraphprotocol/telegraph-foundation/releases/tag/minicheck-deberta-v3-large-512-with-ref-v1-with-training-base). [Build an adapter with the participant kit](https://github.com/telegraphprotocol/telegraph-wasm-baseline).

> **This is a different foundation from the earlier release.** The earlier release, `minicheck-deberta-v3-large-512-v1` (identity `675c4647…`), is retired. The graph, tokenizer and engine are the same files, but the weights are new and a `head.safetensors` file is added. Adapters built for the earlier release **do not fit this foundation**: rebuild and re-register them against the files below. The first validator start on this foundation marks every adapter built for the old one `superseded` (`foundation_updated`).

## Files you need

The release holds two sets of files for the same model. **Validators and runnable executors need the foundation files. Only people who train adapters also need the training base.**

Foundation files:

| File | Purpose |
|---|---|
| `foundation.json` | Manifest binding the exact model graph, external weights, head, tokenizer and input limit |
| `foundation.onnx` | Frozen model graph with LoRA/head inputs |
| `foundation.onnx.data` | External model weights (1.74 GB); keep next to the graph |
| `head.safetensors` | The model's own two-class classifier. The node uses it to score with the foundation alone (see [node operators](upgrade-shared-foundation.md#node-operators)). It belongs to these weights: never mix it with others |
| `foundation_engine.wasm` | Compatible shared WASM scoring engine |
| `tokenizer.json` | Pinned MiniCheck tokenizer |
| `SHA256SUMS` | Integrity checks for the files above |
| `THIRD_PARTY_NOTICES.md` | Model attribution and licensing references |

Training base files (adapter trainers only):

| File | Purpose |
|---|---|
| `model.safetensors` | The same fine-tuned weights as a PyTorch model (1.74 GB). The adapter trainer starts from these |
| `config.json` | The PyTorch model's settings |
| `SHA256SUMS.training-base` | Integrity checks for the two files above |

An adapter is a delta on the exact weights validators run, so it must be trained from the training base. **Do not train from the original `lytang/MiniCheck-DeBERTa-v3-Large`:** the foundation is a fine-tune of it, and an adapter trained on the original does not fit. The kit's trainer checks the hashes below and refuses any other weights.

Download the foundation files into one directory and verify them:

```bash
mkdir -p foundation && cd foundation
BASE=https://github.com/telegraphprotocol/telegraph-foundation/releases/download/minicheck-deberta-v3-large-512-with-ref-v1-with-training-base
for f in foundation.json foundation.onnx foundation.onnx.data head.safetensors foundation_engine.wasm tokenizer.json SHA256SUMS THIRD_PARTY_NOTICES.md; do
  curl -fL --retry 3 -O "$BASE/$f"
done
sha256sum -c SHA256SUMS      # macOS: shasum -a 256 -c SHA256SUMS
```

To train adapters, also fetch the training base into `foundation/training-base/`. The kit's `scripts/download-foundation.sh foundation --training-base` does both steps and checks every hash. By hand:

```bash
mkdir -p training-base && cd training-base
for f in model.safetensors config.json SHA256SUMS.training-base; do
  curl -fL --retry 3 -O "$BASE/$f"
done
sha256sum -c SHA256SUMS.training-base
```

The same files are in the [`foundation/`](https://github.com/telegraphprotocol/telegraph-foundation/tree/main/foundation) and [`training-base/`](https://github.com/telegraphprotocol/telegraph-foundation/tree/main/training-base) folders of the foundation repository. Use a participant-kit version that downloads this release. Do not re-export the base model: a re-export changes its identity and may produce incompatible scores.

## Compatibility

| Item | Required value |
|---|---|
| Upstream model (what it was fine-tuned from) | `lytang/MiniCheck-DeBERTa-v3-Large`, revision `2f2d01a54fa022a7ffadb76260e1ea8bc88c82bb` |
| Training base for adapters | The release's `model.safetensors` and `config.json`, not the upstream model |
| Foundation revision | `full-ft-ref-v4-seed1` (fine-tuned weights) |
| Foundation version | `minicheck-deberta-v3-large` |
| Input maximum | **512 tokens** |
| Judge input | `### Task:` (the question, first 400 characters), `### Reference:` (the reference answer, first 700 characters), `### Answer:` (the answer being judged) |
| Adapter format | safetensors, `format_version="2"`, `abi="lora-v2"` |
| LoRA | Plain attention LoRA, rank 1–16 |
| Scoring head | Two classes; reward is `logit[1] - logit[0]` |

The foundation identity is SHA-256 of `foundation.json`: `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726`.

| File | SHA-256 |
|---|---|
| `foundation.onnx` | `d59b85650bd3a31f4b29e6c23693336bd5a30674dc6431ea86905b9274b4f46f` |
| `foundation.onnx.data` | `fe6cc0ab8bd5edf2c83537f8578131bddb83376af55c04e84c50ca82c6ad761f` |
| `head.safetensors` | `23ce7d5588acea643b4bb7f2f2aae0dd5821b1f219ceb4807793d931728c9aff` |
| `foundation_engine.wasm` | `7927d9c857e575ac21b3f2a7b6d5b2fa0d1af8f2c8dd68ef75078ff56ef9a5e8` |
| `tokenizer.json` | `8bfb874b90f3b3ea9481289bf351eef77462f0935f526ea107f53789708cc5d4` |
| `model.safetensors` (training base) | `49bca68b9a2988f5ded2fe43407460d1c0e97b42b902ead7d2b699841b84b891` |
| `config.json` (training base) | `5116f3a0490b00a695ef87f14eb7c33a38ae8970115e5fcdab226c29ebf0512d` |

The engine and the tokenizer are the same files as in the earlier release.

The manifest's `model` field keeps the base model's name because the adapter kit tools refuse any other name. The real identity is the manifest hash above, and `revision` marks the weights as fine-tuned.

These hashes establish compatibility, not model quality. Registration uses Ethereum **Keccak-256 of your final adapter file**, which the kit prints. Passing local checks does not replace the network's hidden qualification and competition.

## License and attribution

The weights are a full fine-tune of `lytang/MiniCheck-DeBERTa-v3-Large` (MIT per its model card), itself fine-tuned from `microsoft/deberta-v3-large`. Upstream attribution is kept in `THIRD_PARTY_NOTICES.md` in the release, which also notes that these weights are a further fine-tune. The training base is the same weights in PyTorch form and carries the same attribution.
