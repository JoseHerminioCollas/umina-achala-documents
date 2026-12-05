# Delivering an Item

How a stone (Umiña) or a piece of jewelry (Achala) sold by Umiña Achala (UA) reaches its buyer, and how the delivery is recorded. Delivery grows in three stages, simplest first:

1. **By hand:** UA meets the buyer and hands over the item.
2. **In Peru:** UA sends the item to the buyer by courier.
3. **International:** UA exports the item to a buyer outside Peru.

Each stage starts only when the one before works. Stage 1 is what UA does at launch.

- [Delivering an Item](#delivering-an-item)
  - [Sale and Delivery Are Two Facts](#sale-and-delivery-are-two-facts)
  - [Recording a Delivery](#recording-a-delivery)
  - [Stage 1: By Hand](#stage-1-by-hand)
  - [Stage 2: In Peru, by Courier](#stage-2-in-peru-by-courier)
  - [Stage 3: International](#stage-3-international)
  - [Decisions Still Open](#decisions-still-open)

## Sale and Delivery Are Two Facts

- **The sale is ownership.** The NFT and the payment move in one transaction on Hedera, and UA records a `SALE` event. From that moment the buyer's wallet holds the item's token: that is the buyer's proof of ownership (see [why-ua.md](why-ua.md)).
- **The delivery is custody.** Nothing on the ledger shows that the buyer actually has the stone. UA records it separately, with a `DELIVERED` event on the provenance topic.

There is no shop. The buyer does not need to visit one: the token in the wallet is the proof, and the item comes to the buyer.

## Recording a Delivery

The provenance topic records each step, with no personal data: HCS messages are public and permanent, and Peru's personal data law (Ley 29733) applies. Only account IDs, dates, methods and hashes of documents kept off the network go on it; never names, addresses, phone numbers or tracking numbers that reveal an address.

| Event | When | Fields | Stage |
|---|---|---|---|
| `DELIVERED` | The buyer has the item | the buyer's account, the method (`in_person`), the time, the proof (`signed` or `none`) | Built for stage 1 (`recordEvent.js delivered`, see [scripts.md](scripts.md)) |
| `SHIPPED` | The item is handed to the carrier | the carrier, the date, a hash of the shipping receipt | Planned, stage 2 |
| `DELIVERED` with method `courier` | The buyer confirms receipt | as above | Planned, stage 2 |
| `EXPORTED` | The item leaves Peru | the export declaration (DAM) number and permit | Planned, stage 3 |

**The best proof of delivery** is a short message signed by the buyer with the wallet that received the NFT. `recordEvent.js delivered --proof <file>` records its hash and marks the proof `signed`; without it, the proof is `none`.

## Stage 1: By Hand

UA and the buyer meet in person, in Lima, and do the whole sale there.

1. **Before meeting:** the buyer installs a Hedera wallet on their phone (for example HashPack), associates UA's token, and holds enough HBAR for the price and the network fee.
2. **At the meeting:** the buyer checks the item against its record (photos, weight, measurements, the inclusions in its description, the certificate).
3. **The sale:** the buyer buys on UA's site from their phone. The NFT and the payment move in one transaction.
4. **Check before handing over:** HashScan or the site shows the buyer's account holding the NFT. Only then is the item handed over.
5. **The papers:** the buyer also gets paper copies of the item's documents, useful when leaving Peru with it.
6. **Record it:** UA records `DELIVERED` with method `in_person`, ideally with the buyer's signed message.

**Safety.** Meet in a public place with staff (a bank, a mall, a café), in daylight. Do not hand over the item until the transfer is confirmed.

## Stage 2: In Peru, by Courier

UA ships the item to a buyer elsewhere in Peru.

- **Carriers:** a Peruvian courier with tracking and insurance for the declared value, such as Olva Courier, Shalom or Serpost. Choose by coverage of the buyer's city, price, insurance limit, and whether stones and gold are accepted. Some offer pickup at an agency, which keeps the buyer's address off the label at home.
- **Steps:** the sale on the site, then packing (sealed, padded, the item's ID on the inner packing), `SHIPPED` when handed to the carrier, `DELIVERED` with method `courier` when the buyer confirms.
- **Risk in transit:** who carries it, and when the NFT moves (see [Decisions Still Open](#decisions-still-open)).
- **Cost:** shipping and insurance shown to the buyer before the sale.

## Stage 3: International

UA exports the item to a buyer outside Peru.

- **It is an export.** It needs a customs declaration (DAM) with the HS code, value and weight, and proof of origin: the concession, REINFO and vendor RUC, which are already in the item's record (see [mining-export.md](mining-export.md)). Gold has its own rules, and customs often inspects it.
- **Carriers:** Serpost's Exporta Fácil for small shipments (check its value limit and whether stones and gold are allowed), or an international courier (DHL, FedEx, UPS) with a commercial invoice.
- **Duties and taxes:** the buyer pays import duties and taxes in their own country. Say so before the sale.
- **Events:** `SHIPPED`, `EXPORTED`, `DELIVERED`.
- **A buyer who carries the item out of Peru themselves** needs no delivery, but the same documents: the record and the paper copies support the customs declaration; they do not replace it.

## Decisions Still Open

1. **When the NFT moves for a shipped item:** at payment (simple; if the item is lost, the buyer holds a token for a lost item and a `LOST` event is recorded), or held until delivery is confirmed (safer for the buyer, more work).
2. **Proof of delivery:** the buyer's signed message, the carrier's proof, or both.
3. **Returns and lost shipments:** who pays, and how the NFT comes back (a transfer to UA's Treasury, recorded on the provenance topic).
4. **Stage 1 records:** one `SALE` and one `DELIVERED`, or a single `SALE` that says it was delivered in person.
