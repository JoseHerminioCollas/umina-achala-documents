# Umiña Achala: Regulatory and Technical Reference Directory (2026 Updated)

This directory contains the essential links and statutory references for the Umiña Achala project to maintain legal compliance with Peruvian law and technical alignment with the Hedera ecosystem.

## 1. Peruvian Regulatory & Export Authorities
*   **[SUNAT](https://www.sunat.gob.pe):** (Superintendencia Nacional de Aduanas y de Administración Tributaria). The authority for tax and customs.
    *   *Reference:* [Customs Tariff Search (Arancel de Aduanas)](http://www.aduanet.gob.pe)
*   **[PROMPERÚ](https://www.gob.pe/promperu):** The Commission for the Promotion of Peru for Export and Tourism.
    *   *Reference:* [Exportemos Portal](https://exportemos.pe)
*   **[VUCE](https://www.vuce.gob.pe):** (Ventanilla Única de Comercio Exterior). Portal for electronic permits and **Digital Certificates of Origin (COD)** for regional trade.
*   **[MINCETUR](https://www.gob.pe/mincetur):** The ministry overseeing foreign trade.
*   **[SERPOST / Exporta Fácil](https://www.gob.pe/7464-hacer-envios-por-serpost-exporta-facil):** The simplified export regime for small businesses and artisans.

## 2. Mining & Legal Frameworks
*   **[INGEMMET](https://www.gob.pe/ingemmet):** (Instituto Geológico, Minero y Metalúrgico). Manages mining concessions and the **National Mining Cadastre**.
*   **[MINEM](https://www.gob.pe/minem):** (Ministerio de Energía y Minas). Oversees **REINFO** (its deadline has been extended several times; the latest confirmed, DS 012-2025-EM, ran to Dec 31, 2025; check the current status) and the transition to the new **MAPE Law** (Small-Scale and Artisanal Mining).
    *   *Reference:* REINFO lookup and how to use it: see [section 3](#3-public-lookups-checking-a-stones-origin).
*   **[Ley General de Minería](https://portal.ingemmet.gob.pe/documents/73138/93255/01_DS_014_92_EM_Texto_Unico_Ordenado_Ley_General_Mineria.pdf/dcdf1387-722f-4bf0-b4c9-ef0ebd411350):** (Texto Único Ordenado, DS Nº 014-92-EM). Primary legislation governing mineral origin. The link is the official text from the Ministry of Justice's legal information system (SPIJ), hosted by INGEMMET, updated to 27/11/2013; later amendments are not in it.
    *   *Article 3 (Comercialización):* trade in mineral products is free, inside Peru and for export, and needs no concession.
    *   *Article 4 (Compra de productos minerales):* minerals bought from someone authorized to dispose of them cannot be claimed back; buying from someone not authorized makes the buyer liable, and **the buyer must verify the origin of the minerals**. This is the legal basis for the origin checks in [section 3](#3-public-lookups-checking-a-stones-origin).
    *   *Article 7 (Sistema de concesiones):* exploration, extraction, processing, general labor and mining transport are carried out through the concession system.

## 3. Public Lookups: Checking a Stone's Origin

Every stone's record holds two values that tie it to a legal source: the **Código Único** of its mining concession (INGEMMET, 9 digits) and the **miner's RUC** (SUNAT, 11 digits). There is no separate "REINFO ID": a REINFO entry is found with these two values. These are the public sites where a buyer, or UA before a mint, looks them up. How a buyer uses them is in [why-ua.md](why-ua.md#research-the-stones-origin); the change of fields is umina-achala/umina-achala-chain#53.

*   **[SIDEMCAT](https://digital.ingemmet.gob.pe/serviciosdigitales/app/sidemcat/consulta)** (INGEMMET, Sistema de Derechos Mineros y Catastro). The register of every mining right in Peru, formal or not.
    *   *Search:* Tipo "Derecho Minero", Buscar por "Código", the Código Único in **Ingresar**, then **Buscar** (or search by name, narrowed by department, province and district).
    *   *Gives:* a row with the **Código**, **Nombre**, **Situación** (for example *Vigente* or *Extinguido*), estado and **Tipo** (for example a *petitorio*); the magnifier opens its general data and holder, its validity and penalty payments, its file (expediente) as a PDF, and a link to its place on the Geocatmin map.
    *   *Situación and Tipo:* read both. **Situación** is the status of the right: *Vigente* (in force) or *Extinguido* (ended: fees unpaid, application rejected or abandoned, given up). **Tipo** says what kind of right it is: a granted concession (titled) or a **petitorio**, an application still being processed. A *petitorio* that is *Vigente* is an application still alive, not a granted concession.
    *   *Holder:* the magnifier shows who holds the right. Miners in formalization often work on someone else's concession: several REINFO miners can share one code. A miner who is not the holder normally needs an agreement with the holder (a contract of assignment or exploitation) to formalize.
    *   *Use:* for every stone: the right exists, is **not extinguished**, lies in the region named in the record, and its Tipo and holder are noted. Whether mining on a *petitorio* is legal for a miner in REINFO is an open question (#53).
    *   *Examples (seen 2026-12-08):* 040006824 is *Vigente*, Tipo *Petitorio (D.Leg. 708)*, and five REINFO miners list it, all *Vigente*. 010239093 is *Extinguido*, also a petitorio, yet a REINFO miner still lists it as *Vigente*. This check is needed even when REINFO says *Vigente*: a REINFO entry can still be listed as *Vigente* on a concession that SIDEMCAT shows as *Extinguido*. The two pages are run by different agencies and do not contradict each other: REINFO's **Estado** is the status of the miner's registration, SIDEMCAT's **Situación** is the status of the right, and REINFO is not updated from INGEMMET automatically.
*   **[REINFO lookup](https://pad.minem.gob.pe/REINFO_WEB/Index.aspx)** (MINEM, Registro Integral de Formalización Minera). The list of small-scale and artisanal miners **in the process of formalization**. Mining companies and miners who have finished formalizing are not in it. Its information is public and updated continuously (DS 018-2017-EM, art. 3, para. 3.4, quoted on the page).
    *   *Search:* under Listados choose *Listados Todas* (the page starts on *Listado Vigentes*, which hides suspended entries), then the miner's RUC in **RUC** and the Código Único in **Código Derecho**, and set Departamento to *[Todos]* or the stone's department.
    *   *Gives:* one row per entry: the miner (RUC and name), the concession (Código Único and name), its department, province and district, and its **Estado** (for example *Vigente*). One concession can have several miners, and one miner several concessions, which is why both values are needed to find the stone's entry. Codes such as `B081003-08-01`, named *Actividad de beneficio*, are processing plants, not concessions where stones are mined.
    *   *Use:* for a miner in formalization: they may mine and sell only while the entry is *Vigente*, and only on the concession registered with it. UA mints a stone from such a miner only if both hold; the record keeps the status at the mint (`reinfo_status`).
    *   *Guides:* [What REINFO is](https://www.gob.pe/8487-superintendencia-nacional-de-aduanas-y-de-administracion-tributaria-registro-integral-de-formalizacion-minera-reinfo) (SUNAT, gob.pe); [How to search REINFO](https://www.gob.pe/867-buscar-en-el-registro-integral-de-formalizacion-minera-reinfo) (MINEM, gob.pe); [REINFO portal](https://pad.minem.gob.pe/REINFO_PORTAL/) (MINEM: the formalization steps, IGAFOM and land use).
    *   *Note:* REINFO's deadlines have been extended several times and MINEM has been removing suspended entries; check the current rules before relying on a status (#53).
*   **[Consulta RUC](https://e-consultaruc.sunat.gob.pe/cl-ti-itmrconsruc/FrameCriterioBusquedaWeb.jsp)** (SUNAT). The taxpayer register.
    *   *Search:* the **Por RUC** tab, the 11-digit RUC (the miner's or the vendor's), then **Buscar**. The other tabs search by identity document or by name (*Por Documento*, *Por Nomb./Raz.Soc.*).
    *   *Gives:* the name, whether the taxpayer is active and its address is verified (*Activo*, *Habido*), and its registered economic activities.
    *   *Use:* the miner and the vendor named in the record are real, active taxpayers; a miner's activity should include mining.

## 4. Cultural & Artistic Heritage
*   **[RNA (Registro Nacional del Artesano)](https://www.gob.pe/747-inscribirse-en-el-registro-nacional-del-artesano-rna):** The official registry for Peruvian artisans managed by **MINCETUR**. Used for metadata verification and artisan recognition.
*   **[Ministerio de Cultura](https://www.gob.pe/cultura):** Responsible for certifying that stones are not "Patrimonio Cultural" (National Cultural Heritage).
*   **[SERFOR](https://www.gob.pe/serfor):** (Servicio Nacional Forestal y de Fauna Silvestre). Required for specimens involving organic gems or stones from protected forestry zones.

## 5. Technical Infrastructure
*   **[Hedera Developer Docs](https://docs.hedera.com):** Documentation for **HTS** (Token Service) and **HCS** (Consensus Service).
    *   *Tokens (HTS):* [Create a token](https://docs.hedera.com/native/tokens/define), [Custom token fees](https://docs.hedera.com/native/tokens/custom-fees), [Mint](https://docs.hedera.com/native/tokens/mint), [Associate](https://docs.hedera.com/native/tokens/associate), [Transfer](https://docs.hedera.com/native/tokens/transfer), [Approve an allowance](https://docs.hedera.com/native/accounts/approve-allowance), [Token ID](https://docs.hedera.com/native/tokens/). The full list, matched to each script, is in [scripts.md](scripts.md#hedera-documentation).
    *   *Topics (HCS):* [Create a topic](https://docs.hedera.com/native/consensus/create-topic), [Submit a message](https://docs.hedera.com/native/consensus/submit-message).
*   **Chain scripts:** how to run each script and what its options mean: [scripts.md](scripts.md).
*   **[HIP-412 Metadata Standard](https://hips.hedera.com):** The community standard for NFT metadata on Hedera.
*   **[IPFS (InterPlanetary File System)](https://ipfs.tech):** Decentralized storage for immutable stone imagery and 3D scans.
