---
description: Request schema-shaped intelligence from a smart contract and receive it in an authenticated callback.
---

# On-Chain Jobs

ERC-8183 is an on-chain standard for agentic commerce. A smart contract creates a **job**: it pays for it, names an [intent](intents.md) and its parameters, and receives the result in a callback once the protocol resolves it. The whole lifecycle is on-chain.

Jobs are the **only** on-chain request rail. The older "on-chain miner request" (`outboundSubnetMessage`) was removed together with `SubnetFacet`. See [On-Chain Miner Requests](onchain-miner-requests.md) for how to move over.

Use jobs when:
- A smart contract needs intelligence as part of its logic (a prediction market settling on verified data, a DeFi protocol adjusting a parameter).
- You want an auditable on-chain record of the request, the miner that answered, and a hash committing to the answer.
- You want your callback to take any action on receipt of the result.

> **Two things changed in V2 that affect every integration.** First, the request and the answer are now **fixed per intent**. You no longer read a miner's YAML to learn where things go; you read the intent's layout from the node. Second, a job can **fail**. If no miner can answer, the validator quorum fails the job and your agent is refunded at once, and your callback is told.

## The job lifecycle

```
Your contract → createJob*() → [JobCreated event, carries the request]
                                          ↓
                      Node routes to the intent's ranked miners
                      builds the miner request from the intent's inputs
                                          ↓
                                  Miner responds
                                          ↓
              Node reads the answer into the intent's processed answer
                                          ↓
         Validator quorum signs the resolution (or a failure)
                                          ↓
       transitionToTerminal()  or  failJob()   called on-chain
                                          ↓
   resolved: the price joins the epoch's USDC split (40% miners), callback gets the answer
   failed:   agent refunded at once into its escrow, callback gets ok = false
```

States: `Funded (0)`, then `Terminal (1)` when resolved, or `Cancelled (2)` when cancelled or failed.

## Step 1: Approve the Diamond for the job's USDC

Every `createJob*` takes its budget from your wallet in the same call, with `transferFrom`, so approve the Diamond first. What it takes depends on the function (see [Step 3](#step-3-create-the-job)): the price for `createJob` and `createJobAndPay`, all of `maxBudget` for `createJobCapped` (and `createJobForMiner` without `payNow`). Whatever the job does not use, and every refund, goes into your Telegraph [escrow](escrow-inference.md) on the Diamond, not back to your wallet. The commands on this page use the variables set in step 0 of [A complete run](#a-complete-run).

```bash
# let the Diamond take up to 2 USDC for jobs
cast send $USDC "approve(address,uint256)" $DIAMOND 2000000 --rpc-url $RPC --private-key $KEY
```

> To take refunds or a job's unused budget out of escrow, see [Withdrawing](escrow-inference.md#withdrawing).

## Step 2: Find the intent id and its layout

`createJob*` takes a `bytes32 intentId`. It is the `keccak256` of the **canonical intent name**:

```bash
cast keccak "YOUR_INTENT"
```

It must be a canonical **intent**, not a prefix and not a miner registration id. Anything else reverts with `not a canonical intent`. A prefix such as `FX_NOW` is not an intent. See [Intents](intents.md).

Then read the intent's layout. This is the contract between you and the node:

```bash
curl https://devnode.telegraphprotocol.com/engine/v1/intents/YOUR_INTENT
```

Look at three things in the reply.

- `onchain.ready` must be `true`. If it is `false`, a job for that intent fails at once with reason 3 (see [When a job fails](#when-a-job-fails)). `onchain.reason` says why.
- `onchain.request` is where each input goes in your `params`.
- `onchain.response` is where each field of the answer arrives in your callback.

Each entry has a `slot` (`strings`, `integers` or `bools`) and an `index` within it. This is the live layout of `WEATHER_CHECK_TEMPERATURE`:

```bash
curl -s https://devnode.telegraphprotocol.com/engine/v1/intents/WEATHER_CHECK_TEMPERATURE | jq .onchain
```

```json
{
  "format_version": 3,
  "ready": true,
  "request":  [ { "name": "location", "type": "string", "slot": "strings", "index": 0, "max_bytes": 256 } ],
  "response": [ { "name": "temp_c", "type": "number", "slot": "integers", "index": 0, "decimals": 6,
                  "unit": "degrees Celsius", "range": [-90, 60] } ],
  "served_by": "WEATHER_CHECK"
}
```

Other intents have other fields, and some list `off_chain` fields. Read the layout of the intent you use.

Take the on-chain names and positions from `onchain`, not from `response.fields`.
The two can differ: for `WEATHER_CHECK_TEMPERATURE` the HTTP answer calls the
field `temperature_c`, while `onchain.response` calls it `temp_c`.

### How values are laid out

| Type | Slot | As |
|---|---|---|
| `number` | `integers` | `round(value x 10^decimals)`, half away from zero, as an int256. A negative value arrives in two's complement. The `decimals` come from the layout. |
| `integer` | `integers` | the value |
| `bool` | `bools` | the value |
| `string`, `enum`, `date`, `datetime` | `strings` | the value as text, at most 256 bytes |

So a temperature of `-3.5` degrees with `decimals: 6` is `-3500000` in `integers[0]`, and the callback must cast it with `int256(response.integers[0])`.

Fields marked `off_chain` (lists, objects, long free text, values only given "when stated", values that just echo your request) stay in the API answer and are **left out** of the callback. The callback gets the other fields in order.

> **A job's params are public and permanent.** They are in the `JobCreated` event, on chain, for good. Send no personal data the intent does not need. For example, `PAYMENT_METHOD_VERIFY` takes only a card's BIN, and names sent to `SANCTIONS_SCREENING_MATCH`, addresses and IPs are visible to anyone.

### The layout only grows

An intent's on-chain request and answer slots are only ever **appended**. They are never reordered, retyped or rescaled. A breaking change is published as a new intent. So a contract that reads `integers[0]` today will read the same thing later.

## Step 3: Create the job

Pick the function that fits.

| Function | Pays from | Use it when |
|---|---|---|
| `createJob(intentId, params, callback)` | your USDC: the price | You do not need a price limit. |
| `createJobCapped(intentId, params, callback, maxBudget)` | your USDC: all of `maxBudget` | You want protection from a price that rose between your quote and inclusion (reverts `job price above maxBudget`), and want the job able to pay more than one miner. The unused part goes into your escrow when the job ends. |
| `createJobAndPay(intentId, params, callback, maxBudget)` | your USDC: the price | A dapp pays for its user. `maxBudget` is only a price cap. |
| `createJobForMiner(intentId, miner, params, callback, maxBudget, payNow)` | your USDC: `maxBudget`, or the price with `payNow` | You want one registered miner tried first (`miner` is its registration id, which stays the same for its life). It is never refused or failed over that choice: a miner that does not serve the intent, or does not answer, gives way to the intent's ranked miners. |

`params` is an `OnChainData`:

```solidity
struct OnChainData {
    address[] addresses;  // up to 5
    uint256[] integers;
    string[]  strings;
    bool[]    bools;
}
```

Example, with the `WEATHER_CHECK_TEMPERATURE` layout from step 2 (`strings[0]` = location). For another intent, build `params` from that intent's `onchain.request`. A name that is not a canonical intent reverts `not a canonical intent`:

```bash
cast send $DIAMOND \
  "createJobCapped(bytes32,(address[],uint256[],string[],bool[]),address,uint256)(uint256)" \
  "$(cast keccak 'WEATHER_CHECK_TEMPERATURE')" \
  '([],[],["Lahore"],[])' \
  "$CALLBACK" 1500000 \
  --rpc-url $RPC --private-key $KEY
```

Pass `0x0000000000000000000000000000000000000000` as `$CALLBACK` if you have no callback contract. To check the call before you send it, run the same arguments with `cast call ... --from $YOUR_ADDRESS`: it returns the job id the transaction would get, or the revert reason.

The job is created and `JobCreated` is emitted:

```solidity
event JobCreated(
    uint256 indexed jobId,
    address indexed agent,
    bytes32 intentId,
    address callback,
    uint256 miner,        // 0, or the registration id you asked for
    OnChainData params,   // your request
    uint256 budget,       // USDC taken from your wallet: maxBudget (createJobCapped, or createJobForMiner without payNow), else the price
    uint256 fee           // always 0, kept so the signature does not change
);
```

The node reads your request from this event. It does not re-read the transaction.

### Price

**You do not choose the budget.** The job is priced by the protocol, scaled by the [demand multiplier](../protocol/addresses-and-params.md#demand-multiplier-tiers) for the target Intent's 24-hour volume, and debited when the transaction runs. Read the base price with `cast call $DIAMOND "getJobBasePrice()(uint256)"`. A miner's `min_price_usdc` is not used for job pricing. The event carries only `budget`, the USDC the job took. Read the other amounts with `getJob`:

```bash
cast call $DIAMOND \
  "getJob(uint256)((address,bytes32,address,uint256,uint256,uint256,uint8,uint256))" \
  $JOB_ID --rpc-url $RPC
# (agent, intentId, callback, budget, minerPayment, protocolFee, state, createdAt)
```

## Step 4: Implement the callback

A callback is optional. Pass the zero address if you do not want one, and read the outcome yourself with `getJob` (the state) and `getJobOutput`. If you pass an address it must be a contract with code, or `createJob` reverts with `callback has no code`.

> [!NOTE]
> Without a callback, the processed values do not reach any contract.
> `getJobOutput` returns only a `bytes32` hash, not the answer. To read the
> values on-chain, use a callback. Off-chain, `GET /engine/v1/job/{id}/result`
> shows the miner's raw answer (`raw_response`) and its `signal_hash`.

The callback keeps the same function name it always had:

```solidity
function subnetMessage(
    uint256 jobId,
    bool    success,
    OnChainData memory response,
    string  memory errorMessage
) external;
```

(The name is legacy. It delivers a job's result.) What changed is what the arguments mean.

| | Resolved | Failed |
|---|---|---|
| `success` | `true` | **`false`** |
| `response` | the intent's processed answer, laid out as in step 2 | empty |
| `errorMessage` | `""` | the reason in words |

The failure messages are exactly:

| Reason | `errorMessage` |
|---|---|
| 1 | `no miner answered` |
| 2 | `the request does not fit the intent's inputs` |
| 3 | `the node could not process the answer` |

Write a real error branch:

```solidity
function subnetMessage(uint256 jobId, bool success, OnChainData calldata response, string calldata errorMessage) external {
    require(msg.sender == DIAMOND, "only protocol");
    if (!success) {
        failed[jobId] = errorMessage;      // you are already refunded; decide what to do next
        return;
    }
    // Read by the layout from step 2. A number is value x 10^decimals as an int256.
    int256 tempE6 = int256(response.integers[0]);   // temp_c x 10^6
    results[jobId] = tempE6;
}
```

A complete contract around it, which compiles with Foundry as is:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

struct OnChainData {
    address[] addresses;
    uint256[] integers;
    string[] strings;
    bool[] bools;
}

contract JobConsumer {
    address public constant DIAMOND = 0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b;

    mapping(uint256 => int256) public tempE6;    // WEATHER_CHECK_TEMPERATURE: temp_c x 10^6
    mapping(uint256 => string) public failed;    // the reason, when a job failed

    function subnetMessage(uint256 jobId, bool success, OnChainData calldata response, string calldata errorMessage) external {
        require(msg.sender == DIAMOND, "only protocol");
        if (!success) {
            failed[jobId] = errorMessage;
            return;
        }
        tempE6[jobId] = int256(response.integers[0]);
    }
}
```

Save it as `src/JobConsumer.sol` in a Foundry project (`forge init`), deploy it
with `forge create src/JobConsumer.sol:JobConsumer --rpc-url $RPC --private-key $KEY --broadcast`,
and pass the `Deployed to:` address as `$CALLBACK`. After the job resolves, read
the value with `cast call $CALLBACK "tempE6(uint256)(int256)" $JOB_ID --rpc-url $RPC`.

Things that are true of how you are called:

- **Your revert is swallowed.** The protocol calls you inside `try ... catch`. If your callback reverts or runs out of gas, the job **still** settles (resolved or failed) and there is no retry.
- **You get a gas stipend.** The Diamond forwards `protocolParams().jobCallbackGas` (300,000 on the testnet). It is an owner-set protocol parameter (at most 2,000,000): read it as the 4th value of `protocolParams()`. The node sizes the resolving transaction from its gas estimate so the stipend is never starved. A callback that copies large arrays into storage can still exceed it, in which case your contract is simply not told. **Keep the callback to a few cheap writes** and do anything expensive in a transaction you send yourself.
- **A callback with no code is skipped**, not reverted.

A dapp that pays for its user: because the **dapp** is the agent, a refund lands in the **dapp's** escrow, not the user's. The dapp must send it on to its user.

## Step 5: Wait for the outcome

Each job is resolved on its own as soon as a miner has answered. It is **not** batched into the epoch. The node reads the chain at Sepolia's `safe` block, so it first sees your `JobCreated` about 10 to 15 minutes after the transaction. After that, expect seconds to a few minutes, not an epoch boundary. Until the node has seen the job, `GET /engine/v1/job/{id}` shows `"state_name": "Funded"` and `/result` answers `404 {"error":"job result not found"}`; that is normal.

What the node does after `JobCreated`:

1. Sends the job to the intent's **ranked miners**. It is never failed over a miner that is simply down: it tries the next one.
2. Builds the miner's API request from the intent's inputs (the same request builder an `ask` uses).
3. Reads the miner's answer into the intent's processed answer with the response parser.
4. Has the **validator quorum** sign the resolution. The signature binds the chain, the validator set, the job, the miner and the exact response, so nobody can change the answer on the way to the chain. The node builds the message itself and signs only if the chain's own view agrees.
5. Calls `transitionToTerminal`.

After `transitionToTerminal`:
- The price is held for the next ledger root's split: 40% miners, 40% evaluators, 20% validator. No fee is taken (`fee` is 0).
- The miner claims its share in USDC with `claimMinerEntitlement`.
- `JobTerminal(jobId, fee, minerPaid)` is emitted and your callback runs.

Read the node's record of the job (the raw miner answer, and which format the answer reached the chain in):

```bash
curl https://devnode.telegraphprotocol.com/engine/v1/job/42
curl https://devnode.telegraphprotocol.com/engine/v1/job/42/result
```

## When a job fails

If no miner can answer, the job is **failed, never resolved with a made-up answer**. The validator quorum signs `failJob(jobId, reason, ...)`. Your agent is refunded **at once** (not after the cancel delay), into its escrow on the Diamond: everything the job took, less 2% of one call for an invalid request (reason 2), which goes to the Treasury. No miner is paid. `JobFailed(jobId, reason)` is emitted and your callback is called with `success = false`.

| Reason | When it happens |
|---|---|
| 1 | No miner answered. Every candidate was tried, or no live miner serves the intent. |
| 2 | The request does not fit the intent's inputs: a value missing, out of range, not allowed. It was not dispatched. |
| 3 | The node could not process the answer. Its request builder or parser stayed unavailable through every retry (the node retries for 37 minutes), **or at once** because the intent has no on-chain answer format (`onchain.ready` is false) or the node has no request builder. A miner's raw answer never goes on-chain. |

Other rules worth knowing:
- An answer with a field the parser could not read is never sent with an invented `0` or `""`. The job tries its next miner instead.
- An empty answer pays no miner.
- A failure never replaces an answer already held for the same job.

You no longer need to guess whether a job "is still in progress". A job that has not resolved or failed after a few minutes can still be cancelled, see below. The state of a job in `Funded` for a long time means the quorum could not finish it; check `GET /engine/v1/job/{id}/result` for an `error_msg`.

## Cancelling a job

```
JobFacet.cancelJob(jobId)
```

Only the original `agent` can cancel, and only after `protocolParams().jobCancelDelay` (genesis 1 hour) has passed since funding. Before that it reverts `job cancel lock`; after the job resolved or failed it reverts `not fundable`. A cancelled job returns everything it took to the agent's escrow on the Diamond.

## A complete run

This uses `WEATHER_CHECK_TEMPERATURE`, as in step 3. The capped job takes
2 USDC from your wallet and spends 1 USDC; the other 1 USDC goes into your escrow.

```bash
# 0. set up (KEY is your testnet private key)
export DIAMOND=0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b
export USDC=0xcc194e1a843B658526D0D5C431f670028582Ae17   # test USDC: the Anjoman faucet, or mint(address,uint256)
export RPC=https://ethereum-sepolia-rpc.publicnode.com
export YOUR_ADDRESS=$(cast wallet address --private-key $KEY)
export CALLBACK=0x0000000000000000000000000000000000000000   # or your consumer contract

# 1. let the Diamond take the job's 2 USDC budget from your wallet
cast send $USDC "approve(address,uint256)" $DIAMOND 2000000 --rpc-url $RPC --private-key $KEY

# 2. read the layout and the price
curl -s https://devnode.telegraphprotocol.com/engine/v1/intents/WEATHER_CHECK_TEMPERATURE | jq .onchain
cast call $DIAMOND "getJobBasePrice()(uint256)" --rpc-url $RPC

# 3. create the job, capped
TX=$(cast send $DIAMOND \
  "createJobCapped(bytes32,(address[],uint256[],string[],bool[]),address,uint256)(uint256)" \
  "$(cast keccak 'WEATHER_CHECK_TEMPERATURE')" '([],[],["Lahore"],[])' "$CALLBACK" 2000000 \
  --rpc-url $RPC --private-key $KEY --json | jq -r .transactionHash)

# the job id is the first indexed topic of JobCreated
JOB_ID=$(cast receipt $TX --json --rpc-url $RPC | jq -r '.logs[] | select(.topics[0]=="'$(cast sig-event "JobCreated(uint256,address,bytes32,address,uint256,(address[],uint256[],string[],bool[]),uint256,uint256)")'") | .topics[1]' | xargs cast to-dec)
echo $JOB_ID

# 4. watch it: state 1 = resolved, 2 = cancelled or failed
cast call $DIAMOND \
  "getJob(uint256)((address,bytes32,address,uint256,uint256,uint256,uint8,uint256))" \
  $JOB_ID --rpc-url $RPC
cast call $DIAMOND "getJobOutput(uint256)(bytes32)" $JOB_ID --rpc-url $RPC
curl -s https://devnode.telegraphprotocol.com/engine/v1/job/$JOB_ID/result | jq '{miner_slug, raw_response, tx_hash}'
```

At first `getJob` shows state `0` (Funded). About 10 to 15 minutes later it
shows `1`, `getJobOutput` returns a non-zero hash, and the node's record shows
which miner answered and what it said. With a callback contract, read the value
from your contract instead.

For a contract that receives the answer, use the `JobConsumer` in
[Step 4](#step-4-implement-the-callback).

## Reverts you may hit

| Revert | Cause |
|---|---|
| `not a canonical intent` | `intentId` is not the hash of a canonical intent name (a prefix, a registration id, a removed or misspelled name) |
| `job price above maxBudget` | The price rose above your limit |
| A token error (insufficient balance or allowance) | Your wallet holds, or approved, less than the job takes: the price, or all of `maxBudget` for `createJobCapped` |
| `USDC payment failed` | `createJobAndPay` without enough balance or allowance |
| `callback has no code` | The callback address is not a contract |
| `job cancel lock` | `cancelJob` before the cancel delay |
| `not fundable` | `cancelJob` on a job that is already resolved, failed or cancelled |
| `job not fundable` | `failJob` on a job that is already resolved, failed or cancelled |
| `not enough gas for the callback` | A resolution sent by hand with too little gas. The node sizes this itself. |
