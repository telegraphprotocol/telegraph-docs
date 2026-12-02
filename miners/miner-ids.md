---
description: Your miner's id is its on-chain registration id. It stays yours for life, through updates and deregistration, and you can move it to another wallet. How to bring an id back, transfer it, and call a miner by id.
---

# Your Miner Id

A miner has **one id: its registration id**, the number the chain gives it when you call `registerMiner`. It is **yours for life**:

- `updateMiner` changes your miner in place and keeps the id.
- `deregisterMiner` ends the id, but it stays yours. `reregisterMiner` brings the same id back.
- `offerMiner` and `acceptMiner` move an ended id to another wallet.
- An id is never given to another miner, and its slug stays reserved for it.

Every API uses this id. You send it in `POST /engine/v1/ask/{minerId}`, in WebSocket `ask_direct` (`subnet_id`) and in `GET /api/miners/{registrationId}`. You get it back as `id` in `GET /engine/v1/miners` and `GET /api/miners`, as `miner_id` in a reply, and as `miner` in the payment receipt. A reply, its receipt and its entry in the epoch block all name the same number. Your earnings are kept per id too (`GET /v1/entitlements/miner/{registrationId}`).

> [!IMPORTANT]
> **The `id:` line in your YAML is not your miner id.** It is optional and ignored. Older YAMLs that have one still work (it must be a whole number, 0 or more), and two miners may declare the same one. A call that names a miner by its YAML id is refused with `400 retired_miner_id` before payment. See [Calling a miner by id](#calling-a-miner-by-id).

## Find your id

- **When you register:** the dry run in [Step 4](miner-registration.md#step-4-register-on-chain) prints it, and the transaction's `MinerRegistered` event carries it as `registrationId`.
- **Every id your wallet ever registered**, with its slug and status:

```bash
WALLET=$(echo 0xYourWallet | tr 'A-F' 'a-f')   # send the address in lowercase
curl -s "https://devnode.telegraphprotocol.com/miner-dispatcher/miners/address/$WALLET/yamls" \
  | jq '[.yamls[] | {registration_id, slug, activation_status}]'
```

- **A live miner's id, by slug:**

```bash
curl -s https://devnode.telegraphprotocol.com/engine/v1/miners \
  | jq '.miners[] | select(.slug=="your-slug") | .id'
```

## What keeps your id

| You call | Your id |
|---|---|
| `updateMiner(id, ...)` | The same id. Your YAML, price, fee address and intents change in place. See [Updating your miner](miner-registration.md#updating-your-miner) |
| `deregisterMiner(id)` | The same id, ended. Calls to it answer `404`. It stays yours, and so does its slug |
| `reregisterMiner(id, ...)` | The same id, live again. See [Bring an ended id back](#bring-an-ended-id-back) |
| `offerMiner(id, to)`, then `acceptMiner(id)` | The same id, owned by the new wallet. See [Move an id to another wallet](#move-an-id-to-another-wallet) |
| `registerMiner(...)` again | A **new** id. To change a miner, use `updateMiner`. To bring an ended one back, use `reregisterMiner` |

## Bring an ended id back

After `deregisterMiner(id)`, the owner brings the same id back with:

```
reregisterMiner(uint256 registrationId, string yamlUrl, bytes32 yamlHash,
                address feeAddress, uint256 minPriceUsdc, string[] supportedIntents)
```

- Only the id's current owner can call it, and only while the id is ended.
- The fields and checks are the same as `registerMiner`. You can use the same YAML or a new one.
- The bond is taken again, as at registration. Approve the Diamond first. See [What the bond costs](miner-registration.md#what-the-bond-costs).
- The node validates the id again like a new miner: it stays `pending` until every intent passes. The one exception is a quick restart: if the same wallet deregistered the id while it was live, less than an hour before, with the same slug, it goes live at once and is graded afterwards. A node restart drops that window, and then it is held like a new miner. See [Miner validation](miner-validation.md#when-it-runs).
- Install your API key again once it is live. See [API keys](miner-registration.md#installing-or-rotating-your-api-key).

```bash
export DIAMOND=0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b
export RPC=https://ethereum-sepolia-rpc.publicnode.com
export MINER_PRIVATE_KEY=0x...
export MINER_ADDRESS=0xYourWallet
export REG_ID=1234                           # your ended id
export YAML_URL=ipfs://bafkreig5nxc...
export YAML_HASH=0x$(sha256sum my-miner.yaml | cut -d' ' -f1)
export FEE_ADDRESS=0xYourFeeAddress
export MIN_PRICE=10000

# 1. Dry run (free). It prints the revert reason if the call would fail.
cast call "$DIAMOND" \
  "reregisterMiner(uint256,string,bytes32,address,uint256,string[])" \
  "$REG_ID" \
  "$YAML_URL" \
  "$YAML_HASH" \
  "$FEE_ADDRESS" \
  "$MIN_PRICE" \
  '["FX_NOW_EUR","FX_NOW_CAD"]' \
  --from "$MINER_ADDRESS" \
  --rpc-url "$RPC"

# 2. Send it (approve the bond first, as in Step 4 of the registration guide).
cast send "$DIAMOND" \
  "reregisterMiner(uint256,string,bytes32,address,uint256,string[])" \
  "$REG_ID" \
  "$YAML_URL" \
  "$YAML_HASH" \
  "$FEE_ADDRESS" \
  "$MIN_PRICE" \
  '["FX_NOW_EUR","FX_NOW_CAD"]' \
  --private-key "$MINER_PRIVATE_KEY" \
  --rpc-url "$RPC"
```

It emits `MinerRegistered` for the same `registrationId`. A wallet that holds no gas can sign instead and let anyone relay it with `reregisterMinerFor(miner, registrationId, yamlUrl, yamlHash, feeAddress, minPriceUsdc, supportedIntents, maxBond, deadline, signature)`. It works like `registerMinerFor`: the same EIP-712 domain and nonce (`metaTxNonce`), the type `ReregisterMiner(address miner,uint256 registrationId,string yamlUrl,bytes32 yamlHash,address feeAddress,uint256 minPriceUsdc,string[] supportedIntents,uint256 maxBond,uint256 nonce,uint256 deadline)`, and the owner pays the bond, at most `maxBond`.

## Move an id to another wallet

You can give an id, with its slug, to another user or to your own new wallet. Only an **ended** id can move, because a bond belongs to a wallet and cannot move with it. The new owner posts its own bond when it re-registers.

1. **Deregister it**, from the owner wallet: `deregisterMiner(id)`. Your bond is released to you. Withdraw it with `withdrawMinerBond()` 2 days after your latest release (see [Deregistering](miner-registration.md#deregistering)).
2. **Wait, then claim the id's earnings.** Whatever the id has not claimed when the transfer is accepted is paid to the new owner. Wait until the last epoch the id served can be claimed, then claim with `claimMinerEntitlement`. See [Claim the last earnings before you offer](#claim-the-last-earnings-before-you-offer).
3. **Offer it**, from the owner wallet: `offerMiner(id, newWallet)`. There is one offer per id: a new offer replaces the old one, and `offerMiner(id, 0x0000000000000000000000000000000000000000)` cancels it. `minerOffer(id)` shows the pending offer.
4. **Accept it**, from the new wallet: `acceptMiner(id)`. The new wallet is now the owner **and the fee address**, so the id pays it from now on.
5. **Re-register it**, from the new wallet: `reregisterMiner(id, ...)` with its own YAML, fee address and bond, as in [Bring an ended id back](#bring-an-ended-id-back). It is always validated like a new miner. Then install its own API key.

```bash
export NEW_WALLET_PRIVATE_KEY=0x...          # the wallet that takes the id

# Owner wallet: offer the ended id to the new wallet.
cast send "$DIAMOND" "offerMiner(uint256,address)" \
  "$REG_ID" \
  0xNewWallet \
  --private-key "$MINER_PRIVATE_KEY" \
  --rpc-url "$RPC"

# New wallet: accept it.
cast send "$DIAMOND" "acceptMiner(uint256)" \
  "$REG_ID" \
  --private-key "$NEW_WALLET_PRIVATE_KEY" \
  --rpc-url "$RPC"
```

From the accept on, the old wallet has no control over the id. Its stored API key for the slug is deleted, and `updateMiner`, `deregisterMiner`, `reregisterMiner`, `offerMiner` and `requalifyMiner` from it revert. There is no relayed version of `offerMiner` or `acceptMiner`: each wallet sends its own transaction.

The events are `MinerTransferOffered(registrationId, from, to)` on each offer (`to` is zero when it is cancelled) and `MinerTransferred(registrationId, from, to)` on the accept.

> [!NOTE]
> **The slug goes with the id**, with one exception. If you used the same slug on a newer id of yours (a second `registerMiner`), the newest id keeps the slug, so transferring an older id does not move it.

### Claim the last earnings before you offer

What a miner earns in epoch `E` is in the entitlement roots of epoch `E + 1`, not of `E`. The roots of `E` are built when `E` closes. The USDC of `E` is only booked on chain when those roots go live, so the next epoch's roots are the first to include it. The roots of `E + 1` go live at least 15 minutes after `E + 1` ends. On the testnet (3-hour epochs) that is 3 to 7 hours after the id stops serving. The contract does not enforce this wait. The wait protects your own unclaimed earnings.

1. Wait until the node shows the id as `deregistered`. Then note the current epoch. This is `E`, the last epoch the id served.

```bash
NODE=https://devnode.telegraphprotocol.com
curl -s "$NODE/api/miners/$REG_ID" | jq -r .miner.activation_status   # deregistered
curl -s "$NODE/api/epoch" | jq .current_epoch                           # for example 99
```

2. Wait until `published_epoch` is `E + 1` or more (here 100). It is the epoch of the live entitlement roots:

```bash
curl -s "$NODE/v1/entitlements" | jq .published_epoch                   # 98: wait
```

The same number is on chain. It is the second value of `entitlementRoots()`:

```bash
cast call "$DIAMOND" \
  "entitlementRoots()((bytes32,uint256,uint256,bytes32,uint256,uint256,bytes32,bytes32),uint256,bool)" \
  --rpc-url "$RPC"
# (0x6525bf92…, 130731707 [1.307e8], …)   the live roots
# 98                                       the epoch they come from
# true                                     roots are live
```

3. Read what the id is owed:

```bash
curl -s "$NODE/v1/entitlements/miner/$REG_ID" | jq '{published_epoch, lifetime, proof}'
# {"published_epoch": 98, "lifetime": "13656704", "proof": ["0xdaa4b87d…", …]}
```

- **It returns `lifetime` and `proof`:** claim them with `claimMinerEntitlement`, as in [Getting paid](miner-overview.md#getting-paid). `GET /v1/entitlements/miner/{id}/periods` lists what the id earned in each epoch (`period`).
- **It returns `404 {"error":"no entitlement in the published roots"}`** while `published_epoch` is `E + 1` or more: the id never earned anything. There is nothing to claim, so offer it now.
- **The claim reverts `nothing to claim`:** you already claimed everything. Offer it now.

## Your slug stays with your id

A slug is reserved for the id that used it, for life, even after `deregisterMiner`. Only that id's current owner can use it. A registration of the same slug from another wallet is rejected:

```
slug "fx-oracle" is reserved for registrationId=1234 (deregistered), owned by a different wallet (0x...).
A slug stays with its registration id for life, even after deregistration, and only that id's owner may use it.
```

- **It is your own ended miner:** bring the id back with `reregisterMiner` from the owner wallet, not a new `registerMiner` from another wallet.
- **You want someone else's slug:** ask its owner to [transfer the id](#move-an-id-to-another-wallet) to you, or pick another slug.

A slug made only of digits, such as `5083`, is rejected too, because a miner is called by slug or by registration id and `5083` would take the calls meant for registration 5083. Use a slug with a letter in it, such as `sn5083`.

## Calling a miner by id

Call a miner by its registration id, or by its slug in the canonical form (`intent` + `params`). These answers come **before payment**: nothing is charged and no miner is called.

| Status | Body | Meaning | What to do |
|---|---|---|---|
| `400` | `{"error": "retired_miner_id", "message": "...", "slug": "...", "registration_id": "..."}` | You sent the `id:` from a miner's YAML, not its registration id | Use `registration_id` from the error. When several live miners declare that YAML id, the error names none: find the miner by slug in `GET /engine/v1/miners` |
| `409` | `{"error": "ambiguous_miner_id", "message": "...", "candidates": [{"slug": "...", "registration_id": "..."}, ...]}` | The number is one miner's registration id and also another miner's old YAML id, and both could take this call | For the first candidate, call it by slug with `intent` + `params`, or name an endpoint or intent only it has. For any other candidate, use its `registration_id` |
| `404` | `{"error": "miner_not_found", ...}` (canonical form) or `{"error": "miner not found: <id>"}` (native form) | No live miner has that id: it was never registered, or it is ended | Take a live id from `GET /engine/v1/miners` |

The same rules apply to WebSocket `ask_direct` (the same `error` values, before the escrow check). Example of the `400`:

```json
{
  "error": "retired_miner_id",
  "slug": "zk-hashprice",
  "registration_id": "4859",
  "message": "71083 is the YAML id of miner zk-hashprice, not a miner id: a miner's id is its on-chain registration id. Use 4859"
}
```

An old reply may show `miner_id: "71083"` while its receipt shows `miner: "4859"`. They are the same miner: the first was its YAML id, the second its registration id. Old receipts still verify by their `receipt_hash`.

## Revert messages

`reregisterMiner`:

| Revert | What it means | Fix |
|---|---|---|
| `MinerRegistryFacet: still active` | The id is live | Use `updateMiner` to change it |
| `MinerRegistryFacet: not the registrant` | The sending wallet does not own the id (after a transfer, only the new owner does) | Send from the owner wallet |
| `MinerRegistryFacet: not found` | No miner was ever registered with that id | Check the id ([Find your id](#find-your-id)) |
| `bond above maxBond` | `reregisterMinerFor` only: the bond is more than the signed `maxBond` | Sign again with a higher `maxBond` |
| `registration opens when the migration closes` | The network is mid-migration | Wait until registration opens |

`unsupported intent`, `a prefix is not an intent`, `duplicate intent`, `no intents`, `below min floor` and the `ERC20` bond errors mean the same as at registration. See [Troubleshooting](miner-registration.md#troubleshooting).

`offerMiner`:

| Revert | What it means | Fix |
|---|---|---|
| `MinerRegistryFacet: not found` | No miner was ever registered with that id | Check the id |
| `MinerRegistryFacet: not the registrant` | The sending wallet does not own the id | Offer from the owner wallet |
| `MinerRegistryFacet: still active` | Only an ended id can move | `deregisterMiner(id)` first |
| `MinerRegistryFacet: offer to self` | You offered the id to the wallet that already owns it | Offer it to the new wallet |

`acceptMiner` has one revert:

| Revert | What it means | Fix |
|---|---|---|
| `MinerRegistryFacet: no offer` | The id is not offered to the sending wallet. That covers every case: no offer was made, it was cancelled, it names another wallet, it was already accepted, the owner re-registered the id (which drops the offer), or the id was never registered | Run `minerOffer(id)`. It must return your wallet. If not, ask the owner to call `offerMiner(id, yourWallet)` |

`updateMiner` on an ended id reverts with `MinerRegistryFacet: already deregistered`: use `reregisterMiner`.

## ABI for scripts and AI agents

The functions on this page, with the Diamond address and chain id, are in [`abi/miner-lifecycle.json`](https://github.com/telegraphprotocol/telegraph-docs/blob/main/abi/miner-lifecycle.json) ([raw](https://raw.githubusercontent.com/telegraphprotocol/telegraph-docs/main/abi/miner-lifecycle.json)). Always call the Diamond, never a facet.

| Item | Value |
|---|---|
| Chain | Ethereum Sepolia, chain id `11155111` |
| Contract to call | Diamond `0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b` |
| `reregisterMiner(uint256,string,bytes32,address,uint256,string[])` | `0x2a4c7f17` |
| `reregisterMinerFor(address,uint256,string,bytes32,address,uint256,string[],uint256,uint256,bytes)` | `0xd9954dc9` |
| `offerMiner(uint256,address)` | `0x5d4caa27` |
| `acceptMiner(uint256)` | `0x203e131a` |
| `minerOffer(uint256)` | `0x62792ec7` |
| `MinerTransferOffered(uint256,address,address)` topic | `0x5750e35bbabf64496f9eecce2d2ff6b456287abba0b9762046d2e378b88d3a0d` |
| `MinerTransferred(uint256,address,address)` topic | `0xc9e40cf9cba2a0f39bb0247103c5de99adc78e0c2a8ac5c9ca07940f518035b8` |

For an AI agent moving an id, the steps are:

1. Read `getMiner(id)`: the first field must be the seller's wallet and `active` must be `false` (else `deregisterMiner(id)` first).
2. Seller: once `GET /api/miners/{id}` shows `deregistered`, read `current_epoch` from `GET /api/epoch`. Call it `E`. Wait until `published_epoch` in `GET /v1/entitlements` is at least `E + 1`. Then claim the id's earnings with `claimMinerEntitlement(uint256,uint256,bytes32[])` (not in this ABI file; take `lifetime` and `proof` from `GET /v1/entitlements/miner/{id}`; a `404` there means nothing to claim). See [Claim the last earnings before you offer](#claim-the-last-earnings-before-you-offer). Then `offerMiner(id, buyer)`. Check `minerOffer(id)` returns the buyer.
3. Buyer: dry-run `acceptMiner(id)` with `eth_call`, then send it. `getMiner(id)` now shows the buyer as owner and fee address.
4. Buyer: approve the bond, then `reregisterMiner(id, ...)`. Check `GET /api/miners/{id}` until it is `active`.
