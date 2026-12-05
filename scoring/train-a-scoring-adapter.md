---
description: Train, export, validate and serve a 512-token MiniCheck evaluator adapter for the fine-tuned foundation that judges against a reference.
---

# Train an Evaluator Adapter

Build one `lora-v2` safetensors delta for the shared MiniCheck foundation. [Supported Scoring Model](current-models.md) lists the released artifacts and compatibility requirements. Use the [participant kit](https://github.com/telegraphprotocol/telegraph-wasm-baseline) for every step below.

> **Adapters for the earlier foundation do not work.** The foundation is now a fine-tuned MiniCheck that judges an answer against a **reference answer**. An adapter built for the earlier release (`675c4647…`) is incompatible and is marked `superseded` when validators move. Build against the files on [Supported Scoring Model](current-models.md).

## What the node scores

For every answer, the node builds one input from the question, the reference answer for that question and the miner's answer, and your adapter scores it:

```
### Task:
<the question, first 400 characters>

### Reference:
<the reference answer, first 700 characters>

### Answer:
<the answer being judged>
```

The reference answer is the one the evaluation pool's contributor wrote for that question (the `truth` field of the row, see [Contribute Evaluation Data](contribute-evaluation-data.md)). The whole input is cut to 512 tokens, so a long question and reference leave less room for the answer. Train on the same input, or your adapter sees something different from what validators send it. The kit's trainer builds exactly this input. If a question has no reference, the node falls back to the older two-part input (`### Task` and `### Answer`), which the foundation was not trained on.

## Prerequisites

Use Linux x86_64 with Python 3.10+, Go 1.25.7+, a C compiler and Git. GPU training is recommended; export and WASM scoring can run on CPU. Allow sufficient RAM for the 435M-parameter foundation, runtime and training state; benchmark your executor before registration. The shared runtime uses CGO and pinned Wasmtime v51, linked by its Go module; a separately installed Wasmtime CLI is not required.

```bash
git clone https://github.com/telegraphprotocol/telegraph-wasm-baseline.git
cd telegraph-wasm-baseline
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
go build -o adapterbuild ./cmd/adapterbuild
go build -o adapterexec ./cmd/adapterexec
bash scripts/download-foundation.sh foundation --training-base
```

For GPU training, install the appropriate CUDA-enabled PyTorch build for your system. The download script fetches and checks the released manifest, graph, external weights, head, engine and tokenizer into `foundation/`. `--training-base` also fetches the foundation's PyTorch weights (`model.safetensors`, 1.74 GB, and `config.json`) into `foundation/training-base/`; only adapter trainers need them (see [Supported Scoring Model](current-models.md#files-you-need)). Keep all these files together. Use a current kit: an older build rejects the manifest's `head` entry.

## 1. Prepare preference pairs

Write `pairs.jsonl`, one object per line. Each example needs the question, a reference answer for it, a better answer and a worse answer, the same four parts as an [evaluation-pool row](contribute-evaluation-data.md#what-a-row-looks-like):

```json
{"prompt":"Review this function for correctness: ...", "truth":"The reference answer for this question ...", "chosen":"A precise review identifying the actual defect ...", "rejected":"An incorrect or incomplete review ..."}
```

The trainer reads the reference from `truth` (or `reference`; for a Hugging Face dataset use `--reference-col`). Every training row needs one: rows without it are skipped and counted, unless you pass `--allow-no-reference`, which trains them on the two-part input instead. Hybrid intents are not covered by this version of the kit.

Use representative examples for the target intent or family and separate held-out data. Check the file first with `python -m float_runtime.train_adapter --intent CODE_REVIEW --data pairs.jsonl --check-data`: it runs the dataset quality gate in seconds. It also warns, without failing, when a rule that just picks the answer closest to the reference already solves the data, because the model may then learn to copy the reference instead of judging. The trainer checks dataset quality, then checks held-out ordering accuracy. Use enough examples to pass those checks; the line above illustrates the format only.

## 2. Train

```bash
python -m float_runtime.train_adapter \
  --intent CODE_REVIEW --data pairs.jsonl --out runs/CODE_REVIEW
```

Training starts from the foundation's own PyTorch weights in `foundation/training-base/` (`--base-checkpoint` points elsewhere). The trainer checks their SHA-256 hashes and the tokenizer's, and refuses any other model, including the original `lytang/MiniCheck-DeBERTa-v3-Large`: an adapter is a delta on the weights validators run, so it must be trained on exactly those. Defaults train query/value LoRA at rank 8, alpha 16, and save the two-class `classifier`. Pairwise reward is `logit[1] - logit[0]`. The pinned tokenizer must match the node, and so must the judge input above. Input length must be 1–512; rank must be 1–16. The trainer reports how many inputs are cut at the maximum length. `--help` lists optimization and data options.

Training saves the PEFT checkpoint under `runs/CODE_REVIEW/adapter/` and a result record. A local training PASS does not qualify the adapter for network use.

## 3. Export

```bash
python tools/minicheck/export_adapter.py \
  --peft runs/CODE_REVIEW/adapter \
  --manifest foundation/foundation.json \
  --class judgment --intent CODE_REVIEW --max-tokens 512 \
  --out runs/CODE_REVIEW/CODE_REVIEW.safetensors
```

Use the intent's actual class (`judgment`) and registered family prefix. The exporter accepts plain LoRA attention targets and a saved classifier; unsupported trained weights, DoRA, rsLoRA and rank/alpha patterns are refused. It never merges or includes the base weights.

## 4. Validate and smoke-score the actual package

```bash
./adapterbuild lora \
  --intent CODE_REVIEW \
  --package runs/CODE_REVIEW/CODE_REVIEW.safetensors \
  --foundation foundation/foundation.json \
  --score \
  --engine foundation/foundation_engine.wasm \
  --engine-hash 7927d9c857e575ac21b3f2a7b6d5b2fa0d1af8f2c8dd68ef75078ff56ef9a5e8
```

Without `--score`, the tool checks structure only. With `--score` and the released engine, the tool loads the real released model and scores twice, requiring identical bits. It prints one JSON object containing the artifact's Ethereum **Keccak-256**, SHA-256 and validation manifest. Register the Keccak-256 of the final safetensors bytes; NIST SHA3-256 is different.

## 5. Serve the runnable endpoint

```bash
export FOUNDATION_MODEL_PATH="$PWD/foundation/foundation.json"
export FOUNDATION_MODEL_HASH=ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726
export FOUNDATION_MODEL_VERSION=minicheck-deberta-v3-large
export FOUNDATION_ENGINE_WASM_PATH="$PWD/foundation/foundation_engine.wasm"
export FOUNDATION_ENGINE_WASM_HASH=7927d9c857e575ac21b3f2a7b6d5b2fa0d1af8f2c8dd68ef75078ff56ef9a5e8
./adapterexec --package runs/CODE_REVIEW/CODE_REVIEW.safetensors --listen 127.0.0.1:8080
```

The service accepts `POST /runnable` with `{"batch":[{"tokens":[1,100,200,2]}]}` and returns one `score` per item as raw F32 bits. It also reports the actual foundation, adapter and tokenizer identity when requested, and computes the batch input root. Validators supply token IDs; the executor must score those IDs exactly.

Put it behind a public HTTPS reverse proxy and keep it available throughout validation. Test a complete batch on your real hardware. Validators compare its results with their own execution of the downloaded artifact.

## 6. Host and register

Host the immutable `.safetensors` file at an HTTPS or IPFS URL. Use its Keccak-256, the intent's registered prefix, your fee address and runnable URL in `registerWasm`. Follow the current [registration guide](https://docs.telegraphprotocol.com/docs/scoring/build-a-scoring-module#registering-directly) for network addresses, bond and transaction examples. Deterministic intents take no new model adapter.

Registration is followed by compatibility checks and hidden competition. Your adapter competes against the adapter already live on the intent or, when there is none, against **the foundation's own score**, on the same hidden pairs and with the same reference answers. It must win at least **2 more pairs** than that opponent. A successful local build or an on-chain registration does not make an adapter Active. See [the competition](build-a-scoring-module.md#stage-2-for-model-adapters-competition-on-the-hidden-evaluation-pool).
