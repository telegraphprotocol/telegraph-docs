---
description: Your miner was disqualified for one intent after 2 epochs in which it could not be reached. Check it, fix it, and get back in with requalifyMiner or updateMiner.
---

# Disqualified for an Intent? How to Get Back In

A node stops asking your miner about an intent when the miner cannot be reached for it in **2 epochs in a row**. This is **disqualification**. It does not end by itself. This page shows how to check it, fix it and get back in.

Disqualification is not the validation a node runs when a new miner registers. For the difference, see [Miner Validation and Disqualification](miner-validation.md).

> [!IMPORTANT]
> **Fix your miner first.** When you come back, the count starts again from zero. A miner that still fails is disqualified again after 2 more failed epochs (about 6 hours on the testnet).

## What disqualification is

Every epoch (3 hours on the testnet), the node asks each miner a scoring question for each intent it declares.

- **A failed epoch** is one in which your miner does not return a valid response for the intent. The node waits up to 3 minutes for each answer, and does not list which kinds of failure count. Several failed questions for the same intent in one epoch count as one failed epoch.
- Any bad answer scores 0 for that question.
- **In a row** means no good answer between the two failed epochs. Only a good answer resets the count. An epoch in which the node did not ask you does not count, and does not break the row.
- **A node outage does not count.** If the node reaches no miner at all for a question, it checks its own internet connection. If that check fails too, nobody's count goes up.

After 2 failed epochs in a row, your miner is **disqualified for that one intent**:

- The node does not ask it, rank it, or route requests to it for that intent. It earns nothing from that intent.
- Your other intents are not affected.
- A new epoch or a node restart does not lift it.
- **Automatic retry:** 30 epochs after the disqualification the node sends the miner one question. A valid answer brings it back from the next epoch, with a fresh count. A failed retry waits another 30 epochs, and **after 2 failed retries the disqualification is permanent**.
- To come back sooner, or after a permanent disqualification, the wallet that owns the registration can lift it in one of the two ways below, at most 3 times per intent per 30 epochs.

The node keeps the disqualification off chain. The on-chain call is how you tell the nodes to lift it. The main node has applied this rule since 27 November 2026. The two ways back work from 29 November 2026, 06:47 UTC.

## Step 1: Check your status

Public, no key needed. Use your miner's `slug` from its YAML:

```bash
curl -s "https://devnode.telegraphprotocol.com/miner-status?miner=your-slug"
```

Add `&status=disqualified` to see only the disqualified intents. The answer has one row per intent:

```json
{
  "statuses": [
    {
      "intent_id": "LIVE_PORT_CONGESTION_GENERAL",
      "miner_slug": "your-slug",
      "status": "disqualified",
      "reason": "unresponsive in 2 consecutive epochs (up to epoch 78); the owner must call requalifyMiner",
      "updated_at": "2026-11-29T06:21:46.9091Z"
    }
  ],
  "total": 1,
  "limit": 100,
  "offset": 0
}
```

The `miner` filter matches the slug exactly. The list returns 100 rows per page. Use `limit` and `offset` for more.

| `status` | What it means | What to do |
|---|---|---|
| `online` | Asked and routed as normal. After a lift, `reason` says `requalified by owner` | Nothing |
| `suspicious` | One spot check got an empty answer. No effect on routing yet | Check your miner |
| `offline` | No response in this epoch (timeout, lost connection, `408` or `5xx`), or 2 failed spot checks in a row. It ends when the next epoch scores the intent again | Fix the miner. It comes back by itself |
| `disqualified` | Not reachable in 2 epochs in a row. The node retries it after 30 epochs (permanent after 2 failed retries), or you lift it | Fix the miner, then use [Option 1](#option-1-requalifyminer-recommended) or [Option 2](#option-2-updateminer) |

To see why each epoch failed, read your scoring rows. A failed call has a `failure_reason`:

```bash
curl -s "https://devnode.telegraphprotocol.com/scores?miner=your-slug&intent=LIVE_PORT_CONGESTION_GENERAL&limit=5" \
  | jq '.scores[] | {epoch_id, score, failure_reason}'
```

## Step 2: Fix the miner

Find the cause in `failure_reason` and fix it before you ask to come back. Common causes:

- **Errors for inputs you do not cover.** Since 30 November 2026 a `404` for an input you have no data for scores 0 for that question and ranks you last for it, but no longer disqualifies you. Before that it did: pairs disqualified that way stay disqualified until you lift them. The node can ask any question that fits the intent. If you declare an intent, be ready to answer any input it allows. If you cannot, remove the intent with [Option 2](#option-2-updateminer).
- **Your upstream is down or too slow.** A timeout counts as no answer, and so does a `502` or `503` your miner returns when its upstream fails.
- **The node cannot build your request.** Check `description`, `intents` and `params` in your YAML (see [YAML Configuration](yaml-config.md#why-description-intents-and-params-decide-whether-you-get-traffic)).

Then call your endpoint yourself with a request like the one in `failure_reason`, and check that you get a 2xx with a real answer.

## Step 3: Find your registration id

You need your miner's registration id. It stays the same through every `updateMiner` (see [Your Miner Id](miner-ids.md)). If you registered the same slug more than once, use the id that **serves your slug now**.

```bash
WALLET=$(echo 0xYourWallet | tr 'A-F' 'a-f')   # send the address in lowercase
curl -s "https://devnode.telegraphprotocol.com/miner-dispatcher/miners/address/$WALLET/yamls" \
  | jq '[.yamls[] | select(.slug=="your-slug") | {registration_id, activation_status}]'
```

Use the row with `"activation_status": "active"`. Then read that registration on chain and check three things: the first line is your wallet, `active` is `true`, and the intent is in the list, spelled exactly the same:

```bash
export DIAMOND=0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b
export RPC=https://ethereum-sepolia-rpc.publicnode.com
export REG_ID=1234   # your active registration id

cast call "$DIAMOND" \
  "getMiner(uint256)(address,string,bytes32,bool,bytes32,address,uint256,string[])" \
  "$REG_ID" \
  --rpc-url "$RPC"
# owner, YAML URL, YAML hash, active, intentId, fee address, min price, intents
```

> [!WARNING]
> **An old id can succeed and still do nothing.** If you registered the same slug twice, the older registration can still be active on chain, so the call does not revert. The node ignores it because that registration no longer holds your slug. Always use the id the node shows as `active`.

## Option 1: `requalifyMiner` (recommended)

This lifts one intent. It is cheap, and it does not change your registration.

```
requalifyMiner(uint256 registrationId, string intent)
```

- Send it from the **wallet that owns the registration**.
- The registration must be **active**.
- `intent` must be the **exact declared string**, for example `LIVE_PORT_CONGESTION_GENERAL`. A prefix (`LIVE_PORT_CONGESTION`) or lower case reverts.
- Send one call per intent.
- **Only for a disqualified intent.** If the intent is not disqualified, the call still succeeds and costs gas, but the node changes nothing. It does not reset a count of failed epochs either. Check [Step 1](#step-1-check-your-status) first.
- Gas depends on where the intent is in your list. It is about 36,000 for the first intent (35,730 in a live test). Each intent before it adds about 3,000: about 66,000 for the 10th, 260,000 for the 68th and 470,000 for the 136th. For your own figure, run the dry run below with `cast estimate` instead of `cast call`.
- It emits `MinerRequalified(uint256 indexed registrationId, address indexed miner, string intent)`. Nodes lift the disqualification when they see it.

> [!WARNING]
> **Send it to the Diamond `0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b`.** The function lives in a facet, but never call a facet itself. It has no miner data and always reverts `not the owner`. An upgrade can move the function to a new facet. To see the current facet, run `cast call 0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b "facetAddress(bytes4)(address)" 0x84175488 --rpc-url https://ethereum-sepolia-rpc.publicnode.com`.

### With Etherscan (no code)

1. Open the Diamond's [Write as Proxy tab on Sepolia Etherscan](https://sepolia.etherscan.io/address/0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b#writeProxyContract).
2. Click **Connect to Web3**. Connect the wallet that owns the registration, on Sepolia.
3. Find `requalifyMiner` in the list.
4. Enter `registrationId` (your active id from [Step 3](#step-3-find-your-registration-id)) and `intent`, the exact declared string, for example `LIVE_PORT_CONGESTION_GENERAL`.
5. Click **Write** and confirm in your wallet. Do this once per intent.

If Etherscan or your wallet says the transaction will fail, do not send it. Look up the reason in [Revert messages](#revert-messages).

> [!WARNING]
> **Always use the Diamond's Write as Proxy tab.** Do not open the page of the facet or of the implementation that Etherscan shows for the proxy. That implementation only lists the functions. A call sent to either address never reaches your registration. Both addresses can change when the Diamond is upgraded. To see the current implementation, run `cast implementation 0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b --rpc-url https://ethereum-sepolia-rpc.publicnode.com`.

### With cast

```bash
export DIAMOND=0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b
export RPC=https://ethereum-sepolia-rpc.publicnode.com
export MINER_PRIVATE_KEY=0x...       # the wallet that owns the registration
export MINER_ADDRESS=0xYourWallet    # the address of that wallet
export REG_ID=1234                   # your active registration id
export INTENT=LIVE_PORT_CONGESTION_GENERAL

# 1. Dry run (free, sends nothing). Prints 0x if it would work, or the revert reason.
cast call "$DIAMOND" "requalifyMiner(uint256,string)" \
  "$REG_ID" \
  "$INTENT" \
  --from "$MINER_ADDRESS" \
  --rpc-url "$RPC"

# 2. Send it.
cast send "$DIAMOND" "requalifyMiner(uint256,string)" \
  "$REG_ID" \
  "$INTENT" \
  --private-key "$MINER_PRIVATE_KEY" \
  --rpc-url "$RPC"
```

More than one intent? Send one call for each:

```bash
for INTENT in LIVE_PORT_CONGESTION_GENERAL FX_NOW_EUR; do
  cast send "$DIAMOND" "requalifyMiner(uint256,string)" \
    "$REG_ID" \
    "$INTENT" \
    --private-key "$MINER_PRIVATE_KEY" \
    --rpc-url "$RPC"
done
```

### With ethers v6

```js
import { ethers } from "ethers";

const DIAMOND = "0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b";
const abi = [
  "function requalifyMiner(uint256 registrationId, string intent)",
  "function getMiner(uint256 registrationId) view returns (address miner, string yamlUrl, bytes32 yamlHash, bool active, bytes32 intentId, address feeAddress, uint256 minPriceUsdc, string[] supportedIntents)",
  "event MinerRequalified(uint256 indexed registrationId, address indexed miner, string intent)",
];

const provider = new ethers.JsonRpcProvider("https://ethereum-sepolia-rpc.publicnode.com");
const wallet = new ethers.Wallet(process.env.MINER_PRIVATE_KEY, provider);
const diamond = new ethers.Contract(DIAMOND, abi, wallet);

const registrationId = 1234n; // your active registration id
const intent = "LIVE_PORT_CONGESTION_GENERAL";

// Check the registration: owner, active, declared intents.
const m = await diamond.getMiner(registrationId);
console.log(m.miner, m.active, m.supportedIntents);

// Dry run: throws with the revert reason (err.reason) and sends nothing.
await diamond.requalifyMiner.staticCall(registrationId, intent);

const tx = await diamond.requalifyMiner(registrationId, intent);
const receipt = await tx.wait();
console.log("requalified in block", receipt.blockNumber, tx.hash);
```

### With viem

```js
import { createPublicClient, createWalletClient, http, parseAbi } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { sepolia } from "viem/chains";

const DIAMOND = "0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b";
const abi = parseAbi([
  "function requalifyMiner(uint256 registrationId, string intent)",
  "event MinerRequalified(uint256 indexed registrationId, address indexed miner, string intent)",
]);

const account = privateKeyToAccount(process.env.MINER_PRIVATE_KEY);
const transport = http("https://ethereum-sepolia-rpc.publicnode.com");
const publicClient = createPublicClient({ chain: sepolia, transport });
const walletClient = createWalletClient({ account, chain: sepolia, transport });

// Dry run: throws with the revert reason and sends nothing.
const { request } = await publicClient.simulateContract({
  account,
  address: DIAMOND,
  abi,
  functionName: "requalifyMiner",
  args: [1234n, "LIVE_PORT_CONGESTION_GENERAL"], // your active registration id, the exact intent
});

const hash = await walletClient.writeContract(request);
const receipt = await publicClient.waitForTransactionReceipt({ hash });
console.log("requalified in block", receipt.blockNumber, hash);
```

## Option 2: `updateMiner`

Use this when you must change your YAML anyway: to fix an endpoint or `params`, or to remove an intent you cannot serve. One update lifts **every intent the updated miner declares**.

```
updateMiner(uint256 oldRegistrationId, string yamlUrl, bytes32 yamlHash,
            address feeAddress, uint256 minPriceUsdc, string[] supportedIntents)
```

- Send it from the **same wallet**.
- **Keep the same `slug`** in the YAML. A new slug keeps your id but starts clean: it has no scores, and nothing is lifted for the old slug.
- The lift happens when the **updated miner goes live**. If the node cannot fetch the new YAML yet, or refuses it, nothing is lifted. Then call [`requalifyMiner`](#option-1-requalifyminer-recommended) once it is `active` again.
- `updateMiner` **keeps your registration id**. The call returns the same id.
- `supportedIntents` **replaces** your list. List every intent you want to keep.
- The bond follows your intents. Only extra intents cost extra bond, in test USDC. For that, approve the Diamond first. See [What the bond costs](miner-registration.md#what-the-bond-costs).
- `yamlHash` is the SHA-256 of the raw YAML bytes, with `0x` in front.
- It costs much more gas than `requalifyMiner`, because it rewrites your record, and more for each intent. Estimate it with `cast estimate`, using the same arguments as the dry run below.

```bash
export DIAMOND=0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b
export RPC=https://ethereum-sepolia-rpc.publicnode.com
export USDC=0xcc194e1a843B658526D0D5C431f670028582Ae17
export MINER_PRIVATE_KEY=0x...
export MINER_ADDRESS=0xYourWallet
export OLD_REG_ID=1234                       # your active registration id
export YAML_URL=ipfs://bafkreig5nxc...       # the fixed YAML, same slug
export YAML_HASH=0x$(sha256sum my-miner.yaml | cut -d' ' -f1)
export FEE_ADDRESS=0xYourFeeAddress
export MIN_PRICE=10000                       # 0.01 USDC, the minimum

# 1. Only if you add intents: let the Diamond take the extra bond (here 1 USDC, 6 decimals).
cast send "$USDC" "approve(address,uint256)" \
  "$DIAMOND" \
  1000000 \
  --private-key "$MINER_PRIVATE_KEY" \
  --rpc-url "$RPC"

# 2. Dry run (free). Prints your registration id (the same one), or the revert reason.
cast call "$DIAMOND" \
  "updateMiner(uint256,string,bytes32,address,uint256,string[])(uint256)" \
  "$OLD_REG_ID" \
  "$YAML_URL" \
  "$YAML_HASH" \
  "$FEE_ADDRESS" \
  "$MIN_PRICE" \
  '["LIVE_PORT_CONGESTION_GENERAL"]' \
  --from "$MINER_ADDRESS" \
  --rpc-url "$RPC"

# 3. Send it.
cast send "$DIAMOND" \
  "updateMiner(uint256,string,bytes32,address,uint256,string[])" \
  "$OLD_REG_ID" \
  "$YAML_URL" \
  "$YAML_HASH" \
  "$FEE_ADDRESS" \
  "$MIN_PRICE" \
  '["LIVE_PORT_CONGESTION_GENERAL"]' \
  --private-key "$MINER_PRIVATE_KEY" \
  --rpc-url "$RPC"
```

The transaction emits `MinerUpdated(oldRegistrationId, newRegistrationId, miner)`, with both ids the same (your id). It also emits `MinerRegistered`, `IntentRegistered` and `MinerBondSet` for that same id. They do not mean a new miner. The full update guide is in [Updating your miner](miner-registration.md#updating-your-miner).

`updateMiner` is also on the Diamond's [Write as Proxy tab](https://sepolia.etherscan.io/address/0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b#writeProxyContract), with the same warning as [above](#with-etherscan-no-code). Enter `supportedIntents` as a list, for example `["LIVE_PORT_CONGESTION_GENERAL"]`.

## Step 4: Check that it worked

The node reads the chain about 10 to 15 minutes behind the newest block. So wait about 15 minutes, then check again:

```bash
curl -s "https://devnode.telegraphprotocol.com/miner-status?miner=your-slug&intent=LIVE_PORT_CONGESTION_GENERAL"
```

You want `"status": "online"` and `"reason": "requalified by owner"`. The node asks and ranks your miner again from the next epoch, with a fresh count.

Still `disqualified` after 30 minutes?

- Did you send it to the Diamond, not the facet or an old address?
- Is the id the one the node shows as `active` for your slug? (See [Step 3](#step-3-find-your-registration-id).)
- For `updateMiner`: is your miner `active` again? If not, call `requalifyMiner` once it is.
- Did you send `requalifyMiner` before 29 November 2026, 06:47 UTC? The node did not act on it then. Send it again.

## Revert messages

`requalifyMiner`:

| Revert | What it means | Fix |
|---|---|---|
| `MinerRegistryFacet: not the owner` | The sending wallet does not own this registration. You also get this if you sent the call to the facet address instead of the Diamond | Send from the wallet that registered the miner, to the Diamond |
| `MinerRegistryFacet: registration not active` | This id is deregistered | Bring it back with [`reregisterMiner`](miner-ids.md#bring-an-ended-id-back), or use your active id ([Step 3](#step-3-find-your-registration-id)) |
| `MinerRegistryFacet: intent not declared` | The intent is not in this registration's list. Matching is exact and case-sensitive, so a prefix or lower case fails | Copy the exact string from `getMiner` |
| `Diamond: Function does not exist` | This address has no `requalifyMiner`. You are calling an old Diamond (such as `0x3624EB012B5E998BB57B6bE6C9Cfc9c4bc5eb99b`), or the signature has a typo. Before 29 November 2026 the current Diamond did not have it either | Use `0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b` and `requalifyMiner(uint256,string)` |

`updateMiner`:

| Revert | What it means | Fix |
|---|---|---|
| `MinerRegistryFacet: not the registrant` | The sending wallet does not own the id | Send from the wallet that owns it |
| `MinerRegistryFacet: already deregistered` | The id is ended (deregistered) | Bring it back with [`reregisterMiner`](miner-ids.md#bring-an-ended-id-back) instead |
| `MinerRegistryFacet: not found` | No registration has that id | Check the id ([Step 3](#step-3-find-your-registration-id)) |
| `ERC20: insufficient allowance` | The new list has more intents, and the Diamond may not take the extra bond | `approve` the Diamond for the extra amount |
| `ERC20: transfer amount exceeds balance` | The wallet holds less test USDC than the extra bond | Get test USDC ([Getting test tokens](../protocol/addresses-and-params.md#getting-test-tokens)) |

`unsupported intent`, `a prefix is not an intent`, `duplicate intent` and `below min floor` mean the same as at registration. See [Pick your intents](miner-registration.md#step-1-pick-your-intents).

## ABI for scripts and AI agents

The same ABI, with the Diamond address and chain id, is in the file [`abi/miner-requalify.json`](https://github.com/telegraphprotocol/telegraph-docs/blob/main/abi/miner-requalify.json) ([raw](https://raw.githubusercontent.com/telegraphprotocol/telegraph-docs/main/abi/miner-requalify.json)).

| Item | Value |
|---|---|
| Chain | Ethereum Sepolia, chain id `11155111` |
| Contract to call | Diamond `0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b` |
| `requalifyMiner(uint256,string)` selector | `0x84175488` |
| `updateMiner(uint256,string,bytes32,address,uint256,string[])` selector | `0xc3e35965` |
| `getMiner(uint256)` selector | `0x3cc8f306` |
| `MinerRequalified` event topic | `0x9821a6a33b2ccca272e47cd6e6b147c7de37bdc287a5012cd52a95d8dcbdf721` |
| Status | `GET https://devnode.telegraphprotocol.com/miner-status?miner=<slug>` |

```json
[
  {
    "type": "function",
    "name": "requalifyMiner",
    "stateMutability": "nonpayable",
    "inputs": [
      { "name": "registrationId", "type": "uint256" },
      { "name": "intent", "type": "string" }
    ],
    "outputs": []
  },
  {
    "type": "function",
    "name": "updateMiner",
    "stateMutability": "nonpayable",
    "inputs": [
      { "name": "oldRegistrationId", "type": "uint256" },
      { "name": "yamlUrl", "type": "string" },
      { "name": "yamlHash", "type": "bytes32" },
      { "name": "feeAddress", "type": "address" },
      { "name": "minPriceUsdc", "type": "uint256" },
      { "name": "supportedIntents", "type": "string[]" }
    ],
    "outputs": [{ "name": "newRegistrationId", "type": "uint256" }]
  },
  {
    "type": "function",
    "name": "getMiner",
    "stateMutability": "view",
    "inputs": [{ "name": "registrationId", "type": "uint256" }],
    "outputs": [
      { "name": "miner", "type": "address" },
      { "name": "yamlUrl", "type": "string" },
      { "name": "yamlHash", "type": "bytes32" },
      { "name": "active", "type": "bool" },
      { "name": "intentId", "type": "bytes32" },
      { "name": "feeAddress", "type": "address" },
      { "name": "minPriceUsdc", "type": "uint256" },
      { "name": "supportedIntents", "type": "string[]" }
    ]
  },
  {
    "type": "event",
    "name": "MinerRequalified",
    "anonymous": false,
    "inputs": [
      { "name": "registrationId", "type": "uint256", "indexed": true },
      { "name": "miner", "type": "address", "indexed": true },
      { "name": "intent", "type": "string", "indexed": false }
    ]
  }
]
```

For an AI agent, the steps are:

1. `GET /miner-status?miner=<slug>&status=disqualified` and list the disqualified intents.
2. Read `failure_reason` from `GET /scores?miner=<slug>&intent=<intent>`. Stop and report it if the miner is still broken.
3. Find the active registration id for the slug ([Step 3](#step-3-find-your-registration-id)). Check with `getMiner` that the owner is the signing wallet, `active` is true, and each intent is in `supportedIntents`.
4. For each disqualified intent, dry-run `requalifyMiner(registrationId, intent)` with `eth_call`, then send it to the Diamond on chain id `11155111`. Do not send it for an intent that is not disqualified: it succeeds and does nothing.
5. After about 15 minutes, check `/miner-status` again for `online` and `requalified by owner`.
