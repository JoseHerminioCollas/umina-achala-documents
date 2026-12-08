# Why Umiña Achala

Umiña Achala (UA) sells Peruvian stones (Umiña) and jewelry (Achala) with a record of each item on the Hedera network: an NFT for the item, its documents pinned to IPFS, and its history on a public topic. This page explains what that gives buyers and merchants compared with the usual way stones and jewelry are bought and sold, how an NFT shows who owns a physical object, and where its limits are.

- [Why Umiña Achala](#why-umiña-achala)
  - [In Short](#in-short)
  - [The Market Problems UA Addresses](#the-market-problems-ua-addresses)
  - [How an NFT Shows Ownership of an Object](#how-an-nft-shows-ownership-of-an-object)
    - [A Receipt and an NFT](#a-receipt-and-an-nft)
    - [What the NFT Proves by Itself](#what-the-nft-proves-by-itself)
    - [What Ties the Token to the Object](#what-ties-the-token-to-the-object)
    - [What the NFT Does Not Prove](#what-the-nft-does-not-prove)
    - [What UA Can Still Do After a Sale](#what-ua-can-still-do-after-a-sale)
    - [Where the Receipt Fits](#where-the-receipt-fits)
  - [What the Buyer Gains](#what-the-buyer-gains)
    - [Research the Stone's Origin](#research-the-stones-origin)
  - [What the Merchant Gains](#what-the-merchant-gains)
  - [Costs and Limits](#costs-and-limits)
  - [How to Check an Item Yourself](#how-to-check-an-item-yourself)

## In Short

- **For the buyer:** where the stone comes from and that it was traded legally can be checked before buying, by anyone, without trusting the shop's word. The record follows the item to every later owner.
- **For the merchant:** a piece can be sold to buyers anywhere, with its documents attached, and the merchant earns a share of later resales.
- **The NFT is not the stone.** It is a record of the stone that names its current holder. It shows ownership of the object because the record describes that one object and UA's terms tie the object to whoever holds the token.

## The Market Problems UA Addresses

Buying a stone or a piece of jewelry in Peru, or from Peru, usually means trusting the seller. These are the problems that come from that, what UA does about each, and what it leaves open. The wider picture (informal mining, export law, cultural heritage) is in [mining-export.md](mining-export.md).

| Problem | What UA does | What is left |
|---|---|---|
| **Origin cannot be checked.** Most stones are sold with no papers, or with papers the buyer cannot check. | Every item is minted with the Código Único of its mining concession, the miner's RUC and the vendor's RUC, which anyone can look up in the public registries: with the first two, the concession can be found at INGEMMET, and a miner still formalizing in REINFO. Items without them are not listed. | UA checks that the documents are present and valid in form; the registries are the authority on what they say. |
| **Illegal or informal mining.** A stone from an unregistered mine looks the same as a legal one. | Only stones with a registered concession and a formalized miner are minted, and the check is recorded before the mint. | A determined seller can still lie about which concession a stone came from. |
| **Imitations and treated stones.** Dyed, glass or synthetic stones are sold as natural. | The record names the stone type and form, with photos and weight; a lab certificate is attached when there is one, and the record names the vendor who sold it. | Without a lab report, the identification is the seller's and UA's. A lab certificate is the real check. |
| **Fossils and heritage items.** A buyer can break the law without knowing, and taking a protected item out of Peru is a crime. | The mint refuses fossils; UA does not accept cultural heritage items. | Heritage status is decided by the authorities; UA's checks do not replace theirs. |
| **The history is lost at each sale.** A receipt names the first buyer only, and is lost or separated from the stone. | The record and its history follow the item to every later owner, on a public ledger. | The record follows the token; the owner must keep it with the object (see [What the NFT Does Not Prove](#what-the-nft-does-not-prove)). |
| **No proof of ownership.** For a valuable piece, proving it is yours (after a theft, for insurance, for an heir) depends on old papers. | The token in the owner's wallet, with its history, shows who owns the item, checkable by anyone. | It depends on the owner keeping the wallet safe. |
| **Buyers abroad cannot trust a seller they cannot visit.** Small merchants and artisans cannot reach them. | A merchant's piece is shown with its documents and sold through UA's site to buyers anywhere. | Delivery abroad still needs a carrier and customs. |
| **Leaving Peru with a stone.** Papers have to be gathered by hand, and a stone without them can be stopped at customs. | The documents and the HS code are already in the record, ready to show. | Customs still needs its own declaration; the record supports it, it does not replace it. |
| **Sellers earn nothing when a piece is resold.** | A royalty on resales goes back automatically when a sale is paid on the network. | A sale paid outside the network pays a fixed fee instead of the royalty. |

## How an NFT Shows Ownership of an Object

### A Receipt and an NFT

A receipt proves that a sale happened: one seller, one buyer, one date, one price. It does not say who owns the stone today, and it is only as good as the paper and the person showing it.

| | Receipt | UA's NFT |
|---|---|---|
| What it records | One sale | Every transfer since the item was minted, in order |
| Who it names | The buyer of that sale | The account that holds the item **now** |
| Who can check it | Whoever is shown the paper | Anyone, on a public explorer such as HashScan |
| Can it be altered or faked? | A copy or a forgery is hard to spot | The ledger cannot be changed; a fake token has a different token ID |
| After a resale | The old receipt still names the first buyer | The new owner's account holds it; the history shows the chain |
| Documents | Separate papers | Photos, permits and certificates pinned with the item, each with a checksum |

### What the NFT Proves by Itself

On its own, an NFT proves facts about a **token**, not about a stone:

- **Which account holds it now.** The Hedera ledger records the holder of every serial. Anyone can look it up by token ID and serial number.
- **Its history.** Every transfer of the serial is on the ledger, with its time. Who held it before, and when it changed hands, can be read by anyone.
- **Who issued it.** Only UA can mint Umiña and Achala tokens (UA holds the supply key), so a token with UA's token ID was issued by UA.
- **That its record has not changed.** The token points to one metadata file on IPFS. The tokens have no metadata key, so that pointer can never change, and IPFS addresses a file by its content: change one byte and the address changes.

### What Ties the Token to the Object

Four things together turn "holds the token" into "owns the stone":

1. **The record describes one object.** The metadata names the item (its ID, for example `UMINA-2026-CH-03`), its type, form, cut and weight, describes marks that set it apart, such as visible inclusions, in its `description`, and links its photos and documents: mining permit, REINFO registration (for a miner still formalizing), the vendor's RUC, the store receipt, any lab certificate. For a piece of jewelry, the record includes each of its stones in full and what they are set in. See [metadata.md](metadata.md).
2. **The history is public and fixed.** UA records what happens to the item on a Hedera Consensus Service topic: the compliance check before the mint, the mint, each sale. These messages are timestamped by the network and cannot be edited or removed. See [create-hcs-topic.md](create-hcs-topic.md).
3. **The terms say so.** UA's terms of sale make the holder of the NFT the owner of the object it describes. A token is a record; it is the agreement that makes the record count as ownership. See [terms.md](terms.md); the terms are not yet final.
4. **The object matches its record.** The buyer compares the stone in hand with its photos, weight, measurements and certificate. A label on the item with its ID (and, planned, a QR code to its page) lets anyone holding the object find its record.

### What the NFT Does Not Prove

Saying this plainly is part of what makes the record trustworthy:

- **That the object in front of you is the one in the record.** A label can be copied onto another stone. Only the match between the object and its photos, measurements and certificate shows that. For valuable pieces, a certificate from a gem lab adds a physical check.
- **Who has the object physically.** The token can be in one account while the stone is in someone else's hands (in transit, in a shop window, lost). Delivery is a separate fact.
- **That the documents themselves are true.** The record proves which documents were attached and that they have not changed since. It does not replace the authority that issued them; the registries (INGEMMET, MINEM's REINFO, SUNAT) can be checked directly. See [buyer_checklist.md](buyer_checklist.md).
- **A legal title by itself.** Outside UA's terms, the law of the place decides who owns a physical object. The record is strong evidence; it is not a court ruling.

### What UA Can Still Do After a Sale

UA keeps some keys on the tokens, and buyers should know it. Explorers and marketplaces show them.

- **No one can change an item's record**, UA included: there is no metadata key.
- **UA can remove a token from an account** (wipe key) **or stop all transfers** (pause key). These exist for cases such as fraud, a stolen item, or an error at the mint, and every removal is recorded with its reason on the public topic.
- **UA can change the resale royalty** (fee schedule key).

The full list and the trade-off are in [nft-transfers-and-sales.md](nft-transfers-and-sales.md#what-ua-can-still-change-after-a-sale).

### Where the Receipt Fits

The receipt does not go away. The store receipt is one of the item's pinned documents, with its checksum in the metadata, so anyone can check that a receipt shown later is the one attached at the mint. Customs, a tax office or a court may still ask for it on paper. The NFT keeps the receipt with the item and adds what a receipt cannot: the current owner and the chain of owners since.

## What the Buyer Gains

| The buyer's question | The usual way | With UA |
|---|---|---|
| Where does it come from? | The seller's word, sometimes a paper certificate | The miner's RUC and the concession's Código Único in the record: with them, anyone can find the concession at INGEMMET and, for a miner still formalizing, the miner in MINEM's REINFO list (see below); the vendor's RUC at SUNAT |
| Was it traded legally? | Hard to know | UA checks the documents before the mint and records the check; the mint refuses fossils, and UA does not accept cultural heritage items |
| Is it what the seller says it is? | Trust, or a separate lab report | Photos, weight and measurements in the record; a lab certificate when there is one |
| Do I own it? | A receipt in a drawer | The token in the buyer's wallet, visible to anyone |
| Can I resell it with its history? | The history is lost at each sale | The next owner sees the whole record |
| Can I take it out of Peru? | Papers gathered by hand | The documents and the HS code are already in the record (customs still needs its own declaration; see [mining-export.md](mining-export.md)) |

### Research the Stone's Origin

Every UA stone carries two values that let the buyer look up where it came from without asking anyone:

- **Código Único (INGEMMET):** the 9-digit code of the mining concession where the stone was mined.
- **Miner RUC (SUNAT):** the 11-digit tax ID of the miner who works it.

On the item's page, the stone's origin shows both, with links to the lookups below. For a miner still formalizing, it also shows their **REINFO status at mint**, for example *Vigente*. For a piece of jewelry, each of its stones has its own.

#### The concession, at INGEMMET

INGEMMET's register of mining rights covers every concession in Peru. In its lookup, [SIDEMCAT](https://digital.ingemmet.gob.pe/serviciosdigitales/app/sidemcat/consulta):

1. Choose **Derecho Minero**, search by **Código**, enter the Código Único and press **Buscar**.
2. Read the row it finds: the concession's code and name, its **Situación** (*Vigente*, or *Extinguido* if the right has ended) and its **Tipo**: a granted concession, or a *petitorio*, an application still being processed. A *petitorio* that is *Vigente* is an application still alive, not yet a granted concession.
3. Open the magnifier to see who holds the right, its payments and its file, with a link to its place on the Geocatmin map. The holder is often not the miner: several miners can work one concession, and a miner who is not the holder normally works under an agreement with them.

The buyer learns that the concession exists, whether it is still in force, who holds it and where it is, and can compare that with the region in the item's record. This check matters even for a miner in REINFO. The two registries track different things: REINFO's *Estado* is the miner's registration, INGEMMET's *Situación* is the right itself, and one is not updated from the other. A REINFO entry can still show *Vigente* on a concession that INGEMMET lists as extinguished.

#### The miner, in REINFO

REINFO, the Registro Integral de Formalización Minera, is MINEM's public list of small-scale and artisanal miners **in the process of formalization** ([what it is](https://www.gob.pe/8487-superintendencia-nacional-de-aduanas-y-de-administracion-tributaria-registro-integral-de-formalizacion-minera-reinfo), [how to search it](https://www.gob.pe/867-buscar-en-el-registro-integral-de-formalizacion-minera-reinfo)). Mining companies and miners who have finished formalizing are not in it; for them, the INGEMMET lookup above is the check.

A miner in REINFO may mine and sell while their entry is current (*Vigente*), but only on the concession registered with it. So UA mints a stone from such a miner only if the entry is *Vigente* and its concession is the stone's Código Único.

To check it in the [REINFO lookup](https://pad.minem.gob.pe/REINFO_WEB/Index.aspx):

1. Under **Listados**, choose all the entries (*Listados Todas*); the page starts on the current ones only, which hides a suspended registration.
2. Enter the miner's RUC in **RUC** and the Código Único in **Código Derecho**, then search.
3. Read the row it finds: the miner (RUC and name), the concession (Código Único and name), where it is (department, province and district) and its **Estado**.

Both values are needed: several miners can work one concession, and one miner can work several.

The buyer learns that a registered miner works the concession the stone is said to come from, where it is down to the district, and whether the registration is still current. The record keeps the status at the time of the mint; REINFO shows it today. A change since then does not undo what was true at the mint, but it is worth knowing. REINFO's rules and deadlines have changed several times, so the registry is the authority on a miner's status today.

These lookups confirm what the registries say about the miner and the concession. They cannot prove that this particular stone came from there; that rests on UA's check before the mint and on the seller (see [Costs and Limits](#costs-and-limits) and [What the NFT Does Not Prove](#what-the-nft-does-not-prove)).

## What the Merchant Gains

- **Buyers anywhere.** A piece can be shown and sold to buyers outside Peru, with its documents attached, without a shop abroad.
- **Trust that travels.** A documented origin is the merchant's best selling point, and the record keeps it with the piece after the sale.
- **A share of resales.** The tokens carry a royalty: when an item is resold on the network, a percentage goes back automatically (see [nft-transfers-and-sales.md](nft-transfers-and-sales.md#when-the-royalty-is-paid)).
- **Fewer disputes.** What was sold, when, and with which documents is on record for both sides.
- **Selling through UA.** A merchant can keep ownership of a piece and let UA sell it, with the split agreed in advance (see [consignment.md](consignment.md)).

## Costs and Limits

- **A wallet.** The buyer needs a Hedera wallet (for example HashPack) and a little HBAR for network fees. It is a new step for most buyers.
- **Keep the recovery phrase.** A lost wallet means a lost token. The stone is still in the owner's hands, but proving it becomes harder, and what UA can do then depends on its terms.
- **Network fees** are small but real, and paid in HBAR. Moving a token as a gift, with no payment, costs the receiver a fixed fee.
- **The record is public.** Anyone can see which account holds an item and its history. UA puts no names, addresses or phone numbers on the network; an account is a number, not a person.
- **Only documented items.** UA lists only stones and jewelry with complete origin documents, so many items on the market do not qualify.

## How to Check an Item Yourself

1. **Open the item on HashScan:** the token ID and serial number are on the item's page on UA's site. Check that the token ID is UA's and see which account holds it.
2. **Open its metadata:** the IPFS link on HashScan shows the record, with the photos and documents.
3. **Compare the object:** photos, weight, measurements, the inclusions in its description, certificate.
4. **Check the documents at their source:** the concession at INGEMMET and, for a miner still formalizing, the miner in REINFO, with the Código Único and the miner's RUC ([Research the Stone's Origin](#research-the-stones-origin)), the vendor's RUC at SUNAT ([buyer_checklist.md](buyer_checklist.md)).
5. **Read its history:** the item's events on UA's provenance topic, from the compliance check and the mint to each sale.
