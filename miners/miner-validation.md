---
description: Nodes check miners per intent in two ways. Validation asks a new miner a few questions for each intent. Disqualification removes a live miner from an intent after 2 epochs in which it could not be reached.
---

# Miner Validation and Disqualification

Nodes check your miner in two separate ways. Both work **per intent**: each intent you declare is checked on its own.

| | Miner validation | Epoch disqualification |
|---|---|---|
| When | Once, after a new registration (or a re-registration) | Every epoch, while your miner is live |
| What it checks | Your answers to up to 5 questions for each intent, graded for quality | Whether your miner can be reached at all |
| What a failure does | The registration is rejected (when the node enforces it, as the main node does) | The miner is not asked, ranked or routed for that intent |
| Where to see it | `GET /api/miners/{registration_id}/validation` | `GET /miner-status?miner=<slug>` |
| How to get back | Fix the miner, then send `updateMiner` | Fix the miner, then call `requalifyMiner` or send `updateMiner` |

> [!IMPORTANT]
> **On the main node (`devnode.telegraphprotocol.com`), validation is enforced.** A new miner stays `pending` until every intent it declares passes, and a miner that fails an intent is rejected. An `updateMiner` of a live miner goes live at once; its results are recorded only. Epoch disqualification is enforced too. The `mode` field of the [validation API](#check-your-result) shows which mode a node runs.

## Part 1: Validation at registration

### When it runs

- **A new registration.** Once the node has loaded your registration (about 10 to 15 minutes after the transaction), it waits 30 seconds to 2 minutes. Then it asks your miner up to 5 questions for each intent you declared. A deterministic or hybrid intent gets at most one question for each fixed scoring question it has. `FX_NOW_EUR` has one, so it gets 1 question.
- **An update of a live miner.** An `updateMiner` keeps your id and goes live at once, even if it changes the slug. The node grades the updated miner afterwards and only records the result. Validation never holds or removes such an update.
- **A re-registered id.** `reregisterMiner` brings an ended id back, and the node validates it like a new registration: it stays `pending` until every intent passes. The exception is a quick restart: if the same wallet deregistered the id while it was live, less than an hour before, with the same slug, it goes live at once and is graded afterwards. A node restart drops that window, and then it is held like a new miner. An id that [moved to another wallet](miner-ids.md#move-an-id-to-another-wallet) is always validated as new.
- **A miner that is already live** is never held or removed by validation.

The questions reach your endpoint like real requests. The node builds each request from your YAML (`description`, `intents` and `params`), so a YAML the node cannot build a request from fails here too. See [why those fields matter](yaml-config.md#why-description-intents-and-params-decide-whether-you-get-traffic).

> [!NOTE]
> This is not the YAML check at [anjoman.ai/dashboard/earn](https://anjoman.ai/dashboard/earn) or in the [Validation API](validation-api.md). That check runs before you register and only tests that your endpoints answer. Miner validation runs after you register and grades your answers.

### What is asked, by intent kind

How a question is graded depends on the intent's [kind](../using/intents.md#the-three-kinds):

| Intent kind | The question | It passes when |
|---|---|---|
| Deterministic or hybrid | One of the intent's fixed scoring questions (for example, the price of one asset). Epoch scoring has stored a reference answer for it from the intent's truth source | Your value matches the reference within the intent's tolerance (a score of at least 0.5 out of 1) |
| Judgment | A case from the evaluation pool that has a known good and a known bad answer. If the pool is too small, one of the intent's stored questions | The evaluator adapter scores your answer at least halfway from the known bad answer to the known good one |
| Any kind the node cannot grade yet | A question for the intent | You give a real answer: not empty, not a body with only an `error`, not an HTML page |

The last row is **liveness only**. The node uses it when it has had nothing to grade the intent with for 3 epochs, or when it has no model to read answers with. The result then shows `"basis": "liveness_only"`.

### The pass bar

For each intent:

1. **At most 40% of the questions may go unanswered**: 2 of 5. No answer means a timeout, a connection error, or any HTTP error status, `4xx` included. With 3 or more of 5 unanswered, the intent fails.
2. **At least 60% of the graded questions must pass**, rounded up: 3 of 5. An unanswered question counts as a graded fail.
3. **Deterministic and hybrid intents need at least one answer with a value the node can read.** If no answer has one, the intent fails.

Fewer questions use the same shares. With 1 question, it must be answered and pass. The result then says `passed 1 of 1 graded questions; needed 1`.

Some questions are left out of the grade. One is a question the node could not grade for a reason on its own side. The other is, for deterministic and hybrid intents, an answer with no value the node could read. This is why `graded` can be lower than `answered`.

The node waits up to **90 seconds** for each answer. After a connection error or a `5xx`, it tries once more 10 seconds later. It does not retry a timeout or a `4xx`.

**Every intent you declare must pass.** When validation is enforced, one failed intent rejects the whole registration. Its `rejection_reason` then starts with `failed validation for <INTENT>:`.

### Problems on the node's side never count against you

- A question the node cannot grade for its own reasons is replaced by another one in the same run.
- If a service of the node is down, the intent is tried again later, and nothing is counted.
- A judgment intent needs at least 3 graded questions to decide. With fewer, it is tried again later.
- An intent still undecided 24 hours after it was queued counts as passed.

### Modes

| Mode | A new registration | A failed intent |
|---|---|---|
| `enforce` (the default, and **the main node**) | Stays `pending` until every intent passes. It is not routed meanwhile, and it is not listed in `/api/miners`. Anjoman shows it as "Pending evaluation" | The registration becomes `rejected` |
| `shadow` | Goes live at once | Recorded and shown only. Routing does not change |
| `off` | Goes live at once | Nothing is asked or graded |

### Check your result

Public, no key needed. Use your registration id (your miner id), from the `MinerRegistered` event or as in [Find your id](miner-ids.md#find-your-id):

```bash
curl -s "https://devnode.telegraphprotocol.com/api/miners/1234/validation"
```

The answer has one row per declared intent:

```json
{
  "registration_id": 812,
  "slug": "fx-oracle",
  "activation_status": "active",
  "mode": "enforce",
  "intents": [
    { "intent_id": "FX_NOW_EUR", "state": "rejected", "basis": "graded",
      "asked": 5, "answered": 5, "graded": 5, "passed": 1,
      "reason": "answered 5 of 5; 1 of 5 graded answers matched the reference within tolerance; needs 3",
      "decided_at": "2026-11-19T10:02:11Z", "attempts": 1, "routable": true },
    { "intent_id": "FX_NOW_CAD", "state": "queued", "position": 14, "routable": true },
    { "intent_id": "FX_NOW_SEK", "state": "not_queued", "routable": true }
  ]
}
```

Here `FX_NOW_EUR` failed. With `enforce`, this registration is rejected. On a node that runs `shadow`, the miner would still be routed for it.

| `state` | What it means |
|---|---|
| `not_queued` | Not validated: validation is off, or the registration went live before validation started |
| `queued` | Waiting. `position` is the rough place in the queue, 1 is next |
| `running` | Being asked and graded now |
| `approved` | Passed. `basis` says how: `graded`, `liveness_only`, or another basis such as `grandfathered` for a miner that was live before validation started |
| `rejected` | Failed. `reason` gives the counts |
| `inconclusive` | The node could not decide. It never counts against you |
| `cancelled` | The registration went away |

| Field | What it means |
|---|---|
| `mode` | The mode the node runs: `enforce`, `shadow` or `off` |
| `asked`, `answered`, `graded`, `passed` | The question counts behind the result |
| `reason` | The result in plain words, with the counts and what was needed |
| `routable` | Whether validation lets this intent be routed. `true` for every intent of an `active` registration, whatever the result. `false` while a new registration is held |

- The answer never shows the questions, the reference answers or your answers.
- It is cached for 10 seconds. Too many calls get a plain-text `429`. An unknown id gets `404`.
- `GET /api/miners/{registration_id}` carries the same list as `validation`, without `reason`.

### If an intent failed

1. Read `reason`, and fix the cause. See [What to fix first](#what-to-fix-first).
2. **With `enforce`:** the registration is rejected. Send `updateMiner` on the same id with the fixed YAML, or without the intent you cannot serve. It is validated again. See [Updating your miner](miner-registration.md#updating-your-miner).
3. **With `shadow`:** your miner is live, so nothing blocks you. But the same problem usually shows up in epoch scoring, where it can get you disqualified. Fix it now.

`requalifyMiner` does not help a rejected registration. It only lifts a disqualification.

## Part 2: Disqualification during epochs

Every epoch (3 hours on the testnet), the node asks each live miner a scoring question for each intent it declares. If a miner does not return a valid answer for an intent in 2 epochs in a row, it is disqualified for that intent. It is no longer asked, ranked or routed for that intent, and your other intents are not affected.

- **Not returning a valid response in 2 epochs in a row disqualifies the miner for that intent.** The node waits up to **3 minutes** for each answer. It does not list which kinds of failure count, so answer every question properly.
- **One failed epoch counts once.** If the node asks several questions for the intent in the same epoch, all the failures together add 1 to the count.
- **A good answer in between resets the count.** An epoch in which the node did not ask you neither adds to the count nor resets it.
- A disqualified miner is not asked, ranked or routed for that intent. Your other intents are not affected.
- A new epoch or a node restart does not lift it. The count is kept in the node's database.
- **A node outage does not count.** If the node reaches no miner at all for a question, it checks its own internet connection (two public addresses, 3 seconds). If that check fails, the problem is on the node's side: nobody's count goes up and the earlier ranking for that question is kept. If it passes, the failures count against the miners as usual.
- Check your status with `GET https://devnode.telegraphprotocol.com/miner-status?miner=<slug>`.

**Automatic retry.** A disqualified miner is not left out for ever. **30 epochs** after the disqualification, the node sends it one question. If the miner returns a valid answer (it does not have to be correct), it is asked and ranked again from the next epoch, with a fresh count.

- If the retry fails, the node waits another 30 epochs and tries once more.
- **After 2 failed retries the disqualification is permanent.** Only the owner can lift it, as below.
- A miner that comes back and is disqualified again within 30 epochs keeps the retries it already used. After 30 clean epochs they are forgotten.
- A failure on the node's own side (it could not build the question or reach out) never counts as a failed retry.

**To get back in sooner**, fix the miner first. Then call `requalifyMiner(registrationId, intent)`, or send an `updateMiner` that keeps the same slug. Both work on the main node. The owner can lift a given intent at most 3 times per 30 epochs. Lifting it also clears the retry count, even for a permanent disqualification. The steps, examples and revert messages are in [Disqualified for an Intent?](requalify-miner.md).

### How it differs from a validation failure

- **Validation** runs once, when a new miner registers. When enforced, it rejects the whole registration. You fix it with `updateMiner`.
- **Disqualification** can happen at any time while you are live. It removes you from one intent only. You fix it with `requalifyMiner` or `updateMiner`.
- Validation grades how good your answers are. Disqualification only looks at whether your miner could be reached: a `4xx`, an empty or malformed `200`, and a `200` with only null fields score 0 in that epoch, but they do not count toward disqualification.

## What to fix first

### `404` (or another `4xx`) for inputs you don't cover

The node can ask for any input the intent allows, for example any port for a port intent. Validation counts a `4xx` as no answer: 3 unanswered questions out of 5 fail the intent. Epoch scoring scores a `4xx` 0 for that question and ranks you last for it, but does not disqualify you.

- If you declare an intent, answer every input it allows.
- If you cannot, remove the intent with `updateMiner`. `supportedIntents` replaces your whole list.
- If your `400` or `422` is about a parameter name, the node built the wrong request. Add `params` to the endpoint so it sends the names you expect. See [`params`](yaml-config.md#params-the-request-contract).

### Timeouts

- Validation waits 90 seconds per answer and does not retry a timeout. Epoch scoring on the main node waits up to 3 minutes.
- Keep your upstream up and fast. A `502` or `503` your miner returns when its upstream fails is also no answer.
- Hosting that sleeps when idle can time out on the first call. Keep it awake.

### Wrong shape

- For deterministic and hybrid intents, the node reads each field the intent is scored on from your answer. Return those fields, with the names and units in the intent's spec (`GET /engine/v1/intents/{intent}`), or declare an [`intent_mapping`](yaml-config.md#intent-mapping-optional).
- A wrong value fails the question. An answer with no readable value is left out, and if no answer has one, the intent fails.
- An empty body, an empty JSON value, a JSON body whose fields are all null, or a body with only an `error` is not an answer.
- Read `warnings` in `GET /api/miners/{registration_id}`. A line that starts with `not eligible for <INTENT>` means the node will not route or score you for that intent until you fix your YAML.

## Next Steps

- **[Disqualified for an Intent?](requalify-miner.md)**: check your status and get back in.
- **[Registering as a Miner](miner-registration.md)**: register, and read the node's verdict.
- **[YAML Configuration](yaml-config.md)**: the fields that decide how the node calls you.
