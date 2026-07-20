# Agentic Interaction Handshake

## Kritikus konzisztencia-audit

**Auditált artefaktumok:**

- `01-decision-record-hu.md`
- `02-rfc-outline-en.md`

**Audit célja:** az eddigi döntések közötti ellentmondások, rejtett előfeltevések, scope-túllépések és még nem bizonyított protokollállítások feltárása. Ez az audit szándékosan nem tekinti a koncepciót késznek.

## Vezetői összegzés

Az Agentic Interaction Handshake koherens problémát céloz: a technikai tool access és a legitim, intentet megőrző interakció közötti hiányzó szerződéses réteget. A legerősebb differenciáló állításai:

1. a Root Mandate privát marad, és csak célhoz kötött állítások kerülnek a rendszerhez;
2. a létrejövő Agentic Interaction Contract verziózott és kritikus részeiben determinisztikusan érvényesített;
3. a material-change kezelés összeköti az autonómiát a felhasználói kontrollal;
4. a completion nem azonos a rendszer `success` státuszával;
5. a pattern a UCP, WebMCP és AP2 fölött/között kíván működni, nem helyettük.

A legnagyobb jelenlegi kockázat nem technikai részlethiány, hanem a fogalom túlterhelése. Az Agentic Interaction Contract egyszerre próbál authority-, privacy-, negotiation-, execution-, outcome-, evidence-, incentive- és orchestration-keret lenni. A v0.1 RFC-nek bizonyítania kell, hogy ezek mögött van egy valóban minimális közös mag, különben a javaslat „minden jó agentikus tulajdonság gyűjtőfogalmává” válik.

## 1. Kritikus kérdések

### C1 — Mi a minimális új szemantikai mag?

**Súlyosság:** kritikus  
**Feszültség:** A UCP már támogat capability discoveryt, verzióegyeztetést, profilokat és commerce-primitíveket. Az AP2 már mandate-eket, verziókat, receiptet és dispute evidence-t definiál. A WebMCP már strukturált tool surface-t ad.

**Kockázat:** Az AIH új terminológiával újracsomagolhat meglévő mechanizmusokat.

**Szükséges feloldás a v0.1 előtt:** fogalmazzunk meg egy 5–8 elemes minimális delta-listát. Előzetes jelölt:

- privát Root Mandate ↔ minimálisan feltárt bilateral contract;
- intent-preserving material-change semantics;
- guarantee/estimate/unverified claim megkülönböztetés;
- contracthoz kötött authority és user approval;
- execution receipt ↔ Root Mandate acceptance összerendelés;
- több protokollon átívelő contract lifecycle.

### C2 — A „kölcsönösen elfogadott” contract és a statikus rendszer viszonya

**Súlyosság:** kritikus  
**Feszültség:** A rendszer oldalán nem feltételezünk agentet vagy tárgyaló intelligenciát, mégis kölcsönös megállapodásról beszélünk.

**Lehetséges feloldás:** a rendszer acceptance-je determinisztikus protokollesemény, nem mentális vagy agentikus beleegyezés. Az RFC-nek kerülni kell az antropomorf nyelvet: a rendszer validál, counteroffert ad, elfogad vagy elutasít egy contractverziót.

### C3 — „Enforceable” pontos jelentése

**Súlyosság:** kritikus  
**Feszültség:** A contract technikailag kikényszeríthetőnek van nevezve, miközben az AIH nem írja elő a rendszer belső architektúráját, és nem garantálja az állítások igazságát.

**Kockázat:** túlzó biztonsági állítás.

**Javasolt pontosítás:** az `enforceable` csak a résztvevő implementáció által kontrollált műveleti határokra vonatkozhat. A külső világ eredményeihez `verifiable`, `attested`, `estimated` vagy `unverified` minősítés kell. A v0.1 különítse el:

- policy enforcement;
- action authorization;
- system commitment;
- real-world outcome assurance.

### C4 — Determinisztikus material-change vs. kontextuális jelentés

**Súlyosság:** kritikus  
**Feszültség:** A material-change trigger determinisztikus, de azt, hogy egy változás módosítja-e az intent jelentését, gyakran LLM értelmezi.

**Kockázat:** a determinisztikus enforcement csak egy hibásan lefordított mandate-et érvényesít pontosan.

**Javasolt feloldás:** a determinisztikus réteg csak strukturált dimenziókat és policyket validál. A szemantikai fordítás confidence/provenance-köteles, és a magas hatású vagy alacsony bizalmú mezők authorizationt igényelnek. Ezt nem szabad teljes determinisztikus megoldásként kommunikálni.

### C5 — Agentic Interaction Contract vagy technikai szerződéscsalád?

**Súlyosság:** magas  
**Feszültség:** Egy contractban szerepel outcome, authority, disclosure, evidence, compensation, incentive és retention.

**Kockázat:** túl nagy, minden domainre nehezen szabványosítható artefaktum.

**Vizsgálandó alternatíva:** az Agentic Interaction Contract legyen moduláris envelope:

- core agreement envelope;
- authority reference;
- disclosure policy;
- execution/commit module;
- evidence/receipt module;
- domain extensionök.

Ez közelebb állna a UCP composable capability-modelljéhez.

## 2. Normativitási feszültségek

### N1 — Trusted Decision Surface: core vagy High Assurance?

**Súlyosság:** magas  
**Feszültség:** A felhasználói jóváhagyás megbízhatóságához szükségesnek tűnik, de a döntési jegyzőkönyv ajánlott patternként és High Assurance elemként kezeli.

**Javasolt feloldás:** core követelmény legyen a verzióhoz kötött, hiteles user authorization event. A Trusted Decision Surface konkrét, determinisztikus renderelő modellje maradjon ajánlott/High Assurance profile. Így a szemantikai minimum kötelező, az UI-host architektúra nem.

### N2 — Determinisztikus enforcement mint core követelmény

**Súlyosság:** magas  
**Feszültség:** Az RFC nem ír elő belső architektúrát, mégis determinisztikus enforcementet követel.

**Feloldás:** conformance szempontból megfigyelhető tulajdonságot kell definiálni: kritikus policy-korlátot nem írhat felül LLM-output, és az érvénytelen state transitiont a rendszernek el kell utasítania. A megvalósító belső komponensszerkezete szabad.

### N3 — Portability mint felhasználói kontroll

**Súlyosság:** közepes  
**Feszültség:** A mandate-export és más agenthez delegálás elfogadott felhasználói kontroll, de interoperábilis formátum nélkül nem tesztelhető core invariant.

**Javaslat:** a megtekintés, revocation és célhoz kötött használat core; a strukturált export és cross-agent delegation a Portable Mandates profile része.

### N4 — Incentive provenance kikényszeríthetősége

**Súlyosság:** magas  
**Feszültség:** Kötelező disclosure-t kérünk, de az AIH nem tudja megállapítani, hogy egy jutalékot elhallgattak-e.

**Javaslat:** a core csak a deklarált incentive mezők és a ranking provenance konzisztens kezelését tesztelheti. A teljesség assurance, audit vagy jogi kötelezettség kérdése. Az RFC ne ígérjen technikai bizonyítást ott, ahol csak self-attestation van.

## 3. Privacy és accountability feszültségek

### P1 — Durable evidence vs. data minimization

**Súlyosság:** kritikus  
**Feszültség:** Tartós bizonyítékláncot és minimális retentiont akarunk egyszerre.

**Kockázat:** a hash vagy commitment továbbra is személyes adat vagy korrelációs azonosító lehet; önmagában nem bizonyítja a mögöttes tartalom jogszerűségét.

**Szükséges pontosítás:** adatmezőnként külön retention és disclosure policy; kriptográfiai commitment csak technikai eszköz, nem privacy-garancia. A jogi megőrzési kötelezettségek és törlési jogok implementáció- és joghatóságfüggők.

### P2 — Contract Graph privacy vs. dependency proof

**Súlyosság:** magas  
**Feszültség:** A child résztvevő nem láthatja a teljes gráfot, de tudnia kell, hogy a saját commitjának milyen külső előfeltétele van.

**Nyitott kérdés:** milyen minimális dependency proof igazolja például a payment authorizationt anélkül, hogy más kereskedőket vagy teljes vásárlási stratégiát felfedne?

**Lehetséges irány:** opaque dependency handle + státuszattestáció + célhoz kötött verifier audience.

### P3 — Cross-contract usage policy és a felhasználói jogok

**Súlyosság:** közepes  
**Feszültség:** A rendszer usage policy-t rendelhet az adathoz, de nem tehet publikus tényt mesterségesen bizalmassá és nem írhat felül jogot.

**Javaslat:** a policy metadata legyen deklarált rendszerfeltétel, ne automatikusan érvényes jogi minősítés. Az agent külön kezelje a technikai contractot és a magasabb rendű policy/jogi szabályt.

## 4. Lifecycle és distributed execution

### L1 — Saga mint ajánlott minta vagy AIH-felelősség

**Súlyosság:** magas  
**Feszültség:** A saga fontos a commerce-demóhoz, de nem minden agent–system interakció több résztvevős vagy kompenzálható.

**Javaslat:** a bilateral AIH core ne követeljen sagát. A saga a Multi-Party profile része legyen. A core-nak csak dependency, commit, reversibility és compensation metadata bővíthetőségét kell biztosítania.

### L2 — Checkout lezárása vs. tartós kereskedői kötelezettség

**Súlyosság:** magas  
**Feszültség:** A checkout-contract rövid életű, miközben a szállítás, garancia és return policy tovább él.

**Javasolt modell:** különítsük el az aktív authority lejáratát a vállalt obligation fennmaradásától. A contract `closed_for_action` lehet, miközben egyes commitments `outstanding` állapotúak. A post-purchase contract ezekre hivatkozik.

### L3 — Completion state túl egyszerű

**Súlyosság:** magas  
**Feszültség:** Egy contract egyszerre lehet teljesített egyes obligationökben és megsértett másokban.

**Javaslat:** ne egyetlen globális státuszt használjunk. Legyen obligation-szintű state, és abból származtatott contract summary. A `completed`, `violated` és `disputed` nem feltétlenül kölcsönösen kizáró kategóriák.

### L4 — Negotiation monotonicitás

**Súlyosság:** közepes  
**Feszültség:** „Minden counteroffer szűkítse a nyitott kérdéseket” túl erős lehet; egy új feltétel legitim módon új ágat nyithat.

**Javaslat:** ne matematikai monotonicitást követeljünk, hanem mérhető semantic progress-t vagy új evidence-t. A budget és no-progress detector legyen implementációs policy, nem globálisan bizonyított konvergencia.

## 5. Existing-protocol boundary audit

### E1 — UCP-átfedés

**Súlyosság:** kritikus  
**Megfigyelés:** A UCP `/.well-known/ucp` profilt, capability intersectiont, verziózást, transport bindingokat és AP2 extensiont biztosít.

**AIH-delta, amelyet példával kell bizonyítani:** a platform-capability intersection nem fejezi ki a privát user mandate-et, a material-change küszöböt, a disclosure envelope-ot vagy a teljes Root Mandate completiont.

**Teszt:** mutassunk olyan telefonvásárlási helyzetet, amely technikailag teljesen UCP-konform, de AIH nélkül mégis intent- vagy authority-hibához vezet.

### E2 — WebMCP és UCP MCP nem azonos

**Súlyosság:** kritikus  
**Megfigyelés:** A WebMCP browser-side JavaScript tool surface. A UCP MCP binding backend MCP/OpenRPC transport. Az RFC jelenlegi referenciaflow-ja mindkettőt említi, de nem bizonyítja, hogy egyszerre szükségesek.

**Javaslat:** két külön bindingként kezeljük:

- UCP over REST/MCP/A2A — commerce service binding;
- WebMCP — browser-mediated interaction surface binding.

A referenciaflow válasszon egy primer utat, a másikat alternatív bindingként mutassa be.

### E3 — AP2-átfedés

**Súlyosság:** kritikus  
**Megfigyelés:** AP2 már definiál Checkout Mandate-et, Payment Mandate-et, receiptet, verziót és dispute evidence-t.

**Javasolt határ:** AIH ne definiáljon új payment authorizationt vagy AP2-vel párhuzamos receiptet. Az AIH completion model hivatkozzon AP2 artefaktumokra mint child evidence-re. Az AIH Root Mandate maradjon tágabb a konkrét checkout/payment mandátnál.

### E4 — Európai megfelelőség

**Súlyosság:** magas  
**Megfigyelés:** AP2 támogat SCA/dynamic-linking szempontból releváns mechanizmusokat, de ebből nem következik blanket EU compliance.

**Javaslat:** csak konkrét mechanizmus-kompatibilitást állítsunk; jogi megfelelőséget ne.

## 6. Evidence és termékválasztás

### V1 — „Jó kamera” pontozásának normativitása

**Súlyosság:** magas  
**Feszültség:** Provenance-alapú score auditálható, de a súlyok, forrásválasztás és normalizáció továbbra is agent inference lehet.

**Javaslat:** a reference binding definiáljon egy konkrét, demonstrációs scoring policy-t, de ne tegye domainfüggetlen core elemmé. Az autonóm commit feltétele ne pusztán score legyen, hanem minimum evidence coverage és uncertainty threshold is.

### V2 — Merchant commitment vs. third-party fact

**Súlyosság:** magas  
**Feszültség:** A kereskedő garantálhat árat és szállítást, de nem feltétlenül tudja garantálni a gyártó ötéves támogatását vagy a kamera objektív minőségét.

**Javaslat:** minden acceptance criterionhoz legyen felelős issuer/verifier. A contract ne emeljen harmadik félre vonatkozó állítást automatikusan merchant guarantee-vé.

### V3 — Frissesség és commit-time revalidation

**Súlyosság:** közepes  
**Megfigyelés:** ár, készlet és szállítás gyorsan változik.

**Javaslat:** a contractmezők kapjanak `valid_until` vagy revalidation policy-t. A commit előtti frissítés új contractverziót igényelhet, ha a garantált feltétel változik.

## 7. Terminológiai kockázatok

### T1 — „Contract” jogi félreérthetősége

**Súlyosság:** közepes  
**Javaslat:** az RFC első használatkor mondja ki, hogy az Agentic Interaction Contract technikai artefaktum; jogi hatása implementáció- és joghatóságfüggő. Ne használja a `legally binding` kifejezést.

### T2 — Rövidítések

**Súlyosság:** alacsony  
**Megfigyelés:** AIH és AIC több más fogalommal ütközhet.

**Javaslat:** a v0.1-ben az Agentic Interaction Handshake teljes név domináljon. Rövidítés csak terminológiai keresés után kerüljön a címbe vagy brandingbe.

### T3 — Mandate vs. AP2 Mandate

**Súlyosság:** magas  
**Feszültség:** A `Root Mandate` könnyen összekeverhető az AP2 Intent/Checkout/Payment Mandate fogalmaival.

**Javaslat:** definiáljuk explicit módon a kapcsolatot és fontoljuk meg a `Private User Mandate` vagy `Root User Mandate` nevet. Az AP2 mandate legyen domain binding artefaktum, amely a szélesebb root authorityből származik.

## 8. Adoption és conformance

### A1 — Core belépési küszöb

**Súlyosság:** magas  
**Feszültség:** A core jelenleg verziózást, mutual acceptance-et, deterministic enforcementet, receiptet, privacy-t és incentive disclosure-t egyszerre követel.

**Kockázat:** a rendszer túl nehéz ahhoz, hogy fokozatosan adoptálják; minden részleges implementáció „nem AIH”.

**Vizsgálandó opciók:**

1. szigorú core megtartása és adapteres adoption;
2. `AIH Negotiation Core` + külön `Enforced Contract` profile;
3. core feature negotiation, amely egyértelműen tiltja a nem támogatott garancia állítását.

A döntést a biztonsági jelentés és az adoptálhatóság közötti trade-off alapján kell meghozni.

### A2 — Assurance profile-ok ortogonalitása

**Súlyosság:** közepes  
**Feszültség:** A High Assurance, Privacy Enhanced, Multi-Party, Portable Mandates és Commerce Binding részben képesség-, részben assurance-, részben domainprofile.

**Javaslat:** három külön dimenzió:

- conformance level;
- assurance level;
- domain/transport binding.

Ne nevezzünk mindent profile-nak.

### A3 — Legacy inferred contract elnevezése

**Súlyosság:** közepes  
**Kockázat:** az `inferred contract` félreérthetően kölcsönös megállapodást sugall.

**Javaslat:** nevezzük `Local Interaction Policy` vagy `Inferred Interaction Model` artefaktumnak. Soha ne `Agentic Interaction Contractnak`.

## 9. Javasolt módosítások a teljes v0.1 draft előtt

### Kötelező

1. Definiálni az AIH minimális új szemantikai magját és UCP/WebMCP/AP2-deltáját.
2. Szűkíteni az `enforceable` állítás jelentését.
3. Szétválasztani a user authorization eventet a Trusted Decision Surface konkrét implementációjától.
4. Megoldani az obligation-szintű lifecycle és a contract summary viszonyát.
5. Tisztázni a Root Mandate és AP2 Mandate terminológiai kapcsolatát.
6. Primer commerce transport/binding utat választani; a WebMCP-t és a UCP MCP-t nem összemosni.
7. A conformance-, assurance- és domain-binding dimenziókat különválasztani.

### Erősen ajánlott

8. Moduláris Agentic Interaction Contract envelope vizsgálata.
9. Minimális dependency-proof modell kidolgozása a Contract Graphhoz.
10. A reference scoring policy uncertainty- és evidence-coverage feltételeinek definiálása.
11. Konkrét UCP-konform, de AIH nélkül hibás telefonvásárlási failure case megírása.
12. Az incentive provenance self-attestation korlátjának explicit megnevezése.

## 10. Auditált, ideiglenesen stabil állítások

Az alábbi állítások jelenleg belsőleg konzisztensnek tűnnek:

- Az agent a felhasználó delegált képviselője, nem semleges mediátor.
- A teljes user intent privát; csak minimális, célhoz kötött állítások kerülnek ki.
- A technikai capability discovery nem azonos az interakciós megállapodással.
- A lényegi eltérés és a technikai paraméterezés külön kezelendő.
- Az LLM nem lehet saját authority-jának végső érvényesítője.
- Contractmódosítás nem lehet egyoldalú vagy visszamenőleges.
- A completion receipt nem azonos automatikusan a felhasználói cél teljesülésével.
- A rövid életű authority és a tartós accountability különválasztandó.
- Az AIH-nek meglévő protokollokkal kell komponálnia, nem azokat újradefiniálnia.
- Az AX sikerét többdimenziós scorecarddal kell mérni; a puszta sebesség vagy biztonság önmagában félrevezető.

## 11. Ajánlott következő munkaszakasz

Mielőtt elkészül a teljes angol v0.1 RFC:

1. döntsük el a hét kötelező auditpont feloldását;
2. rajzoljuk meg az obligation-szintű state machine-t;
3. készítsük el a mobiltelefon-vásárlás message trace-ét legalább három failure branch-csel;
4. készítsünk egy pontos UCP/WebMCP/AP2 responsibility matrixot;
5. csak ezután írjuk meg a normatív `MUST/SHOULD/MAY` szöveget.
