---
description: Upload questions with a reference answer and better and worse sample answers, or truth sources for deterministic intents, to the evaluation pool. How to sign an upload, the limits, when your rows start being used, and how their use is recorded.
---

# Contribute Evaluation Data

The **evaluation pool** is the set of questions, reference and example answers and truth
sources the network uses to judge [scoring modules](build-a-scoring-module.md),
to rank miners on open-ended intents, and to get the reference value that
deterministic answers are checked against. Anyone with an Ethereum key can add
to it. Each upload is signed, and every row is credited to the address that
signed it.

You don't need to run a node or register anything on-chain. You sign a file of
rows and post it to a node.

## Monetise Domain Knowledge — No Coding, Servers, or Bond Required

If you have academic knowledge, professional experience, or specialist domain expertise—as a student, researcher, engineer, analyst, clinician, lawyer, or subject-matter specialist—you can monetise that expertise by contributing high-quality evaluation material:

- **What you can monetise:** Verified questions with expert reference answers (`truth`) and better/worse example answers (`chosen`, `rejected`) for judgment and hybrid intents, or public no-key API truth sources for deterministic intents.
- **Zero infrastructure & zero upfront fees:** No programming skills, no proprietary models, no servers, no on-chain registration, no bond, and no gas are required to upload. You only need an EVM wallet address to sign the upload (and gas only later if you claim accumulated USDC).
- **Potential recurring passive income (default 25% of paid demand):** Evaluators receive a default configurable **40%** of paid USDC demand per intent: **25% of total revenue by default** is allocated to evaluation material contributors whose cases were used in the finalized ranking rounds governing that demand (weighted by unique cases used per contributor per round), and **15%** goes to the canonical evaluator adapter (read live shares from the Diamond via `protocolParams()` and `adapterBps()`). This creates potential recurring passive income from eligible contributions, contingent on ongoing paid demand and eligibility (not guaranteed).
  - **Eligibility conditions (judgment & hybrid vs. deterministic):** Earnings require genuine paid demand on the intent, at least **3 distinct contributors** (`min_submitters`) in the pool, admitted/eligible rows selected in finalized ranking rounds, and an active **canonical evaluator adapter** on that intent or its family. **Deterministic intents take no evaluator adapter**, so under the current allocation rule, **deterministic truth sources do not currently qualify for the 25% evaluation material allocation** (their evaluator share goes to the Treasury).
  - **Testnet vs. production:** The `devnode.telegraphprotocol.com` examples and Sepolia setup on this page are for testnet onboarding and testing—testnet participation does not generate real USDC income; real USDC earnings apply on production/mainnet deployments.
- **Build a portfolio across domains:** You can contribute across as many relevant intents as your expertise covers (subject to per-intent daily limits of 5,000 rows/day and a 50% pool-share cap once a pool exceeds 200 rows).

### Shortest path with an AI agent

```text
Discover relevant intents → Check pool status → Draft & verify JSONL rows → Sign & upload → Monitor row status → Claim USDC
```

1. **Discover intents & gaps:** Ask your AI agent to list canonical judgment/hybrid intents (`GET /engine/v1/intents`) matching your field, check which ones have a canonical adapter (`GET /api/wasm?resolve=<INTENT>`), and inspect pool size and contributor counts (`GET /api/evalpool/status?intent_id=<INTENT>`).
2. **Prepare & validate rows with AI assistance:** Use your AI agent to format your domain questions and expert reference answers into valid JSONL, verify field lengths (especially putting critical facts in the first 400 characters of `prompt` and first 700 characters of `truth`), check for duplicates, and prepare the signed upload command. Keep your private key out of agent chats, and verify every factual claim yourself—`source_kind` values like `llm` or `synthetic` are marked `unverified`.
3. **Claim earned USDC:** Whenever your address has accrued evaluator entitlements from finalized rankings on paid intents, check and claim them on chain:

```bash
curl https://devnode.telegraphprotocol.com/v1/entitlements/evaluator/$ADDR
# returns lifetime, proof and claim_function

cast send $DIAMOND "claimEvaluatorEntitlement(address,uint256,bytes32[])" \
  $ADDR $LIFETIME "[$PROOF_1,$PROOF_2,...]" --rpc-url $RPC --private-key $KEY
```

## What the pool is used for

The pool holds two kinds of material (see
[How answers are scored](../using/intents.md#the-three-kinds)):

- **Questions with a reference answer and example answers** serve **judgment**
  and **hybrid** intents.
- **Truth sources** serve **deterministic** intents and the checkable part of
  **hybrid** intents. A truth source describes a public API that answers the
  intent's question. Each epoch the node asks a few of them and checks miners
  against the result. See [Truth sources](#truth-sources-deterministic-intents).

Each row in an intent's pool is placed in one of two halves. The half is fixed
per row, and you don't choose it.

| Half | Used for | Who sees it |
|---|---|---|
| **Testing** | Deciding whether a new scoring module replaces the current one. The new module and its opponent (the live adapter, or the foundation's own score when the intent has none) are scored on the same hidden sample, and every pair is judged together with its reference answer, your `truth`. The module that orders your better and worse answers correctly more often wins, and a challenger must win at least 2 more pairs than its opponent. See [Stage 2 for model adapters](build-a-scoring-module.md#stage-2-for-model-adapters-competition-on-the-hidden-evaluation-pool). Truth sources in this half are not used. | Nobody outside the validators. It is never sent to a miner or to a module author's endpoint. |
| **Ranking** | The question miners are asked when a judgment intent is ranked each epoch, with your `truth` as the reference answer the judge compares their answers to, and the truth sources a deterministic or hybrid intent's reference value comes from. | Miners, since they have to answer it. |

An intent's questions are used only once the pool holds material from **at
least 3 different contributors** (`min_submitters` in the
[status](#checking-your-rows) reply). Samples draw evenly across contributors,
so no single contributor can dominate a test. Truth sources have the same
minimum. An intent is scored against its truth sources only once they come from
at least 3 different contributors.
Rows the [material check](#the-material-check) rejects do not count toward
either minimum.

Rows are never shown back. The endpoints on this page return counts, states and
row identities, never row content.

## What a row looks like

Upload a JSON Lines file: one JSON object per line, one intent per upload.

```json
{"prompt":"Review this Go function for bugs: func div(a, b int) int { return a / b }","truth":"The function panics with a division by zero when b is 0. It should check b first and return an error instead of dividing.","chosen":"It panics when b is 0. Check b and return an error instead of dividing.","rejected":"Looks fine, no issues.","label_kind":"preference_pair","provenance":{"source_kind":"human","source_url":"https://example.com/review/123"}}
```

| Field | Required | Meaning |
|---|---|---|
| `prompt` | Yes | The question. |
| `truth` | Yes for `preference_pair`; optional for `ground_truth` and `graded_exemplar` | The reference answer to the question, written by you: what a good answer says. The judge reads it next to every answer it scores. |
| `chosen` | Depends on `label_kind` | A sample **better** answer. |
| `rejected` | Depends on `label_kind` | A sample **worse** answer. |
| `label_kind` | No | `preference_pair` (default), `ground_truth` or `graded_exemplar`. A truth source uses `truth_source` and a different row shape (see [Truth sources](#truth-sources-deterministic-intents)). |
| `intent_id` | No | If present, it must match the intent you upload to. |
| `provenance` | No | Where the row came from: `source_kind` and `source_url`, and optionally a signature (see below). |

What each `label_kind` needs:

| `label_kind` | Needs |
|---|---|
| `preference_pair` | Non-empty `truth`, `chosen` and `rejected`. `chosen` and `rejected` must differ, and `truth` must differ from `rejected`. |
| `ground_truth` | Non-empty `chosen`. `rejected` is optional; if present it must differ from `chosen`. `truth` is optional; if present it is the reference the judge uses. |
| `graded_exemplar` | Same as `ground_truth`. |

> **The row format changed.** Every `preference_pair` row now needs a `truth`.
> A file in the earlier format (`prompt`, `chosen` and `rejected` only) is refused
> row by row, with `truth is required: the eval pool row format has changed …`
> in the response's `errors`. Rows you uploaded **before** the change stay in the
> pool and keep working: they have no `truth`, so the node supplies a reference
> for them itself. To give one of your older rows a `truth`, upload the same
> prompt again with one. It replaces your older row (see below).

A `truth` is a reference answer, not a label. Not to be confused with a **truth
source** (`label_kind: truth_source`), which is a public API that answers a
deterministic intent's question.

**Writing a good `truth`.** Write the answer a careful expert would give. The
judge compares miners' answers with it, so state the facts a good answer must
contain, with the most important ones first: the judge reads only the first 700
characters of it (and the first 400 characters of the prompt). It can match your
`chosen` answer when `chosen` is that answer. The network checks the text of a
`truth` (see [Limits](#limits)), not whether it is right, so check the facts
yourself.

**One question, one row.** The node normalises each prompt (Unicode NFC, runs of
whitespace collapsed to one space) and treats two rows with the same normalised
prompt in the same intent as the same question. The first valid upload of a
question keeps it. Later ones are marked as duplicates.

There is one exception: you can **replace your own older row**. If your stored
row for a question has no `truth`, uploading the same prompt again from the same
address, with a `truth`, replaces it once the new row passes every check (the
old row becomes `superseded` with `reason_code: replaced_by_truth`, and your
`chosen` and `rejected` answers may change too). If the new row fails a check,
the old one stays. Nobody else can replace your row, and a row that already has
a `truth` cannot be replaced this way.

**Provenance** is recorded on each row as a class:

- A row is `verified` when its `provenance` carries `source_signer` and
  `source_signature`, an EIP-191 (`personal_sign`) signature by that signer over
  the string `0x` followed by the row's hash (the `row_hash` that
  [`/mine`](#checking-your-rows) shows). The hash is the Keccak-256 of the row's
  stored form: a compact JSON object (no spaces between tokens) with the keys in
  this order, `prompt`, `chosen`, `rejected`, and then `truth` only if the row
  has one. Each text is first normalised (Unicode NFC, runs of whitespace
  collapsed, ends trimmed) and escaped as Go's `encoding/json` does (`<`, `>` and
  `&` as `<`, `>`, `&`). Because `truth` is part of that form, a
  signature made over the old three-field form **does not verify** for a row with
  a `truth`: the row is not refused, it just stops being `verified`.
- A row with an `http(s)` `source_url` and no valid signature is `attested`.
- A row whose `source_kind` is `llm`, `synthetic`, `generated` or `model` is
  always `unverified`, whatever URL or signature it carries. Anything else is
  `unverified`.

## Signing and uploading

Uploads go to:

```
POST /api/evalpool/submissions?intent_id=<INTENT>&submitter=<your address>
```

with two headers:

| Header | Value |
|---|---|
| `X-Evalpool-Signature` | Your EIP-191 (`personal_sign`) signature of the message below, as 65-byte hex. |
| `X-Evalpool-Nonce` | A fresh value, 8 to 128 characters. Each nonce works once per signer. |

The message you sign is exactly these five lines, joined by `\n`, with no
trailing newline:

```
Telegraph eval-pool submission v1
intent_id: <INTENT>
body_sha256: <lower-case hex sha256 of the exact request body>
nonce: <the X-Evalpool-Nonce value>
chain_id: <the node's chain ID>
```

The node rebuilds this message, recovers the signer and checks that it matches
`submitter`. The body hash means the signature covers exactly the bytes you
send. The nonce stops replays, and the chain ID stops a signature being reused
on another network. On the testnet node (Ethereum Sepolia) the chain ID is `11155111`.

The whole flow from the command line with [Foundry](https://getfoundry.sh):

```bash
NODE=https://devnode.telegraphprotocol.com
INTENT=CODE_REVIEW_GENERAL
FILE=items.jsonl
CONTRIBUTOR_PRIVATE_KEY=0x...   # the key your rows are credited to
ADDR=$(cast wallet address --private-key "$CONTRIBUTOR_PRIVATE_KEY")

BODY_SHA=$(sha256sum "$FILE" | cut -d' ' -f1)
NONCE=$(openssl rand -hex 16)
MSG=$(printf 'Telegraph eval-pool submission v1\nintent_id: %s\nbody_sha256: %s\nnonce: %s\nchain_id: %s' \
  "$INTENT" "$BODY_SHA" "$NONCE" 11155111)

SIG=$(cast wallet sign --private-key "$CONTRIBUTOR_PRIVATE_KEY" "$MSG")

curl -s -X POST "$NODE/api/evalpool/submissions?intent_id=$INTENT&submitter=$ADDR" \
  -H "Content-Type: application/x-ndjson" \
  -H "X-Evalpool-Signature: $SIG" \
  -H "X-Evalpool-Nonce: $NONCE" \
  --data-binary @"$FILE"
```

Use `--data-binary`, not `-d`. `curl -d` strips the newlines, so the node hashes
different bytes than you signed and the upload fails with `signer_mismatch`.

Uploads change the live pool, so check your file before you send it: every
`preference_pair` row needs its `truth`. The adapter kit's data check
([`--check-data`](train-a-scoring-adapter.md#2-train)) runs the same dataset quality gate on
a file of `prompt`, `chosen` and `rejected` rows in seconds; it does not look at `truth`.
Before you upload, look at the intent's pool with
`GET /api/evalpool/status?intent_id=<INTENT>` (see
[Checking your rows](#checking-your-rows)).

There is no fee or bond for uploading.

### The response

```json
{
  "intent_id": "CODE_REVIEW_GENERAL",
  "submitter": "0xabc…",
  "signed": true,
  "received": 120,
  "accepted": 118,
  "duplicate": 1,
  "rejected": 1,
  "errors": ["row 7: invalid JSON: …"],
  "curated": 118,
  "state_counts": { "admitted": 110, "rejected": 3, "superseded": 2, "quarantine": 3 },
  "material_check": {
    "checked": 118, "complete": 110, "rejected": 8, "pending": 0,
    "errors": [
      {
        "row": 7,
        "code": "input_missing",
        "problem": "The question does not say which city to check (input: city).",
        "suggested_fix": "State the missing value in the question text (input: city)."
      }
    ]
  }
}
```

| Field | Meaning |
|---|---|
| `received` | Rows read from the body. |
| `accepted` | Rows newly stored. Each one is then checked (see [What happens to your rows](#what-happens-to-your-rows)). |
| `duplicate` | Rows whose prompt, `truth`, `chosen` and `rejected` (after normalisation) match a row already stored. |
| `rejected` | Rows refused before storage: over 64 KiB, invalid JSON, a NUL character, an `intent_id` that doesn't match, an unknown `label_kind`, an empty `prompt`, or an empty `truth` on a `preference_pair` row (`truth is required: the eval pool row format has changed …`). For truth sources: a `truth_source` row with no `source` or with `prompt`/`truth`/`chosen`/`rejected`, or a `source` field on any other kind of row. `errors` lists them (up to 50). |
| `curated` | State changes made by the checks that ran right after the upload. |
| `state_counts` | The whole intent's pool by state, after those checks. |
| `material_check` | What the [material check](#the-material-check) did with the rows this upload stored. Present when the node has a hosted model. `rejected` rows are each listed in `errors` with the row's line number, an error `code`, the `problem` and a `suggested_fix`; `pending` rows have no verdict yet and are checked again shortly. |

A `200` means the upload was read. Whether each row is good enough is decided
per row: look the rows up afterwards.

### Errors

Error bodies are `{"error": "<message>", "code": "<code>"}`.

| Status | `code` | Meaning |
|---|---|---|
| `400` | `missing_intent_id` / `missing_submitter` | A query parameter is missing. `submitter` is required even though the signature identifies you. |
| `400` | `bad_nonce` | The nonce is shorter than 8 or longer than 128 characters. |
| `401` | `signature_required` | The signature or nonce header is missing. |
| `401` | `bad_signature` | The signature is not 65-byte hex, or no address can be recovered from it. |
| `401` | `signer_mismatch` | The signature recovers to a different address than `submitter`. Either the wrong key signed, or the message the node rebuilt differs from the one you signed: the body bytes, `intent_id`, nonce or chain ID changed. |
| `409` | `nonce_reused` | You already used this nonce. Sign again with a new one. |
| `413` | `body_too_large` | The body is over 32 MB. Split the file on whole lines and upload each part with its own nonce. |

## Limits

These are the node defaults. A node can change them.

| Limit | Default |
|---|---|
| Request body | 32 MB |
| One row | 64 KiB |
| `prompt` length | 16 to 16,000 characters |
| `truth` / `chosen` / `rejected` length | 8 to 32,000 characters each |
| What the judge reads | The first 400 characters of the `prompt` and the first 700 of the `truth` |
| Near-duplicate prompts | A prompt 85% or more similar to an existing question in the pool is rejected. |
| Rows per day | 5,000 rows or 32 MiB per contributor, per intent, per UTC day. Rows over the limit wait and are admitted on a later day. |
| Share of the pool | Once an intent's pool has 200 rows, one contributor may hold at most half of it. Rows over the cap wait until others contribute. |

The minimums are there so one question can't be split into many tiny rows.
Lengths count characters after normalisation.

## What happens to your rows

Every stored row starts in `quarantine` and is checked right after the upload,
and again at every epoch rollover.

| State | Meaning |
|---|---|
| `quarantine` | Stored, not checked yet, or waiting because of a daily or pool-share limit (`reason_code: rate_limited`). Rows held by a limit are released automatically. With the [material check](#the-material-check) on, also a row waiting for its check, or rejected by it with an error code. |
| `admitted` | Passed every check. It joins the pool at the next freeze (below). |
| `eligible` | In a frozen snapshot of the pool. Only these rows are ever used. |
| `rejected` | Failed a check. `reason_code` says which. |
| `superseded` | Another row already holds this question (`reason_code: duplicate_case`), or you replaced this row with a newer upload that has a `truth` (`reason_code: replaced_by_truth`). |
| `revoked` | Withdrawn from the pool. Not used. |

Reason codes on `rejected` and held rows:

| `reason_code` | Meaning |
|---|---|
| `rate_limited` | Over the daily limit or the pool-share cap. Held, not deleted. |
| `duplicate_case` | Same normalised prompt as a row already in the pool. |
| `replaced_by_truth` | Your older row, replaced by your newer upload of the same prompt that carries a `truth`. |
| `near_duplicate` | The prompt is too similar to an existing question. |
| `missing_field` | A field the `label_kind` needs is empty. |
| `identical_answers` | `chosen` and `rejected` are the same, or the `truth` and `rejected` are the same. |
| `unknown_label_kind` | `label_kind` is not one of the three above. |
| `too_short` / `too_long` | A field, `truth` included, is outside the length limits. |
| `invalid_utf8` / `control_chars` | The text is not valid UTF-8, or carries control characters. |
| `schema_mismatch` | The intent's answer is a number, but `chosen` states none. |
| `malformed_payload` | The stored row could not be read. |
| `material_check_pending` / `material_completion_pending` | The [material check](#the-material-check) has no verdict yet, or is filling in something missing. Held, checked again shortly. |
| `off_intent` and the other [material check error codes](#material-check-error-codes) | The material check rejected the question. The code says why. |
| `review_declined` | A person declined the row before manual review was removed. Rejected. No new rows get this code. |
| `source_unparseable` / `source_no_endpoint` / `source_url_rejected` / `source_auth_unsupported` / `source_too_large` | A truth source failed a check. See [What a truth source must pass](#what-a-truth-source-must-pass). |

Truth sources skip the prompt and answer checks above. A truth source is a
`duplicate_case` when the same API call is already in the pool for the intent.

### The material check

On a node, every question is also read once to see whether it holds what a provider needs to
answer it and what the judge needs to evaluate the answer: the inputs, nothing
contradicting itself, nothing the answer is given away by, and a subject that
matches the intent. The check is a model's judgment and every claim it makes is
verified by code, so a question can come out three ways:

| Outcome | What happens |
|---|---|
| **Complete** | The row passes into the pool as before. |
| **Completed** | Something was missing that can be looked up for real, such as the coordinates, country code and timezone of a named place. The node looks it up, stores the value with its source and evidence, and passes the completed inputs to the miners' request builder. They are never written into your question text, and a value is never guessed. |
| **Rejected** | Something is missing or contradictory and cannot be looked up, the answer is given away, or the question is about a different subject than the intent (such as a restaurant tip uploaded to text classification). The row is rejected with an error code, a description of the problem and a suggested fix. A narrower task, a different angle on the same subject or a borderline fit is not rejected. |

A rejected row is kept with its reason, never deleted. There is no manual
review: fix the question as the suggested fix says and upload it again. A
changed question is a new row and is checked afresh. The same text is a
duplicate. A new version of the check re-reads the material. Your `/mine`
status shows the state of each of your rows and, for a rejected row, its
`reason_code`, `problem` and `suggested_fix`. The upload response carries a
`material_check` object with one error per rejected row.

#### Material check error codes

Each rejected row in the upload response's `material_check.errors` is
`{"row", "code", "problem", "suggested_fix"}`. `problem` is what the check found
in your question, and `suggested_fix` says what to change. The row's
`reason_code` is the same `code`. Your `/mine` status gives the same three
fields for a rejected row, also when the row was checked after the upload or
rejected earlier, so you can read what to fix there.

| `code` | When | What to do |
|---|---|---|
| `off_intent` | The question is about a different subject than the intent. | Submit it to the intent it belongs to (named when the check can tell), or rewrite it to be about what this intent describes. |
| `wrong_answer_type` | The question is in the right subject but asks for a different kind of answer than the intent returns. | Rewrite it to ask for what the intent returns. The intent's description and example show it. |
| `input_missing` | The question lacks a value the task needs, and it cannot be taken from the question or looked up. | State the missing value in the question text. The input is named. |
| `input_invalid` | A value the question gives is not valid for the task. | Correct the value in the question text. The input is named. |
| `input_unclear` | The check could not tell whether a value the task needs is there. | State the needed value explicitly and in plain words. |
| `lookup_failed` | A needed value is not in the question and no lookup could supply it. | Write the value in the question text. |
| `contradiction` | The question contradicts itself. | Remove or fix the parts that disagree. |
| `resource_unreachable` | A link or file the question relies on could not be opened. | Fix the link, or put the content in the question text. |
| `not_answerable` | The question cannot be answered as written. | Make it specific enough to have one clear answer. |
| `answer_leaked` | The question gives away its own answer. | Remove the answer from the question text. |
| `check_failed` | The check could not process the question (it failed on it three times while other checks passed). | Rewrite the question more simply and upload it again. |

To get a question through at once, put into it everything a provider needs:
the inputs the question refers to (the text to classify, the code to review,
the address and block to check), and a prompt that does not contain the answer.

## Truth sources (deterministic intents)

A deterministic intent has one right answer: an exchange rate, a price, a
count. The network doesn't have that answer built in. It comes from **truth
sources** that contributors upload to the pool. The checkable part of a hybrid
intent works the same way.

A truth source describes one public API that answers the intent's question,
written in the same format as a [miner YAML](../miners/yaml-config.md). The node
checks it against the same schema, with the same loader, that miner YAMLs use,
so anything that is valid in a miner YAML is valid here.

A truth source is evaluation material, **not a miner**. Uploading one registers
nothing on-chain. It is never routed traffic, never ranked and never paid as a
miner. The same address can upload truth sources and run a miner.

### Writing one

```yaml
version: '1'
kind: miner
slug: truth-frankfurter-ecb
protocol: generic
name: Frankfurter (ECB reference rates)
description: Free, public, no-key exchange-rate API serving the ECB daily reference rates.
base_url: https://api.frankfurter.app
auth:
  type: none
endpoints:
- path: /latest
  external_path: /latest?from=USD
  method: GET
  description: Latest USD exchange rate for one currency. USE THIS for FX_NOW.
  intents:
  - FX_NOW
  params:
    query:
      required:
      - name: to
        type: string
        intents:
        - '*'
        description: Three-letter target currency code (e.g. EUR, CAD, SEK).
semantics:
  supported_intents:
  - FX_NOW
```

- At least one endpoint must list the intent (or `"*"`) in `intents`.
- `slug` is required by the schema but is only a label here. It doesn't need to
  be unique among miners. An `id:` line is optional and ignored, as for a miner.
- Describe the parameters in `params`, as you would for a miner. The node builds
  the request from them.
- The API must need **no key**: `auth.type: none`. Keys are never stored or sent
  for a truth source.

### Uploading a truth source

Upload it to the same endpoint, signed the same way, under the intent it
answers. A truth source is one row with `label_kind: truth_source` and a
`source` field. `source` is either the YAML (or JSON) text as a JSON string, or
the document as a JSON object. The row has no `prompt`, `truth`, `chosen` or
`rejected`.

```json
{"label_kind":"truth_source","source":"version: '1'\nkind: miner\nslug: truth-frankfurter-ecb\nname: Frankfurter\nbase_url: https://api.frankfurter.app\nauth: {type: none}\nendpoints:\n- {path: /latest, external_path: /latest?from=USD, method: GET, intents: [FX_NOW], params: {query: {required: [{name: to, type: string, intents: ['*']}]}}}\n"}
```

Sign and send that line exactly as in [Signing and uploading](#signing-and-uploading).
A source that serves several intents is uploaded once per intent.

To build the row from a YAML file, let `jq` do the JSON string escaping:

```bash
jq -Rsc '{label_kind: "truth_source", source: .}' truth-source.yaml > items.jsonl
```

### What a truth source must pass

Each uploaded source is checked like any other row, and the result is on the row
(see [Checking your rows](#checking-your-rows)):

| `reason_code` | Status | When |
|---|---|---|
| `source_unparseable` | `rejected` | Not YAML or JSON, or not a valid miner YAML document. The error is the same one a miner YAML would get. Also used for a multipart endpoint that serves the intent. |
| `source_no_endpoint` | `rejected` | No endpoint lists the intent (or `"*"`) in `intents`. |
| `source_url_rejected` | `rejected` | `base_url` or `endpoint_base_url` is not an absolute `https://` URL to a public host. Refused: `localhost`, `*.local`, `*.internal`, cloud metadata hosts, private, loopback or link-local IP addresses, and `user:pass@` in the URL. `external_path` must be a path, not a URL. The address the host resolves to is checked again each time the source is called. |
| `source_auth_unsupported` | `rejected` | The source declares credentials: `auth.type` other than `none`, `auth.inject`, or `auth.env_var`. |
| `source_too_large` | `rejected` | Over 32 KB, or more than 32 endpoints. |
| `duplicate_case` | `superseded` | The same endpoints and parameters are already uploaded for the intent. A different `name`, `slug` or `id` does not make it a different source. |
| `rate_limited` | `quarantine` | The usual per-contributor [limits](#limits). |

### How a truth source is used

Truth sources are frozen with the rest of the pool, once per epoch (see
[When your rows take effect](#when-your-rows-take-effect)). Each epoch, for
each question of a deterministic or hybrid intent, the node:

1. Picks **up to 3** truth sources from the ranking half of the intent's active
   snapshot. The pick uses a seed derived from the epoch's ranking seed, and
   draws across contributors before it takes a second source from anyone.
2. Calls each one. The request is built from your YAML by the same request
   builder that builds miner requests.
3. Reads the value out of each answer with the node's response parser and the
   intent's answer format.
4. Takes the **median** of the values it could read (the lower of the two middle
   values when there is an even number). The sources don't need to agree.

That median is the reference every miner's answer is checked against for that
question. It is fixed once per epoch, so every miner is scored against the same
value.

A source that fails (an error status, a timeout, an answer over 1 MB, or an
answer the parser can't read) simply doesn't count toward the median.

If an intent has no truth source in the ranking half of its active snapshot, or
every source picked for a question fails, that question gets no reference. An
intent with no reference for any question is **not ranked that epoch**: its
miners keep their previous ranking and are not penalised.

**A new deterministic intent needs no code.** Once the intent has its scoring
settings on the node (its questions, comparison rule and tolerance) and at least
one truth source in an active snapshot, it is scored.

## When your rows take effect

The pool is **frozen once per epoch, at the epoch rollover**. Each frozen
snapshot is used from the epoch that starts at that rollover, and the epoch that
is already running keeps the snapshot it started with. So rows you upload during
epoch N are frozen at the rollover into N+1 and used from epoch N+1 on.

This keeps every validator scoring an epoch on the same material. You can upload
at any time; nothing is blocked while an epoch runs. Truth sources follow the
same rule: a source uploaded during epoch N is first called in epoch N+1.

A row you replace (see [One question, one row](#what-a-row-looks-like)) leaves
the pool at the next freeze. Snapshots that are already frozen keep the row they
were frozen with.

A test of a new scoring module reads the snapshot that was active for the epoch
its sample is drawn from, so a test that has already been seeded keeps using the
older snapshot.

## How your rows are used, and how use is recorded

- **Testing half.** Rows are sampled to compare scoring modules. Each pair is
  judged with your `truth` as its reference. Your rows decide nothing on their
  own: a sample draws evenly across contributors.
- **Ranking half.** Each epoch, a judgment intent with an active snapshot asks
  its miners one question from this half, and the judge compares every answer
  with that question's `truth`. When at least one miner's answer to your
  question is scored, the node records the use: the epoch, the intent, the
  question, your address and which scoring module scored it. The record is
  marked final once the ranking it fed is applied. There is no public endpoint
  for this record.
- **Truth sources.** When a reference value is built from your source and at
  least one miner is scored against it, the node records the use the same way:
  the epoch, the intent, your source and your address. Only sources whose answer
  counted toward the median are recorded. The record is marked final once the
  ranking it fed is applied.

## Checking your rows

Your rows, newest first, with state and reason. A row the material check
rejected also has its `problem` and `suggested_fix`. No content is returned.

```bash
curl -s "https://devnode.telegraphprotocol.com/api/evalpool/submissions/mine?submitter=0xYourAddress&intent_id=CODE_REVIEW_GENERAL"
```

```json
{
  "submitter": "0xabc…",
  "count": 3,
  "rows": [
    { "intent_id": "CODE_REVIEW_GENERAL", "row_hash": "9a…", "case_id": "41…", "status": "eligible",
      "provenance_class": "attested", "quality_rules_version": "evalpool-quality-v2",
      "created_at": "…", "updated_at": "…" },
    { "intent_id": "CODE_REVIEW_GENERAL", "row_hash": "c0…", "case_id": "77…", "status": "rejected",
      "reason_code": "near_duplicate", "provenance_class": "unverified",
      "created_at": "…", "updated_at": "…" },
    { "intent_id": "CODE_REVIEW_GENERAL", "row_hash": "5e…", "status": "rejected",
      "reason_code": "input_missing",
      "problem": "the question does not say which language the code is in",
      "suggested_fix": "State the missing value in the question text (input: language).",
      "provenance_class": "unverified", "created_at": "…", "updated_at": "…" }
  ]
}
```

`problem` and `suggested_fix` are the same text as in the upload response (see
[Material check error codes](#material-check-error-codes)). A rejected row has
none when another check rejected it (for example `near_duplicate`).

`intent_id` is optional. `limit` (default 500, at most 5,000) and `offset` page
through the list.

The pool for one intent:

```bash
curl -s "https://devnode.telegraphprotocol.com/api/evalpool/status?intent_id=CODE_REVIEW_GENERAL"
```

```json
{
  "intent_id": "CODE_REVIEW_GENERAL",
  "counts": [
    { "status": "eligible", "count": 1180 },
    { "status": "quarantine", "reason": "rate_limited", "count": 40 }
  ],
  "by_state": { "eligible": 1180, "quarantine": 40 },
  "submitters": 7,
  "eligible_submitters": 6,
  "min_submitters": 3,
  "snapshot": { "corpus_version": "5f1c…", "rows": 1180, "submitters": 6, "activation_epoch": 1043, "...": "..." },
  "active_snapshot": { "corpus_version": "a2d9…", "rows": 1104, "submitters": 6, "activation_epoch": 1041, "...": "..." },
  "current_epoch": 1042
}
```

| Field | Meaning |
|---|---|
| `counts` / `by_state` | Rows by state (and reason). |
| `submitters` / `eligible_submitters` | Distinct contributors, in total and with rows in the pool. |
| `min_submitters` | How many contributors the pool needs before it is used. |
| `snapshot` | The most recently frozen snapshot, with the epoch it is active from (`activation_epoch`). It may not be in use yet. `null` until the first freeze. |
| `active_snapshot` | The snapshot the current epoch uses. `null` when none is active yet. |
| `current_epoch` | The node's current epoch. |
| `truth_sources` | For a deterministic or hybrid intent: how many truth sources the active snapshot holds, from how many contributors, and what is still missing before the intent can be scored (`missing`). |

`intent_id` is required here.

If your rows are `eligible` but `active_snapshot` is older than `snapshot`, they
are waiting for the next epoch.
