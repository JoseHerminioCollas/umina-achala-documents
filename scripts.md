# Umiña Achala: Chain Scripts and Their Options

How to run the scripts in `umina-achala-chain`, what each command-line option does, and which Hedera feature each script uses. Every script prints the same information with `--help`.

> **Status:** written for [chain #29](https://github.com/umina-achala/umina-achala-chain/issues/29) (refactor steps 1–4, on `main`, fork and upstream, 2026-11-09; the issue closed 2026-11-11). Its remaining items moved to [chain #28](https://github.com/umina-achala/umina-achala-chain/issues/28) (`--token` on the consignment scripts), [chain #34](https://github.com/umina-achala/umina-achala-chain/issues/34) (refactor V2 before the testnet mint: `config/`, `NETWORK` required, splitting `mintNFT.js`, speed; it took over chain #33, closed 2026-11-14) and [chain #37](https://github.com/umina-achala/umina-achala-chain/issues/37) (reading only new topic messages). Token creation, topic creation, minting and the HCS events described in detail for the first testnet run at chain tag `v0.2.0-testnet.1` (2026-11-10). Anything that writes to Hedera is run by the project owner; dry-run every step first.

## Table of Contents

- [Common to Every Script](#common-to-every-script)
- [Run Order on Testnet](#run-order-on-testnet)
- [Working Examples](#working-examples): a full testnet run, command by command
- [Tokens](#tokens): `createToken.js`, `adminToken.js`, `associateToken.js`, `unpinBurned.js`
- [Topics](#topics): `createTopic.js`
- [Minting](#minting): `mintNFT.js`
- [HCS Events](#hcs-events): the envelope, each event, the display topic, signing, reading the topic
- [Listing](#listing): `displayEvent.js`
- [Catalog](#catalog): `buildCatalog.js`, the site's `catalog.json`
- [Sales](#sales): `sellOwnItem.js`, the sale backend and how to run it (on the server or locally), `recordEvent.js`
- [Consignment](#consignment): `consignToMerchant.js`, `sellConsigned.js`, `endConsignment.js`
- [Hedera Documentation](#hedera-documentation)

## Common to Every Script

| Option | What it does |
|---|---|
| `--dry-run` | Checks the arguments, the environment and (where the script reads it) the provenance topic and the ledger, prints what would happen, and **sends nothing**. Use it before every real run. |
| `-h`, `--help` | Prints the usage and options and stops. It reads no env file and touches no network. |
| `NETWORK=<name>` | Not an option but a shell variable, set before the command: `NETWORK=testnet node src/...`. It chooses the Hedera network, its env file and its mirror node (`config/testnet.js`, `config/mainnet.js`). **Required, no default** ([chain #34](https://github.com/umina-achala/umina-achala-chain/issues/34)): a script refuses to run without it, so a forgotten variable never reaches either network. `validateMetadata.js` and `importIma.js` need none. `mainnet` is listed but **not enabled** until its keys and accounts are decided ([chain #32](https://github.com/umina-achala/umina-achala-chain/issues/32)). |

**Env file.** Each script reads the network's own file, `.env.testnet` on testnet. `createToken.js` and `createTopic.js` also take a file as an argument; its name must contain the network's name, so a mainnet file is never used on testnet by mistake.

**Mistyped options are refused.** A script stops with "Problems found" when it gets an option it does not take (for example `--dryrun` instead of `--dry-run`), an option without its value, or too many arguments. Nothing is read from the env file and nothing is sent.

**Problems found.** Before sending anything, each script lists every problem it finds: a variable that is not set, an ID that does not look like `0.0.1234`, a key that is not an ECDSA private key, a bad serial or price. Fix them all and run again.

**Serials and prices.** A serial is the NFT's serial number within its token (a positive whole number). A price is in HBAR, with at most 8 decimals.

**`--token umina|achala`.** Chooses the token class: `umina` (a stone, `UMINA_TOKEN_ID`, the default) or `achala` (a piece of jewelry, `ACHALA_TOKEN_ID`). An Achala is one NFT that carries its stones in its metadata, so it moves alone, like an Umiña.

## Run Order on Testnet

The full checklist is [chain #22](https://github.com/umina-achala/umina-achala-chain/issues/22). In short:

1. `createToken.js`, then `createToken.js --token achala`; save the token IDs.
2. `createTopic.js provenance`; save `HCS_TOPIC_ID`.
3. `mintNFT.js` for stones, and with `--token achala` for jewelry (an Achala carries its stones, so none is minted for it first).
4. `associateToken.js buyer` (and `merchant`), then the sales and consignment scripts.
5. `adminToken.js` for pause and burn.

## Working Examples

A full testnet run, in order, run from the root of `umina-achala-chain`. Run each command with `--dry-run` first, then again without it. The output shown is from real dry runs on 2026-11-10 at tag `v0.2.0-testnet.1`; the IDs will differ. Steps 1 and 2 were run for real on 2026-11-10 at `v0.2.0-testnet.2` ([chain #22](https://github.com/umina-achala/umina-achala-chain/issues/22)): Umiña [`0.0.11400486`](https://hashscan.io/testnet/token/0.0.11400486), Achala [`0.0.11400589`](https://hashscan.io/testnet/token/0.0.11400589), provenance topic [`0.0.11400670`](https://hashscan.io/testnet/topic/0.0.11400670), display topic [`0.0.11400772`](https://hashscan.io/testnet/topic/0.0.11400772).

The examples use these items. Serials count from 1 in each new token, so on a fresh token they are:

| Item | `umina_id` / `achala_id` | Token, serial | Used for |
|---|---|---|---|
| Stone A | `UMINA-2026-CH-99` | Umiña #1 | Minted from the sample post |
| Stone B | `UMINA-2026-CH-98` | Umiña #2 | Sold loose from the Treasury |
| Stone C | `UMINA-2026-CH-97` | Umiña #3 | Consigned and sold |
| Stone D | `UMINA-2026-CH-96` | Umiña #4 | Consigned, then returned |
| Pendant | `ACHALA-2026-PE-99` | Achala #1 | Sold from the Treasury; its chrysocolla is in its metadata |

`<...>` marks a value to replace: an ID that a previous step printed.

### 0. Before you start

```bash
cd ~/projects/umina-achala/umina-achala-chain
```

```bash
git describe --tags          # v0.2.0-testnet.2
```

```bash
npm install && npm test
```

```bash
ls testnet/                  # achala_a.json  chrysocolla_a.json  chrysocolla_a1.jpg  chrysocolla_a1.png  …
```

In `.env.testnet`, besides the operator, treasury and role keys:

- **`HCS_SUBMIT_KEY` and `HCS_ADMIN_KEY`**: set both. This run uses a separate key for each, generated with OpenSSL, to practise mainnet ([create-hcs-topic.md](create-hcs-topic.md), "Getting one", option 3). They are keys, not accounts, so they need no HBAR. On testnet the operator key is also allowed.
- **`UMINA_TOKEN_ID`, `ACHALA_TOKEN_ID`, `HCS_TOPIC_ID`**: leave them empty. Steps 1 and 2 fill them.
- **`MERCHANT_ID`, `MERCHANT_KEY`, `BUYER_ID`, `BUYER_KEY`**: two testnet accounts with ECDSA keys, each with a little HBAR. The buyer pays for the sales in step 6. See [Test accounts](#test-accounts) below.
- **`PINATA_JWT`**: a key allowed to use `pinFileToIPFS` and `pinJSONToIPFS` (to mint), and `unpin` and `pinList` (for `unpinBurned.js`).

#### Test accounts

The merchant and the buyer are two extra testnet accounts from the [Hedera portal](https://portal.hedera.com), held by the same portal login as the operator account. They stand in for real people: on mainnet the merchant and the buyer sign in their own wallets, and these variables are not used.

1. In the portal, on **Testnet**, use **Create an account with ECDSA key**. Do it twice. Each new account is listed under **Extra Accounts**, marked `ECDSA`, with its account ID (`0.0.…`).
2. Expand each account and copy into `.env.testnet`:
   - its account ID → `MERCHANT_ID` or `BUYER_ID`;
   - its **private** key → `MERCHANT_KEY` or `BUYER_KEY`. Hex or DER both work. Not the public key, and not the EVM address (`0x` and 40 hex characters).
3. Each new account starts with 1000 testnet HBAR, more than the sales in the examples need (the buyer pays 25, 120 and 50 HBAR). The portal shows when each account can be refilled.

The two accounts must differ from each other and from the operator/Treasury account. Check them: this confirms each ID and key are well formed, then asks the mirror node whether the key belongs to that account. It prints no private keys.

```bash
node --input-type=module -e '
```

```bash
import dotenv from "dotenv"; import { envProblems } from "./src/env.js"; import { parseEcdsaKey } from "./src/keys.js"; import { accountKey } from "./src/mirror.js";
```

```bash
dotenv.config({ path: ".env.testnet" });
```

```bash
for (const r of ["MERCHANT", "BUYER"]) {
  const p = envProblems(process.env, [r+"_ID", r+"_KEY"]); if (p.length) { console.log(r, p); continue; }
  const k = await accountKey(process.env[r+"_ID"]);
  const mine = parseEcdsaKey(process.env[r+"_KEY"]).publicKey.toStringRaw();
  console.log(r, process.env[r+"_ID"], k?._type, k?.key?.endsWith(mine) ? "key matches" : "KEY DOES NOT MATCH");
```

```bash
}'
```

Each line should end in `ECDSA_SECP256K1 key matches`.

Any script prints its usage with `--help`:

```bash
NETWORK=testnet node src/mint/mintNFT.js --help
```

### 1. Create the two tokens

```bash
NETWORK=testnet node src/token/createToken.js --dry-run
```
```
🚀 Creating Umiña NFT Class...
Dry run, nothing sent:
{
  name: 'Umiña',
  symbol: 'UMINA',
  saveIdAs: 'UMINA_TOKEN_ID',
  type: 'NonFungibleUnique',
  supplyType: 'Infinite',
  treasury: '0.0.4631334',
  autoRenewAccount: '0.0.4631334',
  royalty: '5/100 to 0.0.4631334',
  fallbackFee: '45 HBAR',
  memo: 'Umiña: Peruvian stones',
  roles: [ 'admin', 'supply', 'feeSchedule', 'pause', 'wipe' ],
  metadataKey: 'none (NFT metadata is immutable)',
  maxTransactionFee: '50 HBAR (a ceiling; the network charges about USD 2 in HBAR)',
  treasurySignsSeparately: false
}
```
```bash
NETWORK=testnet node src/token/createToken.js
```
```
✅ Success! Umiña Token ID: 0.0.<n>
SAVE THIS ID IN .env.testnet AS: UMINA_TOKEN_ID
```
Copy the ID into `.env.testnet`, then do the same for the Achala class:

```bash
NETWORK=testnet node src/token/createToken.js --token achala --dry-run
```

```bash
NETWORK=testnet node src/token/createToken.js --token achala          # save as ACHALA_TOKEN_ID
```

### 2. Create the provenance topic

```bash
NETWORK=testnet node src/topic/createTopic.js provenance --dry-run
```

```bash
NETWORK=testnet node src/topic/createTopic.js provenance              # save as HCS_TOPIC_ID
```

The dry run checks the mirror node like a real run: if `HCS_TOPIC_ID` already names a live topic it stops with `❌ HCS_TOPIC_ID already names topic … Use --force to create a new one anyway.` Without `HCS_SUBMIT_KEY` and `HCS_ADMIN_KEY`, it stops with:
```
❌ Problems in .env.testnet:
   - HCS_SUBMIT_KEY is not set
   - HCS_ADMIN_KEY is not set
```

The display topic is optional; no script posts to it yet:
```bash
NETWORK=testnet node src/topic/createTopic.js display --dry-run
```

```bash
NETWORK=testnet node src/topic/createTopic.js display                 # save as HCS_DISPLAY_TOPIC_ID
```

### 3. Mint the stones

**Optional: look at the images and metadata first.** This needs no credentials and touches no network:
```bash
NETWORK=testnet node src/mint/mintNFT.js --form testnet/chrysocolla_a.json --images-only
```
```
✅ Metadata file generated from testnet/chrysocolla_a.json: generated/UMINA-2026-CH-99.json
✅ Metadata for UMINA-2026-CH-99 are valid.
✅ Made generated/UMINA-2026-CH-99/01.png (image/png, 1080×1080)
✅ Made generated/UMINA-2026-CH-99/02.png (image/png, 300×300)
Would pin generated/UMINA-2026-CH-99/01.png (image/png)
...
Would pin this metadata (CIDs pending):
{ ... }
```

**Stone A** (`UMINA-2026-CH-99`, the sample post as it is):
```bash
NETWORK=testnet node src/mint/mintNFT.js --form testnet/chrysocolla_a.json --dry-run
```

```bash
NETWORK=testnet node src/mint/mintNFT.js --form testnet/chrysocolla_a.json
```
```
✅ COMPLIANCE recorded for UMINA-2026-CH-99: 0.0.<operator>@<time>
✅ Pinned 01.png: ipfs://<cid>
...
✅ Metadata pinned to IPFS: ipfs://<metadata-cid>
✅ Minted Umiña NFT serials: 1 (0.0.<operator>@<time>)
```
followed by a table with `umina_id`, `event: MINT`, `ipfs_cid` and `hcs_tx_id`.

**Stones B, C and D.** Copy the sample post into `generated/` with a new `umina_id`. `generated/` is git-ignored. The post names its files relative to `testnet/`, so the copy points them at `../testnet/`:
```bash
for n in 98 97 96; do
  sed -e "s/UMINA-2026-CH-99/UMINA-2026-CH-$n/" -e 's#"file": "#"file": "../testnet/#' testnet/chrysocolla_a.json > generated/post-CH-$n.json
done
```

```bash
NETWORK=testnet node src/mint/mintNFT.js --form generated/post-CH-98.json --dry-run
```

```bash
NETWORK=testnet node src/mint/mintNFT.js --form generated/post-CH-98.json     # serial 2
```

```bash
NETWORK=testnet node src/mint/mintNFT.js --form generated/post-CH-97.json     # serial 3
```

```bash
NETWORK=testnet node src/mint/mintNFT.js --form generated/post-CH-96.json     # serial 4
```
Only `umina_id` changes. Minting a `umina_id` again is refused:
```
❌ UMINA-2026-CH-99 is already minted (MINT event #2, serials 1). Use --force to mint it again.
```

### 4. Mint the Achala

An Achala is one NFT that carries its stones in full: the post's `uminas` holds each stone's properties, attributes, photos and documents, and `mounting_materials` what they are set in. Nothing is minted for the stones first. Copy the sample post, pointing its files at `../testnet/`:
```bash
sed -e 's#"file": "#"file": "../testnet/#' testnet/achala_a.json > generated/post-PE-99.json
```

```bash
NETWORK=testnet node src/mint/mintNFT.js --form generated/post-PE-99.json --token achala --dry-run
```

```bash
NETWORK=testnet node src/mint/mintNFT.js --form generated/post-PE-99.json --token achala
```
```
✅ COMPLIANCE recorded for ACHALA-2026-PE-99: ...
✅ Pinned ...
...
✅ Minted Achala NFT serials: 1 (...)
```
Each stone's photos and documents are pinned with the piece, and each stone gets the same checks as an Umiña (stone type, certificates, RUC). The mint does not check the stones against Umiña NFTs: the maker of a piece is responsible for its stones. So Stone A (Umiña #1) stays a loose stone that can be sold on its own. Without `--token achala` the post is refused, with a hint to add it.

### 5. Associate the tokens with the buyer

The buyer associates the Umiña token for loose stones and the Achala token for jewelry, one run each. `consignToMerchant.js` associates the merchant by itself, so the merchant line is optional. A token that is already associated is reported and skipped.
```bash
NETWORK=testnet node src/token/associateToken.js buyer --token achala --dry-run
```

```bash
NETWORK=testnet node src/token/associateToken.js buyer
```

```bash
NETWORK=testnet node src/token/associateToken.js buyer --token achala
```

```bash
NETWORK=testnet node src/token/associateToken.js merchant
```

### 6. Sell from the Treasury

**Stone B, loose, for 25 HBAR:**
```bash
NETWORK=testnet node src/sale/sellOwnItem.js 2 25 --dry-run
```

```bash
NETWORK=testnet node src/sale/sellOwnItem.js 2 25
```
```
✅ Sold 0.0.<umina>/2 to 0.0.<buyer>: SUCCESS (0.0.<operator>@<time>)
```

**The pendant, for 120 HBAR:**
```bash
NETWORK=testnet node src/sale/sellOwnItem.js 1 120 --token achala --dry-run
```

```bash
NETWORK=testnet node src/sale/sellOwnItem.js 1 120 --token achala
```
This moves Achala #1, one NFT, to the buyer; its stone is in its metadata. The `SALE` event names the piece by `achala_id`.

### 7. Consignment

**Stone C: consign it, then sell it for 50 HBAR.** The merchant ends with 70% and UA with 30%, royalty included:
```bash
NETWORK=testnet node src/consignment/consignToMerchant.js 3 --dry-run
```

```bash
NETWORK=testnet node src/consignment/consignToMerchant.js 3
```

```bash
NETWORK=testnet node src/consignment/sellConsigned.js 3 50 --dry-run      # shows what each side is paid and ends with
```

```bash
NETWORK=testnet node src/consignment/sellConsigned.js 3 50
```

**Stone D: consign it, then end the consignment:**
```bash
NETWORK=testnet node src/consignment/consignToMerchant.js 4
```

```bash
NETWORK=testnet node src/consignment/endConsignment.js 4 --dry-run
```

```bash
NETWORK=testnet node src/consignment/endConsignment.js 4                  # back to the Treasury, recorded as TRANSFER
```
`endConsignment.js 4 --keep` would instead only revoke UA's allowance and leave the NFT with the merchant.

**A second Achala: consign it, then sell it** ([chain #28](https://github.com/umina-achala/umina-achala-chain/issues/28)). It is one NFT, consigned like a stone; the merchant and the buyer associate the Achala token:
```bash
NETWORK=testnet node src/token/associateToken.js buyer --token achala
```

```bash
NETWORK=testnet node src/consignment/consignToMerchant.js 2 --token achala --dry-run
```

```bash
NETWORK=testnet node src/consignment/consignToMerchant.js 2 --token achala
```

```bash
NETWORK=testnet node src/consignment/sellConsigned.js 2 80 --token achala --dry-run
```

```bash
NETWORK=testnet node src/consignment/sellConsigned.js 2 80 --token achala    # one payment, one NFT to the buyer
```
`endConsignment.js 2 --token achala` would instead return the piece to the Treasury.

### 8. Record a sale or a delivery after the fact

A sale made wallet to wallet or paid off chain is recorded with `recordEvent.js`, which checks it against the ledger first. For example, the delivery of Stone B to the buyer:
```bash
NETWORK=testnet node src/record/recordEvent.js delivered 2 --buyer 0.0.<buyer> --method in_person --dry-run
```

```bash
NETWORK=testnet node src/record/recordEvent.js delivered 2 --buyer 0.0.<buyer> --method in_person
```
And a sale paid in cash, where `<nft-tx>` is the transaction that moved the NFT:
```bash
NETWORK=testnet node src/record/recordEvent.js sale 2 --seller 0.0.<seller> --buyer 0.0.<buyer> \
  --nft-tx <nft-tx> --payment off_chain --sold-for 300 --currency PEN --dry-run
```

### 9. Admin

```bash
NETWORK=testnet node src/token/adminToken.js pause --dry-run
```

```bash
NETWORK=testnet node src/token/adminToken.js pause                         # every transfer of every serial stops
```

```bash
NETWORK=testnet node src/token/adminToken.js unpause
```

```bash
NETWORK=testnet node src/token/adminToken.js fees --fallback-hbar 40 --dry-run
```

```bash
NETWORK=testnet node src/token/adminToken.js fees --fallback-hbar 40       # royalty stays 5%
```

```bash
NETWORK=testnet node src/token/adminToken.js burn 4 --reason "testnet check" --dry-run
```

```bash
NETWORK=testnet node src/token/adminToken.js burn 4 --reason "testnet check"   # Stone D, back in the Treasury
```
`burn` and `wipe` require `--reason`. It is public and permanent, so it must contain no personal data:
```
❌ Problems found:
   - --reason is required: it is recorded in the BURN event
```
`wipe` removes a serial from the account that holds it. For example, Stone C from the buyer:
```bash
NETWORK=testnet node src/token/adminToken.js wipe 3 --account 0.0.<buyer> --reason "testnet check" --dry-run
```

### 10. Check the results

The topic's events, decoded:

```bash
curl -s "https://testnet.mirrornode.hedera.com/api/v1/topics/<topic-id>/messages?limit=100" \
  | jq -r '.messages[].message | @base64d'
```

Who holds each serial:

```bash
curl -s "https://testnet.mirrornode.hedera.com/api/v1/tokens/<umina-token-id>/nfts" \
  | jq '.nfts[] | {serial_number, account_id, deleted}'
```
Or on HashScan: `https://hashscan.io/testnet/topic/<topic-id>` and `https://hashscan.io/testnet/token/<token-id>`.

### Mistakes the scripts catch

A mistyped option sends nothing:
```bash
NETWORK=testnet node src/token/createToken.js --dryrun
```
```
❌ Problems found:
   - Unknown option '--dryrun'. ...
```
A missing variable is named before anything is sent:
```bash
NETWORK=testnet node src/sale/sellOwnItem.js 1 25 --dry-run      # with BUYER_ID and BUYER_KEY not set yet
```
```
❌ Problems found:
   - BUYER_ID is not set
   - BUYER_KEY is not set
```

## Tokens

### `createToken.js`

Creates an NFT token class: its name, symbol and memo, the 5% royalty with the fallback fee, and the role keys. No metadata key, so NFT metadata can never change.

```
NETWORK=testnet node src/token/createToken.js [env-file] [--token umina|achala] [--dry-run]
```

| Argument / option | Meaning |
|---|---|
| `[env-file]` | The env file to read. Default: the network's own (`.env.testnet`). Its name must contain the network's name. |
| `--token umina\|achala` | The class to create (default `umina`). |
| `--dry-run` | Prints the token settings, without keys, and sends nothing. |

Needs: `OPERATOR_ID`, `TREASURY_ID`, `FALLBACK_FEE_HBAR` and the keys `OPERATOR_KEY`, `ADMIN_KEY`, `SUPPLY_KEY`, `FEE_SCHEDULE_KEY`, `PAUSE_KEY`, `WIPE_KEY` (and `TREASURY_KEY` when the treasury is not the operator). Prints the new token ID; save it as `UMINA_TOKEN_ID` or `ACHALA_TOKEN_ID`.

#### The two classes

Both classes have the same settings except these:

| | Umiña (`--token umina`, default) | Achala (`--token achala`) |
|---|---|---|
| Name | `Umiña` | `Achala` |
| Symbol | `UMINA` | `ACHALA` |
| Memo | `Umiña: Peruvian stones` | `Achala: Peruvian jewelry made of Umiña stones` |
| Save the ID as | `UMINA_TOKEN_ID` | `ACHALA_TOKEN_ID` |

#### What the token is created with

One `TokenCreateTransaction` sets all of the following. Only the public halves of the keys go on the token.

| Setting | Value | Why |
|---|---|---|
| Type | `NonFungibleUnique` | Each serial is one item: one stone or one piece of jewelry. |
| Supply type | `Infinite`, initial supply 0, decimals 0 | Serials exist only when `mintNFT.js` mints them; there is no cap. |
| Treasury | `TREASURY_ID` | New serials land here, and the royalty is paid here. |
| Auto-renew account | `TREASURY_ID` | Pays the token's renewal so it does not expire. The renewal period is the SDK default, 90 days: HashScan shows an expiry 90 days ahead, which moves forward at each renewal. Keep the Treasury funded, or the token can expire. |
| Admin key | public key of `ADMIN_KEY` | Can update or delete the token later. It must also sign the creation. |
| Supply key | public key of `SUPPLY_KEY` | Signs every mint and every `burn`. |
| Fee schedule key | public key of `FEE_SCHEDULE_KEY` | Signs `adminToken.js fees`. |
| Pause key | public key of `PAUSE_KEY` | Signs `adminToken.js pause` / `unpause`. |
| Wipe key | public key of `WIPE_KEY` | Signs `adminToken.js wipe`. |
| Metadata key | **none** | NFT metadata can never change. A key left off at creation can never be added (chain #1). |
| Freeze and KYC keys | none | Not used. |
| Custom fee | one royalty fee, see below | |
| Max transaction fee | 50 HBAR | The most the operator will pay for the creation. A token with custom fees costs about USD 2, charged in HBAR at the hour's rate. The SDK's default cap, 30 HBAR, is too low once HBAR is under about 6.7 cents: on 2026-11-10, at 6.54 cents, the network refused the creation with `INSUFFICIENT_TX_FEE` (fixed after tag `v0.2.0-testnet.1`). 50 HBAR covers USD 2 down to 4 cents. It is a ceiling: the network charges the actual fee. |

**The royalty.** 5/100 of the value exchanged for the NFT, paid to `TREASURY_ID` on each transfer that carries HBAR or a fungible token with the NFT. When nothing of value moves with the NFT (a gift, or a sale paid off chain), Hedera charges the **fallback fee** instead: `FALLBACK_FEE_HBAR` HBAR, paid by the receiver. The fallback fee should be about USD 3, converted on the day the token is created. Record the amount and the rate on chain #6, and replace it later with `adminToken.js fees` if the HBAR price moves. `FALLBACK_FEE_HBAR` must be a positive amount with at most 8 decimals, for example `38` or `37.5`.

#### Step by step

1. **Read the command line.** An unknown option, more than one env file, or a `--token` that is not `umina` or `achala` is refused here, before the env file is read.
2. **Choose the env file.** It is the network's own file (`.env.testnet`) or the one given. A file whose name does not contain the network's name is refused, so mainnet credentials are never sent to testnet or the other way round.
3. **Check the environment.** Every problem is listed at once:
   - `OPERATOR_ID` and `TREASURY_ID` must look like `0.0.1234`.
   - `FALLBACK_FEE_HBAR` must be set and positive.
   - `OPERATOR_KEY`, `ADMIN_KEY`, `SUPPLY_KEY`, `FEE_SCHEDULE_KEY`, `PAUSE_KEY` and `WIPE_KEY` must be ECDSA (secp256k1) private keys, as 64 hex characters (optionally with `0x`) or as DER. An ED25519 key is refused.
   - When `TREASURY_ID` is not `OPERATOR_ID`, `TREASURY_KEY` is required too, because the treasury must sign.
4. **Build the transaction** with the settings above.
5. **`--dry-run` stops here.** It prints the name, symbol, the variable to save the ID as, type, supply type, treasury, auto-renew account, royalty, fallback fee, memo, the role names, `metadataKey: none`, the max transaction fee and whether the treasury signs separately. It prints no keys and makes no network call.
6. **Connect** to the network as the operator (`OPERATOR_ID`, `OPERATOR_KEY`). The operator pays the fee.
7. **Sign and send.** The transaction is frozen and signed with `ADMIN_KEY` (and with `TREASURY_KEY` when the treasury is a separate account). The operator signs as payer when it executes.
8. **Wait for the receipt** and print the new token ID with `SAVE THIS ID IN .env.testnet AS: UMINA_TOKEN_ID` (or `ACHALA_TOKEN_ID`).

The script does not edit the env file: copy the ID into it yourself. Running it again creates **another** token; it does not check whether the variable already names one.

**If it fails,** it prints the error with the operator and treasury IDs. A failure before the receipt means no token was created. Common causes: the operator account has too little HBAR; a key in the env file does not belong to the account it is used for; or `INSUFFICIENT_TX_FEE`, when USD 2 in HBAR is more than the 50 HBAR cap (HBAR under 4 cents). The receipt in the error shows the network's rate (`exchangeRateInCents`), and the mirror node shows what was charged: a refused creation costs only the node fee, about 0.002 HBAR.

**Check it** on HashScan (`https://hashscan.io/testnet/token/<token-id>`) or the mirror node (`https://testnet.mirrornode.hedera.com/api/v1/tokens/<token-id>`): the custom fees, the keys and `metadata_key: null`.

Hedera: [Create a token](https://docs.hedera.com/native/tokens/define), [Custom token fees](https://docs.hedera.com/native/tokens/custom-fees).

### `adminToken.js`

Uses the token's admin keys. Each command is signed by its own key.

```
NETWORK=testnet node src/token/adminToken.js <command> [serial] [options] [--token umina|achala] [--dry-run]
```

| Command | Meaning | Signed by |
|---|---|---|
| `fees --fallback-hbar <hbar> [--royalty <percent>]` | Replaces the custom fees: the royalty (default 5%) and the fallback fee in HBAR. Use it when the HBAR price has moved the fallback fee away from about USD 3. | `FEE_SCHEDULE_KEY` |
| `pause` / `unpause` | Stops, or allows again, every transfer of every serial (a compliance hold). | `PAUSE_KEY` |
| `wipe <serial> --account <id> --reason <text>` | Removes a serial from the account that holds it; the serial is burned. | `WIPE_KEY` |
| `burn <serial> --reason <text>` | Burns a serial that is still in the Treasury. | `SUPPLY_KEY` |

| Option | Meaning |
|---|---|
| `--account <id>` | `wipe` only: the account that holds the serial. |
| `--reason <text>` | `wipe` and `burn`: why, at most 200 characters. It is recorded in the `BURN` event, which is public and permanent: no personal data. |
| `--fallback-hbar <hbar>`, `--royalty <percent>` | `fees` only. |
| `--token umina\|achala` | The token class (default `umina`). An Achala is one NFT: burning it burns the piece with the stones recorded in it. |

Hedera: [Update token custom fees](https://docs.hedera.com/native/tokens/update-fee-schedule), [Pause a token](https://docs.hedera.com/native/tokens/pause), [Unpause a token](https://docs.hedera.com/native/tokens/unpause), [Wipe a token](https://docs.hedera.com/native/tokens/wipe), [Burn a token](https://docs.hedera.com/native/tokens/burn).

### `associateToken.js`

Associates the Umiña token, or with `--token achala` the Achala token, with the merchant or buyer test account, so it can receive NFTs: needed before any sale, consignment or transfer to that account, unless it has free automatic association slots. A token already associated is skipped. On testnet only; in production the account does this in its own wallet.

```
NETWORK=testnet node src/token/associateToken.js <merchant|buyer> [--token umina|achala] [--dry-run]
```

| Argument / option | Meaning |
|---|---|
| `<merchant\|buyer>` | The account: `MERCHANT_ID`/`MERCHANT_KEY` or `BUYER_ID`/`BUYER_KEY`. Its key signs; UA pays. |
| `--token umina\|achala` | `umina` (default) associates the Umiña token; `achala` associates the Achala token. An account that takes both stones and jewelry runs it once for each. |

Hedera: [Associate tokens to an account](https://docs.hedera.com/native/tokens/associate).

### `unpinBurned.js`

Unpins from Pinata the IPFS files of burned NFTs that no existing NFT uses: the metadata file, the photos and the documents, and for an Achala each of its stones' photos and documents. A burned NFT's metadata stays on the mirror node, so its files can still be found after the burn. Run it after `adminToken.js burn` or `wipe`, and after any new mint that replaces the burned NFT, so files shared with the new mint are seen as in use.

```
NETWORK=testnet node src/pinata/unpinBurned.js [--dry-run]
```

- It reads every NFT of the Umiña and Achala tokens from the mirror node, burned ones included, and each one's metadata through the IPFS gateway.
- **A CID any existing NFT uses is kept.** A document pinned again for a new mint has the same CID as the old one, so it stays pinned.
- If the metadata of an existing NFT cannot be read, it stops and unpins nothing.
- **A burned NFT whose metadata cannot be read** is looked up in the account's pin list:
  - Not pinned: an earlier run unpinned it, and there is nothing to do.
  - Still pinned: the gateway failed, so its photos and documents are not known. Nothing of that NFT is unpinned, not even its metadata file, and the run ends with a non-zero exit naming it. Run the script again later to finish it.
- The metadata is read 2 files at a time, with a line per NFT: the public gateway takes seconds per file, so a minute or two for 30 NFTs.
- **The gateway's rate limit** (HTTP 429, too many requests) is waited out: the script waits as long as the gateway's `Retry-After` header says, or longer after each 429 in a row (10 s, 20 s, 40 s, at most 2 minutes), and gives up after 5 waits for one file. A 429 does not count as one of the 3 tries a failed read gets. Setting `IPFS_GATEWAY` to a dedicated gateway avoids the public one's limit.
- `--dry-run` lists the CIDs, with the NFTs that used them, and unpins nothing. It still reads the pin list for burned NFTs whose metadata cannot be read.
- A real run unpins each CID with one call, given up after 30 seconds. A CID the account does not pin (already unpinned, or pinned by another account) is reported and skipped.
- Needs `UMINA_TOKEN_ID`, `ACHALA_TOKEN_ID` and `PINATA_JWT`, with the `unpin` and `pinList` scopes. Nothing is sent to Hedera.

## Topics

### `createTopic.js`

Creates an HCS topic with a submit key (only the project can post) and an admin key (the topic can be updated or deleted later).

```
NETWORK=testnet node src/topic/createTopic.js <provenance|display> [env-file] [--force] [--dry-run]
```

| Argument / option | Meaning |
|---|---|
| `<provenance\|display>` | Which topic. Required, so a topic is never created without saying which. |
| `[env-file]` | As for `createToken.js`. |
| `--force` | Create a new topic even when the variable (`HCS_TOPIC_ID` or `HCS_DISPLAY_TOPIC_ID`) already names one that exists. |
| `--dry-run` | Checks the mirror node for an existing topic (as a real run does, unless `--force`), prints the topic settings, without keys, and sends nothing. |

Needs: `OPERATOR_ID`, `OPERATOR_KEY`, `HCS_SUBMIT_KEY`, `HCS_ADMIN_KEY`.

#### The two topics

| Kind | Memo | Save the ID as | Holds |
|---|---|---|---|
| `provenance` | `Umiña Achala provenance` | `HCS_TOPIC_ID` | Each item's history: `COMPLIANCE`, `MINT`, `ISSUED_TO_OWNER`, `SALE`, `TRANSFER`, `DELIVERED`, `BURN` (see [HCS Events](#hcs-events)). Every script that records or checks an event uses this topic. |
| `display` | `Umiña Achala display` | `HCS_DISPLAY_TOPIC_ID` | What the site shows and what is for sale (chain #10). No script posts to it yet. |

#### What the topic is created with

| Setting | Value | Why |
|---|---|---|
| Submit key | public key of `HCS_SUBMIT_KEY` | Only messages signed with this key are accepted, so nobody else can write to the history. |
| Admin key | public key of `HCS_ADMIN_KEY` | Can update or delete the topic later. It must also sign the creation. |
| Auto-renew account | `OPERATOR_ID` | Pays the topic's renewal so it does not expire. |

On mainnet each is a separate key. This testnet run uses separate keys too, generated with OpenSSL, to practise mainnet; see [create-hcs-topic.md](create-hcs-topic.md) for how to generate them in a format the scripts read. On testnet the operator key is also allowed (one key for every role). `--dry-run` shows whether each key is the same as the operator key.

#### Step by step

1. **Read the command line.** The kind (`provenance` or `display`) is required. An unknown option or more than two arguments is refused.
2. **Choose the env file**, as for `createToken.js`: the network's own, or a file whose name contains the network's name.
3. **Check the environment.** `OPERATOR_ID` must look like `0.0.1234`. `OPERATOR_KEY`, `HCS_SUBMIT_KEY` and `HCS_ADMIN_KEY` must be ECDSA private keys. Both topic keys are required, so a topic is never created that anyone could post to or that could not be managed later.
4. **Build the transaction** with the memo and the keys above.
5. **`--dry-run` stops here.** It prints the kind, memo, the variable to save the ID as, the auto-renew account, and whether each key is the operator key. No keys, no network.
6. **Refuse to replace a topic** (skipped with `--force`). It reads the mirror node: if `HCS_TOPIC_ID` (or `HCS_DISPLAY_TOPIC_ID`) already names a topic that exists and is not deleted, it stops and names that topic and its memo. A placeholder ID that does not exist is fine.
7. **Connect** as the operator, who pays.
8. **Sign and send.** The transaction is signed with `HCS_ADMIN_KEY`; the submit key does not sign the creation.
9. **Wait for the receipt** and print the new topic ID with `SAVE THIS ID IN .env.testnet AS: HCS_TOPIC_ID` (or `HCS_DISPLAY_TOPIC_ID`).

Copy the ID into the env file yourself. Keep `HCS_SUBMIT_KEY` in the env file afterwards: every script that records an event signs with it (see [Signing](#signing)).

A new provenance topic starts empty. Items minted on an older topic are not on it, so `mintNFT.js`, the sales scripts and `recordEvent.js` treat them as never minted. Start a new testnet run with a new token **and** a new topic, so the two match.

**Check it** on HashScan (`https://hashscan.io/testnet/topic/<topic-id>`) or the mirror node (`https://testnet.mirrornode.hedera.com/api/v1/topics/<topic-id>`): the memo, `submit_key` and `admin_key`.

Hedera: [Create a topic](https://docs.hedera.com/native/consensus/create-topic), [Submit a message](https://docs.hedera.com/native/consensus/submit-message).

## Minting

### `mintNFT.js`

Validates the metadata, makes the image versions, records `COMPLIANCE`, pins the images and the metadata to IPFS, mints, then records `MINT`. The code: `mintNFT.js` keeps that order; `prepare.js` does the checks (no network), `publish.js` pins and mints, and `umina.js` / `achala.js` hold what differs by class (`mintSteps`: attributes, `COMPLIANCE` fields, the `MINT` fields; [chain #34](https://github.com/umina-achala/umina-achala-chain/issues/34)).

```
NETWORK=testnet node src/mint/mintNFT.js <metadata-file | --form post-file> [--token umina|achala] [--out dir] [--force] [--dry-run | --images-only]
```

| Argument / option | Meaning |
|---|---|
| `<metadata-file>` | A metadata JSON file to mint. |
| `--form <post-file>` | A mint form post. The metadata file is generated from it (from the class's template) and then minted. Give either this or a metadata file. |
| `--out <dir>` | Where `--form` writes the generated metadata file and where the image versions go, in `<dir>/<umina_id>/` or `<dir>/<achala_id>/` (default `generated/`). |
| `--token umina\|achala` | The token class (default `umina`). An Achala carries its stones in its post; none is minted for it first. |
| `--force` | Mint even when the `umina_id` or `achala_id` already has a `MINT` on the topic. |
| `--images-only` | Makes the image versions and stops: no network, no pinning. |
| `--dry-run` | Checks the environment and the metadata and sends nothing; it still writes the generated metadata file. |

Needs: `OPERATOR_ID`, `OPERATOR_KEY`, `SUPPLY_KEY`, the token ID, `HCS_TOPIC_ID`, `PINATA_JWT`. `HCS_SUBMIT_KEY` is needed unless the topic's submit key is the operator key (see [Signing](#signing)). `--images-only` needs none of them. See [mint-nft-token.md](mint-nft-token.md).

#### The order: record, pin, mint, record

A mint writes to three places: HCS, IPFS (through Pinata) and the token. They happen in this order, so a failure never leaves a `MINT` event for an NFT that does not exist:

| # | Step | Writes to | If it fails |
|---|---|---|---|
| 1 | `COMPLIANCE` event | HCS | Nothing was pinned or minted. |
| 2 | Pin each image version and document | IPFS | The CIDs pinned so far are printed: unpin them in Pinata. The `COMPLIANCE` event stays on the topic. |
| 3 | Pin the metadata JSON | IPFS | As step 2. |
| 4 | Mint one serial whose metadata is `ipfs://<metadata CID>` | Token | As step 2. |
| 5 | `MINT` event | HCS | The NFT exists but has no `MINT`. The script prints the serial and the `ipfs://` URI so it can be recorded by hand. |

`COMPLIANCE` comes first because the metadata is immutable once pinned: its `compliance_proof_hcs` can only point to a message that already exists.

#### The input: a metadata file or a form post

- **Metadata file** (`NETWORK=testnet node src/mint/mintNFT.js <file>`): a HIP-412 JSON file with no `image` or `files` of its own. It names its photos and documents in input-only fields, each with a `file` (a path relative to the metadata file) and a `description`:
  - `main_image` (required): becomes `image`, and is not repeated in `files[]` ([chain #42](https://github.com/umina-achala/umina-achala-chain/issues/42)).
  - `images` (optional): up to 20 more photos ([chain #35](https://github.com/umina-achala/umina-achala-chain/issues/35); metadata is immutable, so add every photo at the mint).
  - `documents` (optional): receipts, permits and 3D scans, `.pdf` or `.glb`.
  - An Achala's `properties.uminas`: one entry per stone, each a stone post with its own `properties` (from `umina_id` on, as an Umiña's), `attributes`, `main_image`, `images` and `documents`. A group of small stones of one type is one entry with `count` (2 or more) and `total_carats`. `properties.mounting_materials` lists what the stones are set in, as free text (`gold`, `silver`, `macramé`), each with optional `fineness`, `weight_g` and `document` (an invoice, which must be one of the Achala's `documents`).
- **Form post** (`--form <post-file>`): a JSON file standing in for the mint form. The script copies the class's template (`json/umina-template.json` or `json/achala-template.json`), fills it from the post, and writes it to `<out>/<umina_id>.json` or `<out>/<achala_id>.json` (default `generated/`):
  - `description` and `creator` go to the top level (`creator` stays the template's, Umiña Achala, unless the post sets it to the seller or artisan).
  - The post has **no `name`**: the mint builds it from the type and the item's ID ("Opal · UMINA-2026-OP-01", "Pendant, chrysocolla in silver · ACHALA-2026-PE-01"; a stone of an Achala "Opal", or "Chrysocolla × 12" for a group) and refuses a post or metadata file that types one, as `validateMetadata.js` does ([chain #38](https://github.com/umina-achala/umina-achala-chain/issues/38)).
  - `attributes` (a map) becomes `attributes` pairs.
  - Every other field goes under `properties`.
  - Upload paths are made absolute, and empty fields (`null` or `""`) are removed, so a missing compliance field fails validation instead of passing as an empty string.

  The generated file is written even on `--dry-run`, so it can be read before minting.

The item's ID decides the class and must match `--token`: `properties.umina_id`, `UMINA-YYYY-XX-NN` (e.g. `UMINA-2026-CH-03`), for an Umiña; `properties.achala_id`, `ACHALA-YYYY-XX-NN` (e.g. `ACHALA-2026-RI-01`), for an Achala. Each stone of an Achala keeps its own `umina_id`, once per piece. Metadata of the other class is refused, with a hint to give `--token`.

#### The photos

Each photo is checked from its file header before anything is written:

- JPEG, PNG or WebP only, by the real type and not the extension. GIF, HEIC (iPhone) and RAW are refused; export iPhone photos as JPEG.
- At most 25 MB and about 100 megapixels.
- Each photo listed once.

Then each photo becomes **one file** in `generated/<umina_id>/` or `generated/<achala_id>/` (an Achala's stones in `generated/<achala_id>/<umina_id>/`), `01` for `main_image` and `02`, `03`, ... for `images` ([chain #42](https://github.com/umina-achala/umina-achala-chain/issues/42)). Each is turned upright from its EXIF orientation, fitted inside 1600 px on its long side (never enlarged) and written **without any metadata**, so no EXIF or GPS location of a mine reaches IPFS:

| Photo | File | Format |
|---|---|---|
| With transparency (a cut-out) | `<nn>.png` | PNG with a reduced palette, quality 90: slightly lossy, the transparency kept, so a wallet shows it on its own theme. About a quarter of a lossless PNG (gold A: 827 KB instead of 4 MB). |
| Without transparency | `<nn>.jpg` | JPEG, quality 82. For a piece photographed on a background. |

The sizes and qualities are in `config/umina-achala.js` (`images`). The SHA-256 of each file is computed. Running again overwrites the files.

#### The pinned metadata

What is pinned is the metadata with:

- `main_image`, `images` and `documents` removed.
- `image` = `ipfs://<CID of 01.png>` (or `01.jpg`), and `type` its MIME type. Wallets and marketplaces show `image`.
- Each `properties.certifications[].document` = the `ipfs://` URI of that report, which must be one of the `documents` ([chain #38](https://github.com/umina-achala/umina-achala-chain/issues/38)).
- `files[]`: one entry per photo in `images` (`uri`, `type`, `checksum` (its SHA-256), `metadata.description`), then one per document. The main photo is only in `image`, so a wallet that shows `image` and the images in `files[]` (HashPack does) shows each photo once; no entry has `is_default_file` ([chain #42](https://github.com/umina-achala/umina-achala-chain/issues/42)). The web site and the app resize what they need, so no thumbnails are made.
- `properties.compliance_proof_hcs` = the `COMPLIANCE` transaction ID, and `properties.hcs_compliance_topic` = `HCS_TOPIC_ID`.
- `name`, built from the type and the item's ID ([chain #38](https://github.com/umina-achala/umina-achala-chain/issues/38)).
- An Achala's stones each get the same: their own `name`, `image`, `type` and `files` (photos and documents), certificate links and attributes. A mounting material's `document` becomes the `ipfs://` URI of its invoice.
- The attributes wallets show, written from the data, replacing any hand-written ones with the same `trait_type`:
  - Umiña: `Stone Type`, `Materials` and `Form`, from `schema/stone-types.json`; with `certifications`, `Certified by` (the issuers) and `Certified grade` (from a certificate covering quality; with two, each grade names its issuer) ([chain #38](https://github.com/umina-achala/umina-achala-chain/issues/38)).
  - Achala: `Piece Type`, `Mounting` (each material with its fineness, "Gold 18k"), `Stones` (each stone's name) and `Artisan`; each of its stones gets an Umiña's, and a group also `Count` and `Total Weight`.

Each file is pinned to Pinata (`pinFileToIPFS`) under the name `<item ID>-<file name>`, and the same file listed twice is pinned once. The metadata is pinned with `pinJSONToIPFS` under the name of the item's ID. `PINATA_JWT` needs both permissions.

#### Step by step

1. **Read the command line.** One of a metadata file or `--form` is required, not both. `--dry-run` and `--images-only` cannot be combined.
2. **Check the environment** (skipped by `--images-only`). `OPERATOR_ID`, the token ID (`UMINA_TOKEN_ID` or `ACHALA_TOKEN_ID`) and `HCS_TOPIC_ID` must look like `0.0.1234`. `OPERATOR_KEY` and `SUPPLY_KEY` must be ECDSA keys. `PINATA_JWT` must be set. `HCS_SUBMIT_KEY`, if set, must be an ECDSA key.
3. **Generate the metadata file** from `--form`, if given.
4. **Check the metadata**, listing every problem at once:
   - the photo and document entries;
   - that every file exists (and that `testnet/`, which is git-ignored, exists when files point into it);
   - the item's ID against the class, and for an Achala each `umina_id` once;
   - each photo's header;
   - the schema (`schema/hip412-umina-schema.json` or `schema/hip412-achala-schema.json`), with placeholder `ipfs://pending` URIs since nothing has a CID yet;
   - what a schema cannot check: stone types against the list (not deprecated, not a fossil, exactly one `host` in `materials`), and the check digits of `vendor_ruc` and `reinfo_id`, for an Umiña and for each stone of an Achala.
5. **`--dry-run` stops here.** It lists the image files it would make and the documents it would pin. Nothing is written except the generated metadata file, and nothing is sent.
6. **Make the image files** into the item's folder in `generated/`, one per photo.
7. **`--images-only` stops here.** It lists what it would pin, prints the metadata it would pin (CIDs pending), and names the token and topic it would use. It needs no credentials and touches no network.
8. **Read the provenance topic** from the mirror node. It stops if the topic does not exist or is deleted. It stops if the item's `umina_id` or `achala_id` already has a `MINT` event, naming that event's sequence number and serials; `--force` mints it again anyway. An Achala's stones are not checked against Umiña NFTs or other Achalas: the maker of a piece is responsible for its stones.
9. **Connect** as the operator.
10. **Record `COMPLIANCE`** in the provenance topic and wait for its receipt. An Achala gets one, for the piece.
11. **Pin** each photo's file and each document (an Achala's and each of its stones'), then the metadata JSON.
12. **Mint.** A `TokenMintTransaction` on the class's token, with one metadata entry, the bytes of `ipfs://<metadata CID>`, signed with `SUPPLY_KEY`. The operator pays. The receipt gives the new serial: serials count up from 1 in each token, and the token's treasury holds the new NFT.
13. **Record `MINT`** with the serial, `ref` = the mint transaction ID, and `ipfs_cid` = the metadata CID. It names the item by `umina_id` or `achala_id`; an Achala's `MINT` does not list its stones, which are in its metadata.
14. **Print a table:** the item's ID, `event`, `actor_id`, `ipfs_cid`, `hcs_tx_id` and the time.

#### Minting on testnet with the sample posts

- `testnet/chrysocolla_a.json` mints `UMINA-2026-CH-99` from `chrysocolla_a1.jpg` (main image) and `chrysocolla_a1.png`–`a3.png` (three views, transparent), with `chrysocolla_a_store-receipt.pdf` and `chrysocolla_a_mining-permit.pdf`, all beside the post. `testnet/` is a symlink to the `umina-achala-testnet` repo, which holds every testnet post, image and document; it is git-ignored here, and its README has the naming convention.
- To mint a second stone, copy the post and change its `umina_id` (e.g. `UMINA-2026-CH-98`). The same `umina_id` again is refused without `--force`, and minting it again with `--force` gives one `umina_id` two serials. To remint a stone, burn or wipe the old serial first.
- `testnet/achala_a.json` mints `ACHALA-2026-PE-99`, a pendant whose `uminas` holds one chrysocolla, set in silver. It needs no Umiña minted first.

**Check it** on HashScan (`https://hashscan.io/testnet/token/<token-id>/<serial>`), on the mirror node (`/api/v1/tokens/<token-id>/nfts/<serial>`: the `metadata` field is the base64 of `ipfs://<CID>`), and on any IPFS gateway (`https://gateway.pinata.cloud/ipfs/<CID>`).

Hedera: [Mint a token](https://docs.hedera.com/native/tokens/mint), [Submit a message](https://docs.hedera.com/native/consensus/submit-message).

## HCS Events

Every record the scripts make is one JSON message on the provenance topic (`HCS_TOPIC_ID`). The topic is the item's history: the scripts read it back from the mirror node before they act, for example to find a serial's item ID, to refuse a second `MINT`, or to see whether a serial is burned.

### The envelope

Every event starts with the same fields (chain #10), followed by the event's own:

| Field | Meaning |
|---|---|
| `event` | The event type, e.g. `MINT`. |
| `schema_version` | `1`. Bumped when an event's shape changes. |
| `umina_id` or `achala_id` | The item's ID, in the field its prefix names: `umina_id` for `UMINA-...`, `achala_id` for `ACHALA-...`, when there is one. |
| `token_id` | The token, `0.0.1234`. |
| `serials` | The serials, as strings. Empty for `COMPLIANCE`, which comes before the mint. |
| `actor_id` | The account that recorded it: the operator. |
| `occurred_at` | When it happened, UTC to the second, e.g. `2026-11-10T14:00:00Z`. |
| `ref` | The related Hedera transaction ID, when there is one (the mint, the transfer). |

A message must fit in one HCS message, **1024 bytes** of JSON. A larger event is refused before anything is sent.

### The events

| Event | Recorded by | Its own fields |
|---|---|---|
| `COMPLIANCE` | `mintNFT.js`, before pinning | Umiña: `stone_type`, `vendor_ruc`, `mining_concession`, `reinfo_id`, `hs_code`, and `certifications` (`issuer`, `report_no` of each) when the stone has any ([chain #38](https://github.com/umina-achala/umina-achala-chain/issues/38)). Achala: one for the piece, with `piece_type`, `artisan_rna`, `vendor_ruc`, `hs_code` and `stone_count`; its stones get no `COMPLIANCE` of their own, their data is in the Achala's metadata. |
| `MINT` | `mintNFT.js`, after the mint | `ipfs_cid` (the metadata). `ref` is the mint transaction. |
| `ISSUED_TO_OWNER` | `consignToMerchant.js` | `to_id` (the merchant) and `allowance_ref` (the allowance transaction). `ref` is the transfer to the merchant. |
| `SALE` | `sellOwnItem.js`, `sellConsigned.js`, `recordEvent.js sale` | `seller_id`, `buyer_id`, `payment` (`on_chain` or `off_chain`) and the price (`sold_for`). `ref` is the transfer. |
| `TRANSFER` | `endConsignment.js` | `from_id` (the merchant), `to_id` (the Treasury), `reason: "consignment_ended"`. `ref` is the return transfer. |
| `DELIVERED` | `recordEvent.js delivered` | The method, the time, and the proof (`signed` or `none`). `ref` is the sale. |
| `BURN` | `adminToken.js wipe` and `burn` | `reason`, `method` (`wipe` or `burn`), and for wipe `from_id`. `ref` is the wipe or burn. |

An Achala's events are about the one NFT, like an Umiña's: none lists its stones.

How the scripts read them:

- **Minted:** a `MINT` with that `umina_id` or `achala_id` (and for a serial, that token and serial).
- **Item ID of a serial:** from its `MINT`.
- **Burned:** a `BURN` that names that token and serial.

### The display topic

What UA has for sale on its site is on a second topic, the display topic (`HCS_DISPLAY_TOPIC_ID`), with the same envelope and the same submit key ([chain #10](https://github.com/umina-achala/umina-achala-chain/issues/10), [chain #43](https://github.com/umina-achala/umina-achala-chain/issues/43)). See [Listing](#listing).

| Event | Recorded by | Its own fields |
|---|---|---|
| `LISTED` | `displayEvent.js listed` | `price` (text, HBAR, written the short way: `50.5`) and `currency` (`HBAR`). A new `LISTED` changes the price. |
| `UNLISTED` | `displayEvent.js unlisted`; after a sale, `sellOwnItem.js` and the sale backend (reason `sold`) | `reason`, when given. |

- **Listed:** the item's latest `LISTED` or `UNLISTED`, among those made **after the NFT last arrived in the Treasury**, is a `LISTED`. The arrival is the latest transaction on the mirror node that moved the NFT into the Treasury (its mint, or its return). So an item sold and returned is not listed by its old `LISTED`: it is listed again by hand.
- `DISPLAYED` and `HIDDEN` are planned, not built: in Phase 2B, listed means shown.

### Signing

The topic only accepts messages signed with its submit key. Each message is a `TopicMessageSubmitTransaction`, paid for and signed by the operator. When `HCS_SUBMIT_KEY` is set, it also signs.

- When the topic's submit key **is** the operator key, the operator's signature is enough and `HCS_SUBMIT_KEY` may be left empty.
- When it is a **different** key, `HCS_SUBMIT_KEY` must be set, or every event is rejected with `INVALID_SIGNATURE`. In `mintNFT.js` that happens at `COMPLIANCE`, before anything is pinned or minted.

Simplest on testnet: set `HCS_SUBMIT_KEY` to the same value as when the topic was created and leave it there.

Each submission waits for its receipt, so a message rejected at consensus (a wrong signature, a deleted or expired topic) is reported as a failure, not as a record. The script prints the transaction ID of each message it records.

### Reading the topic

- The mirror node lists the messages, oldest first, base64 encoded: `https://testnet.mirrornode.hedera.com/api/v1/topics/<topic-id>/messages`. The scripts decode them and skip anything that is not a JSON object.
- HashScan shows them decoded: `https://hashscan.io/testnet/topic/<topic-id>`.

The mirror node can be a few seconds behind consensus. A script run straight after another may not see the event just recorded yet; wait a few seconds and run it again.

## Listing

### `displayEvent.js`

Records what UA has for sale on its site, and at what price, on the display topic ([chain #43](https://github.com/umina-achala/umina-achala-chain/issues/43)). The site's catalog (`buildCatalog.js`, [below](#catalog)) lists an item only while it is listed. It never moves an NFT or HBAR. Phase 2B: only items the Treasury holds, no consignment.

```
NETWORK=testnet node src/display/displayEvent.js listed <serial> --price <hbar> [--token umina|achala] [--dry-run]
```

```
NETWORK=testnet node src/display/displayEvent.js unlisted <serial> [--reason <text>] [--token umina|achala] [--dry-run]
```

```
NETWORK=testnet node src/display/displayEvent.js status [--token umina|achala]
```

| Option | Meaning |
|---|---|
| `listed <serial>` | List the item, or change its price. One item per run. |
| `--price <hbar>` | The asking price in HBAR, positive, at most 8 decimals. Required with `listed`. |
| `unlisted <serial>` | Take the item off the site without a sale. |
| `--reason <text>` | Why, at most 200 characters. Public and permanent: no personal data. |
| `status` | Every item the Treasury holds, whether it is listed and at what price. Sends nothing, and needs no operator key. |
| `--token umina\|achala` | The token class; default `umina` (`status`: both). |

Checks before anything is sent, also on `--dry-run`:

- The item has a `MINT` on the provenance topic; the event's `umina_id` or `achala_id` comes from it. An Achala is listed as one item at one price.
- The NFT exists on the mirror node. For `listed`, the Treasury holds it now and it is not burned. `unlisted` only clears a listing, so it also works for an item already sold: after a sale whose `UNLISTED` failed, `unlisted <serial> --reason sold` posts it.
- `listed` at the same price as now is refused (nothing would change); `unlisted` of an item that is not listed is refused.

Example: list agate A (Umiña serial 15) and the gold Achala G (Achala serial 5), change a price, take one off, and check:
```bash
NETWORK=testnet node src/display/displayEvent.js status
```

```bash
NETWORK=testnet node src/display/displayEvent.js listed 15 --price 50 --dry-run
```

```bash
NETWORK=testnet node src/display/displayEvent.js listed 15 --price 50
```

```bash
NETWORK=testnet node src/display/displayEvent.js listed 5 --price 120 --token achala
```

```bash
NETWORK=testnet node src/display/displayEvent.js listed 15 --price 45          # new price
```

```bash
NETWORK=testnet node src/display/displayEvent.js unlisted 15 --reason "Photo retake"
```

```bash
NETWORK=testnet node src/display/displayEvent.js status
```

Needs `OPERATOR_ID`, `OPERATOR_KEY`, `TREASURY_ID`, `UMINA_TOKEN_ID`, `ACHALA_TOKEN_ID`, `HCS_TOPIC_ID`, `HCS_DISPLAY_TOPIC_ID` and, when the topic's submit key is not the operator key, `HCS_SUBMIT_KEY`. Each event costs about USD 0.001, paid by the operator.

## Catalog

### `buildCatalog.js`

Builds the site's catalog, `catalog.json`, from the chain and IPFS ([chain #44](https://github.com/umina-achala/umina-achala-chain/issues/44)). It is a cache: never edited by hand, and it can be deleted and rebuilt at any time. Run it by hand after a mint, a listing change or a sale, then publish the file ([web #89](https://github.com/umina-achala/umina-achala-web/issues/89)). It only reads: nothing is sent to Hedera, and it needs no key.

```
NETWORK=testnet node src/catalog/buildCatalog.js <out-dir> [--dry-run]
```

| Option | Meaning |
|---|---|
| `<out-dir>` | The folder for `catalog.json` and `media/`, e.g. `../umina-achala-web/frontend/public/data` for the site in development. |
| `--dry-run` | Print what would be in the catalog and how many files it would read, and write nothing. |

**What is in it: only what UA has for sale** (Phase 2B: the Treasury). No sold items and no "Sold" badge. An NFT is in the catalog when:

- it is not burned or wiped;
- the Treasury holds it;
- it has a `MINT` on the provenance topic;
- its latest display event since it last arrived in the Treasury is `LISTED`, which gives the price. An item sold and returned is listed again by hand.

The same holds for an Umiña and an Achala: each is one NFT, and an Achala's stones are in its metadata. The run prints what is in, and what is left out with the reason.

**Metadata** is read through the IPFS gateway, Pinata's public one by default (`IPFS_GATEWAY` in the env file changes it), tried 3 times. A CID already in the previous `catalog.json` in `<out-dir>` is not read again: an IPFS file never changes. Each file is checked against its schema; an item whose metadata is not valid is left out, with a warning.

**Copies of the files** go under `<out-dir>/media/<cid>/`, so the site never loads a file from the IPFS gateway on a visit:

| File in the metadata | Copies |
|---|---|
| A photo (`image`, and each `image/*` file; an Achala's and each of its stones') | `thumb.webp` (fitted inside 400 px) for the cards, `display.webp` (1080 px) for the detail view; transparency kept |
| A 3D model (`model/gltf-binary`) | `model.glb`, unchanged |
| A PDF document (`application/pdf`) | `document.pdf`, unchanged |

Each file is read through the gateway once: a copy already on disk is not read again. A file that cannot be read gets no copy, with a warning; the build goes on and the site loads that one file through the gateway. The run ends with the total size of `media/`; the 3D models are the largest files (a few MB each).

**Failures:** if the mirror node or the gateway fails, the build stops and the old catalog stays. The file is written to `catalog.json.tmp`, then renamed.

**The file** (`schema/catalog-schema.json`, copied to umina-achala-web):

| Field | Holds |
|---|---|
| `schema_version`, `network`, `built_at` | `2`, `testnet`, when it was built |
| `source` | The mirror node, gateway, token and topic IDs, the Treasury, and the last sequence number read from each topic |
| `items[]` | Sorted by kind (`umina`, then `achala`) and serial |
| `items[].kind`, `item_id`, `token_id`, `serial` | The item; `item_id` is the `umina_id` or `achala_id` of its `MINT` |
| `items[].metadata_cid`, `metadata` | Its HIP-412 metadata, as pinned; an Achala's stones are in `metadata.properties.uminas` |
| `items[].price` | `amount`, `currency` (HBAR), `listed_seq` and `listed_at` of its `LISTED` |
| `items[].events[]` | Its provenance events (`seq`, `consensus_timestamp`, `event`): the `COMPLIANCE` before its `MINT`, and the events naming its token and serial |
| `media` | Each copied file's `ipfs://` URI to its copies, relative to `catalog.json`: `{ thumb, display }` for a photo, `{ file }` for a model or document |

Two builds with no change on the chain differ only in `built_at`.

Example, after listing agate A and Achala G (above):
```bash
NETWORK=testnet node src/catalog/buildCatalog.js ../umina-achala-web/frontend/public/data --dry-run
```

```bash
NETWORK=testnet node src/catalog/buildCatalog.js ../umina-achala-web/frontend/public/data
```

Needs `TREASURY_ID`, `UMINA_TOKEN_ID`, `ACHALA_TOKEN_ID`, `HCS_TOPIC_ID` and `HCS_DISPLAY_TOPIC_ID`. Costs nothing.

## Sales

### `sellOwnItem.js`

Sells an item UA holds itself, straight from the Treasury, in one transfer: the buyer pays UA and the NFT goes to the buyer (one NFT, an Umiña or an Achala). Records `SALE` on the provenance topic, then posts `UNLISTED` (reason `sold`) on the display topic, so the item leaves the site's catalog. A sale on the website ends the same way: the sale backend uses the same code (see [The sale backend](#the-sale-backend)). If either message fails after the sale has settled, the script says how to record it by hand.

```
NETWORK=testnet node src/sale/sellOwnItem.js <serial> <price-hbar> [--token umina|achala] [--dry-run]
```

| Argument / option | Meaning |
|---|---|
| `<serial>` | The NFT serial, held by the Treasury. |
| `<price-hbar>` | The price in HBAR. |
| `--token umina\|achala` | The token class (default `umina`). |
| `--dry-run` | Make every check and show the sale; send nothing. |

The provenance topic and the holders (mirror node) are read first, also on `--dry-run`: a serial with no `MINT`, a burned one, or one the Treasury no longer holds is refused before anything is sent. The `MINT` gives the item's ID for `SALE` and `UNLISTED`.

Then the listing and the buyer are checked, also on `--dry-run`:

- **Listing (a warning, the sale can go ahead).** The script warns when the item is not listed on the site, or is listed at another price than the one given. An item that was not listed gets `SALE` but no `UNLISTED`. The website's sale backend is stricter: it sells only listed items, at the listed price.
- **Buyer (refused, nothing is sent).** The buyer's account must exist, have associated the token (`associateToken.js buyer [--token achala]`), and hold at least the price in HBAR. UA pays the network fee, so the buyer needs only the price.

Needs: `OPERATOR_ID`, `OPERATOR_KEY`, `TREASURY_ID`, the token ID, `HCS_TOPIC_ID`, `HCS_DISPLAY_TOPIC_ID`, `BUYER_ID`, `BUYER_KEY`.

Hedera: [Transfer tokens](https://docs.hedera.com/native/tokens/transfer), [Get NFT info](https://docs.hedera.com/native/tokens/get-nft-info).

### The sale backend

A sale on the website goes through a small Node service, `umina-achala-server` (a separate repository; its README has the endpoints, the configuration and how to run it). It installs this repository as a dependency and uses the same sale code as `sellOwnItem.js`:

1. `POST /api/sale/prepare`: checks the item is listed (the price comes from the display topic), held by the Treasury, not being bought, and that the buyer's account can receive it. Builds the one transfer with UA as payer and a 2-minute validity window, and signs it as UA (and the Treasury).
2. The buyer signs in their wallet.
3. `POST /api/sale/submit`: takes only the buyer's signature, adds it to the transaction it built, checks it, and submits. Then it records `SALE`, posts `UNLISTED` (reason `sold`), and rebuilds the catalog.

It also watches the display topic and rebuilds the catalog whenever a new `LISTED` or `UNLISTED` appears, so a sale from the command line or a listing changed by hand reaches the site within about a minute.

The modules it uses are listed in this repository's `package.json` (`exports`), and `umina-achala-chain/sdk` gives it the same copy of the Hedera SDK.

### Running the sale backend

The sale backend is a plain Node process that runs **on the web server**, next to the site. pm2 keeps it running, and Nginx sends the site's `/api/` path to it, so the site and the API share one origin.

- **One process.** Pending sales and the catalog queue live in memory, so it runs as a single instance (pm2 fork mode), restarted by pm2 if it stops.
- **Local only.** It listens on `127.0.0.1` (port `8787` unless `PORT` says otherwise). Only Nginx reaches it.
- **Testnet only for now.** It refuses to start on another network, or when a variable is missing or wrong, and prints why.
- **Keys stay on the server.** They are in an env file outside the repository, readable only by the account that runs the service (`chmod 600`), whose name contains `testnet`. The pm2 config passes its path in `UMINA_ACHALA_ENV_FILE`.
- **It writes the catalog in place.** `CATALOG_DIR` in the env file is the live site's data folder (it must exist). The service rebuilds `catalog.json` there once at start, after each sale on the site, and within about a minute of each new display topic message. Nothing needs to be copied to the server.
- **The command line can run there too.** With this repository cloned on the same server and the same env file, listings, mints and manual catalog builds also happen next to the site. A listing made from any computer still reaches the site, since it is a message on the chain that the service reads.

The env file needs `OPERATOR_ID`, `OPERATOR_KEY`, `TREASURY_ID` (and `TREASURY_KEY` when the Treasury is not the operator), `UMINA_TOKEN_ID`, `ACHALA_TOKEN_ID`, `HCS_TOPIC_ID`, `HCS_DISPLAY_TOPIC_ID` (and `HCS_SUBMIT_KEY` when the topics have a submit key that is not the operator key), and `CATALOG_DIR`. Copy only these: the backend needs no buyer, supply or admin key. `CATALOG_DIR` is a path on the server, not the one in a development env file.

At start the backend reads both topics from the mirror node and refuses to start when it could not post to them (a submit key it does not have, or a topic that is gone), naming the topic. Without that check, a missing `HCS_SUBMIT_KEY` would show only after a sale had settled, when its `SALE` and `UNLISTED` fail with `INVALID_SIGNATURE`. If the mirror node does not answer at start, it only warns and starts.

**First install**, on the server. Get the service:

```
git clone https://github.com/umina-achala/umina-achala-server.git
```

From its folder, install the exact dependencies, including this repository at the release tag pinned in its `package.json`:

```
npm ci
```

Start it under pm2 with the env file:

```
UMINA_ACHALA_ENV_FILE=<path-to-testnet-env-file> pm2 start ecosystem.config.cjs
```

Save the process list, so pm2 starts it again after a reboot:

```
pm2 save
```

Then register pm2 itself to start at boot (it prints one `sudo` command to run):

```
pm2 startup
```

**Nginx.** In the site's server block, send `/api/` to the service:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8787;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    add_header Cache-Control "no-store" always;
}
```

- No trailing slash on `proxy_pass`, so the path arrives unchanged (`/api/sale/prepare`), as the service's routes expect. With a slash, Nginx strips `/api/` and every call is a 404.
- `X-Forwarded-For` gives the service the visitor's IP, which its rate limit counts per visitor. The service trusts only a proxy on its own machine, so a header a visitor sends cannot change it. Without this line, every visitor shares Nginx's address and one limit.
- `Cache-Control: no-store` keeps sale and health replies out of every cache, errors included.
- `Host` and `X-Forwarded-Proto` are not used by the service today; they keep its logs and any later redirect correct.

Check the configuration, then reload Nginx:

```
sudo nginx -t
```

```
sudo systemctl reload nginx
```

**Check that it runs.** The health check answers with the network, the pending sales and the catalog's state:

```
curl -s 127.0.0.1:8787/api/health
```

The log shows the first catalog build and each later one:

```
pm2 logs umina-achala-sale
```

**Update it** to a new release. From its folder, get the new code:

```
git pull
```

Install what it now pins:

```
npm ci
```

Restart it:

```
pm2 restart umina-achala-sale
```

A pending sale does not survive a restart: the buyer gets an expired sale and starts again. When this repository gets a new release, update the service's pinned tag in the same step, so the command line and the service run the same sale code.

### Running it locally

To test sales on a development computer, run the service there under pm2, next to the website's dev server. The website's Vite config already sends `/api` to `127.0.0.1:8787`, so no Nginx is needed.

- **Env file.** The command line's testnet env file can be used as is, with `CATALOG_DIR` set to the website's dev data folder (`frontend/public/data` in the website repository). The service writes `catalog.json` there, and the dev server serves it on the next page load.
- **Repositories side by side.** Clone the service next to this repository and the website, then run `npm ci` in its folder.

From the service's folder, start it with that env file:

```
UMINA_ACHALA_ENV_FILE=<path-to-testnet-env-file> pm2 start ecosystem.config.cjs
```

Save the process list, so `pm2 restart` finds it later:

```
pm2 save
```

From the website's folder, start the dev server:

```
npm run dev
```

Check the service the same way as on the server (`curl -s 127.0.0.1:8787/api/health` and `pm2 logs umina-achala-sale`). Its log shows a catalog build at start, and one within about a minute of each listing change, so `buildCatalog.js` does not need to be run by hand while it is up.

**When `pm2 restart` says the process is not found.** pm2's process list is empty, for example after a reboot on a computer where `pm2 save` and `pm2 startup` were not run. Check the list:

```
pm2 ls
```

If `umina-achala-sale` is not in it, start it again with the `pm2 start` command above, then `pm2 save`.

**Testing on an Android phone.** Connect the phone by USB with USB debugging on, and check that it shows as `device`:

```
adb devices
```

Forward the phone's port 5173 to the computer's dev server:

```
adb reverse tcp:5173 tcp:5173
```

On the phone, open `http://localhost:5173` in the browser. Use `localhost`, not the computer's network address: the forward only covers `localhost`. The phone reaches the sale service through the dev server's `/api` proxy, so port 8787 needs no forward. Run `adb reverse` again after the phone is unplugged or the adb server restarts. If the phone cannot connect, check that the dev server is running: the forward succeeds even when nothing is listening on the computer's side.

### `recordEvent.js`

Records a `SALE` or `DELIVERED` event for something that already happened, after checking it against the ledger. It never moves an NFT or HBAR.

```
NETWORK=testnet node src/record/recordEvent.js sale <serial> --seller <id> --buyer <id>
  --nft-tx <tx-id> --payment <on_chain|off_chain> [--payment-tx <tx-id>]
  [--sold-for <amount> [--currency <code>]] [--item-id <id>]
  [--token umina|achala] [--dry-run]
```

```
NETWORK=testnet node src/record/recordEvent.js delivered <serial> --buyer <id>
  [--method in_person] [--delivered-at <date-time>] [--proof <file>]
  [--item-id <id>] [--token umina|achala] [--dry-run]
```

| Option | Meaning |
|---|---|
| `--seller <id>`, `--buyer <id>` | The accounts. |
| `--nft-tx <tx-id>` | `sale`: the transaction that moved the NFT from the seller to the buyer. |
| `--payment on_chain\|off_chain` | `sale`: paid on Hedera, or in cash, bank or card. |
| `--payment-tx <tx-id>` | `sale`, `on_chain`: the payment, when it was a separate transaction. |
| `--sold-for <amount>`, `--currency <code>` | `sale`: the price. Checked against the payment when on chain; recorded as stated when off chain. |
| `--method in_person` | `delivered`: how it was delivered. |
| `--delivered-at <date-time>` | `delivered`: when. |
| `--proof <file>` | `delivered`: a JSON file with the delivery message signed by the buyer's key (optional). |
| `--item-id <id>` | The item's `umina_id` or `achala_id`. It is taken from the serial's `MINT`; when given, it must match. |
| `--token umina\|achala` | The token class (default `umina`). An Achala is one NFT, recorded like an Umiña. |

## Consignment

See [consignment.md](consignment.md) for the flow and the 70 / 30 split.

Every consignment script takes `--token umina|achala`. An Achala is one NFT, consigned, sold and returned like an Umiña, with one allowance and one event. Each script takes the item's ID from the serial's `MINT`, refuses a serial with no `MINT` or a burned one, and checks on the mirror node that the NFT is where it should be, also on `--dry-run`.

### `consignToMerchant.js`

Consigns an Umiña or an Achala to the merchant: the merchant associates the token, the Treasury sends the NFT, the merchant gives UA an NFT allowance on it, and one `ISSUED_TO_OWNER` is recorded.

```
NETWORK=testnet node src/consignment/consignToMerchant.js <serial> [--token umina|achala] [--dry-run]
```

| Argument / option | Meaning |
|---|---|
| `<serial>` | The NFT serial in the class's token, held by the Treasury. |
| `--token umina\|achala` | The token class (default `umina`). |

Hedera: [Approve an allowance](https://docs.hedera.com/native/accounts/approve-allowance), [Transfer tokens](https://docs.hedera.com/native/tokens/transfer).

### `sellConsigned.js`

Sells a consigned Umiña or Achala in one transfer: the buyer pays once, the merchant ends with 70% and UA with 30% after the royalty, and UA moves the NFT with the merchant's allowance. Records one `SALE`. The buyer must have associated the token (`associateToken.js buyer [--token achala]`).

```
NETWORK=testnet node src/consignment/sellConsigned.js <serial> <price-hbar> [--token umina|achala] [--dry-run]
```

| Argument / option | Meaning |
|---|---|
| `<serial>` | The NFT serial in the class's token, held by the merchant. |
| `--token umina\|achala` | The token class (default `umina`). One NFT moves, so one royalty is charged, for an Achala as for an Umiña. |
| `<price-hbar>` | The price in HBAR. `--dry-run` shows what each side is paid and ends with. |

Hedera: [Transfer tokens](https://docs.hedera.com/native/tokens/transfer), [Custom token fees](https://docs.hedera.com/native/tokens/custom-fees).

### `endConsignment.js`

Ends a consignment: the merchant revokes UA's allowance and returns the NFT to the Treasury, recorded as one `TRANSFER`.

```
NETWORK=testnet node src/consignment/endConsignment.js <serial> [--token umina|achala] [--keep] [--dry-run]
```

| Argument / option | Meaning |
|---|---|
| `<serial>` | The NFT serial in the class's token, held by the merchant. |
| `--token umina\|achala` | The token class (default `umina`). |
| `--keep` | Only revoke the allowance: the merchant keeps the NFT and UA can no longer sell it. No event is recorded. |

Hedera: [Delete an allowance](https://docs.hedera.com/native/accounts/adjust-allowance), [Transfer tokens](https://docs.hedera.com/native/tokens/transfer).

## Testnet tools

Tools for the testnet run that sign as the test merchant and buyer. They refuse any `NETWORK` but `testnet` before the env file is read: on mainnet UA never holds those keys.

### `transferBetweenWallets.js`

A wallet-to-wallet transfer between the test merchant and the test buyer, **signed by both**: a sale made elsewhere ([chain #40](https://github.com/umina-achala/umina-achala-chain/issues/40)). A wallet's plain **Send** signs with the sender only and fails with `INVALID_SIGNATURE`, because the token's fallback fee is charged to the receiver when no HBAR moves.

```
NETWORK=testnet node src/testnet/transferBetweenWallets.js 5 --from merchant --dry-run              # no HBAR: the buyer pays the fallback fee
```

```
NETWORK=testnet node src/testnet/transferBetweenWallets.js 3 --from merchant --hbar 0.00000001      # 1 tinybar: royalty 0, no fallback fee
```

```
NETWORK=testnet node src/testnet/transferBetweenWallets.js 3,4 --from buyer --hbar 10               # two stones of one token: one royalty
```

```
NETWORK=testnet node src/testnet/transferBetweenWallets.js 2 --token achala --from buyer           # an Achala, one NFT
```

| Argument / option | Meaning |
|---|---|
| `<serial>[,<serial>...]` | The NFT serial. Several Umiña serials move in one transfer; an Achala takes one. |
| `--from merchant\|buyer` | The sender (`MERCHANT_ID`/`MERCHANT_KEY` or `BUYER_ID`/`BUYER_KEY`). It is the operator and pays the network fee. |
| `--to merchant\|buyer` | The receiver, who also signs. Defaults to the other wallet. |
| `--token umina\|achala` | The token class (default `umina`). An Achala is one NFT. |
| `--hbar <amount>` | The receiver pays this to the sender in the same transaction, so the royalty applies to it. Without it no HBAR moves and the receiver pays the fallback fee. |
| `--dry-run` | Reads the topic and the holders and sends nothing. |

Before sending it checks on the mirror node that the sender holds every NFT. After the transfer it prints the custom fees assessed, and the `recordEvent.js sale` command that records it (one NFT per `SALE`, so not for several stones). It records nothing itself.

## Hedera Documentation

The Hedera pages behind the scripts, from the [Hedera documentation](https://docs.hedera.com) (Native SDKs):

| Topic | Page |
|---|---|
| Token classes, keys, supply | [Create a token](https://docs.hedera.com/native/tokens/define), [Token types](https://docs.hedera.com/native/tokens/token-types), [Token ID](https://docs.hedera.com/native/tokens/), [NFT ID](https://docs.hedera.com/native/tokens/nft-id), [Token Properties](https://docs.hedera.com/learn/core-concepts/tokens/properties) |
| Royalty and fallback fee | [Custom token fees](https://docs.hedera.com/native/tokens/custom-fees), [Custom Fee Schedule](https://docs.hedera.com/learn/core-concepts/tokens/custom-fees), [Update token custom fees](https://docs.hedera.com/native/tokens/update-fee-schedule) |
| Minting and admin | [Mint](https://docs.hedera.com/native/tokens/mint), [Burn](https://docs.hedera.com/native/tokens/burn), [Wipe](https://docs.hedera.com/native/tokens/wipe), [Pause](https://docs.hedera.com/native/tokens/pause), [Unpause](https://docs.hedera.com/native/tokens/unpause), [Delete a token](https://docs.hedera.com/native/tokens/delete), [Update a token](https://docs.hedera.com/native/tokens/update) |
| Accounts and transfers | [Associate tokens](https://docs.hedera.com/native/tokens/associate), [Transfer tokens](https://docs.hedera.com/native/tokens/transfer), [Approve an allowance](https://docs.hedera.com/native/accounts/approve-allowance), [Delete an allowance](https://docs.hedera.com/native/accounts/adjust-allowance), [Get NFT info](https://docs.hedera.com/native/tokens/get-nft-info) |
| Consensus Service | [Create a topic](https://docs.hedera.com/native/consensus/create-topic), [Submit a message](https://docs.hedera.com/native/consensus/submit-message) |
| Network fees | [Fees](https://docs.hedera.com/networks/fees) |
