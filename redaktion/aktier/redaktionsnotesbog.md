# Aktier med Grok – Redaktionsnotesbog

Opdateret efter nr. 2 (august 2026, *"Fire dips, stadig intet udsalg i indekset"*).  
OpenRouter: **kun** `.env.aktier` (nøgle endnu ikke oprettet). Imagine: `.env.local`.

## Identitet

**Aktier der er faldet for langt, ser for billige ud, og har et argument for de næste 3–6 måneder.**

- Konkrete, kildedækkede købskandidater på NYSE, Nasdaq, Euronext, Nasdaq Copenhagen, Oslo Børs og Nasdaq Stockholm.
- Ikke gururåd, ikke "tips", ikke daytrading.
- Hård dokumentation: pris, 52-ugers interval, P/E (trailing og forward), P/B, EV/EBITDA, udbytte, og en præcis invalidation.
- Disclaimeren er ikke pynt — magasinet giver ikke personlig investeringsrådgivning.

**vs andre titler:** KRAFTEN dækker energiaktier som sektor; Aktier med Grok dækker værdiansættelse på tværs af sektorer. DOSIS dækker sundhed; vi dækker NOVO-B som aktie, ikke som medicin.

## Format

- **Artikeltal:** ~10–12 (inkl. Leder, Markedet, features, Tallet, ETF'erne, Porteføljen, Rygtebørsen, Bagsnit).
- **Ordmål:** 400–700 for features (kandidat-artikler), 150–250 for Leder, 400–600 for Markedet, 500–700 for Tallet (kildetabel).
- **Standard `mustCite`:** 2–3 for kandidat-features (Yahoo Finance + virksomhedskilde), 3+ for Markedet, 0 for Leder/Rygtebørsen.
- **Hårde tal i hver kandidat-artikel:** ticker, børs, pris, 52w interval, % fra top, P/E (trail/fwd), P/B, invalidation.
- **Jargon-forklaring:** P/E (*price-to-earnings*, kurs/indtjening), P/B (*price-to-book*, kurs/bogført værdi), EV/EBITDA, drawdown (fald fra toppen), forward P/E (forventet), trailing P/E (bagudrettet).
- **Sleeves:** CORE (stor position, høj overbevisning), SATELLITE (mindre position), BINARY (binært udfald, fx omkring regnskab), YIELD (udbyttefokus).

## Nr. 1 — udgivet (2026-08-29)

**Tema:** Fem kandidater i et marked uden bred nedtur  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald. `productionCostUSD: 0`.

**Fem kandidater:**
1. **NOVO-B.CO** (Novo Nordisk, København) — DKK 295,50, −27,9 % fra top, trail P/E 11,25, CORE.
2. **LULU** (Lululemon, Nasdaq) — $120,81, −46,5 % fra top, trail P/E 9,31, SATELLITE/BINARY.
3. **ZTS** (Zoetis, NYSE) — $77,34, −50,2 % fra top, trail P/E 12,24, SATELLITE.
4. **RI.PA** (Pernod Ricard, Euronext Paris) — €63,20, −37,1 % fra top, yield 7,29 %, YIELD.
5. **BMW.DE** (BMW, Xetra) — €62,64, −36,0 % fra top, P/B 0,38, CYCLICAL.

## Nr. 2 — udgivet (2026-08-31)

**Tema:** Fire dips, stadig intet udsalg i indekset  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**Fire nye kandidater (pris 28. aug 2026 lukke):**
1. **PYPL** (PayPal, NasdaqGS) — $53,66 (−12,71 % fredag), −32,3 % fra top, trail P/E 11,62, SATELLITE. Deal-break washout.
2. **YAR.OL** (Yara International, Oslo Børs) — NOK 446,40, −25,5 % fra top, trail P/E 7,82, yield 4,93 %, YIELD.
3. **HUSQ-B.ST** (Husqvarna, Nasdaq Stockholm) — SEK 37,98, −29,7 % fra top, P/B 0,83 (under bog), SATELLITE.
4. **AD.AS** (Ahold Delhaize, Euronext Amsterdam) — €30,57, −28,1 % fra top, +0,8 % over 52w bund, yield 4,06 %, YIELD.

**Porteføljen (fra nr. 1):** NOVO-B, LULU, ZTS, RI.PA, BMW — alle uændret. LULU aflægger Q2 3. sep.

**Rygtebørsen (afviste):** FISV (følger, ikke feature), CHTR (D/E 441 %, short 51,6 %), ELUX-B.ST (dilution-fælde), STLAP.PA, ORCL, CMCSA, ERIC-B.ST, Ørsted.

**ETF-vurdering:** Ingen ETF anbefales. SPY/VOO −1,3 %, QQQ −4,3 %, EUNL −1,2 %, EXS1 −0,2 % (på top). Rabat kun i enkeltnavn.


## Produktion

```bash
python3 production/load_env.py aktier   # når .env.aktier oprettes
```

**Nøgle mangler:** `.env.aktier` er endnu ikke oprettet. Nr. 1 og nr. 2 er editor-led. Før kommissionerede artikler kan produceres, skal ejeren oprette en dedikeret OpenRouter-nøgle.

## Nr. 3 — udgivet (2026-09-07)

**Tema:** LULU invalideret — fem nye dips mens indekset holder toppen  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**LULU invalideret:**
- Q2 regnskab 3. sep 2026: omsætning −4 %, comps −10 %, FY-guide skåret til $10,35–10,50 mia.
- Aktien faldt 17,4 % til $100,61 (nu ~55 % under 52w top).
- Per notesbog-regel: guide-down = invalideret, ud af porteføljen.
- Tab fra nr.1: ~$120,81 → $100,61 = ~17 %.

**Fem nye kandidater (pris 4. sep 2026 lukke):**
1. **NKE** (Nike, NYSE) — $38,40, −50,1 % fra top, trail P/E 18,30, P/B 3,83, yield 4,3 %, SATELLITE.
2. **DECK** (Deckers/HOKA/UGG, NYSE) — $85,81, −31,3 % fra top, trail P/E ~12, P/B ~5, SATELLITE.
3. **BSX** (Boston Scientific, NYSE) — $47,80, −56,3 % fra top, trail P/E ~19, P/B ~2,7, SATELLITE.
4. **VOLCAR-B.ST** (Volvo Cars, Stockholm) — SEK 18,86, −48,4 % fra top, P/E 5,94, P/B 0,37, SATELLITE.
5. **MBG.DE** (Mercedes-Benz, Xetra) — €47,69, −23,5 % fra top, P/E 8,93, P/B ~0,49, yield 7,3 %, YIELD.

**Porteføljen (efter LULU exit):**
- Fra nr.1: NOVO-B (hold), ZTS (hold), RI.PA (hold), BMW.DE (hold).
- Fra nr.2: PYPL (+1 %), YAR.OL (+2 %), HUSQ-B.ST (+3 %), AD.AS (+4 %).
- 9 kandidater aktive fra nr.1+nr.2.

**Rygtebørsen (afviste):** CMCSA (−19 %, ikke nok rabat), BALD-B.ST (for illikvid), RNO.PA (foretrækker MBG), LULU som re-pick (nej).

**ETF-vurdering:** Ingen ETF anbefales. SPY −1,2 %, QQQ −3,9 %, EUNL −1,0 %. P/E ~25 på S&P 500. Rabat kun i enkeltnavn.

## Nr. 4 — udgivet (2026-09-14)

**Tema:** Comcast endelig med — Rockwool åbner København-siden  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**Fem nye kandidater (pris 11. sep 2026 lukke):**
1. **CMCSA** (Comcast, NasdaqGS) — $25,20, −23,3 % fra top, trail P/E 8,08, yield 5,24 %, CORE/YIELD.
2. **STZ** (Constellation Brands, NYSE) — $122,45, −27,4 % fra top, trail P/E 11,67, yield 3,36 %, CORE.
3. **CAP.PA** (Capgemini, Euronext Paris) — €102,9, −32,8 % fra top, trail P/E 13,1, fwd 7,5, CORE.
4. **WKL.AS** (Wolters Kluwer, Euronext Amsterdam) — €66,24, −43,6 % fra top, trail P/E 11,3, yield 3,9 %, CORE.
5. **ROCK-B.CO** (Rockwool, Nasdaq Copenhagen) — DKK 190,4, −22,2 % fra top, fwd P/E 12,6, yield 2,2 %, CORE.

**Porteføljen (fra nr.1+nr.2+nr.3):**
- Fra nr.1: NOVO-B (hold), ZTS (hold), RI.PA (hold), BMW.DE (hold).
- Fra nr.2: PYPL (+2 %), YAR.OL (+2 %), HUSQ-B.ST (+3 %), AD.AS (+1 %).
- Fra nr.3: NKE (−1 %), DECK (0 %), BSX (0 %), VOLCAR-B.ST (+1 %), MBG.DE (−1 %).
- 14 kandidater aktive fra nr.1+nr.2+nr.3, ingen invalidationer.

**Rygtebørsen (afviste):** FISV (−62 %, falling knife), UPS (−18 %, under screen), DG (P/E ~16), BALD-B (illikvid), CHTR (leverage veto), CPB/CAG/GIS (value-trap), STLAP/ELUX (traps), ERIC (ikke billig), ORSTED (ingen trail P/E), RNO/VOW3 (auto-overlap), COLO/AMBU/GN (dyre).

**ETF-vurdering:** Ingen ETF anbefales. SPY −1,9 %, QQQ −4,5 %, OMXS30 −0,4 %. P/E ~24,7 på S&P 500. Rabat kun i enkeltnavn.

## Nr. 5 — udgivet (2026-09-21)

**Tema:** Efter Fed: Adobe til rabat — yield i UPS, Sanofi, Telenor og Telekom  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**Fem nye kandidater (pris 18. sep 2026 lukke):**
1. **ADBE** (Adobe, NasdaqGS) — $248,92 (−32,8% fra 52w top $370,31). Trail P/E 15,0, fwd 10,0, P/B 8,9 (asset-light), ingen udbytte. CORE. GenAI-frygt vs. 90% recurring.
2. **UPS** (United Parcel Service, NYSE) — $99,06 (−19,1% fra 52w top $122,41). Trail P/E 15,1, fwd 12,5, yield 6,6%. CORE/YIELD. Near-miss i nr.4, nu klar.
3. **SAN.PA** (Sanofi, Euronext Paris) — €74,05 (−18,8% fra 52w top €91,15). Trail P/E 19,3, **fwd 8,7**, P/B 1,33, yield 5,4%. CORE/YIELD. Dupixent-pipeline.
4. **TEL.OL** (Telenor, Oslo Børs) — NOK 132,00 (−26,1% fra 52w top NOK 178,70). Trail P/E 11,3, yield 7,2%. YIELD. Defensiv nordisk cash.
5. **DTE.DE** (Deutsche Telekom, Xetra) — €27,11 (−21,1% fra 52w top €34,36). Trail P/E 15,8, fwd 11,8, yield 3,5%. CORE/YIELD. ~50% T-Mobile US.

**Porteføljen (fra nr.1+nr.2+nr.3+nr.4):**
- Fra nr.1: NOVO-B (hold), ZTS (hold, nær low), RI.PA (hold), BMW.DE (hold).
- Fra nr.2: PYPL (hold), YAR.OL (hold), HUSQ-B.ST (hold), AD.AS (hold).
- Fra nr.3: NKE (**BINÆRT** Q1 29. sep), DECK (hold), BSX (hold, nær low), VOLCAR-B.ST (hold, nær low), MBG.DE (hold).
- Fra nr.4: CMCSA (hold), STZ (hold), CAP.PA (hold), WKL.AS (hold), ROCK-B.CO (hold).
- 19 kandidater aktive fra nr.1–4 + 5 nye = **24 i alt**.

**Rygtebørsen (afviste):** FISV (falling knife), DSV.CO (P/E 40+), KER.PA (earnings stress), IFX.DE (ekstrem P/E), MC.PA (luxury derating), DG (value trap), ADS.DE/PUM (NKE overlap), ORSTED.CO (ingen P/E), ERIC-B (ikke billig), F/VOW3 (auto overlap), BN.PA (P/E 20+), INTC (AI-kompleks).

**ETF-vurdering:** Ingen ETF anbefales. SPY −2,3%, QQQ −3,6%, EUNL −2,2%. Rabat kun i enkeltnavn.

## Nr. 6 — udgivet (2026-09-28)

**Tema:** Intuit-vask — Pepsi, Lowe's og Orkla mens Nike venter  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**Fem nye kandidater (pris 25. sep 2026 lukke):**
1. **INTU** (Intuit, NasdaqGS) — $275,79 (−60,8% fra 52w top $703,96). Trail P/E 16,8, fwd 10,2, P/B 3,90, yield 1,7%. CORE. GenAI + Free File frygt vs. 90% recurring.
2. **PEP** (PepsiCo, NasdaqGS) — $128,63 (−25,0% fra 52w top $171,51). Trail P/E 16,9, fwd 14,4, P/B 7,95, yield 4,5%. CORE/YIELD. Volumen-frygt vs. Dividend King.
3. **LOW** (Lowe's, NYSE) — $189,28 (−35,4% fra 52w top $293,02). Trail P/E 16,0, fwd 14,5, yield 2,6%. CORE. Billigere end HD.
4. **ORK.OL** (Orkla, Oslo Børs) — NOK 93,35 (−28,8% fra 52w top NOK 131,11). Trail P/E 14,2, fwd 13,6, P/B 1,92, yield 4,3%. YIELD. Nordisk staples.
5. **PHIA.AS** (Philips, Euronext Amsterdam) — €21,87 (−21,0% fra 52w top €27,68). Trail P/E 19,2, fwd 13,0, P/B 1,87, yield 4,0%. CORE/YIELD. Health-tech recovery.

**Porteføljen (fra nr.1+nr.2+nr.3+nr.4+nr.5):**
- Fra nr.1: NOVO-B (hold), ZTS (hold, nær low), RI.PA (hold), BMW.DE (hold).
- Fra nr.2: PYPL (hold), YAR.OL (hold), HUSQ-B.ST (hold, nær low), AD.AS (hold).
- Fra nr.3: NKE (**BINÆRT Q1 29. sep — I MORGEN!**), DECK (hold), BSX (hold, nær low), VOLCAR-B.ST (hold, nær low), MBG.DE (hold).
- Fra nr.4: CMCSA (hold, nær low), STZ (hold), CAP.PA (hold), WKL.AS (hold), ROCK-B.CO (hold).
- Fra nr.5: ADBE (hold), UPS (hold), SAN.PA (hold), TEL.OL (hold), DTE.DE (hold).
- 24 kandidater aktive fra nr.1–5 + 5 nye = **29 i alt**.

**Rygtebørsen (afviste):** FISV (−64%, falling knife), NOW (P/E ~85), ORCL (AI-kompleks), EL (absurd P/E), BA (ingen earnings), SHOP/CMG (rig), DG (value-trap), FDX (UPS overlap), HD (richer end LOW), TOM.OL (cyklisk), COLO-B (dyr), MC/KER (luxury), EQT.ST (P/B ekstrem), SAP (P/E 28), UNA (mild dip), WMT (P/E 39), LULU (ingen re-pick).

**ETF-vurdering:** Ingen ETF anbefales. SPY −1,0%, QQQ −0,6%, EUNL −0,7%. Indekserne ved toppen. Rabat kun i enkeltnavn.

## Nr. 7 — udgivet (2026-10-05)

**Tema:** Regnskabsdag: ni ud, tre ind — vi rydder op i porteføljen  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**RETTELSE:** Nr. 4, 5 og 6 skrev fejlagtigt "ingen invalidationer" — ni kandidater var allerede invalideret på pris. Korrekt antal var 28, ikke 29. Nike Q1 FY27 blev aflagt 1. okt, ikke 29. sep.

**Ni invaliderede (pris-baseret):**
1. **ZTS** (nr. 1) — niveau $71, brud 24. sep, lukke $69,69, −9,9 %
2. **BMW.DE** (nr. 1) — niveau €56,40, brud 25. sep, lukke €54,32, −13,3 %
3. **HUSQ-B.ST** (nr. 2) — niveau SEK 34,19, brud 24. sep, lukke SEK 34,74, −8,5 %
4. **NKE** (nr. 3) — niveau $38, brud 9. sep, lukke $33,87, −11,8 %
5. **BSX** (nr. 3) — niveau $45, brud 8. sep, lukke $42,60, −10,9 %
6. **DECK** (nr. 3) — niveau $78,91, brud 15. sep, lukke $79,12, −7,8 %
7. **VOLCAR-B.ST** (nr. 3) — niveau SEK 18, brud 18. sep, lukke SEK 14,18, −24,8 %
8. **MBG.DE** (nr. 3) — niveau €42, brud 24. sep, lukke €39,72, −16,7 %
9. **STZ** (nr. 4) — niveau $120,25, brud 18. sep, lukke $112,87, −7,8 %

**Tre nye kandidater (pris 2. okt 2026 lukke):**
1. **ACN** (Accenture, NYSE) — $198,90, −31,7 % fra top, trail P/E 15,9, fwd 12,5, yield 3,4 %, CORE. Q4 FY26 beat.
2. **BKNG** (Booking Holdings, NasdaqGS) — $159,02, −29,3 % fra top, trail P/E 17,6, fwd 12,9, yield 1,1 %, SATELLITE. AI-agent-frygt.
3. **RBREW.CO** (Royal Unibrew, København) — DKK 405,40, −38,0 % fra top, trail P/E 12,4, fwd 10,7, yield 4,0 %, CORE/YIELD. Første nye CPH-kandidat siden Rockwool.

**Porteføljen (efter oprydning):**
- **19 aktive fra nr. 1–6:** NOVO-B, RI.PA, PYPL, YAR.OL, AD.AS, CMCSA, CAP.PA, WKL.AS, ROCK-B, ADBE, UPS, SAN.PA, TEL.OL, DTE.DE, INTU, PEP, LOW, ORK.OL, PHIA.AS.
- **3 nye i nr. 7:** ACN, BKNG, RBREW.CO.
- **22 aktive i alt.**

**Track record (ærligt):**
- Snit alle 28 kandidater: **−6,3 %**
- SPY i samme periode: **~0 %**
- EUNL i samme periode: **~+1,8 %**
- Indekset slog vores kandidater.

**Lærdom:** At købe navne *på* 52-ugers bund uden bundformation producerede for mange faldende knive. Fra nr. 7: krav om bekræftet højere bund eller indtruffet katalysator, invalidation stramt under synlig støtte, færre navne.

## Nr. 8 — udgivet (2026-10-12)

**Tema:** SpaceX-chokket: telekom i frit fald — vi køber ikke kniven  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**RI.PA INVALIDERET:**
- Pernod Ricard lukkede €58,04 mandag 5. oktober 2026 — under invalidationsniveauet €58,60.
- Nr. 7 flagede den ved €58,62 den 2. oktober.
- Ved brud: −8,2 % fra entry (€63,20). Ved 9. okt (€61,60): −2,5 %.
- Exit bekræftet. Ingen re-entry (samme regel som LULU/HUSQ/DECK).

**SpaceX telekomchok (8.–9. oktober 2026):**
- SpaceX aftalte køb af 800 MHz lavbånds-spektrum fra Grain Management (~$8 mia.).
- TMUS −13,3 %, VZ −8,8 %, T −9,8 % på fredag 9. oktober.
- Samlet tab: ~$58 mia. markedsværdi.
- DTE.DE (vores nr. 5) faldt −7,9 % til €24,70 (−8,9 % fra entry).
- CMCSA (vores nr. 4) ramte 52w bund $20,66 (−18,0 % fra entry).
- Vi køber IKKE TMUS/VZ/T — følger, venter på bekræftet bund.

**Én ny kandidat:**
1. **CCL** (Carnival, NYSE) — $26,35, −22,6 % fra top, +20,9 % over bund (24. sep $21,79), trail P/E 11,6, fwd 10,3, yield 1,7 %, SATELLITE. Q3 beat-and-raise 29. sep. Invalidation lukke < $22,14.

**Ærligt scorecard (31 kandidater, nr. 1–7):**
- Snit: **−3,8 %**
- I plus: **8 af 31**
- Indekset slog os igen.
- Kun nr. 7 foran SPY/EUNL — én uge, for tidligt at konkludere.

**Rettelse:** Nr. 7 skrev "Comcast Q3 24. oktober". Korrekt: **22. oktober** (24. okt er lørdag).

**Porteføljen nu:** 21 aktive fra nr. 1–7 (efter RI.PA exit) + 1 ny = **22 aktive kandidater**.

## Nr. 9 — udgivet (2026-10-19)

**Tema:** Chipkrakket: Nasdaq −4,5 %, vores kandidater +3,7 % — og vi køber intet  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**INGEN NYE KANDIDATER** — dette er en bevidst, ærlig beslutning:
- Screen-resultat: navne der faldt mest har ingen bund; navne med bund er enten i porteføljen eller har regnskab inden for dage.
- Et ærligt "ingen nye køb" er systemet der virker, ikke en mangel.
- Følgelisten-feature erstatter kandidat-feature: TMUS, VZ, T, CTSH, COF, BOL.ST — alle følges, ingen købes.

**Chip-crash (uge 12–16. okt):**
- SMH −10 % på ugen (største ugefald siden april 2025).
- Nasdaq Composite −4,5 %, S&P 500 −2,0 %.
- ASML/TSMC rapporterede stærke tal → faldende priser (markedet prissætter cyklen).

**Ærligt scorecard (lukkekurs 16. okt 2026):**
- Alle 32 kandidater (nr. 1–8): **+0,4 %** (16 af 32 i plus) — første positive snit.
- 22 aktive: **+2,7 %** siden publikation (13 af 22 i plus).
- Sidste uge (9.–16. okt): 22 aktive **+3,7 %**, 20 af 22 i plus. SPY −2,0 %, EUNL −0,8 %.
- Nr. 4, 6 og 7 nu foran både SPY og EUNL over deres respektive perioder.
- Foran SPY (−0,6 % pick-matchet), bagud af EUNL (+2,0 % pick-matchet).

**Bedste aktive:** WKL.AS +23,1 %, CAP.PA +17,9 %, INTU +17,9 %, ACN +15,5 % (+9,9 % sidste uge).  
**Værste aktive:** CMCSA −13,1 %, NOVO-B −12,1 %, YAR.OL −7,7 %.

**Alle 10 exits steget siden salg (Tallet):**
- STZ +16,4 %, ZTS +13,9 %, RI.PA +10,7 %, NKE +9,6 %, DECK +8,3 %, BMW.DE +5,0 %, BSX +4,2 %, MBG.DE +3,4 %, HUSQ-B.ST +2,8 %, VOLCAR-B.ST +0,1 %.
- RI.PA: én lukke under niveau (€58,04 den 5. okt), nu €68,22 (+17,5 % fra bund, +7,9 % over entry).
- **Åbent spørgsmål:** er single-close-reglen for stram? Evalueres før nr. 10 (ikke ny regel).

**RETTELSER fra nr. 8:**
- Booking Holdings Q3: ~27. okt → **3. november** efter US-lukke
- PayPal Q3: 28. okt → **27. oktober** før US-åbning
- Rockwool Q3: 6. nov → **25. november**

**Invalidationer denne uge: INGEN.** Alle prisniveauer holdt.

**Porteføljen efter nr. 9:** 22 aktive (samme som nr. 8 — ingen exits, ingen nye).

## Nr. 10 — udgivet (2026-10-26)

**Tema:** Volvo Car −25 % på en uge: exitten holdt — og vi køber Balder til halv substans  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**VOLVO CAR Q3 (23. oktober 2026):**
- Driftstab SEK 5,6 mia. (mod overskud SEK 6,4 mia. året før)
- Omsætning SEK 66,9 mia.
- Trak forward-looking statements, annoncerede SEK 5 mia. besparelser, ~2.500 stillinger
- Aktien faldt ~28–30 % den dag, lukkede ugen −24,6 % til SEK 10,70
- Vores nr. 7-exit (18. sep < SEK 18,00) undgik −43 % vs entry (kun −11 % ved exit)
- **Single-close-reglen holdt.** Beslutning: vi holder reglen uændret.

**ÉN NY KANDIDAT:**
1. **BALD-B.ST** (Balder, Nasdaq Stockholm) — SEK 49,02 (lukke 23. okt), **SATELLITE**
   - ~50 % af langsigtede NAV (EPRA NRV SEK 97,03)
   - P/B 0,60, trail P/E 10,6, fwd P/E 9,4
   - Q3 i linje med konsensus: lejeindtægter +5,7 %, driftsoverskud +5,9 %
   - Bekræftet bund: SEK 43,51 (12. okt), derefter +12,7 % før Q3
   - Risici: LTV 50,2 %, rentefølsomhed, EPS faldt
   - **Invalidation:** lukke < SEK 43,50

**Scorecard (lukkekurs 23. okt):**
- Alle 32 kandidater: **+1,4 %**, 17 af 32 i plus
- 22 aktive: **+5,1 %** siden publikation, 14 af 22 i plus
- Sidste uge: **+2,2 %**, 18 af 22 i plus (SPY −0,4 %, EUNL −0,5 %)

**Invalidationer denne uge: INGEN.** BKNG lukker kun 1,1 % over niveau — Q3 3. nov er binært.

**Porteføljen efter nr. 10:** **23 aktive** (22 fra nr. 1–8 + BALD-B.ST).

## Nr. 11 — udgivet (2026-11-02)

**Tema:** Alphabets værste dag nogensinde — vi griber ikke kniven, men køber T-Mobile efter regnskabet  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**BKNG INVALIDERET (nr. 7):**
- Niveau $154,13. Første lukke under: **mandag 26. oktober $153,14** (−1,7 % på dagen, ny 52w lav).
- Exit per single-close-regel ved $153,14 = **−3,7 %** vs. vores $159,02.
- Fredagslukke $148,13 (−6,8 % vs. vores pris).
- Vi er ude *før* Q3-rapport tirsdag 3. november — reglen besluttede, ikke et gæt.
- Status: **OUT (nr. 11)**.

**ALPHABET Q3 (28. oktober) — TALLET:**
- Torsdag 29. oktober: GOOGL −12,6 % (fra $324,89 til $283,82), værste dag siden 2004, ~$500 mia. tabt.
- Q3: revenue miss, FCF −$9,1 mia. (2. kvartal i træk), capex fastholdt $195–205 mia.
- Trailing P/E 14,6 vs. **forward P/E 18,5** (markedet forventer faldende earnings).
- **Følgeliste-betingelse:** højere lukkebund over $273,50 (30. mar lav) + FCF/capex-stabilisering.

**ÉN NY KANDIDAT:**
1. **TMUS** (T-Mobile US, Nasdaq) — $156,44 (lukke 30. okt, +6,8 % uge, +6,2 % fredag), **SATELLITE**
   - 52w top $224,75 (intradag 24. feb), −30,4 % fra top
   - Trailing P/E 15,1, **forward P/E 11,0**, P/B 2,95, yield ~3,0 %, market cap ~$166 mia.
   - **Q3 beat-and-raise (28. oktober):** Revenue $23,58 mia. (+7,4 %, konsensus $23,15 mia.); diluted EPS $3,22 (+34 %, FactSet $2,89); net income $3,46 mia. (+27 %); postpaid +9 %; guidance hævet (core adj. EBITDA midpoint +$100 mio., adj. FCF midpoint +$150 mio.).
   - **Bekræftet bund:** Lukkebund $146,54 (23. okt), intradag lav $143,75 (28. okt), derefter rally til $156,44.
   - **Risici:** SpaceX-trussel (23. okt Bloomberg), churn 1,09 % (fra 0,97 %), net adds 274k (vs. 396k y/y), DTE.DE overlap.
   - **Invalidation:** lukke < **$143,50**.

**Scorecard (lukkekurs 30. okt):**
- Alle 33 kandidater (nr. 1–10): **+2,4 %**, 20 af 33 i plus
- Exited (11 navne inkl. BKNG): −7,3 % gennemsnit vs. publikation, 4 i plus
- **22 aktive (start af ugen): +7,3 %** siden publikation, 16 af 22 i plus
- Uge: +1,8 %, 15 af 22 i plus (SPY −0,6 %, EUNL −0,1 %)

**Bedste:** WKL.AS +31,3 %, ACN +29,8 %, CAP.PA +24,1 %, INTU +23,7 %.  
**Værste aktive:** YAR.OL −11,8 %, NOVO-B −9,9 %, CMCSA −7,9 %.

**Ankomne regnskaber (hold):** UPS Q3 (+7 % rev, beat), PayPal Q3 (EPS beat, guide hævet), Sanofi Q3 (+14 % konstant FX, guide opjusteret).

**Porteføljen efter nr. 11:** 22 aktive (efter BKNG exit) + TMUS = **23 aktive kandidater**.

## Nr. 12 — udgivet (2026-11-09)

**Tema:** Tvillingerne: Fiserv +26 %, FIS −25 % — vi ventede på regnskabet, og det betalte sig  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**INGEN INVALIDATIONER.** Alle 23 prisniveauer holdt.

**ÉN NY KANDIDAT:**
1. **FISV** (Fiserv, NasdaqGS) — $62,88 (+25,7 % uge), **SATELLITE**
   - Forward P/E 7,9 (EPS $7,97); på 2026 adj. guide midpoint $7,30 → ~8,6×
   - P/B 1,59, market cap ~$33,5 mia., ingen udbytte
   - Q3 (3. nov): adj. EPS $1,75 beat vs. $1,72; guide $7,20–7,40 reaffirmed; Project Elevate besparelser fordoblet til $1 mia.; $500 mio. tilbagekøb i Q4
   - Bekræftet bund: 2. okt lav $44,36 → rapport-gap til $58,40 (+12,5 %)
   - Risici: vi køber efter +26 %, RSI ~82, overlap med PYPL
   - **Invalidation:** lukke < **$54,50** (under rapport-gap)

**TALLET: FIS −25,5 %** (tvillingen der faldt)
- 4. nov: $38,99 → $29,76 (−23,7 %), ny 52w lav
- Trail P/E 4,3, fwd 5,1, yield 6,1 % — "billigere" end FISV
- Q3: guide skåret (FY adj. EPS growth 1,2–2,4 %), CFO James Kehoe trådte tilbage
- **Afvist** (faldende kniv, ny lav, CFO-exit)

**BKNG STEG EFTER VORES EXIT:**
- Exit 26. okt $153,14 (−3,7 % vs. $159,02)
- Q3 rapport 3. nov → 4. nov: $170,97 (+9,8 %)
- Fredag 6. nov: $160,67 — **+4,9 % over vores exit**, **+1,0 % over vores købspris**
- Reglen kostede os gevinsten. Vi holder den alligevel (Volvo Car i nr. 10).

**Scorecard (lukkekurs 6. nov):**
- Alle 34 kandidater (nr. 1–11): **+5,8 %**, **24 af 34 i plus**
- Exited (11 navne): −4,0 % vs. publikation, 6 i plus
- **23 aktive (start af ugen): +10,4 %** siden publikation, **18 af 23 i plus**
- Uge: **+3,2 %**, **19 af 23 i plus** (SPY −2,7 %, EUNL −1,8 %)

**Bedste:** WKL.AS +36,0 %, ACN +31,0 %, PHIA.AS +25,0 %, INTU +23,8 %.  
**Værste aktive:** YAR.OL −10,2 %, NOVO-B −8,8 %, DTE.DE −4,4 %, ADBE −3,9 %.  
**Ugens bevægere:** PHIA.AS +12,7 %, BALD-B +10,4 %, LOW +7,4 %, ROCK-B +5,3 %.

**Ankomne regnskaber (hold):** Novo Nordisk Q3 (guide hævet), Deutsche Telekom Q3 (guide hævet), Ahold Delhaize Q3 (cyber-cut, one-off, hold), Philips Q3 (+12,7 % uge), Orkla Q3.

**Porteføljen efter nr. 12:** 23 aktive + FISV = **24 aktive kandidater**.

## Nr. 13 — udgivet (2026-11-16)

**Tema:** Nvidia mister sin chef og 13 % — vi køber mursten i stedet: Saint-Gobain  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**INGEN INVALIDATIONER.** Alle 11 prisniveauer holdt (tættest: YAR NOK 406,40 vs 353,40 = +15,0 %; FISV $63,78 vs $54,50 = +17,0 %).

**ÉN NY KANDIDAT:**
1. **SGO.PA** (Saint-Gobain, Euronext Paris) — €75,30 (lukke 13. nov, −0,8 % på dagen, +1,6 % uge), **SATELLITE**
   - 52w top €91,30 (intradag) / €90,86 (højeste lukke 13. feb) → −17,5 %
   - Trailing P/E 14,0, **forward P/E 11,5** (forward EPS €6,57), **P/B 1,45**, yield ~3,0 %, market cap ~€36,7 mia.
   - Chart: lukkebund €64,76 (7. okt), højere lave €66,36 (21. okt), €66,64 (28. okt), breakout lukke €70,40 (2. nov), sidelæns €74,94–76,34 (9.–13. nov)
   - Q3-salg 27. okt: €11,62 mia. vs konsensus €11,58 mia., like-for-like +2,5 % (under 3,6 % konsensus), priser +3,2 %, volumen let negativt; 2026 EBITDA-margin >15 % bekræftet
   - **Vi bøjede betingelsen** (pullback over ~€70 kom aldrig — sidelæns i stedet). Siger det åbent. Kompensation: stram invalidation.
   - **Overlap med Rockwool (ROCK-B.CO, nr. 4)** — byggematerialer/isolering, ROCK-B rapporterer 25. nov → SATELLITE
   - **Invalidation:** lukke < **€70,00**

**TALLET: −12,7 % — Nvidia uden Jensen Huang (faldende kniv)**
- NVDA faldt 12,7 % på ugen ($186,64 → $162,85), laveste lukke i 1-års filen
- Torsdag 12. nov: CEO Jensen Huang trådte tilbage (udenomsægteskabelige affærer, spionmistanke); CFO Colette Kress midlertidig CEO
- 52w top $243,37 (6. okt intradag) → −33,1 %; intradag-lav $148,80 (12. nov)
- Trailing P/E 20,6, **forward P/E 10,3** (forward EPS $15,85 = 2× nuværende), P/B 17,2
- **Hvorfor ingen køb:** ledelseskrisen åben, ingen successionsplan, mulig Kina/eksport-risiko, Q3-rapport 17. nov er binær, ingen bekræftet højere bund
- **Følgeliste-betingelse:** rapport fordøjet + højere lukkelav > $162,85 + ledelsesklarhed

**ROYAL UNIBREW Q3 — BINÆRT BESTÅET:**
- EBIT +5,5 % til DKK 820 mio., margin 18,9 % (+0,8 pp), EPS +10,6 % til DKK 12,5, FCF +37 % til DKK 706 mio.
- Guide indsnævret til 6–8 % organisk EBIT-vækst (fra 6–10 %)
- Aktie: DKK 449,00 (11. nov) → DKK 479,00 (13. nov) = **+5,5 % uge, +18,2 % vs vores DKK 405,40**
- **Forbliver aktiv** — marginer og cash flow holder

**Scorecard (lukkekurs 13. nov):**
- Alle 35 kandidater (nr. 1–12): **+7,0 %**, **24 af 35 i plus**
- Exited (11 navne): −3,6 % vs. publikation, 5 i plus
- **24 aktive (start af ugen): +11,8 %** siden publikation, **19 af 24 i plus**
- Uge: **+1,8 %**, **21 af 24 i plus** (SPY +2,6 %, EUNL +2,45 %)
- **Vi lagged indekset** — rallyet var chips og energi, som vi ikke ejer (ACN −3,8 % var tungest)

**Bedste:** WKL.AS +37,1 %, ACN +25,9 %, PHIA.AS +25,4 %, INTU +23,9 %, CAP.PA +23,8 %.  
**Værste aktive:** YAR.OL −9,0 %, NOVO-B −5,8 %, ADBE −2,3 %, DTE.DE −1,9 %.  
**Ugens bevægere:** RBREW +5,5 %, AD.AS +5,3 %, TMUS +4,9 %, SAN.PA +4,6 %, UPS +3,8 %, NOVO-B +3,3 %, CMCSA +3,2 %; ACN −3,8 %, CCL −1,2 %, BALD-B −0,7 %.

**Porteføljen efter nr. 13:** 24 aktive + SGO.PA = **25 aktive kandidater**.

**Koncentrationsadvarsler:** IT-services/software (ACN, CAP, WKL, ADBE, INTU); byggematerialer (ROCK-B + SGO).

## Nr. 14 — udgivet (2026-11-23)

**Tema:** Værste uge siden april 2025: Nvidia −23 % trods rekordkvartal — vi køber intet  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**INGEN NYE KANDIDATER** — samme disciplin som nr. 9. I en uge hvor 93 % af amerikanske aktier faldt, og næsten hvert billigt navn lukkede på ny bund fredag, er det billigste at købe ingenting.

**NVIDIA Q3 (tirsdag 17. nov):**
- Omsætning $115,8 mia. (+103 % y/y), Data Center $107,6 mia. (+110 %), non-GAAP EPS $2,68 (konsensus $2,47)
- Q4-guide $130 mia. slog konsensus $125 mia.
- **Men aktien faldt −22,9 % på ugen ($162,85 → $125,53)** — syvende ugefald i træk, længste siden 2008
- Fredag: SEC gransker regnskabspraksis, aktien −14 % til $125,53 (laveste lukke i 1-års fil)
- Forward P/E 7,6 — billigste i filen
- **Følgeliste-betingelse opdateret:** højere lukkebund > $125,53 + permanent CEO + klarhed om SEC

**INTUIT Q1 FY27 (torsdag 19. nov):**
- Omsætning +12 % til $4,4 mia., Global Business Solutions +15 %, non-GAAP EPS +56 % til $2,91
- **Fuldårs-omsætningsguide skåret** til $23,08–23,37 mia. (+8–9 %) fra $23,28–23,51 mia. (+9–10 %), drevet af Credit Karma
- Justeret EPS-guide $22,88–23,12 fastholdt
- Mailchimp solgt til Bending Spoons for ~$3,68 mia.
- **Aktie −20,9 % på ugen til $270,44**, −1,9 % vs vores $275,79
- **Nyt prisniveau tilføjet:** lukke < $255,00 = ud (under 25. jun lukkebund $255,07)

**LOWE'S Q3 (onsdag 18. nov) — BESTÅET:**
- Comps +1,8 % (sjette positive kvartal i træk), omsætning +9,3 % til $22,8 mia., adj. EPS $3,10 (+1,3 % inkl. IEEPA-toldrefusion)
- FY-guide hævet
- Aktie −3,0 % uge til $220,84, +16,7 % vs vores $189,28

**SGO.PA og FISV tæt på exit:**
- SGO.PA €71,22 vs exit €70,00 = **1,7 % over** (fem dage i træk ned, −5,4 % vs vores €75,30)
- FISV $55,88 vs $54,50 = **2,5 % over** (−12,4 % uge, −11,1 % vs vores $62,88)
- **Rockwool Q3 onsdag 25. nov** kan flytte SGO

**INGEN INVALIDATIONER.** Alle 12 prisniveauer holdt.

**Scorecard (lukkekurs 20. nov):**
- Alle 36 kandidater (nr. 1–13): **+0,3 %**, **19 af 36 i plus**
- Exited (11 navne): −10,4 % vs. publikation, 3 i plus
- **25 aktive (start af ugen): +4,9 %** siden publikation, **16 af 25 i plus**
- Uge: **−5,7 %**, **1 af 25 i plus** (kun RBREW +0,4 %) vs SPY −8,6 %, EUNL −5,9 %

**Bedste aktive:** WKL.AS +29,6 %, PHIA.AS +20,7 %, RBREW +18,6 %, LOW +16,7 %, SAN.PA +14,7 %, CAP.PA +14,4 %.  
**Værste aktive:** YAR.OL −14,0 %, ADBE −12,5 %, FISV −11,1 %, NOVO-B −10,5 %, SGO −5,4 %.  
**Ugens bevægere:** RBREW +0,4 %, CMCSA −1,0 %, DTE.DE −1,0 %, TEL.OL −2,1 %; INTU −20,9 %, FISV −12,4 %, ACN −11,7 %, ADBE −10,4 %.

**Porteføljen efter nr. 14:** Ingen exits, ingen nye = **25 aktive kandidater**.

**Koncentrationsadvarsel bekræftet:** IT-services/software/payments (ACN, CAP, WKL, ADBE, INTU, PYPL, FISV) var ugens slæb.

## Nr. 15 — udgivet (2026-11-30)

**Tema:** Rockwool skærer i prognosen — vi sælger efter vores egen regel, mens markedet har sin bedste uge siden april 2025  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**ROCK-B.CO INVALIDERET (nr. 4):**
- Q3 rapporteret 25. nov: omsætning +2,4 % lok. valutaer, EBIT-margin 11,2 %.
- **Outlook 2026 skåret:** omsætningsvækst ~5 % (fra 5–7 %), **EBIT-margin ~12 % (fra 13–14 %)**.
- Årsag (CEO-citat): "Significantly higher than expected energy prices put pressure on margins in the quarter."
- Aktie −15,6 % til DKK 178,00 (25. nov), uge −14,3 %.
- **Nr. 3-regel (LULU): guide-down = invalideret.**
- **Exit: DKK 178,00** (rapport-dag-lukke). Tab: **−6,5 %** vs vores DKK 190,40.
- Prisniveauet DKK 165,96 holdt (174,10 er 4,9 % over) — tesen holdt ikke.

**INGEN NYE KANDIDATER** — samme disciplin som nr. 9 og nr. 14.

**Markedet (uge 23–27 nov, holiday-shortened):**
- S&P 500 +5,60 % til 7.297,49 — bedste uge siden april 2025.
- Nasdaq +6,68 % til 24.129,50, Dow +5,46 % til 50.774,94.
- Mandag 23. nov: S&P +4,7 %, Nasdaq +4,8 % (Jensen Huang reinstalled som Nvidia-CEO).
- STOXX 600 +2,91 % til 643,85, OMXC25 +2,82 %, OMXS30 +3,86 %.
- VIX 23,81, 10y yield ~4,85 %.

**TALLET: +31,5 % — NVDA mandag 23. nov:**
- $125,53 (20. nov bund) → $165,05 (23. nov) = **+31,5 %**.
- Uge +19,9 % til $150,49. Stadig −38 % fra 52w top $243,37.
- Jensen Huang genindført som CEO med øjeblikkelig virkning.
- SEC-granskning, bestyrelsesundersøgelse og forsinket indberetning fortsætter.
- **Betingelse opdateret:** permanent CEO opfyldt, men ingen højere lav endnu (3 lavere lukker fulgte mandag).

**SGO og FISV langt fra exit:**
- SGO.PA €74,54, **+6,5 % over exit** €70,00 (−1,0 % vs pub). ROCK-B overlap væk.
- FISV $61,49, **+12,8 % over exit** $54,50 (−2,2 % vs pub).
- INTU $271,94, +6,6 % over niveau $255,00.
- Alle 11 resterende prisniveauer holdt.

**Scorecard (lukkekurs 27. nov):**
- Alle 36 kandidater (nr. 1–13): **+4,8 %**, **22 af 36 i plus** (nr. 14: +0,3 %, 19/36).
- Exited (12 inkl. ROCK-B): −6,1 % vs publikation, 4 i plus.
- **25 aktive (start af ugen): +9,5 %** siden publikation, **18 af 25 i plus**.
- Uge: **+4,4 %**, **24 af 25 i plus** (kun ROCK-B faldt) vs SPY +5,6 %, EUNL +3,7 %.
- **24 aktive efter exit: +10,3 %** siden publikation, **18 af 24 i plus**.

**Bedste aktive:** WKL.AS +33,8 %, SAN.PA +31,9 %, PHIA.AS +25,6 %, LOW +24,9 %, ACN +21,6 %, RBREW +19,5 %.  
**Værste aktive:** YAR.OL −13,6 %, ADBE −5,7 %, NOVO-B −5,0 %, FISV −2,2 %, INTU −1,4 %.  
**Ugens bevægere:** SAN.PA +15,0 %, PYPL +11,0 %, FISV +10,0 %, ACN +9,3 %, BALD-B +8,1 %; ROCK-B −14,3 %, YAR.OL +0,5 %, INTU +0,6 %.

**Porteføljen efter nr. 15:** **24 aktive** (25 − ROCK-B exit).

**København efter exit:** NOVO-B (−5,0 % vs pub), RBREW (+19,5 % vs pub) — kun to tilbage.

## Nr. 16 — udgivet (2026-12-07)

**Tema:** Nvidia udskyder regnskabet og AI-handlen knækker — Fiserv rammer vores exit, og vi køber Société Générale til 0,66 × bogført værdi  
**Editor-led:** Alle artikler skrevet af chefredaktionen uden byline. Ingen OpenRouter-kald (`.env.aktier` endnu ikke oprettet). `productionCostUSD: 0`.

**FISV INVALIDERET (nr. 12):**
- Lukke $54,01 fredag 4. december — under invalidationsniveauet $54,50.
- Fem røde dage i træk. Uge −12,2 %.
- Ingen selskabsnyhed: Guggenheim Neutral-initiering, tredje CEO på 14 måneder, rotation.
- **Exit: $54,01** (single-close-regel). Tab: **−14,1 %** vs vores $62,88 fra nr. 12.
- Nr. 15: 12,8 % over exit. Fem dage senere: ude.

**ÉN NY KANDIDAT:**
1. **GLE.PA** (Société Générale, Euronext Paris) — €67,85 (lukke 4. dec, +5,4 % uge), **SATELLITE**
   - Første bank i porteføljen.
   - P/B 0,66, fwd P/E 7,3, trailing P/E 8,3, yield 2,58 %.
   - 52w top €84,82 (intradag 6. aug) → −20,0 % fra top.
   - Højere lav: €61,33 (25. nov) > €59,66 (23. okt).
   - Q3 rekordoverskud €1,9 mia. (+24 %), ROTE 13 %, CET1 13,4 %, €1,3 mia. buyback annonceret 2. dec.
   - Risici: fransk budget (Senat 9. dec), Moody's negativ outlook, equities-trading-afhængighed.
   - **Invalidation:** lukke < **€59,60**

**Markedet (uge 30. nov – 4. dec):**
- S&P 500 −0,01 % til 7.297,07 — men **fredagen alene: −1,47 %** (Nasdaq −2,37 %).
- Nvidia −7,8 %, Oracle −9,4 %, SMH −6,1 % (fredag).
- OpenAI-indtægtsrapport + Nvidia 10-Q-udskydelse drev faldet.
- STOXX 600 +1,98 %, OMXC25 +3,59 % — Europa holdt.
- VIX 21,67. 10y yield 5,02 %. Fed 9. dec ~94 % 25bp hike. Payrolls −6.000.

**TALLET: −7,8 % — NVDA fredag 4. dec:**
- $150,57 (tors) → $138,81 (fre) = **−7,8 %**.
- Semafor rapporterede forsinket 10-Q. Efter lukke: Nvidia Form 12b-25.
- **"Material weaknesses"** i intern kontrol: "senior management failed to set an appropriate tone at the top."
- Eksportkontrol og afsløringer under gennemgang. 10-Q forventet inden for 5 dage (~9. dec).
- Huang's lukkede kongreshøring 10. dec.
- −43 % fra 52w top $243,37; +10,6 % over $125,53 bund.
- **Betingelse strammet:** 10-Q indgivet + pullback > $125,53 + ingen yderligere kontrolfund.

**SGO, INTU, YAR tæt på exit:**
- SGO.PA €75,50, +7,9 % over exit €70,00.
- INTU $276,65, +8,5 % over niveau $255,00.
- YAR.OL NOK 391,40, +10,8 % over niveau NOK 353,40.
- Alle 11 resterende prisniveauer holdt.

**Scorecard (lukkekurs 4. dec):**
- Alle 36 kandidater (nr. 1–13): **+4,8 %**, **22 af 36 i plus** (uændret fra nr. 15).
- Exited (13 inkl. FISV): −8,0 % vs publikation, 3 i plus.
- **24 aktive (start af ugen): +10,9 %** siden publikation, **19 af 24 i plus**.
- Uge: **+0,4 %**, **15 af 24 i plus** vs SPY −0,03 %, EUNL +1,9 %.
- **23 aktive efter exit: +12,0 %** siden publikation, **19 af 23 i plus**.

**Bedste aktive:** WKL.AS +38,8 %, SAN.PA +34,5 %, ACN +29,0 %, PHIA.AS +26,9 %, LOW +26,5 %, CAP.PA +24,2 %, RBREW +24,1 %.  
**Værste aktive:** YAR.OL −12,3 %, ADBE −12,2 %, NOVO-B −3,1 %, CMCSA −3,0 %, INTU +0,3 %, SGO.PA +0,3 %.  
**Ugens bevægere:** ACN +6,1 %, UPS +5,7 %, CAP.PA +5,0 %, ORK.OL +5,0 %; FISV −12,2 %, ADBE −6,9 %, CMCSA −6,2 %, PEP −4,4 %.

**Porteføljen efter nr. 16:** 23 (efter FISV exit) + GLE.PA = **24 aktive kandidater**.

**No-re-entry-listen:** LULU, NKE, RI.PA, BKNG, ROCK-B, **FISV** (tilføjet).

## Nr. 17 — kandidater / opfølgning

**(2026-12-09)** Fed-beslutning (~94 % sandsynlighed 25bp hike); **Adobe Q4 FY2026 efter lukke (ADBE, aktiv)**; Fransk Senat-afstemning om hele 2027-finansloven — Vinci, SocGen, CAP/SAN/SGO.

**(2026-12-10)** US CPI; Huang's lukkede kongreshøring (Reuters). Nvidia's 10-Q skal indgives inden for fem kalenderdage (~9. dec; Nvidia's 12b-25) — dato ikke uafhængigt bekræftet.

**(2026-12-17)** General Mills Q2 FY27 (følger, før åbning); **Accenture Q1 FY27 (8:00 ET; ACN, aktiv)**; ECB-møde (25 bp hike har støtte).

**(2026-12-18)** Carnival Q4 FY26 — forventet dato, **ikke bekræftet af selskabet**.

**(2027-02-04)** Société Générale Q4/FY2026-resultater (selskabskalender).

**(TBD)** Saint-Gobain FY, Fiserv Q4 (vi er ude).

**Følger (ikke feature endnu):**
- **NVDA** — følgeliste, betingelse strammet: 10-Q indgivet + pullback der holder > $125,53 + ingen yderligere kontrolfund. $138,81 (4. dec). Fwd P/E 8,4.
- **DG.PA** (Vinci) — €117,75 (+2,0 % uge), trailing P/E 13,1, fwd 12,1, yield 4,3 %. Højere lav bekræftet (3. nov €108,80 > 1. okt €105,60). **Budget 9. dec** + hold > €108,80.
- **GIS** (General Mills) — $33,51 (−6,5 % uge), fwd P/E 10,7, yield 7,3 %. **Rapport 17. dec.** Betingelse: udbytte fastholdt + guide holdt.
- **PRX.AS** (Prosus) — €30,56 (−2,4 % uge). 25. nov lukkebund €29,27; +4,4 % over. For ungt (7 sessioner). Betingelse: pullback der holder > €29,27 i uger, ikke dage.
- **BOL.ST** (Boliden) — SEK 499,70 (+4,3 % uge), trailing P/E 9,9. Ingen højere lav endnu (20. nov-lav kun to uger siden).

**Afvist:**
- **LKQ** — $19,24, højere lav, **men guide trukket 23. okt** (nr. 3-regel: guide-down = afvist). Ikke kandidat før ny outlook.
- **Chips (MU $727,08 +12,4 %, AMD $451,14 +6,3 %, SMH −34,4 %)** — big bounce, ingen højere lav. Fredagens fald (AMD −8,0 %, MU −4,5 %) viser basen ikke er der.
- **ORCL $97,52** — laveste lukke i 1-års fil, −61 % fra top. Faldende kniv.
- **STLA $3,44 (−11,6 %), FIS $26,39 (−6,5 %), ELUX-B.ST SEK 28,65 (−5,5 %)** — faldende knive.
- **TAP (Molson Coors), CHTR (Charter)** — overlap (RBREW, CMCSA).
- **BNP.PA/ACA.PA** — koncentration (vi valgte GLE.PA, én fransk bank).
- **CTSH $66,02** — overlapper ACN/CAP.PA i IT-services.
- **NCLH $18,64** — overlapper CCL.
- **TRMD-A.CO DKK 245,60** — kun −15,7 % fra top, +98 % over bund, ikke solgt af.
- **NAS.OL, EN.PA og andre** — skærmhits vi ikke analyserede.
- **LULU/NKE/RI.PA/BKNG/ROCK-B/FISV** — ingen re-entry (magasinregel).

**København:** OMXC25 +3,6 %. NOVO-B +2,0 % uge (−3,1 % vs pub), RBREW +3,8 % (+24,1 %). Intet nyt København-navn opfyldte højere-lav-kravet.

## Log

- **2026-08-29:** Nr. 1 publiceret — *"Fem kandidater i et marked uden bred nedtur"*. Editor-led, ingen bylines, `productionCostUSD: 0`. Fem kandidater: NOVO-B, LULU, ZTS, RI.PA, BMW.
- **2026-08-31:** Nr. 2 publiceret — *"Fire dips, stadig intet udsalg i indekset"*. Editor-led, ingen bylines, `productionCostUSD: 0`. Fire nye kandidater: PYPL, YAR.OL, HUSQ-B.ST, AD.AS. Porteføljen følger nr. 1's fem navne. LULU Q2 3. sep er det aktive binære.
- **2026-09-07:** Nr. 3 publiceret — *"LULU invalideret — fem nye dips mens indekset holder toppen"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **LULU exit** (guide-down, −17 % tab). Fem nye kandidater: NKE, DECK, BSX, VOLCAR-B.ST, MBG.DE. Porteføljen nu 9 aktive fra nr.1+nr.2 (minus LULU).
- **2026-09-14:** Nr. 4 publiceret — *"Comcast endelig med — Rockwool åbner København-siden"*. Editor-led, ingen bylines, `productionCostUSD: 0`. Fem nye kandidater: CMCSA, STZ, CAP.PA, WKL.AS, ROCK-B.CO. **Rockwool** er første rene CPH-kandidat udover Novo. Porteføljen nu 19 aktive (14 fra nr.1–3 + 5 nye). Ingen invalidationer.
- **2026-09-21:** Nr. 5 publiceret — *"Efter Fed: Adobe til rabat — yield i UPS, Sanofi, Telenor og Telekom"*. Editor-led, ingen bylines, `productionCostUSD: 0`. Fem nye kandidater: ADBE, UPS, SAN.PA, TEL.OL, DTE.DE. **Adobe** er første software-kandidat. Fire yield-navne (UPS 6,6%, SAN 5,4%, TEL 7,2%, DTE 3,5%). Porteføljen nu **24 aktive** (19 fra nr.1–4 + 5 nye). **NKE Q1 29. sep er binært** — hold uden exit før regnskab.
- **2026-09-28:** Nr. 6 publiceret — *"Intuit-vask — Pepsi, Lowe's og Orkla mens Nike venter"*. Editor-led, ingen bylines, `productionCostUSD: 0`. Fem nye kandidater: INTU, PEP, LOW, ORK.OL, PHIA.AS. **Intuit** er største drawdown (−61%). Fire yield-navne (PEP 4,5%, ORK 4,3%, PHIA 4,0%, LOW 2,6%). Porteføljen nu **29 aktive** (24 fra nr.1–5 + 5 nye). **NKE Q1 29. sep er i morgen** — binært.
- **2026-10-05:** Nr. 7 publiceret — *"Regnskabsdag: ni ud, tre ind — vi rydder op i porteføljen"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **RETTELSE** af nr. 4–6's fejl om invalidationer. **Ni invalideret** (ZTS, BMW, HUSQ, NKE, BSX, DECK, VOLCAR, MBG, STZ). Tre nye kandidater: ACN, BKNG, RBREW.CO. **ACN** er første +60%-over-bund kandidat (bekræftet vending). **RBREW** er anden CPH-kandidat efter Rockwool. Track record −6,3 % vs. SPY ~0 % — indekset slog os. Porteføljen nu **22 aktive** (19 fra nr.1–6 + 3 nye).
- **2026-10-05 (post-merge rettelse):** SVG-filer rettet for UTF-8-kodningsfejl (cp1252 → UTF-8) og XML-well-formedness. Artikler 02–05, 07 og 10 rettet: fjernet usourcerede tal (ACN-medarbejdere, 65 %→57 %, Booking 90 % hotel, targets $230–250/$180–200/DKK 450–480), DAX-niveau korrigeret (21.918→25.231), falsk Reuters-fodnote erstattet med Boursier/TrustFinance, CAC 40/Vinci-kausalitet præciseret, udgivelsesdag søndag→mandag.
- **2026-10-12:** Nr. 8 publiceret — *"SpaceX-chokket: telekom i frit fald — vi køber ikke kniven"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **RI.PA exit** (€58,04 < €58,60 den 5. okt). **SpaceX telekomchok** (TMUS −13%, VZ −9%, T −10%). DTE.DE −7,9%, CMCSA −18% (holder, fundamental inv.). **Én ny kandidat: CCL** (Carnival, SATELLITE, Q3 beat-and-raise). Vi køber ikke TMUS/VZ/T — shock-day lav er præcis hvad vi stoppede med at købe. **Rettelse:** Comcast Q3 er 22. okt, ikke 24. okt (lørdag). **Ærligt scorecard:** 31 kandidater snit −3,8%, 8 i plus. Indekset slog os igen. Porteføljen nu **22 aktive** (21 fra nr.1–7 + 1 ny).
- **2026-10-19:** Nr. 9 publiceret — *"Chipkrakket: Nasdaq −4,5 %, vores kandidater +3,7 % — og vi køber intet"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **INGEN NYE KANDIDATER** — ærlig beslutning: faldende navne har ingen bund, bundnavne har regnskab inden for dage. **Chip-crash:** SMH −10 % uge (største siden apr 2025), Nasdaq −4,5 %. **Portefølje:** +3,7 % uge, 20 af 22 i plus. **Alle-picks snit +0,4 %** — første positive. **10 af 10 exits steget**: STZ +16,4 % til RI.PA +10,7 %. RI.PA +17,5 % fra single-close-bund — åbent spørgsmål om reglen. **Tre rettelser**: Booking Q3 = 3. nov, PayPal Q3 = 27. okt, Rockwool Q3 = 25. nov. Porteføljen stadig **22 aktive**.
- **2026-10-26:** Nr. 10 publiceret — *"Volvo Car −25 % på en uge: exitten holdt — og vi køber Balder til halv substans"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **VOLVO CAR Q3**: driftstab SEK 5,6 mia., aktien −24,6 % på ugen. Vores nr. 7-exit (18. sep) undgik −43 % vs entry. **Single-close-reglen holdt** — beslutning: vi holder reglen uændret. **Én ny kandidat: BALD-B.ST** (Balder, SATELLITE, ~50 % af NAV, invalidation < SEK 43,50). Scorecard: 32 kandidater +1,4 % (17 i plus), 22 aktive +5,1 % siden pub, +2,2 % uge (18 af 22 i plus). **BKNG 1,1 % over niveau — Q3 3. nov er BINÆRT.** Ingen invalidationer. Porteføljen nu **23 aktive** (22 + Balder).
- **2026-11-02:** Nr. 11 publiceret — *"Alphabets værste dag nogensinde — vi griber ikke kniven, men køber T-Mobile efter regnskabet"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **BKNG exit**: $153,14 < $154,13 den 26. okt, −3,7 % vs. publikation, ud før Q3-rapport. **Alphabet −12,6 %** (værste dag siden 2004): ~$500 mia. tabt, trail P/E 14,6 vs. fwd 18,5, FCF −$9,1 mia. for 2. kvartal — nu på følgeliste med betingelse. **Én ny kandidat: TMUS** (T-Mobile US, SATELLITE, $156,44, fwd P/E 11,0, Q3 beat-and-raise, bekræftet bund $146,54, invalidation < $143,50). Scorecard: 33 kandidater +2,4 % (20 i plus), 22 aktive +7,3 % (16 i plus), uge +1,8 % (SPY −0,6 %). **DTE.DE overlap bevidst — TMUS er SATELLITE.** Porteføljen nu **23 aktive** (22 + TMUS).
- **2026-11-09:** Nr. 12 publiceret — *"Tvillingerne: Fiserv +26 %, FIS −25 % — vi ventede på regnskabet, og det betalte sig"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **Ingen invalidationer.** **Én ny kandidat: FISV** (Fiserv, SATELLITE, $62,88, fwd P/E 7,9, Q3 beat, guide holdt, besparelser fordoblet, invalidation < $54,50). **FIS afvist** (−25,5 % uge, guide cut, CFO-exit, ny 52w lav). **BKNG steg efter exit:** $153,14 → $160,67 (+4,9 %) — reglen kostede os gevinsten, vi holder den. **Midtermschok:** torsdag 5. nov S&P −4,4 %, Nasdaq −5,5 %, værste dag siden apr 2025. SMH −11 % uge. Scorecard: 34 kandidater +5,8 % (24 i plus), 23 aktive +10,4 % (18 i plus), uge +3,2 % (19 i plus) vs SPY −2,7 %. **IT-services/software + PYPL overlap — FISV er SATELLITE.** Porteføljen nu **24 aktive** (23 + FISV).
- **2026-11-16:** Nr. 13 publiceret — *"Nvidia mister sin chef og 13 % — vi køber mursten i stedet: Saint-Gobain"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **Ingen invalidationer.** **Én ny kandidat: SGO.PA** (Saint-Gobain, SATELLITE, €75,30, fwd P/E 11,5, P/B 1,45, bekræftet højere bund, invalidation < €70,00). **Vi bøjede betingelsen** (pullback over ~€70 kom aldrig), siger det åbent. **NVDA −12,7 %** CEO Jensen Huang trådte tilbage — på følgelisten, ikke køb (ledelseskrisen, Q3 rapport 17. nov binær). **RBREW Q3 bestod** (+5,5 % uge, margin/FCF holder). Scorecard: 35 kandidater +7,0 % (24 i plus), 24 aktive +11,8 % (19 i plus), uge +1,8 % (21 i plus) vs SPY +2,6 %. **Indekset slog os** (rally var chips/energi). **ROCK-B overlap — SGO er SATELLITE.** Porteføljen nu **25 aktive** (24 + SGO).
- **2026-11-23:** Nr. 14 publiceret — *"Værste uge siden april 2025: Nvidia −23 % trods rekordkvartal — vi køber intet"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **Ingen invalidationer.** **INGEN NYE KANDIDATER** — samme disciplin som nr. 9. **NVDA Q3 rekord:** +103 % y/y, men −22,9 % uge til $125,53 (syvende ugefald, laveste lukke i 1-års fil), SEC-granskning. **INTU guide-cut:** −20,9 % uge, Mailchimp solgt, nyt prisniveau $255,00 tilføjet. **LOW Q3 bestod:** +1,8 % comps, guide hævet. **SGO 1,7 % over exit, FISV 2,5 % over exit** — overvågning. **GOOGL/COF fjernet** (brød niveauer). Scorecard: 36 kandidater +0,3 % (19 i plus), 25 aktive +4,9 % (16 i plus), uge −5,7 % (kun RBREW +0,4 %) vs SPY −8,6 %. **Vi slog indekset** (defensiv komposition). Porteføljen stadig **25 aktive** (ingen ændring).
- **2026-11-30:** Nr. 15 publiceret — *"Rockwool skærer i prognosen — vi sælger efter vores egen regel, mens markedet har sin bedste uge siden april 2025"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **ROCK-B.CO exit**: EBIT-margin-guide skåret til ~12 % (fra 13–14 %), aktie −15,6 % til DKK 178,00. Nr. 3-regel (LULU): guide-down = invalideret. Exit DKK 178,00, tab −6,5 % vs pub. Prisniveau holdt, tese holdt ikke. **INGEN NYE KANDIDATER** — samme disciplin som nr. 9 og nr. 14. **Markedet:** S&P +5,60 % (bedste uge siden apr 2025), Nasdaq +6,68 %, STOXX 600 +2,91 %. **Tallet:** NVDA +31,5 % mandag (Huang genindført som CEO), uge +19,9 % til $150,49. Stadig −38 % fra top; betingelse: CEO opfyldt, højere lav mangler. **SGO +6,5 % over exit, FISV +12,8 % over exit.** Scorecard: 36 kandidater +4,8 % (22 i plus), 24 aktive +10,3 % (18 i plus), uge +4,4 % (24/25 i plus) vs SPY +5,6 %. **Vi laggede indekset** (chip-led rally). **CPH:** kun NOVO-B og RBREW tilbage. Porteføljen nu **24 aktive** (25 − ROCK-B).
- **2026-12-07:** Nr. 16 publiceret — *"Nvidia udskyder regnskabet og AI-handlen knækker — Fiserv rammer vores exit, og vi køber Société Générale til 0,66 × bogført værdi"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **FISV exit**: $54,01 < $54,50 den 4. dec (single-close-regel), 5 røde dage, uge −12,2 %, tab −14,1 % vs pub. Nr. 15: 12,8 % over exit; 5 dage senere ude. Ingen selskabsnyhed. **Én ny kandidat: GLE.PA** (Société Générale, SATELLITE, €67,85, P/B 0,66, fwd P/E 7,3, Q3 rekord €1,9 mia., højere lav €61,33 > €59,66, invalidation < €59,60). Første bank i porteføljen. **NVDA −7,8 %** fredag (10-Q udskudt, Form 12b-25 "material weaknesses" i intern kontrol); betingelse strammet: 10-Q + pullback > $125,53 + ingen fund. **Markedet:** S&P −0,01 % uge, men fredag −1,47 % (AI-handel knækkede). STOXX 600 +1,98 %, OMXC25 +3,59 %. SMH −6,1 % fredag, Oracle −9,4 %. Fed 9. dec ~94 %. Scorecard: 36 kandidater +4,8 % (22 i plus), 23 aktive +12,0 % (19 i plus), uge +0,4 % (15/24 i plus) vs SPY −0,03 %, EUNL +1,9 %. **FISV tilføjet til no-re-entry-listen.** Porteføljen nu **24 aktive** (23 + GLE.PA).
- **2026-12-14:** Nr. 17 publiceret — *"Fed hæver renten, Adobe skærer i guiden — vi sælger på reglen og køber intet"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **ADBE exit**: FY27-outlook skuffede massivt (omsætning $27,90–28,10 mia. vs $29 mia. konsensus, ARR-vækst 3 % vs 8,2 %, Creativity flat). **Nr. 3-regel (LULU): guide-down = invalideret.** Exit $207,89, tab **−16,5 %** vs pub ($248,92). **INGEN NYE KANDIDATER** — samme disciplin som nr. 9 og nr. 14 (faldende navne har ingen bund, bundnavne har regnskab). **Markedet:** S&P −3,2 % til 7.066,17 , Fed +25 bp til 4,00–4,25 %, CPI 3,7 % (uændret), VIX 23,25. NVDA 10-Q indgivet 9. dec med material weaknesses, ingen restatements. **Scorecard:** 37 kandidater +2,3 % (20 i plus), 23 aktive +8,1 % (17 i plus), uge −5,1 % (1/23 i plus, kun BALD-B) vs SPY −3,2 %. **ADBE tilføjet til no-re-entry-listen.** Porteføljen nu **23 aktive** (24 − ADBE).
- **2026-12-21:** Nr. 18 publiceret — *"Centralbankerne hæver i december — vi tilføjer FLSmidth og Prosus mens alle 23 holder"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **INGEN INVALIDATIONER** — alle 23 aktive holdt! SGO.PA lukkede €70,08 torsdag (+€0,08 / +0,11 % over €70,00 exit) før opsving til €71,12 fredag. **ACN Q1 FY27 bestod** (omsætning $19,44 mia. +4 %, book-to-bill 1,1×, guide uændret). **CCL Q4 FY26 bestod** (rekord Q4-omsætning $6,46 mia., Adj. EPS $0,24 beat). **To nye SATELLITE-kandidater: FLS.CO** (FLSmidth, København, DKK 478,80, −22,7 % fra top, højere lav bekræftet, Q3 ordreindgang +36 %, guide opjusteret, invalidation < DKK 451,80) og **PRX.AS** (Prosus, Amsterdam, €32,63, −41,9 % fra top, 3-trins højere lav, Adj. EPS +12 %, $5 mia. buyback, invalidation < €29,27). **Markedet:** S&P 500 korrektion tirsdag 15. dec (6.893,46, −12,1 % fra top) → rally +5,92 % på 3 dage til 7.301,33 (+3,33 % uge). **Lutnick NVDA-hop:** torsdag +11,75 % efter "unlikely" Kina-kommentar, +$1,5 bio. Nasdaq 100. **Centralbanker:** ECB +25 bp til 2,75 % (deposit rate), BoJ +25 bp til 1,50 % (31-års høj). US 10Y 4,98 %, VIX −25 % til 17,39. **Scorecard:** 37 kandidater +2,4 % (22 i plus), 23 aktive +11,0 % (19 i plus), uge +0,15 % (14/23 i plus) vs SPY +3,13 %. **Vi laggede indekset** (AI-rebound). Porteføljen nu **25 aktive** (23 + FLS.CO + PRX.AS).
- **2026-12-28:** Nr. 19 publiceret — *"Juleugen løfter næsten alt: 24 af 25 stiger, Oslo lukker på årets højeste — ingen nye kandidater"*. Editor-led, ingen bylines, `productionCostUSD: 0`. **INGEN INVALIDATIONER** — alle 25 aktive holdt! 24 af 25 steg (kun CCL −2,37 %). SGO.PA +3,57 % til €73,66, nu +5,2 % over exit €70,00. PRX.AS +6,13 % (ugens bedste). **INGEN NYE KANDIDATER** — samme disciplin som nr. 9, 14, 17; tynd juleuge, billige navne har ingen bund. **HPE ny på radaren** ($50,92, fwd P/E 8,5, betingelse: pullback over $41,45). **Markedet:** S&P 500 +1,78 % til 7.430,93, STOXX 600 +2,31 % til 658,61, OBX 2.065,97 (1-års højeste lukke). Chip-eksportlov vedtaget, handelsvåbenhvile forlænget. SMH −4,67 %. VIX 14,82. **Tallet:** OBX +29,3 % år til dato (1.597,87 → 2.065,97). **Scorecard:** 39 kandidater +4,8 % (26 i plus), 25 aktive +12,7 % (22 i plus), uge +2,41 % (24/25 i plus) vs SPY +1,77 %. **Vi slog indekset** (defensiv komposition + Europa-tilt). Porteføljen stadig **25 aktive** (ingen ændring).

## Nr. 20 — kandidater / opfølgning

**Nytårskalender:**
- **28. dec (mandag):** London **lukket** (UK Bank Holiday).
- **30. dec:** Xetra kort dag (lukker 14:00).
- **31. dec:** København, Stockholm, Oslo, Xetra **lukket**. Euronext Paris/Amsterdam kort dag (13:55 CET). NYSE/Nasdaq normal dag.
- **1. jan:** Alle børser **lukket**.

**Kommende regnskaber:**
- **~26. jan:** UPS (estimeret dato).
- **28. jan:** CMCSA, SAN.PA, TMUS Q4.
- **2. feb:** PYPL Q4.
- **3. feb:** NOVO-B, TEL.OL årsregnskab.
- **4. feb:** GLE.PA FY2026.

**SGO.PA og FLS.CO i overvågning:**
- SGO.PA €73,66, €70,00 exit — +5,2 % over. Buffer steg fra +1,6 % til +5,2 %.
- FLS.CO DKK 489,00, DKK 451,80 exit — +8,2 % over.

**Følger (ikke feature endnu):**
- **NVDA** — $141,83 (24. dec). S&P nedgraderede til AA−, eksportlov på vej. Betingelse: højere lav bekræftet over $119,22 + klarhed om eksportlov.
- **DG.PA** (Vinci) — €116,60 (24. dec). **AFVIST** — nedjusterede 2026-guiden 18. dec. Købte indiske motorvejskoncessioner 22. dec (€1,5 mia. EV).
- **GIS** (General Mills) — $30,93 (24. dec). Ny CEO Dana McNabb 1. jan 2027. **AFVENTER** — faldende kniv med lille hop.
- **BOL.ST** (Boliden) — SEK 449,10 (23. dec). 2027-guiden fra 8. dec udskyder kobber-lødig til 2028, SEK 800 mio. vedligeholdelsestræk. **AFVENTER** — ingen base endnu.
- **HII** (Huntington Ingalls) — $322,18 (24. dec). Højere lav bekræftet. Fwd P/E 15,7, FCF-yield 2,6 %. **FØLGER** — ikke billig nok.
- **AAK.ST** (AAK AB) — SEK 190,40 (23. dec). +12,7 % over 25. nov bund. Q3 driftsresultat −8 %. **FØLGER**.
- **HPE** (Hewlett Packard Enterprise) — $50,92 (24. dec). Ny på radaren. Fwd P/E 8,5, højere lav $41,45 (14. dec). +112 % år til dato. **BETINGELSE:** pullback der holder over $41,45.

**Fravalgt i screeningen:**
- **FSLR** — sænkede salgsguiden 29. okt. Afvist.
- **AKSO.OL** — omsætning ned NOK 53–55 mia. → NOK 35–40 mia. i 2027. Afvist.

**No-re-entry (7 navne):** LULU, NKE, RI.PA, BKNG, ROCK-B, FISV, ADBE.

**København:** OMXC25 +1,8 % uge. NOVO-B +0,37 % uge (−7,3 % vs pub), RBREW +1,54 % uge (+20,5 % vs pub), FLS.CO +2,13 % uge (+2,1 % vs pub). **Tre CPH-navne** aktive.
