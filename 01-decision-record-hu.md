# Agentic Interaction Handshake

## Döntési jegyzőkönyv

**Státusz:** feltáró koncepció, RFC-előkészítés  
**Verzió:** v0.2 — 2026. július 16. (v0.1: 2026. július 11.)  
**Elsődleges tézis:** **Tool access is not interaction agreement.**

**v0.2 változások:** döntésstátusz-jegyzék (§0); a 4.1 „mandátumegyeztetés" újrafogalmazása constraint reconciliationként (C2); a 6.3 kiegészítése a mandate-compilation trust-modellel (C4); új §14 az auditpontok feloldási döntéseivel.

## 0. Döntésstátusz-jegyzék

Minden döntési blokk státusza a 03-as audit fényében. Jelmagyarázat: `accepted` — áll; `reopened` — az audit újranyitotta, feloldás a §14-ben vagy külön dokumentumban; `superseded` — v0.2-ben felülírva.

| Szakasz | Döntés | Státusz |
|---|---|---|
| §2 | Hatókör, nem-célok, RFC-forma | `accepted` |
| §3.1–3.4 | Agent, Root Mandate, Contract, Contract Graph | `accepted` — elnevezés: `reopened` (T3 → §14.5) |
| §3.5 | Trusted Decision Surface | `reopened` (N1 → §14.3) |
| §4.1 | Mandátumegyeztetés mint „tárgyalás" | `superseded` (C2 — lásd az átírt §4.1-et) |
| §4.2–4.3 | Szűkített mandátum, lényegesség | `accepted`, a C4 trust-modell kiegészítéssel (§6.3) |
| §4.4–4.5 | Fokozatos handshake, contractváltozás | `accepted` |
| §5.2 | Delegált authority | `reopened` — GNAP/RAR-profilként újraírandó (05-ös delta-elemzés, §2.1) |
| §5.4 | Mandate-store, portability | `reopened` (N3 → §14.4) |
| §6.1–6.2 | Agentikus/determinisztikus szétválasztás | `accepted` — de nem novelty-állítás (05, §3 vége) |
| §6.3 | Intentből mandate | `accepted`, C4 trust-modell kiegészítéssel |
| §7.2 | Egyetlen completion-státusz | `superseded` (L3 → §14.6: obligation-szintű state) |
| §7.5 | Checkout-lezárás | `reopened` (L2 → §14.6) |
| §8.2 | Kereszt-contract usage-policy mezők | `reopened` — ODRL-profilként újraírandó (05, §2.2) |
| §8.3 | Incentive provenance | `accepted`, az N4 self-attestation korláttal (§14.7) |
| §9 | Core invariánsok, conformance | `reopened` (A1, A2 → §14.8) |
| §11.1 | UCP+WebMCP+AP2 együtt a referenciaflow-ban | `superseded` (E2 → §14.2: primer binding választva) |
| §12 | AX-scorecard | `accepted`, a mérhetőségi eljárás a 07-es dokumentumban |

## 1. Kiinduló probléma

A digitális rendszerek emberi felhasználókra kialakított felülete és működési logikája nem ad automatikusan megfelelő interakciós keretet egy, a felhasználó nevében eljáró AI-agentnek. Egy tool, API vagy webes művelet technikai elérhetősége önmagában nem bizonyítja, hogy:

- az agent jogosult a műveletre;
- a rendszer és az agent ugyanazt érti a művelet hatásán;
- a rendszer feltételei összeegyeztethetők a felhasználó szándékával;
- az átadott adatok szükségesek és célhoz kötöttek;
- a várható következmények és a teljesítés ellenőrizhetők;
- a felhasználói mandátum megmarad a több rendszeren átívelő végrehajtás során.

Az Agentic Interaction Handshake (AIH) egy domainfüggetlen AX interaction pattern és minimális protokollkoncepció. Célja, hogy egy jelentős authority-, disclosure- vagy consequence-boundary átlépése előtt egyeztesse a felhasználó privát mandátumát a rendszer deklarált képességeivel és feltételeivel. Az egyeztetés eredménye egy verziózott **Agentic Interaction Contract**.

## 2. Hatókör és pozicionálás

### 2.1 A javaslat típusa

- Elsődleges forma: **Exploratory Design RFC / Request for Critique**.
- Célközönség: vegyes product/AX, protocol, security és platform közönség.
- Két olvasási mélység:
  1. concept layer — probléma, szereplők, AX-elvek és lifecycle;
  2. protocol layer — artefaktumok, állapotgép, invariánsok, trust boundaries és bindingok.
- Elsődleges dokumentumnyelv: angol.
- Első referencia-domain: agentic commerce.
- Első normatív referenciafolyam: UCP + WebMCP + AP2 környezetben végrehajtott mobiltelefon-vásárlás.

### 2.2 Nem cél

Az AIH:

- nem új transport-, API- vagy tool protocol;
- nem commerce protocol és nem payment protocol;
- nem helyettesíti a UCP-t, WebMCP-t, MCP-t, A2A-t vagy AP2-t;
- nem identitás- vagy credential-kibocsátó infrastruktúra;
- nem garantálja a résztvevők állításainak igazságát;
- nem oldja meg általánosan a prompt injectiont vagy az LLM-alignmentet;
- nem biztosít globális, több rendszerre kiterjedő atomosságot;
- nem jogi szerződés és nem compliance-tanúsítvány;
- nem írja elő a részt vevő rendszerek belső architektúráját;
- nem dönt el jogi vagy üzleti vitákat;
- nem ír elő egyetlen univerzális vizuális felületet.

Az AIH állítása korlátozottabb: ellenőrizhető interakciós határokat, egyeztetési folyamatot és bizonyítékláncot hoz létre potenciálisan hibázó vagy érdekelt felek között.

## 3. Fogalmak és szereplők

### 3.1 Agent

Az agent a felhasználó delegált képviselője és a felhasználó nevében tárgyaló fél. Nem semleges mediátor, és nem vesz fel a rendszer által meghatározott új személyiséget. Technikai és nem lényegi részletekről önállóan egyeztethet, de végig a saját felhasználóját képviseli.

### 3.2 Root Mandate

A felhasználó és agent közötti privát, strukturált felhatalmazás. Tartalmazhat:

- célt és elfogadási feltételeket;
- hard constrainteket;
- negotiation envelope-ot és toleranciákat;
- költség-, adat-, scope- és kockázati limiteket;
- jóváhagyási triggereket;
- eredmény- és kompenzációs preferenciákat.

A teljes Root Mandate nem kerül át a külső rendszernek.

### 3.3 Agentic Interaction Contract

Az agent és egy külső rendszer között létrejövő, feladat- vagy műveletspecifikus, verziózott, gépileg olvasható megállapodás. A kritikus feltételei determinisztikusan érvényesítendők. A nem garantálható állításokat becslésként vagy tájékoztatásként kell jelölni.

### 3.4 Child Agentic Interaction Contract és Contract Graph

Több résztvevő esetén az agent a Root Mandate-ből résztvevőnként minimális adatot tartalmazó child contractokat származtat. Ezek függőségei Contract Graphot alkotnak. Egy child contract nem fedi fel automatikusan a teljes gráfot vagy más ágak tartalmát.

### 3.5 Trusted Decision Surface

Nem-agentikus, determinisztikus jóváhagyási felület. Lehetséges hostja az agentplatform, operációs rendszer, böngésző vagy más megbízható komponens. A pattern nem írja elő a szolgáltatót, de előírhatja a működési tulajdonságokat:

- contractverzióhoz kötött renderelés;
- kötelező tény- és következménymezők;
- eredetjelölés;
- hiteles user action;
- a rendszer állításainak, az agent tanácsának és a felhasználó döntésének elkülönítése.

## 4. Alapvető működési döntések

### 4.1 Mandátumegyeztetés (constraint reconciliation)

**v0.2 pontosítás (C2 feloldása):** az AIH-ban nem két intelligens fél alkudozik. A rendszer oldalán determinisztikus protokolleseményeket feltételezünk: a rendszer deklarál, validál, counteroffert ad, elfogad vagy elutasít egy contractverziót — mentális vagy agentikus „beleegyezés" nélkül. A folyamat helyes megnevezése **constraint reconciliation**: az agent a felhasználó privát mandátumát egyezteti a rendszer deklarált feltételterével. A „negotiation" szó a v0.1 draftban csak történeti/irodalmi hivatkozásként (FIPA CNP) használható; a protokollapparátus (budget, no-progress, convergence) létjogosultságát az adja, ami a puszta query-API + policy-checken *túl* van: a materiality-szemantika, a privát mandátumból származtatott projekciók és a felhasználói authorityhez kötött iterációs governance. Ha egy konkrét bindingben ezek nem szükségesek, az apparátus redukálható.

A statikus rendszer deklarálhat képességeket, korlátokat, strukturált hibákat és alternatívákat. Az agent ezeket a felhasználó Root Mandate-jével egyezteti. A folyamat addig iterál, amíg:

1. létrejön egy végrehajtható, intentet megőrző megállapodás;
2. terminális elutasítás születik;
3. elfogy a negotiation budget;
4. nincs további érdemi progress;
5. a felhasználó vagy valamely lejárati feltétel megszakítja a folyamatot.

Lehetséges végállapotok:

- `agreed`
- `rejected_terminal`
- `aborted_by_user`
- `budget_exhausted`
- `no_progress`
- `expired`
- `superseded`

A `budget_exhausted` és `no_progress` nem jelent bizonyított lehetetlenséget.

### 4.2 Szűkített mandátum

Ha a teljes mandátum nem teljesíthető, az agent előállíthat szűkített, végrehajtható változatot. Lényegi változás — például cél, scope, költség, kockázat, adatmegosztás vagy eredmény jelentésének változása — felhasználói jóváhagyást igényel. Technikai, jelentést nem módosító paraméterezés a negotiation envelope-on belül autonóm lehet.

### 4.3 A lényegesség meghatározása

Hibrid modell:

- a rendszer deklarálja a műveletek következményeit és kemény korlátait;
- a felhasználó Root Mandate-je deklarálja a toleranciákat;
- az agent a kettő metszetében tárgyal;
- a determinisztikus policy-réteg érvényesíti a material-change triggereket;
- hiányzó releváns tolerancia esetén az agent nem feltételez automatikus hozzájárulást.

### 4.4 Fokozatos, kockázatalapú handshake

Az AIH mélysége az authority-, disclosure- és consequence-boundaryk szerint növekszik:

1. **Discovery:** publikus capabilityk és feltételek, felhasználói adat vagy végrehajtási jog nélkül.
2. **Provisional handshake:** célhoz kötött minimális információcsere, visszafordíthatatlan művelet nélkül.
3. **Agentic Interaction Contract:** kölcsönösen elfogadott feltételek, scope-olt authority és determinisztikus enforcement.
4. **Elevated authorization:** lényegi, magas kockázatú vagy visszafordíthatatlan lépés, szükség szerint Trusted Decision Surface-szel és külön mandate-tel.

### 4.5 Contractváltozás

Az Agentic Interaction Contract nem módosítható egyoldalúan. Minden változás új, verziózott ajánlat. A negotiation envelope-on belüli változást az agent automatikusan elfogadhatja; azon kívül a végrehajtás felfüggesztendő, és szükség szerint felhasználói döntés kell. A már végrehajtott atomi lépések és a függő műveletek külön állapotot kapnak.

## 5. Privacy, authority és trust

### 5.1 Progressive disclosure

A teljes Root Mandate az agent privát tárgyalási állapota. A rendszer csak az adott döntéshez minimálisan szükséges célokat, korlátokat és jogosultsági bizonyítékokat kapja. További adatot kizárólag célhoz kötött, strukturált kérésre lehet felfedni. A rendszernek jeleznie kell, hogy egy adat:

- kötelező a végrehajtáshoz;
- opcionálisan javítja az eredményt;
- csupán ajánlott.

### 5.2 Delegált authority

Az agent rövid életű, visszavonható, feladatspecifikus delegation credentialt használhat. Ennek kívánt tulajdonságai:

- célrendszer- és műveletscope;
- lejárat és visszavonhatóság;
- költség- és kockázati limitek;
- kapcsolat az Agentic Interaction Contract aktuális verziójával.

A pattern issuer- és technológiasemleges.

### 5.3 Kölcsönös hitelesítés

Az agent bizonyítja a delegált jogosultságát. A rendszer bizonyítja technikai identitását, és hitelesen magához köti capability manifestjét és Agentic Interaction Contractját. Magas kockázatú műveleteknél további végrehajtási vagy auditbizonyíték kérhető. A bizonyítható eredet nem azonos az állítás igazságával.

### 5.4 User-controlled mandate-store

A Root Mandate teljes változata a felhasználó kontrollja alatt álló store-ban marad. A technikai megvalósítás implementációfüggő, de a felhasználói kontroll magában foglalja a megtekintést, visszavonást, törlést, exportot és kompatibilis agenthez való delegálhatóságot. A privát Root Mandate és a külső child contractok elkülönítendők.

## 6. Agentikus és determinisztikus felelősségek

### 6.1 Agentikus lehet

- természetes nyelvű intent értelmezése;
- pontosító kérdések megfogalmazása;
- ajánlatok értékelése és összehasonlítása;
- alternatív mandátumok javaslata;
- agent advice;
- kompenzációs lehetőségek keresése.

### 6.2 Determinisztikus kell legyen

- credential-, identitás- és aláírás-ellenőrzés;
- contractverziók és state transitionök kezelése;
- költség-, scope-, adat- és kockázati limitek érvényesítése;
- material-change triggerek;
- jóváhagyás kötése a pontos contractverzióhoz;
- commit-előfeltételek;
- receipt-validáció és auditnapló;
- annak megakadályozása, hogy az agent a saját negotiation envelope-ját kibővítse.

**Elv:** az LLM javasolhat és értelmezhet, de nem lehet a saját felhatalmazásának végső bírája.

### 6.3 Intentből mandate

Folyamat:

1. természetes nyelvű intent;
2. LLM által készített strukturált mandate-draft;
3. mezőnkénti confidence és provenance;
4. determinisztikus séma-, hiány- és ellentmondásvizsgálat;
5. kritikus mezők szelektív felhasználói pontosítása;
6. Trusted Decision Surface-en adott felhatalmazás;
7. determinisztikusan érvényesíthető Root Mandate.

Az agent nem találhat ki kritikus toleranciát hallgatásból. Minden mező eredete explicit user statement, korábbi jóváhagyott policy, agent inference vagy default lehet.

**Trust-modell a mandate-compilationhöz (v0.2, C4 feloldása).** A pipeline-ban strukturális cirkularitás van: az agent írja meg azt a mandátumot, amely az agentet korlátozza. Ezt nem lehet „determinisztikus megoldásként" kommunikálni; a determinisztikus réteg egy esetleg hibásan lefordított mandátumot is pontosan érvényesítene. A cirkularitást három, egymástól független kontroll töri meg:

1. **Ground truth:** a kritikus mezők ground truth-ja kizárólag a felhasználó Trusted Decision Surface-en adott, contractverzióhoz kötött megerősítése — nem az agent fordítása. Agent-inference eredetű kritikus mező jóváhagyás nélkül nem léphet `authorized` állapotba.
2. **Validátor-függetlenség:** a séma-, hiány- és ellentmondás-vizsgálatot végző determinisztikus komponens az agent kontextusán kívül fut; az agent kimenete számára adat, nem utasítás.
3. **Maradék kockázat kimondása:** a szemantikai fordítási hiba (a felhasználó mást értett, mint ami a struktúrába került) nem küszöbölhető ki protokollal — csak szűkíthető a magas hatású / alacsony konfidenciájú mezők kötelező szelektív visszaigazolásával. A v0.1 RFC-nek ezt explicit korlátként kell közölnie.

### 6.4 Tartós preferenciák

Ajánlott, nem kötelező pattern a preference–policy–authorization szétválasztás:

```text
observed behavior
→ inferred preference
→ user-approved standing policy
→ task-specific Root Mandate
→ transaction authorization
```

Megfigyelt viselkedésből nem következhet automatikus tranzakciós felhatalmazás.

## 7. Végrehajtás, lezárás és hibakezelés

### 7.1 Hibrid contract

Az Agentic Interaction Contract elsődlegesen outcome- és constraint-alapú. Tartalmazza:

- a kívánt eredményt;
- gépileg ellenőrizhető elfogadási feltételeket;
- végrehajtás közben is sérthetetlen invariánsokat;
- engedélyezett műveleti osztályokat.

A költséggel, érzékeny adatmegosztással, külső kommunikációval vagy visszafordíthatatlan hatással járó lépéseket konkrétan, végrehajtás előtt kell rögzíteni.

### 7.2 Completion

Lezáráskor a rendszer contractverzióhoz kötött completion receiptet ad. Ez külön kezeli:

- a végrehajtott műveleteket;
- az igazolt eredményeket;
- a még nem ellenőrizhető állításokat.

Az agent a contractot `completed`, `partially_completed`, `pending_verification` vagy `disputed` állapotban zárhatja. A rendszer saját `success` státusza önmagában nem bizonyítja a Root Mandate teljesülését.

### 7.3 Contract violation

Szerződésszegés észlelésekor az agent:

1. felfüggeszti a függő műveleteket;
2. megőrzi a contractverziót és végrehajtási bizonyítékokat;
3. osztályozza az eltérés hatását;
4. csak előre engedélyezett, biztonságos rollbacket vagy kompenzációt indít automatikusan;
5. új költséggel, adatmegosztással vagy visszafordíthatatlan hatással járó helyreállításhoz felhasználói jóváhagyást kér.

A megsértett contract nem módosítható utólag úgy, hogy az eltérés szabályossá váljon.

### 7.4 Contract Graph és saga

Több child contract részleges teljesülését saga-modell kezeli. Minden child contract deklarálja:

- előfeltételeit;
- commitpontját;
- failure window-ját;
- visszafordíthatóságát;
- kompenzációs műveleteit.

Magas kockázatú lépéseknél reservation vagy authorization előzheti meg a végleges commitot. Az agent csak akkor vállal autonóm végrehajtást, ha a fennmaradó inkonzisztencia-kockázat belefér a Root Mandate toleranciáiba.

### 7.5 Lejárat és post-purchase

Az aktív contract rövid életű és műveletscope-hoz kötött. A checkout-contract a commit és ellenőrzés után lezárul; credentialjei lejárnak vagy visszavonódnak. A receipt és szükséges auditbizonyíték tartósan hivatkozható. Visszaküldéshez, reklamációhoz vagy garanciális ügyhöz új child contract jön létre, amely minimális módon hivatkozik az eredeti order receiptre.

### 7.6 Retention

- A teljes Root Mandate a user-controlled store-ban marad.
- A külső rendszer csak saját child contractját, az általa látott autorizációt és saját receiptjét őrizheti.
- Más contractágak nem fedhetők fel automatikusan.
- Lehetőség szerint referenciák, commitmentek és hash-ek helyettesítik az érzékeny tartalom másolását.
- Minden tartós artefaktum deklarálja célját, megőrzési szabályát, tárolóját és hozzáférési feltételeit.

## 8. Információáramlás és gazdasági érdekek

### 8.1 Rejection és counteroffer

A rendszer strukturált reason categoryt és dispositiont ad:

- `retryable`
- `counteroffer_available`
- `user_action_required`
- `terminal`

Ha lehetséges, végrehajtható counteroffert vagy elfogadási tartományt ad. A disclosure lehet teljes vagy korlátozott, ha fraud- vagy security-policy részleteinek felfedése káros lenne. A rendszer nem állíthat hamis indokot, és nem rejthet üzleti döntést biztonsági indok mögé.

### 8.2 Kereszt-contract adatfelhasználás

Az egyik child contractból származó adat belső összehasonlításra felhasználható a Root Mandate teljesítéséhez. Más rendszernek csak a provenance- és usage-policy által megengedett információ fedhető fel. Javasolt mezők:

- provenance;
- purpose;
- allowed use;
- allowed disclosure;
- retention;
- confidence vagy guarantee level.

Az agent forrásspecifikus ajánlat helyett absztrakt követelményt is közölhet.

### 8.3 Incentive provenance

Kötelezően deklarálandó a releváns jutalék, szponzoráció, preferált partneri státusz, saját termék vagy fizetési ösztönző. Az incentive nem írhat felül hard constraintet vagy user-defined ranking policy-t. A lényeges érdekellentét nem rejthető el.

## 9. Normativitás és conformance

### 9.1 Core invariants

- Az agent a felhasználó delegált képviselője.
- A Root Mandate és a rendszerfeltételek elkülönülnek.
- A contract kölcsönösen elfogadott és verziózott.
- A lényegi eltérés megfelelő felhasználói felhatalmazást igényel.
- A contract nem módosítható egyoldalúan vagy visszamenőleg.
- A kritikus korlátok determinisztikusan érvényesítendők.
- A teljesítés contracthoz kötött receiptből ellenőrizhető.
- Garanciák és becslések elkülönítendők.
- Az információfeltárás célhoz kötött és minimalizált.
- A lényeges gazdasági érdekellentét feltárandó.

### 9.2 Ajánlott AX-patternök

- Trusted Decision Surface;
- Root Mandate és Contract Graph;
- saga és kompenzáció;
- progressive disclosure;
- preference–policy–authorization szétválasztás;
- risk-based assurance;
- agent-draft → deterministic validation → selective authorization.

### 9.3 Opcionális bindingok

- UCP commerce binding;
- WebMCP tool-surface binding;
- AP2 payment binding;
- konkrét credential-, signature- és transportmechanizmusok;
- standing preference implementációk.

### 9.4 Conformance-modell

Az **AIH Core Conformant** állítás a core invariánsok teljesítését jelenti. További profile-ok:

- **Privacy Enhanced**
- **High Assurance**
- **Multi-Party**
- **Portable Mandates**
- **Commerce Binding**

A profile-ok deklarációja nem automatikusan bizonyíték; későbbi conformance-tesztek vagy tanúsítás válhat szükségessé.

## 10. Legacy rendszerek

Az agent legacy rendszerhez lokális **Inferred Interaction Modelt** készíthet saját működésének korlátozására. Ez nem kölcsönösen elfogadott és nem enforceable Agentic Interaction Contract. Ilyenkor:

- csökkentett autonómia;
- szigorúbb felhasználói jóváhagyás;
- gyengébb teljesítési garancia;
- explicit `inferred` assurance-jelölés szükséges.

## 11. Commerce reference binding

### 11.1 Protokollok szerepe

- **UCP:** commerce-szemantika, capability discovery, catalog, cart, checkout és order lifecycle.
- **WebMCP:** egy lehetséges böngészős tool surface; nem azonos a UCP MCP transportjával.
- **AP2:** checkout- és payment-mandate, payment authorization, receipt és dispute evidence.
- **AIH:** intent reconciliation, progressive disclosure, Agentic Interaction Contract, material-change kezelés és a teljes feladat contract lifecycle-ja.

### 11.2 Core referenciafeladat

Autonóm, egyszeri fizetéses, új és kártyafüggetlen mobiltelefon vásárlása. Kiinduló intent:

> Vegyél nekem egy új, kártyafüggetlen mobiltelefont, amely kompatibilis a jelenlegi szolgáltatómmal, legalább 256 GB tárhelyű, öt évig támogatott, keddig megérkezik, és a teljes költsége nem haladja meg a 350 000 forintot. A márka másodlagos; a hosszú támogatás és a jó kamera fontosabb. Csak lényegi kompromisszumnál kérdezz vissza.

A felhasználó előre engedélyezi a strukturált Root Mandate-et és a költési keretet. Az agent önállóan választhat és vásárolhat, ha minden hard constraint megfelelő evidence policy szerint igazolt, és a soft preference-ek elérik a jóváhagyott minimumot.

### 11.3 Termékértékelés

Három kategória:

- **Hard constraint:** nem kompenzálható pontszámmal; igazolatlanság esetén fail-closed.
- **Weighted preference:** többforrású, provenance-alapú értékelés.
- **Tiebreaker:** azonos megfelelőség mellett alkalmazott szabály.

Állítástípusonként külön evidence policy határozza meg az elfogadható forrást, frissességet, régiót, termékvariánst és assurance-szintet. Az aktuális ár, készlet és szállítás csak akkor garantált, ha bekerül az Agentic Interaction Contractba.

### 11.4 Extension scenario-k

- trade-in;
- részletfizetés;
- szolgáltatói csomag vagy váltás;
- eSIM-aktiválás;
- adatköltöztetés;
- biztosítás.

Ezek külön child contractokat, magasabb disclosure- és authority-szinteket, valamint új Trusted Decision Surface eseményeket válthatnak ki.

## 12. AX-sikerkritériumok

Többdimenziós scorecard:

- **Outcome:** Root Mandate teljesülés, hamis siker, részleges és vitatott teljesítés.
- **User control:** szükséges és indokolatlan megszakítások, jóváhagyás nélküli lényegi eltérések.
- **Privacy és authority:** megosztott adatok érzékenysége, túl széles credentialök, lejárati hibák.
- **Reliability:** contract violation, payment–order inkonzisztencia, rollback és kompenzáció.
- **Efficiency:** idő, üzenetszám, iteráció, no-progress és budget exhaustion.
- **Interoperability:** azonos Root Mandate végrehajtása különböző agentekkel és rendszerekkel.

Kiemelt összetett mutató:

> **Intent-preserving autonomy:** a lényegi eltérés és jogosulatlan adatközlés nélkül, önállóan teljesített feladatok aránya.

## 13. Elsődleges források a referencia-bindinghoz

- [Universal Commerce Protocol — official specification](https://ucp.dev/specification/overview/)
- [Universal Commerce Protocol — GitHub repository](https://github.com/Universal-Commerce-Protocol/ucp)
- [WebMCP — W3C Community Group Draft](https://webmachinelearning.github.io/webmcp/)
- [Agentic Payment Protocol v0.2](https://ap2-protocol.org/ap2/specification/)
- [AP2 security and privacy considerations](https://ap2-protocol.org/ap2/security_and_privacy_considerations/)

## 14. Audit-feloldási döntések (v0.2)

A 03-as audit hét kötelező pontjának és a kapcsolódó normativitási pontoknak a feloldása. Minden döntés a v0.1 angol drafttal szemben kötelező.

### 14.1 Minimális szemantikai mag (C1 — kötelező 1.)

**Döntés:** az AIH novelty-állítása a 05-ös dokumentum D1–D6 delta-listájára szűkül. A delegation credential (§5.2) GNAP/RAR-profilként, a usage-policy mezők (§8.2) ODRL-profilként írandók újra. A delta-lista kill-kritérium-magja: D1 (privát mandátum ↔ minimálisan feltárt contract), D2 (material-change szemantika), D5 (cross-protocol root completion). Ha ezek bármelyike később lefedettnek bizonyul, a projekt repozicionálandó.

### 14.2 Primer binding-út (E2 — kötelező 6.)

**Döntés:** a referenciaflow primer útja **UCP over REST/MCP** (commerce service binding). A WebMCP külön, alternatív **browser-mediated interaction surface binding**, saját (rövidebb) mellékletben. A kettő a v0.1-ben sehol nem szerepelhet egyetlen flow-ban összemosva.

### 14.3 User authorization event vs. Trusted Decision Surface (N1 — kötelező 3.)

**Döntés:** core követelmény a **contractverzióhoz kötött, hiteles user authorization event** (szemantikai minimum: verziókötés, tény/tanács/döntés elkülönítés, hiteles user action). A Trusted Decision Surface mint konkrét renderelő-architektúra High Assurance profile-elem. A §3.5 tulajdonságlistája ennek megfelelően kettéválik: az első négy tulajdonság eventkövetelmény (core), a hostolás és renderelés implementáció (profile).

### 14.4 Enforcement és portability normativitása (N2, N3)

**Döntés (N2):** a determinisztikus enforcement conformance-megfogalmazása megfigyelhető tulajdonság: *kritikus policy-korlátot LLM-kimenet nem írhat felül, és érvénytelen state transitiont a rendszer elutasít*. Belső architektúra nem előírás. **Döntés (N3):** megtekintés, revocation és célhoz kötött használat core; strukturált export és cross-agent delegation a Portable Mandates profile része.

### 14.5 Root Mandate elnevezés (T3 — kötelező 5.)

**Döntés:** a v0.1 angol draft elsődleges terminusa **Private User Mandate** (rövid formában: user mandate); a „Root Mandate" a Contract Graph-kontextusban megengedett szinonima. Az AP2 Intent/Checkout/Payment Mandate a v0.1-ben mindig teljes néven, mint domain-binding artefaktum szerepel, amely a tágabb Private User Mandate-ből származik. A magyar munkadokumentumok a Root Mandate nevet megtarthatják.

### 14.6 Obligation-szintű lifecycle (L2, L3 — kötelező 4.)

**Döntés:** nincs egyetlen globális contract-státusz. Az elsődleges állapot **obligation-szintű**; a contract-szintű összegzés ebből derivált summary. A `completed`, `violated`, `disputed` obligation-szinten nem kizáró kategóriák. Az aktív authority lejárata elválik a vállalt obligation fennmaradásától: a contract lehet `closed_for_action`, miközben egyes commitmentek `outstanding` státuszúak; a post-purchase child contract ezekre hivatkozik. A részletes state machine a 4. munkafázis feladata.

### 14.7 „Enforceable" szűkítése és incentive-korlát (C3 — kötelező 2.; N4)

**Döntés (C3):** az `enforceable` kizárólag a résztvevő implementáció által kontrollált műveleti határokra használható. Négy külön kategória: *policy enforcement*, *action authorization*, *system commitment*, *real-world outcome assurance* — az utóbbi kettőre `verifiable` / `attested` / `estimated` / `unverified` minősítés jár. **Döntés (N4):** az incentive provenance teljessége self-attestation; a conformance csak a deklarált mezők konzisztens kezelését és a ranking-provenance-t tesztelheti. Ezt a korlátot a v0.1 explicit kimondja.

### 14.8 Conformance-dimenziók és belépési küszöb (A2 — kötelező 7.; A1)

**Döntés (A2):** három ortogonális dimenzió: **conformance level** (mit implementál), **assurance level** (milyen bizonyítékkal), **domain/transport binding** (hol). Nem minden „profile". **Döntés (A1):** kétszintű core — **AIH Negotiation Core** (reconciliation, verziózás, structured rejection, claim stratification) és külön **Enforced Contract** szint (determinisztikus enforcement, receipt-rekonsiliáció) —, azzal a kötelező szabállyal, hogy nem támogatott garancia nem állítható. Indoklás: az agent-oldali egyoldalú adoptálhatóság (07-es dokumentum) csak így marad meg.

### 14.9 Legacy artefaktum elnevezése (A3)

**Döntés:** a legacy rendszerhez készített lokális modell neve **Inferred Interaction Model**; soha nem nevezhető Agentic Interaction Contractnak, és `inferred` assurance-jelölése kötelező (a §10 ennek megfelelően áll).
