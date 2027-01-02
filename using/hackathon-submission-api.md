---
description: Submit, edit or withdraw a Season II hackathon entry from a script, signed by the wallet that registered the miner, WASM or evaluation material.
---

# Submit Hackathon Entries by API

A team often registers its work from more than one wallet: a main wallet for miners and adapters, and script wallets on a server for evaluation material. The [submit page](https://anjoman.ai/dashboard/submit) only lists what the signed-in wallet registered. This API lets each wallet submit its own items to one Anjoman account, without a browser and without moving keys.

There is no login and no API key. Each request carries a short message signed by the wallet that registered the item. The message names the Anjoman account the entry goes to. The server checks that the signing wallet really registered the item, then files the entry under that account. It shows up in that account's **My submissions** like any other entry.

**API address:** `https://backend.telegraphprotocol.com`

---

## Before you start

- The account the entries go to must have signed in to [anjoman.ai](https://anjoman.ai) with a wallet at least once. You name it by that wallet address.
- The signing wallet must be the one that registered the miner or WASM, or that sent the eval-pool row. The server reads this live from the validator.
- Season II Part 2 takes submissions from 17 December 2026, 00:00 UTC to 10 January 2027, 23:59 UTC. Outside that window every request is refused.

## The message

Sign this text with `personal_sign` (EIP-191). One `Key: value` per line, under the fixed first line. In Part 2 that line is `Telegraph Hackathon S2P2`. Part 1 used `Telegraph Hackathon S2`, and a Part 1 signature is refused in Part 2:

```
Telegraph Hackathon S2P2
Action: submit
Track: EVAL
Item: 0x3f1c...
Account: 0xd38e50591F6c2a23CE1B34C8149CfC345Bea3190
Issued: 2026-12-05T10:00:00Z
```

| Line | What goes there |
| --- | --- |
| `Action` | `submit`, `edit` or `withdraw` (`list` is described [below](#list-your-entries)) |
| `Track` | `MINER` (Miners / Providers), `WASM` (Evaluator Adapters) or `EVAL` (Evaluation Pool Material). Part 2 has no app track. |
| `Item` | The registration id for a miner or WASM, or the row hash for eval material |
| `Account` | The wallet of the Anjoman account the entry belongs to |
| `Issued` | The current time in UTC. A message older than 10 minutes, or more than a minute in the future, is refused. |

The message is bound to one action, one item and one account. Nobody can reuse it for another item or another account. A repeated submit of the same item is refused because it is already submitted.

The signature covers the message, not the answers sent with it. Keep signed messages out of logs and shared places: for its 10 minutes, anyone holding one could send it again with other answers.

Send the message exactly as signed, in the `message` field, with the signature in `signature`.

## Submit

| Track | Endpoint |
| --- | --- |
| `MINER`, `WASM` | `POST /hackathon/signed/submissions` |
| `EVAL` | `POST /hackathon/signed/eval-submissions` |

Every submit and edit, on any track, needs who to contact if the entry wins:

- `contactName`, `contactEmail` (a valid email) and `discordUsername`

A miner or WASM also needs the same answers as the submit page:

- `projectName`, `githubUrl` (a public GitHub repo), `accessUrl`, `howToRun`, `evidence` and `publicSummary`
- `missions`: at least one Part 2 mission slug: `exchange`, `stablecoin`, `institutional-markets`, `legal`, `conflict-intelligence`, `resources-and-agriculture`, `consumer-platform`, `commodities`, `personal-agent`, `model-economy`, `autonomous-systems`, `mining-and-power`, `asset-management`, `web3-defi`, `consumer-automation`, `business-commerce`, `healthcare-life-sciences`, `science-engineering`
- `details`, an object of text answers, each a non-empty string. A miner needs `pairs` (the Intents it serves) and may add `consumption`. A WASM needs `intent`, `version` and `baseline`. **Both also need `mcp`**: the MCP usage evidence described [below](#what-part-2-reviewers-expect).
- optional: `demoUrl`, `liveUrl`, `contentLinks` (each an `https://` link)

Eval material needs `message`, `signature`, the three contact fields and **`details.mcp`**. The request is refused without it (`details needs mcp for a EVAL submission`). Every other answer is optional to the API, but the Part 2 rules ask for an inventory of what you contribute: send it as `details.inventory` (see [below](#what-part-2-reviewers-expect)). Any missions given must come from the list above.

```js
import { privateKeyToAccount } from "viem/accounts";

const wallet = privateKeyToAccount(process.env.PRIVATE_KEY);

const message = [
  "Telegraph Hackathon S2P2",
  "Action: submit",
  "Track: EVAL",
  "Item: 0x3f1c...",                                   // the row hash
  "Account: 0xd38e50591F6c2a23CE1B34C8149CfC345Bea3190", // your team's Anjoman account
  `Issued: ${new Date().toISOString()}`,
].join("\n");

const res = await fetch("https://backend.telegraphprotocol.com/hackathon/signed/eval-submissions", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    message,
    signature: await wallet.signMessage({ message }),
    contactName: "Ada Lovelace",
    contactEmail: "ada@example.com",
    discordUsername: "ada_dev",
    projectName: "MISO grid power truth source",
    details: {
      inventory: "Batch 0x3f1c: 40 rows, EIA and MISO public data, references checked against the source feeds.",
      mcp: "Asked 'MISO day-ahead price' through Telegraph MCP 2.4.2 on Sepolia; reply and receipt: https://...",
    },
  }),
});
console.log(res.status, await res.json());
```

The reply is the saved entry. Keep its `id` to edit or withdraw it later.

### What Part 2 reviewers expect

The [Part 2 rules](https://anjoman.ai/dashboard/hackathon/season-2/part-2/rules) list the evidence each entry carries. The API enforces only what the table marks **required**; reviewers read the rest. Every text answer is at most 4,000 characters, every link at most 500, and `details` as a whole at most 20,000.

| Answer | Tracks | What to put in it |
| --- | --- | --- |
| `details.mcp` (**required**) | All three | One real mission-related request made through [Telegraph MCP](mcp-server.md): the client and version, the actual network, the returned result, and receipt or accounting evidence. A safe link or a redacted record is enough. Never include wallet keys, API keys or confidential prompts. |
| `details.pairs` (**required**) | `MINER` | Each Miner identity and Miner–Intent pair, with quality, availability and serving conditions. |
| `details.consumption` | `MINER` | Optional: consuming mission apps, independent groups, repeat use, ranked routes and accounting evidence. |
| `details.intent`, `details.version`, `details.baseline` (**required**) | `WASM` | The canonical Intent the adapter covers, each evaluation capability and its version, and the tests with a fair baseline comparison or the new coverage the adapter adds. |
| `details.inventory` | `EVAL` | Evaluation pool material: batch IDs, item counts, provenance, references and review evidence. The rules ask for this, so send it even though the API does not check it. |
| `evidence`, `demoUrl` | `EVAL`, optional | Evidence for every claimed contribution, and a 2–5 minute demo or an accessible equivalent. A miner or WASM must send `evidence`. |

Send sensitive evaluation evidence through the private review path, never in a public Issue, and do not post hidden test cases. See [Evaluation Material](../bounties/evaluation-material.md).

## Edit

`PATCH /hackathon/signed/submissions/{id}` with `Action: edit`, the same `Track` and `Item` as the entry, and the full set of answers, as for a submit. Miner and WASM entries only. Eval material is withdrawn and sent again.

## Withdraw

`DELETE /hackathon/signed/submissions/{id}` with a JSON body of `message` and `signature`, where the message says `Action: withdraw` and names the entry's `Track` and `Item`. The reply is `204` with no body.

Edit and withdraw must still be signed by the wallet that registered the item, and the `Account` must be the account the entry belongs to.

## List your entries

`POST /hackathon/signed/submissions/list` with `message` and `signature`. The message needs only three lines:

```
Telegraph Hackathon S2P2
Action: list
Issued: 2026-12-05T10:00:00Z
```

The reply lists the entries this wallet sent through this API, newest first, with their `id`. Entries made on the website, or signed by another wallet, are not included.

## Errors

Every error carries a message that says what to fix.

| Status | Meaning |
| --- | --- |
| `400` | The message is missing a line or has a wrong value (including the wrong first line for the part), the action, track or item does not match the endpoint or the entry, a mission is not a Part 2 mission, or a required `details` answer is missing (for example `details needs mcp for a EVAL submission`) |
| `401` | The signature can't be read, or the message is more than 10 minutes old |
| `403` | The signing wallet did not register this item, or submissions are not open (before 17 December 2026 00:00 UTC or after the deadline) |
| `404` | No Anjoman account signs in with the `Account` wallet, or the entry is not under that account |
| `409` | This item is already submitted. Withdraw it first to send it again. |
| `429` | More than 30 requests a minute. Wait and retry. |
