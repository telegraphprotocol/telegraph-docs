---
description: Step-by-step guide to registering your miner on-chain and going live on the Telegraph network.
---

# Registering as a Miner

Registration is permissionless: anyone can register a miner. Once registered, Telegraph nodes automatically detect your YAML, validate it, and add you to the routing pool. No approval needed, no contact with the team required.

## The easy way: the registration interface

**[anjoman.ai/dashboard/earn](https://anjoman.ai/dashboard/earn)** does the whole flow for you. Connect your wallet, paste your YAML, and it will:

- validate the YAML and sandbox-test your endpoints against your real API,
- pin the YAML to IPFS,
- send the `registerMiner` transaction from your wallet,
- store your **API key** against your slug, so an authenticated miner works without you sending the key to anyone.

Note the order: the key is stored **after** registration, because it is bound to the wallet that holds the slug. Sandbox-testing a key before you are registered still works and still reports pass or fail per endpoint. It just reports `api_key_stored: false`, and you install the key once you are live.

This is the recommended path, and the only one that lets you supply an API key yourself.

**Scripting it, or driving it from an agent?** The [Validation API](validation-api.md) page describes the HTTP form of the same checks. Its public endpoint, `https://anjoman.ai/dashboard/validate`, answers `404` (see the note on that page), so check your YAML against [YAML Configuration](yaml-config.md), send the registration transaction below yourself, and read the node's verdict with `GET /api/miners/{registrationId}` ([Step 6](#step-6-wait-for-nodes-to-activate-you)).

The rest of this page covers doing the same thing by hand with `cast`.

## Prerequisites

1. **A completed YAML file.** See [YAML Configuration](yaml-config.md), or copy [`example-miner.yaml`](https://github.com/telegraphprotocol/telegraph-examples/blob/master/frontend/yaml/example-miner.yaml) and edit it.
2. **The intents you will serve.** These must be canonical **intents** such as `FX_NOW_EUR`, never prefixes such as `FX_NOW`. See [Pick your intents](#step-1-pick-your-intents).
3. **A hosted YAML.** Publicly reachable at a stable URL. IPFS is strongly recommended; HTTPS is also acceptable.
4. **A small amount of Sepolia ETH**, for gas on the registration transaction.
5. **A little test USDC for the bond.** $1 for the first intent, $0.10 for each further intent up to 9, then $0.07 each, paid in test USDC at face value (1 USDC per $1). A miner has one bond for all its registrations, priced on their intents together, so each registration or update pays only what that bond is short of (see [What the bond costs](#what-the-bond-costs)). It is returned when you deregister. To get test USDC, see [Getting test tokens](../protocol/addresses-and-params.md#getting-test-tokens).
6. **A fee address.** The EVM wallet where your USDC payouts go. It can be the registering wallet or a separate cold address.
7. **`cast` (Foundry).** Install at [getfoundry.sh](https://getfoundry.sh).

## Step 1: Pick your intents

Your `supportedIntents` must each be a **canonical intent**. Two mistakes revert the whole registration:

| Revert | Cause |
|---|---|
| `MinerRegistryFacet: unsupported intent` | The name is not a canonical intent (a typo, wrong case, or one that was never approved) |
| `MinerRegistryFacet: a prefix is not an intent` | You listed a family name such as `FX_NOW`. List the intent, for example `FX_NOW_EUR` |
| `MinerRegistryFacet: duplicate intent` | You listed the same intent twice |
| `MinerRegistryFacet: no intents` | `supportedIntents` is empty. Declare at least one |

A `minPriceUsdc` below `10000` reverts `MinerRegistryFacet: below min floor`.

Matching is exact and case-sensitive. Check before you send:

```bash
cast call "$DIAMOND" "isCanonicalIntent(string)(bool)" "FX_NOW_EUR" --rpc-url "$RPC"
cast call "$DIAMOND" "getCanonicalIntents()(string[])" --rpc-url "$RPC"   # the live set
cast call "$DIAMOND" "getPrefixes()(string[],uint8[])" --rpc-url "$RPC"   # families and their kinds
```

If your service does not fit any listed intent, you have two options:
- **Serve a `_GENERAL` intent.** Judgment families ship with one, for example `CONTENT_EXTRACTION_GENERAL` for OCR and speech-to-text miners, or `FRAUD_DETECTION_GENERAL` for breach checks. The list is in [Intents](../using/intents.md#_general-intents).
- **Propose a new intent** under the right prefix. See [Proposing a new intent](../using/intents.md#proposing-a-new-intent). This is never part of a bounty: bounties use only [Intents that already exist](../bounties/rules-and-rewards.md#only-intents-that-already-exist).

Every intent you list also needs to appear in your YAML. See [YAML Configuration](yaml-config.md#intents-must-be-intents-not-prefixes).

## Step 2: Compute the YAML hash

The registry requires a SHA-256 hash of your raw YAML bytes. Nodes use it to verify that the YAML you host is the YAML you committed to on-chain.

```bash
sha256sum my-miner.yaml | awk '{print "0x"$1}'
```

If you change the YAML after computing the hash, recompute it.

> **Use SHA-256, not keccak256.** The node verifies with SHA-256.

## Step 3: Upload your YAML

Upload to IPFS or a stable HTTPS URL. It must stay reachable as long as you are registered, because nodes fetch it at registration time and again whenever they rebuild from on-chain state.

IPFS: `ipfs://bafkreig5nxc...`  HTTPS: `https://your-host.com/miner.yaml`

## Step 4: Register on-chain

```bash
export DIAMOND="0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b"
export RPC="https://ethereum-sepolia-rpc.publicnode.com"
export USDC="0xcc194e1a843B658526D0D5C431f670028582Ae17"
export YAML_URL="ipfs://bafkreig5nxc..."
export YAML_HASH="0x$(sha256sum my-miner.yaml | awk '{print $1}')"
export FEE_ADDRESS="0xYourFeeAddress"
export MIN_PRICE=10000          # 0.01 USDC in 6-decimal units (minimum allowed)
export MINER_PRIVATE_KEY="0x..."

# 1. Let the Diamond take the bond in test USDC (6 decimals). 5 USDC covers a first
#    registration of up to 54 intents; only what your bond is short of is taken.
#    To approve the exact amount, work it out first (see "What the bond costs").
cast send "$USDC" "approve(address,uint256)" "$DIAMOND" 5000000 \
  --rpc-url "$RPC" --private-key "$MINER_PRIVATE_KEY"

# 2. Dry run (free): the same call with `cast call` returns the registrationId
#    you would get (your miner id), or the exact revert reason. Nothing is sent.
cast call "$DIAMOND" \
  "registerMiner(string,bytes32,address,uint256,string[])(uint256)" \
  "$YAML_URL" "$YAML_HASH" "$FEE_ADDRESS" "$MIN_PRICE" \
  '["FX_NOW_EUR","FX_NOW_CAD"]' \
  --from "$(cast wallet address --private-key "$MINER_PRIVATE_KEY")" --rpc-url "$RPC"

# 3. Register.
cast send "$DIAMOND" \
  "registerMiner(string,bytes32,address,uint256,string[])" \
  "$YAML_URL" "$YAML_HASH" "$FEE_ADDRESS" "$MIN_PRICE" \
  '["FX_NOW_EUR","FX_NOW_CAD"]' \
  --rpc-url "$RPC" --private-key "$MINER_PRIVATE_KEY"
```

> **Dry run says `ERC20: insufficient allowance` right after you approved?** A public RPC can answer from a server that has not seen your approve yet. Wait a minute and run the dry run again.

The addresses above are the Ethereum Sepolia testnet deployment. The current addresses are always in [Addresses & Parameters](../protocol/addresses-and-params.md).

| Parameter | Description |
|---|---|
| `yamlUrl` | IPFS or HTTPS URL where your YAML is hosted |
| `yamlHash` | SHA-256 of the raw YAML bytes, prefixed with `0x` |
| `feeAddress` | EVM address for USDC payouts (must be non-zero) |
| `minPriceUsdc` | Floor price in 6-decimal USDC (minimum: `10000` = $0.01). Changeable later via `updateMiner`. |
| `supportedIntents` | JSON array of at least one canonical **intent** |

### What the bond costs

A miner has **one bond for all its registrations**, priced on the intents they declare together: $1 for the first, $0.10 each up to 9, then $0.07 each. A registration or an update takes only what that bond is short of, in test USDC from the sending wallet. A change that needs less releases the extra.

- **A new registration** of `n` intents takes `quoteMinerBond(intents + n)` minus the USD your bond already covers.
- **An update** first takes the id's old intents out, then adds the new list. Keeping the same intents costs nothing if your bond already covers them.
- **A re-registration** of an ended id (`reregisterMiner`) costs the same as a new registration.

Read both numbers from the Diamond (USD in 6 decimals; the USDC taken is the same number):

```bash
export ME=$(cast wallet address --private-key "$MINER_PRIVATE_KEY")
# Intents your bond covers, the USD it covers, and the USDC it holds.
cast call "$DIAMOND" "minerBondOf(address)(uint256,uint256,uint256)" "$ME" --rpc-url "$RPC"
# The bond for a number of intents (here 37 = the 35 you have + 2 new): USD, USDC.
cast call "$DIAMOND" "quoteMinerBond(uint256)(uint256,uint256)" 37 --rpc-url "$RPC"
```

The second number minus the USD your bond covers is what the transaction takes. Your wallet must hold that much test USDC, and have approved the Diamond for it.

> **Registered before 17 November 2026?** The bond was $0 until then, so your bond may cover your intents but hold nothing. Your **first update** after that date pays the bond for all your intents, even if the list is unchanged. For example, 35 intents cost 3.62 USDC. If the wallet holds less, the update reverts with `ERC20: transfer amount exceeds balance`.

### When registration opens

On a network that was just moved to a new chain, the admin first **imports** the existing miners, and registration opens when that import is closed (`registration opens when the migration closes`). If you see that revert, the network is not open for new registrations yet. Existing miners were copied for you, with the same id and owner. You do not have to register again.

### Registering from a wallet that holds no gas

`registerMiner` binds the registration to the wallet that sends it. To keep your identity on a cold wallet, sign offline and have anyone relay it:

```
registerMinerFor(
  address miner,              // you: ends up owning the registration
  string  yamlUrl,
  bytes32 yamlHash,
  address feeAddress,
  uint256 minPriceUsdc,
  string[] supportedIntents,
  uint256 maxBond,            // the most test USDC the bond can take from `miner` (6 decimals)
  uint256 deadline,           // unix seconds; the signature dies after this
  bytes   signature           // EIP-712, signed by `miner`
)
```

The signature covers every field, so the relayer cannot change your YAML, payout address, price floor, intent list or bond limit. It can only choose whether to submit. The relayer pays only gas. Your wallet (`miner`) pays the bond. If the bond is more than `maxBond`, the call reverts with `bond above maxBond`.

Read the nonce you must sign over with `metaTxNonce(yourAddress)`. The EIP-712 domain is `name: "Telegraph"`, `version: "1"`, your chain id, and `verifyingContract:` the **Diamond address**, not a facet. The signed type is `RegisterMiner(address miner,string yamlUrl,bytes32 yamlHash,address feeAddress,uint256 minPriceUsdc,string[] supportedIntents,uint256 maxBond,uint256 nonce,uint256 deadline)`. `deregisterMinerFor`, `updateMinerFor` and `reregisterMinerFor` are the relayed versions of those calls.

## Step 5: Confirm the registration

The transaction emits `MinerRegistered`:

| Field | Description |
|---|---|
| `registrationId` | Your miner id (indexed). It is never given to another miner and stays yours for life: see [Your Miner Id](miner-ids.md) |
| `miner` | Your registering address (indexed) |
| `yamlUrl` | The URL you provided |
| `yamlHash` | The hash you committed |
| `feeAddress` | Your payout address |
| `minPriceUsdc` | Your declared floor price |
| `supportedIntents` | The intents you declared |

Read the record back with `getMiner(registrationId)`. Keep the id: every API names your miner by it, and the `id:` line in your YAML is ignored.

> **Jobs no longer target your registration id.** An on-chain job names an *intent*, and the protocol picks the best ranked miner for it. A contract can ask for you first with `createJobForMiner(intentId, yourRegistrationId, ...)`, which falls back to the ranked miners if you are down. See [On-Chain Jobs](../using/erc8183-jobs.md).

## Step 6: Wait for nodes to activate you

Activation follows your registration event, not any schedule. A node reads the chain at Sepolia's `safe` block, which trails the newest block by about 10 to 15 minutes, so expect your miner to appear **about 10 to 15 minutes after the transaction**. Each node will:
1. Fetch your YAML from the declared URL.
2. Verify the SHA-256 hash matches the on-chain commitment.
3. Validate the YAML against the schema, including your `intent_mapping` if you declared one.
4. Ask your miner up to 5 questions for each intent and grade the answers. An intent with one fixed scoring question, such as `FX_NOW_EUR`, gets 1. This is [miner validation](miner-validation.md). The main node enforces it: you go live only once every intent passes.
5. Activate you in its routing engine.

Verify you are live:

```bash
curl https://devnode.telegraphprotocol.com/api/miners
```

Your slug should appear. If your API needs a key, install it now, because the key is bound to the wallet holding the slug. See [API keys](#installing-or-rotating-your-api-key).

### If it isn't there

`/api/miners` lists miners a node has successfully **loaded**, so a rejected registration is absent by design. Absence is not evidence the node missed your event. Look up the registration itself, by the `registrationId` from your receipt:

```bash
curl -s https://devnode.telegraphprotocol.com/api/miners/$REGISTRATION_ID | jq '.miner | {activation_status, rejection_reason, retrying}'
```

To see everything one wallet has ever registered:

```bash
WALLET=$(echo 0xYourWallet | tr 'A-F' 'a-f')   # send the address in lowercase
curl -s "https://devnode.telegraphprotocol.com/miner-dispatcher/miners/address/$WALLET/yamls" \
  | jq '{count, yamls: [.yamls[] | {registration_id, slug, activation_status}]}'
```

This lists every id the wallet registered, including deregistered and superseded ones. `updateMiner` keeps the same entry, but updates sent before ids were kept for life each left a new id behind, so filter on `activation_status` to find the live one.

```json
{
  "activation_status": "rejected",
  "rejection_reason": "YAML schema validation failed: [endpoints.0: Additional property input_schema is not allowed]. This will NOT be retried: fix the YAML and re-submit the registration with updateMiner().",
  "retrying": false
}
```

| Status | What it means | What to do |
|---|---|---|
| `active` | Live and routable | Nothing |
| `pending` | YAML validated, activating shortly. When [miner validation](miner-validation.md) is enforced, a new miner stays `pending` until every intent passes | Wait. Check progress with `GET /api/miners/{registrationId}/validation` |
| `unreachable` | The YAML URL didn't answer. `retrying: true` means the node is still trying, every ~5 min up to 5 attempts | Nothing, unless it later becomes `rejected` |
| `rejected` | Terminal. `rejection_reason` says exactly why. `failed validation for <INTENT>` means an intent failed [miner validation](miner-validation.md#if-an-intent-failed) | Fix the cause, then `updateMiner` |
| `superseded` | You registered the same slug again under a new id (`registerMiner` instead of `updateMiner`), and the newer id serves it | Use the newer `registrationId` |
| `deregistered` | Ended on chain. The id and its slug stay yours | Bring it back with `reregisterMiner(id, ...)`. See [Your Miner Id](miner-ids.md#bring-an-ended-id-back) |

A rejection is **not** something you re-register from scratch. Call `updateMiner` with the corrected URL and hash, see [Updating your miner](#updating-your-miner). Validate the fix at [anjoman.ai/dashboard/earn](https://anjoman.ai/dashboard/earn) before spending gas.

Always look your registration up **by `registrationId`**, not by slug. The by-slug lookup returns whoever currently serves that slug, which, if you were rejected for a slug clash, is someone else.

### Request-contract rejections

A YAML can satisfy the JSON schema and still be refused, because passing the schema does not prove the node can work out **how to call you**. These are terminal and need a YAML change:

| `rejection_reason` contains | Meaning | Fix |
|---|---|---|
| `no endpoint declares any intents` | No endpoint carries an `intents:` list, so no intent can select one | Add `intents:` to the endpoint(s) serving your `supported_intents` |
| `endpoint X has no description` | An endpoint doesn't say what it does. The request builder uses the description to decide how to call it | Add `description:` to that endpoint |
| `semantics.supported_intents is empty` | The miner declares nothing it can serve | Add at least one canonical intent |
| `endpoint X declares intent Y not listed in semantics.supported_intents` | An endpoint claims an intent the miner never declared | Add it to `supported_intents`, or drop it from the endpoint |
| `intent_mapping invalid registrationId=N errors=[...]` | Your `intent_mapping` has an error, for example a `formula` that reads no value from the miner's answer | Fix the mapping. See [Intent mapping](yaml-config.md#intent-mapping-optional) |

Full guidance: [YAML Configuration](yaml-config.md#why-description-intents-and-params-decide-whether-you-get-traffic).

Two things **warn** rather than reject, and both are worth acting on:

- **An endpoint with no `params`.** Legal, but without `params` the node has to guess your field names, which is the most common reason a registered, active miner fails the calls it is sent.
- **A single endpoint with no `intents`**, when another endpoint has them. That is how you declare a utility endpoint (a health check, an upload-URL helper) that is deliberately not intent-routed.

> **If you registered before these checks existed, nothing happens to you.** They apply when a YAML is registered or re-submitted. You first meet them on your next `updateMiner`. An update changes your miner in place, so if the node refuses the new YAML (or cannot fetch it), your miner **stops serving until a fixed update loads**. It keeps its id and its slug. Check the new YAML at [anjoman.ai/dashboard/earn](https://anjoman.ai/dashboard/earn) before you send the update.

### Identity rejections

Two terminal rejections concern identity rather than schema:

| `rejection_reason` says | Meaning | Fix |
|---|---|---|
| slug `"x"` is reserved for registrationId=N (...), owned by a different wallet | A slug stays with the id that used it, for life, even after deregistration. Only that id's owner may use it | Pick a different slug, or ask the owner to [transfer the id](miner-ids.md#move-an-id-to-another-wallet) to you |
| slug `"5083"` is only digits | A miner is called by slug or by registration id, so this slug would take calls meant for registration 5083 | Use a slug with a letter in it (`sn5083`), re-pin, `updateMiner` |

Using your own id's slug is never a clash, and a rejected registration keeps its slug reserved for its id: fix it and send `updateMiner` on the same id.

The YAML `id` is not checked: it is ignored. Rejected earlier with `YAML id "N" is already in use`? That rule is gone. Send `updateMiner` on your id with the same YAML to get back in.

## Step 7: Scoring and routing

After activation, participation depends on scoring eligibility and current routing. Registration does not guarantee a grace allocation or reserved traffic share.

Answer every scoring question. A miner that cannot be reached for an intent in 2 epochs in a row (a timeout, a lost connection, `408` or a `5xx`) is **disqualified** for that intent. A `4xx` scores 0 for that question but does not count. It stays out until you fix it and lift it. See [Disqualified for an Intent?](requalify-miner.md), and [Miner Validation and Disqualification](miner-validation.md) for how this differs from validation at registration.

## Updating your miner

Use `updateMiner` to change your YAML, floor price, fee address or intents in **one transaction**. Update the hosted YAML first, then:

```bash
cast send "$DIAMOND" \
  "updateMiner(uint256,string,bytes32,address,uint256,string[])" \
  <oldRegistrationId> "$YAML_URL" "$YAML_HASH" "$FEE_ADDRESS" "$MIN_PRICE" \
  '["FX_NOW_EUR","FX_NOW_CAD","FX_NOW_SEK"]' \
  --rpc-url "$RPC" --private-key "$MINER_PRIVATE_KEY"
```

`updateMinerFor(miner, oldRegistrationId, ..., deadline, signature)` is the relayed twin, signed by `miner`, so a relayer can send it and pay the gas.

What happens:
- The update changes your miner **in place: your id stays the same** (`oldRegistrationId` is your id, and the call returns it). The transaction emits `MinerUpdated(id, id, miner)`. It also emits `MinerRegistered`, `IntentRegistered` and `MinerBondSet` for the same id. They do not mean a new miner. The update does not grant ranking seniority or a guaranteed traffic share.
- The node keeps serving your old version until the new one loads, then swaps it. If it cannot load the new YAML, your miner stops serving until a fixed update loads (it keeps its id and slug).
- The bond moves with it. More intents take only the difference in test USDC, and fewer release the extra. If your bond holds less than your intents now cost (for example, you registered before the bond existed), the update takes the shortfall. Approve the Diamond for it first. See [What the bond costs](#what-the-bond-costs).
- The same intent rule applies. If any intent in the new list is not canonical, or is a prefix, the whole update reverts and your original registration is untouched.
- Only the wallet that owns the id can update or deregister it. There is no admin override. To move a miner to another wallet, see [Your Miner Id](miner-ids.md#move-an-id-to-another-wallet).
- An update that keeps the same slug lifts any disqualification, for every intent the updated miner declares, once it is live. See [Disqualified for an Intent?](requalify-miner.md#option-2-updateminer).
- An update of a live miner goes live at once, even if it changes the slug. [Miner validation](miner-validation.md#when-it-runs) grades it afterwards and only records the result. A new slug starts with no scores.

### Installing or rotating your API key

Your API key is **not** part of your YAML and needs no on-chain update. You replace the key a node holds for you by proving ownership with the wallet that registered the miner. No operator is involved and the key never goes to a human.

**1. Request a challenge**, naming the key you will install by its keccak256 fingerprint. Send the fingerprint, never the key:

```bash
NODE=https://devnode.telegraphprotocol.com
SLUG=your-miner-slug
KEY_HASH=$(cast keccak "your-new-api-key")

curl -X POST "$NODE/miner-dispatcher/miners/$SLUG/api-key/challenge" \
  -H "Content-Type: application/json" \
  -d "{\"key_hash\":\"$KEY_HASH\"}"
```

It is a `POST` because it writes a challenge, and `key_hash` goes in the body to stay out of access logs. A missing or malformed `key_hash` is a `400`; an unregistered slug is a `404`.

You get back a `nonce` and the exact `message` to sign:

```
Telegraph Protocol

Authorise an API key update.

Miner: your-miner-slug
Wallet: 0xabc...
Key: 0x5f8d...
Nonce: 9f86d0...
Issued: 2026-08-17T10:00:00Z
```

**2. Sign that message** with `personal_sign` (EIP-191) using your registered wallet, and submit it with the key:

```bash
curl -X POST "$NODE/miner-dispatcher/miners/$SLUG/api-key" \
  -H "Content-Type: application/json" \
  -d '{"nonce":"9f86d0...","signature":"0x...","api_key":"your-new-api-key"}'
```

The node sandbox-tests the new key against your **registered** YAML before storing it. If it fails, nothing is written and your existing key keeps serving.

- **Sign the exact `message` string returned.** Do not rebuild it.
- **The signature is bound to one key** (it commits to `key_hash`). Changing your mind means a new challenge.
- **Challenges are single-use and expire after 5 minutes.**
- **The stored key is the only source.** It takes effect on the next call, with no restart. Nothing falls back to the environment.
- **The key is bound to your wallet, not the slug.** It is released only while that wallet still holds the slug.
- **Every write is audited** with a keccak256 of the key, never the key.

| Status | Meaning |
|---|---|
| `200` | Key validated and stored |
| `401` | Signature invalid or from the wrong wallet; challenge used, expired, or for another miner; or `api_key` does not match the `key_hash` |
| `422` | Your own endpoints rejected the key. `results` names which. Nothing was stored |
| `429` | This miner's key was updated in the last 30 s. Retry with a fresh challenge |

### Deregistering

```bash
cast send "$DIAMOND" "deregisterMiner(uint256)" <registrationId> \
  --rpc-url "$RPC" --private-key "$MINER_PRIVATE_KEY"
```

Calls to your miner then answer `404`. The id and its slug stay yours: `reregisterMiner(id, ...)` brings the same id back (see [Your Miner Id](miner-ids.md#bring-an-ended-id-back)). Do not register the slug again with `registerMiner`, which would give you a new id.

Deregistering releases your bond. Withdraw it 2 days after the **latest** release to your wallet:

- All USDC released to one wallet waits together, with one unlock time.
- Each new release restarts the 2 days for all of it. A release comes from a deregistration, an update to fewer intents, or an adapter or intent-proposal bond coming back.
- Example: a wallet that deregisters one id at 07:06 and another at 07:31 can withdraw both 2 days after 07:31, not part of it after 07:06.

Check the amount and the unlock time, then withdraw:

```bash
cast call "$DIAMOND" "releasedMinerBond(address)(uint256,uint64)" "$ME" --rpc-url "$RPC"
# 2000000 [2e6]          USDC released to you, 6 decimals (2 USDC)
# 1796369448 [1.796e9]   unlock time, unix seconds: 4 Dec 2026 07:30:48 UTC (date -u -d @1796369448)

cast send "$DIAMOND" "withdrawMinerBond()" --rpc-url "$RPC" --private-key "$MINER_PRIVATE_KEY"
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ERC20: transfer amount exceeds balance` | The wallet holds less test USDC than the bond takes. This happens on an update too, when the bond holds less than your intents cost | Work out the amount ([What the bond costs](#what-the-bond-costs)), top up test USDC, and send again |
| `ERC20: insufficient allowance` | The Diamond is approved for less than the bond takes. Right after an approve, it can also mean the RPC has not seen the approve yet | `approve` the Diamond for at least that amount in test USDC (Step 4). If you just approved, wait a minute and try again |
| `bond above maxBond` | `registerMinerFor` and `updateMinerFor` only: the bond is more than the signed `maxBond` | Sign again with a higher `maxBond` ([Registering from a wallet that holds no gas](#registering-from-a-wallet-that-holds-no-gas)) |
| `MinerRegistryFacet: unsupported intent` | One of your intents isn't canonical | Check each with `isCanonicalIntent(string)` |
| `MinerRegistryFacet: a prefix is not an intent` | You listed a family such as `FX_NOW` | List the intent, for example `FX_NOW_EUR` |
| `registration opens when the migration closes` | The network is mid-migration | Existing miners were imported. New registrations open when the admin closes the migration |
| Miner stuck in pending | YAML unreachable, or hash or schema check failed, or (when enforced) [miner validation](miner-validation.md) is still grading your intents. Activation is not epoch-gated | `curl -s <node>/api/miners/<registrationId>` names the cause. Validation progress is at `.../validation` |
| "Hash mismatch" in node logs | The bytes served differ from what you hashed (often a trailing newline) | Recompute from `curl -s <url>`, then `updateMiner` |
| "Schema validation failed" | Missing required fields in YAML | Check against [YAML Configuration](yaml-config.md) |
| Not in `/api/miners` | Registration rejected, or the node hasn't seen the event yet (it trails the chain by about 10 to 15 minutes) | `curl -s <node>/api/miners/<registrationId>`. `miner registration not found` means the node has not seen it yet; a `rejected` status means the YAML failed |
| `MinerRegistryFacet: below min floor` | `minPriceUsdc` is below `10000` ($0.01) | Use `10000` or more |
| Active but receiving no traffic | Check scoring eligibility, current ranking and routing status | Inspect the intent ranking, failures and latency; activation does not guarantee traffic |
| `/miner-status` shows `disqualified` for an intent | Not reachable for that intent in 2 epochs in a row | Fix the miner, then [get back in](requalify-miner.md) with `requalifyMiner` |
| `rejection_reason` starts with `failed validation for` | An intent failed [miner validation](miner-validation.md) while it was enforced | Read `GET <node>/api/miners/<registrationId>/validation`, fix the miner, then `updateMiner` |
| Upstream returns 401, or requests fail naming a credential | No API key installed for the slug | See [API keys](#installing-or-rotating-your-api-key). Register first |
| Registration rejected over the slug | The slug is reserved for another wallet's id, or is only digits | See [Identity rejections](#identity-rejections) |
| `MinerRegistryFacet: already deregistered` on `updateMiner` | The id is ended | Bring it back with `reregisterMiner`. See [Your Miner Id](miner-ids.md#bring-an-ended-id-back) |
| `bond still locked` on `withdrawMinerBond()` | Less than 2 days since the latest release to this wallet | Wait until the unlock time from `releasedMinerBond(address)` ([Deregistering](#deregistering)) |
| `no released bond` on `withdrawMinerBond()` | Nothing is released to this wallet, or it was already withdrawn | Send from the wallet that deregistered. Check `releasedMinerBond(address)` |
