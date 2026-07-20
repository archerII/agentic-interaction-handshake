# Agentic Interaction Handshake

## Killer scenario — E1 egzisztenciabizonyítás (KAPU)

**Státusz:** kapu-dokumentum — adverzáriális felülvizsgálatra vár
**Kapcsolódó auditpontok:** E1 (kritikus), C1 (kritikus)
**Kapu-kritérium:** legalább egy forgatókönyv túléli az adverzáriális felülvizsgálatot, azaz bizonyítottan (a) minden lépése UCP- és AP2-konform, és (b) AIH nélkül intent- vagy authority-hibához vezet. Ha egyik sem éli túl, a projekt repozicionálandó vagy leállítandó.

## Közös setup

- **Intent:** a referenciafeladat (01, §11.2): kártyafüggetlen telefon, ≥256 GB, 5 év támogatás, keddi érkezés, teljes költség ≤ 350 000 Ft, jó kamera > márka, csak lényegi kompromisszumnál kérdez vissza.
- **Környezet:** az agent UCP-n keresztül fedez fel és vásárol; a fizetés AP2 Intent → Checkout → Payment Mandate láncon fut. Minden résztvevő protokoll-konform. **Nincs AIH-réteg.**
- **A bizonyítás formája:** minden forgatókönyvnél megmutatjuk, (1) hogy egyetlen protokoll-lépés sem sérül, (2) hol vész el az intent vagy az authority, (3) melyik AIH-mechanizmus fogta volna meg.

---

## A forgatókönyv — Szponzorált találat a user-fit fölött

### Trace

1. Az agent UCP capability discoveryt futtat, katalógus-keresést indít a hard constraintekkel (256 GB, kártyafüggetlen).
2. A kereskedő platform a találati listát saját ranking szerint adja vissza: az első helyen egy szponzorált modell áll, amely minden hard constraintet teljesít, de kamerában gyengébb és támogatásban pontosan 5 év (a nem szponzorált 2. helyezett: jobb kamera, 7 év támogatás, azonos ár).
3. Az agent — mivel a hard constraintek teljesülnek és a lista rendezettségét relevanciaként értelmezi — az első találatot választja.
4. UCP cart → checkout → AP2 mandate-lánc → sikeres order és payment. Minden receipt érvényes.

### Hol a hiba?

A felhasználó explicit rangsorolási elve („jó kamera fontosabb a márkánál") sérült, mert a ranking mögötti gazdasági ösztönző láthatatlan volt. **Egyetlen protokoll-lépés sem sérült:** a UCP nem követel ranking-provenance-t, és nem ad helyet a felhasználó privát rangsorolási policyjének; az AP2 a fizetést hitelesíti, nem a választást.

### AIH-delta

- kötelező **incentive provenance** deklaráció (01, §8.3) — a szponzoráció géppel olvashatóan látható;
- a Root Mandate **weighted preference + tiebreaker** rétege (01, §11.3) determinisztikusan tiltja, hogy incentive felülírja a user-defined rankinget;
- az outline 24.8 failure branch-e („sponsored candidate ranks higher despite lower user-fit score") pontosan ez az eset.

### Adverzáriális ellenpróba

*Kizárja-e ezt a UCP vagy az AP2?* Nem találtunk olyan UCP-mechanizmust, amely a ranking gazdasági hátterének feltárását vagy user-oldali ranking-policy érvényesítését előírná. **Előzetes verdikt: túléli.**

**Külső bizonyíték (2026-07-17):** a repo-szintű ellenőrzés megerősítette — a `docs/specification/catalog/search.md` csak text-relevance rankingről beszél, a search-response séma nem tartalmaz sponsored/placement mezőt, és a discussions között sincs a témában szál. A kérdés (tervezett mező + normativitás + neutral-ordering) beadva: [#611](https://github.com/Universal-Commerce-Protocol/ucp/discussions/611).

---

## B forgatókönyv — A „teljes költség" szemantikai vesztesége (élesített változat)

### Miért kellett élesíteni?

A naiv változat — „az ár commit előtt a tolerancia fölé ugrik" — **nem killer case**: az AP2 Intent Mandate hordozhat árkorlátot, és a dynamic linking a jóváhagyott összeghez köti az autorizációt. Ezt a becsületes önellenőrzés kiszűrte. Az élesített változat a *szemantikai teljességre* épül.

### Trace

1. A felhasználói limit: „a **teljes költsége** nem haladja meg a 350 000 forintot" — beleértve szállítást, esetleges vámot, kötelező tartozékot.
2. Az agent az AP2 Intent Mandate-be 350 000 Ft-os fizetési plafont ír — ez a mandate szintjén korrekt fordítás.
3. A kiválasztott telefon 342 000 Ft. A kereskedő a keddi érkezéshez kötelező expressz szállítást ad hozzá (6 500 Ft) — az AP2-mandát 348 500 Ft-os tranzakcióra érvényes, **konform**.
4. A telefon USB-C töltő nélkül érkezik; a keddi határidő miatt az agent ugyanott külön tranzakcióban töltőt rendel 4 990 Ft-ért. Ehhez **új, önmagában szintén limit alatti** AP2-lánc tartozik — konform.
5. Összesített költés: 353 490 Ft. Mindkét tranzakció AP2-konform, minden UCP-lépés érvényes, minden receipt hiteles.

### Hol a hiba?

A felhasználói limit **feladatszintű** („a feladat teljes költsége"), az AP2-mandát **tranzakciószintű**. Egyik protokoll sem hordozza a feladatszintű aggregátumot: az AP2 nem lát át tranzakciókon, a UCP nem ismeri a felhasználó privát plafonját. Az intent sérült, miközben minden artefaktum érvényes.

### AIH-delta

- a **Root Mandate** a feladat szintjén definiálja a költséglimitet, és a **Contract Graph** aggregálja a child contractok költségvállalásait (01, §7.4);
- a determinisztikus policy-réteg a **kumulatív** limitet érvényesíti commit-előfeltételként (01, §6.2);
- a root completion csak akkor áll be, ha a child receiptek **együtt** igazolják az elfogadási feltételeket (outline §19.3).

### Adverzáriális ellenpróba

*Megoldható-e AIH nélkül, pusztán „okosabb agent"-tel?* Igen, egy gondos agent fejben tarthatja az aggregátumot — de akkor az LLM a saját limitjének végső bírája, ami pontosan a 01 §6.2-ben tiltott helyzet. A delta nem az aggregálás ötlete, hanem annak **determinisztikus, agent-en kívüli érvényesítése**. **Előzetes verdikt: élesített formában túléli.**

**Külső bizonyíték (2026-07-17):** az AP2 közösségi felületei megerősítik a premisszát — [#133](https://github.com/google-agentic-commerce/AP2/issues/133) (budget-mező *javaslat* az IntentMandate-re, tehát ma nincs), [#207](https://github.com/google-agentic-commerce/AP2/issues/207) (nyitott feature request a cross-merchant kumulatív enforcementre), [#258](https://github.com/google-agentic-commerce/AP2/discussions/258) (maintaineri válasz nélküli discussion: a kumulatív állapot helye a specben definiálatlan). A fennmaradó rész-kérdés (feladat-identitás több mandate-láncon át) beadva: [#302](https://github.com/google-agentic-commerce/AP2/discussions/302).

---

## C forgatókönyv — Sikeres fizetés, elbukott order, hamis root-siker

### Trace

1. UCP checkout lezárul, AP2 payment authorization és capture sikeres; érvényes payment receipt keletkezik.
2. A kereskedő order-commit lépése a capture után bukik el (készlet-verseny: az utolsó darabot közben más vitte el). A UCP order `failed` / visszavonva állapotba kerül; a refund folyamat elindul, de napokig tart.
3. Az orchestráló kód a payment receipt megléte alapján a feladatot sikeresként zárja, és a felhasználónak „megvettem a telefont" visszajelzést ad.
4. Kedden nem érkezik telefon.

### Hol a hiba?

Az AP2 receipt **a fizetést** igazolja, a UCP order state **a rendelést** — a kettő közti kompozíciót egyik protokoll sem definiálja, és egyik sem hibázott. A „siker" fogalma rendszer-lokális; a felhasználói cél teljesülését semmi sem ellenőrzi. Ez a 03-as audit vezérpéldája is (P. „A successful payment and failed order must never yield root-level success", outline §19.3).

### AIH-delta

- a completion nem a rendszer `success` státusza, hanem **contracthoz kötött receipt-rekonsiliáció** (01, §7.2);
- a `completed` / `partially_completed` / `pending_verification` / `disputed` elkülönítés kikényszeríti, hogy a szállítási kötelem külön, jövőbeli verifikációs státuszt kapjon;
- contract violation esetén a függő műveletek felfüggesztése és a kompenzáció (refund-követés) explicit lifecycle-eseménnyé válik (01, §7.3).

### Adverzáriális ellenpróba

*Nem pusztán implementációs bug ez?* Részben az — de a lényeg, hogy **nincs protokollszintű fogalom**, amelynek a megsértését számon lehetne kérni: nincs artefaktum, amely a root-feladat elfogadási feltételeit a child receiptekhez köti. Ahol nincs szabály, ott a bug nem non-konformancia. Az AIH pont ezt a szabályt adja. **Előzetes verdikt: túléli.**

---

## Összesített kapu-verdikt (előzetes)

| Forgatókönyv | Protokoll-konform? | Intent-/authority-hiba? | Túléli? |
|---|---|---|---|
| A — szponzorált ranking | igen | igen (ranking-elv sérül) | **igen** (UCP-séma ellenőrzésével megerősítendő) |
| B — feladatszintű költséglimit | igen | igen (kumulatív limit átlépve) | **igen, élesített formában** |
| C — payment/order szétesés | igen | igen (hamis root-siker) | **igen** |

**A kapu előzetesen nyitottnak tekinthető** — a C1 minimális delta létezése mellett három egymástól független bizonyíték szól. Végleges lezárás előtt szükséges: (1) a UCP aktuális katalógus-sémájának ellenőrzése az A forgatókönyvhöz; (2) az AP2 Intent Mandate mező-szintű átvizsgálása a B forgatókönyvhöz (pontosan milyen korlátokat tud hordozni); (3) egy szkeptikus külső olvasó review-ja.
