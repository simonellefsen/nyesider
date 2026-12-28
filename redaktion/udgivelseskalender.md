# Udgivelseskalender

Automatisk ledger over `published`-datoer i `content/*/issues/*/issue.json`.
Genopbyg: `python3 production/udgivelseskalender.py`.

## Regel

**Højst ét `status: published`-nummer pr. magasin pr. kalenderdag** (`YYYY-MM-DD`). Flere titler *må* udkomme samme dag (uge-batch), men DOSIS nr. 2 og nr. 3 må ikke dele `2026-08-08`.

Håndhæves som **ERROR** i `production/check_issue.py` (og dermed i `npm run preflight` / Vercel-build).

## Før du sætter `published`

1. Kør denne fil — er dagen allerede taget for titlen?
2. Eller: `python3 production/check_issue.py <slug> <issue-slug>`.
3. Ny dag: typisk næste planlagte udgivelsesvindue (fx +7 dage), ikke “i dag igen” under batch-pres.

## Efter kalenderdag (published)

| Dato | Udgivelser |
|---|---|
| 2026-07-19 | gnisten/2026-07-nr1 (nr. 1); pulsen/2026-07-nr1 (nr. 1); spaending/2026-07-nr1 (nr. 1) |
| 2026-07-20 | horisonten/2026-07-nr1 (nr. 1) |
| 2026-08-01 | dosis/2026-08-nr1 (nr. 1); gnisten/2026-08-nr2 (nr. 2); horisonten/2026-08-nr2 (nr. 2); humanerd/2026-08-nr1 (nr. 1); indeni/2026-08-nr1 (nr. 1); kraften/2026-08-nr1 (nr. 1); kulturboxen/2026-08-nr1 (nr. 1); orbit/2026-08-nr1 (nr. 1); pulsen/2026-08-nr2 (nr. 2); spaending/2026-08-nr2 (nr. 2) |
| 2026-08-08 | dosis/2026-08-nr2 (nr. 2); gnisten/2026-08-nr3 (nr. 3); horisonten/2026-08-nr3 (nr. 3); humanerd/2026-08-nr2 (nr. 2); indeni/2026-08-nr2 (nr. 2); kraften/2026-08-nr2 (nr. 2); kronike/2026-08-nr1 (nr. 1); kulturboxen/2026-08-nr2 (nr. 2); orbit/2026-08-nr2 (nr. 2); pulsen/2026-08-nr3 (nr. 3); spaending/2026-08-nr3 (nr. 3) |
| 2026-08-15 | dosis/2026-08-nr3 (nr. 3); indeni/2026-08-nr3 (nr. 3); kraften/2026-08-nr3 (nr. 3); kulturboxen/2026-08-nr3 (nr. 3); orbit/2026-08-nr3 (nr. 3) |
| 2026-08-19 | humanerd/2026-08-nr3 (nr. 3); kronike/2026-08-nr2 (nr. 2) |
| 2026-08-29 | aktier/2026-08-nr1 (nr. 1); dosis/2026-08-nr4 (nr. 4); gnisten/2026-08-nr4 (nr. 4); horisonten/2026-08-nr4 (nr. 4); humanerd/2026-08-nr4 (nr. 4); indeni/2026-08-nr4 (nr. 4); kraften/2026-08-nr4 (nr. 4); kronike/2026-08-nr3 (nr. 3); kulturboxen/2026-08-nr4 (nr. 4); orbit/2026-08-nr4 (nr. 4); pulsen/2026-08-nr4 (nr. 4); spaending/2026-08-nr4 (nr. 4) |
| 2026-08-31 | aktier/2026-08-nr2 (nr. 2) |
| 2026-09-05 | gnisten/2026-09-nr5 (nr. 5); kraften/2026-09-nr5 (nr. 5); orbit/2026-09-nr5 (nr. 5); pulsen/2026-09-nr5 (nr. 5); spaending/2026-09-nr5 (nr. 5) |
| 2026-09-07 | aktier/2026-09-nr3 (nr. 3) |
| 2026-09-12 | dosis/2026-09-nr5 (nr. 5); horisonten/2026-09-nr5 (nr. 5); humanerd/2026-09-nr5 (nr. 5); indeni/2026-09-nr5 (nr. 5); kronike/2026-09-nr4 (nr. 4); kulturboxen/2026-09-nr5 (nr. 5) |
| 2026-09-14 | aktier/2026-09-nr4 (nr. 4) |
| 2026-09-21 | aktier/2026-09-nr5 (nr. 5) |
| 2026-09-28 | aktier/2026-09-nr6 (nr. 6) |
| 2026-10-03 | dosis/2026-10-nr6 (nr. 6); gnisten/2026-10-nr6 (nr. 6); horisonten/2026-10-nr6 (nr. 6); humanerd/2026-10-nr6 (nr. 6); indeni/2026-10-nr6 (nr. 6); kraften/2026-10-nr6 (nr. 6); kronike/2026-10-nr5 (nr. 5); kulturboxen/2026-10-nr6 (nr. 6); orbit/2026-10-nr6 (nr. 6); pulsen/2026-10-nr6 (nr. 6); spaending/2026-10-nr6 (nr. 6) |
| 2026-10-05 | aktier/2026-10-nr7 (nr. 7) |
| 2026-10-12 | aktier/2026-10-nr8 (nr. 8) |
| 2026-10-18 | dosis/2026-10-nr7 (nr. 7); gnisten/2026-10-nr7 (nr. 7); horisonten/2026-10-nr7 (nr. 7); humanerd/2026-10-nr7 (nr. 7); indeni/2026-10-nr7 (nr. 7); kraften/2026-10-nr7 (nr. 7); kronike/2026-10-nr6 (nr. 6); kulturboxen/2026-10-nr7 (nr. 7); orbit/2026-10-nr7 (nr. 7); pulsen/2026-10-nr7 (nr. 7); spaending/2026-10-nr7 (nr. 7) |
| 2026-10-19 | aktier/2026-10-nr9 (nr. 9) |
| 2026-10-26 | aktier/2026-10-nr10 (nr. 10) |
| 2026-11-02 | aktier/2026-11-nr11 (nr. 11) |
| 2026-11-07 | gnisten/2026-11-nr8 (nr. 8); kronike/2026-11-nr7 (nr. 7) |
| 2026-11-08 | dosis/2026-11-nr8 (nr. 8); horisonten/2026-11-nr8 (nr. 8); humanerd/2026-11-nr8 (nr. 8); indeni/2026-11-nr8 (nr. 8); kraften/2026-11-nr8 (nr. 8); kulturboxen/2026-11-nr8 (nr. 8); orbit/2026-11-nr8 (nr. 8); pulsen/2026-11-nr8 (nr. 8); spaending/2026-11-nr8 (nr. 8) |
| 2026-11-09 | aktier/2026-11-nr12 (nr. 12) |
| 2026-11-16 | aktier/2026-11-nr13 (nr. 13) |
| 2026-11-21 | dosis/2026-11-nr9 (nr. 9); gnisten/2026-11-nr9 (nr. 9); horisonten/2026-11-nr9 (nr. 9); humanerd/2026-11-nr9 (nr. 9); indeni/2026-11-nr9 (nr. 9); kraften/2026-11-nr9 (nr. 9); kronike/2026-11-nr8 (nr. 8); kulturboxen/2026-11-nr9 (nr. 9); orbit/2026-11-nr9 (nr. 9); pulsen/2026-11-nr9 (nr. 9); spaending/2026-11-nr9 (nr. 9) |
| 2026-11-23 | aktier/2026-11-nr14 (nr. 14) |
| 2026-11-30 | aktier/2026-11-nr15 (nr. 15) |
| 2026-12-07 | aktier/2026-12-nr16 (nr. 16) |
| 2026-12-14 | aktier/2026-12-nr17 (nr. 17) |
| 2026-12-21 | aktier/2026-12-nr18 (nr. 18) |
| 2026-12-28 | aktier/2026-12-nr19 (nr. 19) |

## Efter magasin

### aktier

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-29 | published | Fem kandidater i et marked uden bred nedtur |
| 2 | `2026-08-nr2` | 2026-08-31 | published | Fire dips, stadig intet udsalg i indekset |
| 3 | `2026-09-nr3` | 2026-09-07 | published | LULU invalideret — fem nye dips mens indekset holder toppen |
| 4 | `2026-09-nr4` | 2026-09-14 | published | Comcast endelig med — Rockwool åbner København-siden |
| 5 | `2026-09-nr5` | 2026-09-21 | published | Efter Fed: Adobe til rabat — yield i UPS, Sanofi, Telenor og Telekom |
| 6 | `2026-09-nr6` | 2026-09-28 | published | Intuit-vask — Pepsi, Lowe's og Orkla mens Nike venter |
| 7 | `2026-10-nr7` | 2026-10-05 | published | Regnskabsdag: ni ud, tre ind — vi rydder op i porteføljen |
| 8 | `2026-10-nr8` | 2026-10-12 | published | SpaceX-chokket: telekom i frit fald — vi køber ikke kniven |
| 9 | `2026-10-nr9` | 2026-10-19 | published | Chipkrakket: Nasdaq −4,5 %, vores kandidater +3,7 % — og vi køber intet |
| 10 | `2026-10-nr10` | 2026-10-26 | published | Volvo Car −25 % på en uge: exitten holdt — og vi køber Balder til halv substans |
| 11 | `2026-11-nr11` | 2026-11-02 | published | Alphabets værste dag nogensinde — vi griber ikke kniven, men køber T-Mobile efter regnskabet |
| 12 | `2026-11-nr12` | 2026-11-09 | published | Tvillingerne: Fiserv +26 %, FIS −25 % — vi ventede på regnskabet, og det betalte sig |
| 13 | `2026-11-nr13` | 2026-11-16 | published | Nvidia mister sin chef og 13 % — vi køber mursten i stedet: Saint-Gobain |
| 14 | `2026-11-nr14` | 2026-11-23 | published | Værste uge siden april 2025: Nvidia −23 % trods rekordkvartal — vi køber intet |
| 15 | `2026-11-nr15` | 2026-11-30 | published | Rockwool skærer i prognosen — vi sælger efter vores egen regel, mens markedet har sin bedste uge siden april 2025 |
| 16 | `2026-12-nr16` | 2026-12-07 | published | Nvidia udskyder regnskabet og AI-handlen knækker — Fiserv rammer vores exit, og vi køber Société Générale til 0,66 × bogført værdi |
| 17 | `2026-12-nr17` | 2026-12-14 | published | Fed hæver renten, Adobe skærer i guiden — vi sælger på reglen og køber intet |
| 18 | `2026-12-nr18` | 2026-12-21 | published | Centralbankerne hæver i december — vi tilføjer FLSmidth og Prosus mens alle 23 holder |
| 19 | `2026-12-nr19` | 2026-12-28 | published | Juleugen løfter næsten alt: 24 af 25 stiger, Oslo lukker på årets højeste — ingen nye kandidater |

### dosis

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-01 | published | Protein-æraen |
| 2 | `2026-08-nr2` | 2026-08-08 | published | Appetitten under kontrol |
| 3 | `2026-08-nr3` | 2026-08-15 | published | Søvnen, der ikke kan stikkes |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Styrke, tarm og fedtsyrer — tre skeptiske eftersyn |
| 5 | `2026-09-nr5` | 2026-09-12 | published | Tre skeptiske eftersyn: magnesium, creatin og collagen |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Kirkegården for glemte superfødevarer — en obduktion af, hvordan en wellness-myte dør |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Hvad holder i 10 år? — en status på implantater og proteser, fra hofteproteser og cochleaimplantater til cybernetik |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Sundheds-wearables' data — hvad må de samle om os, og hvad kan vi reelt få ud af det |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Hjemmetests og blodprøver — hvornår er tallet dit? |

### gnisten

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-07-nr1` | 2026-07-19 | published | Sig hej til Claude |
| 2 | `2026-08-nr2` | 2026-08-01 | published | Ud af browseren |
| 3 | `2026-08-nr3` | 2026-08-08 | published | Agenten og den lokale hjerne |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Flere agenter, mere ansvar |
| 5 | `2026-09-nr5` | 2026-09-05 | published | Skyen som standardvalg — hvad koster det at komme i gang? |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Indbakken uden at trykke send — kan AI rydde op uden at sende, slette eller love noget på dine vegne? |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Grok Bot, Muse og dots — tre always-on-agenter med egen cloud-computer, set fra en ikke-programmør |
| 8 | `2026-11-nr8` | 2026-11-07 | published | Hvad der sker, når AI får lov at se dine filer — mapper, vedhæftninger og cloud-computerens filsystem — og hvordan du holder mappen lukket |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Når en AI vil huske dig på tværs af samtaler — hukommelse — og hvordan du tømmer den |

### horisonten

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-07-nr1` | 2026-07-20 | published | Mallorca uden for højsæsonen |
| 2 | `2026-08-nr2` | 2026-08-01 | published | Georgien — bjerge, by og bord |
| 3 | `2026-08-nr3` | 2026-08-08 | published | Dolomitterne i efteråret |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Sicilien i efteråret |
| 5 | `2026-09-nr5` | 2026-09-12 | published | Kreta — oldtidens paladser, en kløft der lukker for vinteren, og en ny fast rubrik |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Storby-weekend Lissabon — syv bakker, to verdensarvsmonumenter og en kyststi mod vest |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Storby-weekend Ljubljana — drager, Plečniks broer og Alpernes hovedstad |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Storby-weekend Sevilla + dagstur-vandring i Andalusien — off-season november |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Storby-weekend Budapest — sidst i november, uden for højsæsonen |

### humanerd

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-01 | published | Robotter på arbejde |
| 2 | `2026-08-nr2` | 2026-08-08 | published | Lagerets koreografi |
| 3 | `2026-08-nr3` | 2026-08-19 | published | Tre humanoider, tre beviser |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Nathandleren og samlebåndet |
| 5 | `2026-09-nr5` | 2026-09-12 | published | Dronen som robot — tre beviser, tre autonominiveauer |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Håndens problem — gribere, taktilitet, og hvorfor det bløde stadig er svært |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Robotten der kan se — kameraer, kraftsensorer og grænserne for perception |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Robotter i krig — militære anvendelser, dual use, menneskelig kontrol, fejlrisiko og dokumentation |
| 9 | `2026-11-nr9` | 2026-11-21 | published | IFR World Robotics 2026 — den civile tælling |

### indeni

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-01 | published | Dåsen |
| 2 | `2026-08-nr2` | 2026-08-08 | published | Filteret |
| 3 | `2026-08-nr3` | 2026-08-15 | published | Fjernvarmen — rørene under fortovet |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Kontaktlinsen |
| 5 | `2026-09-nr5` | 2026-09-12 | published | Asfalt — fra stenbrud og raffinaderi til vejen, der genopstår som sig selv |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Køleskabet — fra stål og kølemiddel til kompressoren, der aldrig sover, og kredsløbet der tapper den tom |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Vaskemaskinen — fra tromle og tætningsliste til økoprogrammet, mikrofiberne i udblødningen og fabrikkerne bag tromlerne |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Støvsugeren — fra motorens kobber og cyklonens luftveje til posen, filteret, watt-taket, de afviklede europæiske fabrikker og WEEE-stien |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Opvaskemaskinen — fra ionbytter og spulearme til eco-programmet, Dillingen og Żarów, og WEEE-stien |

### kraften

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-01 | published | Hvad holder lyset tændt |
| 2 | `2026-08-nr2` | 2026-08-08 | published | Strøm overalt |
| 3 | `2026-08-nr3` | 2026-08-15 | published | Hvem får strømmen først? |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Atomkraften vender tilbage — drevet af datacentre, på vej til Månen |
| 5 | `2026-09-nr5` | 2026-09-05 | published | Fra produktion til distribution: kablerne under havet og kobberet i dem |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Gennem skyggen: solpaneler, batterier og strømstyring når lyset forsvinder |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Powerwalls — hjemmebatteriet som elektrificering: kilowatt på væggen, gigawatt på nettet |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Elnettet på Månen — hvad det kræver at holde lys i 14 døgn i træk gennem månenatten |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Er der reelle kommercielle kunder til kraft på Månen? |

### kronike

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-08 | published | Riget formes |
| 2 | `2026-08-nr2` | 2026-08-19 | published | Kvinders valgret — fire aartier, fem aarstal |
| 3 | `2026-08-nr3` | 2026-08-29 | published | Andelsbevægelsen — bønder, der ejede fabrikken |
| 4 | `2026-09-nr4` | 2026-09-12 | published | Christian 4. og stormagtstiden — byggekongen, der forarmede sit rige |
| 5 | `2026-10-nr5` | 2026-10-03 | published | Slesvig-Holsten før 1864 — hertugdømmerne, helstaten og den forfatning, der blev påskud |
| 6 | `2026-10-nr6` | 2026-10-18 | published | Kalmarunionen i dybden — tre riger, to dokumenter, ét kongefællesskab set fra Norge og Sverige |
| 7 | `2026-11-nr7` | 2026-11-07 | published | Oktober 1943 — jødeaktionen, advarslen og de 481 |
| 8 | `2026-11-nr8` | 2026-11-21 | published | Dansk videnskab i det 20. århundrede — to papirer, ikke to liv |

### kulturboxen

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-01 | published | Supra og tillid |
| 2 | `2026-08-nr2` | 2026-08-08 | published | Tre sprog, ét plateau |
| 3 | `2026-08-nr3` | 2026-08-15 | published | Landet der arbejder ude |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Marokko |
| 5 | `2026-09-nr5` | 2026-09-12 | published | Japan uden kirsebærtræer — arbejde, bolig, dating og hverdag |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Portugal — hverdag, arbejde, bolig, mad, penge, normer |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Slovenien — hverdag, arbejde, bolig, mad, penge, normer |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Spanien — hverdag, arbejde, bolig, mad, penge, normer |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Ungarn — hverdag, arbejde, bolig, mad, penge, normer |

### orbit

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-08-nr1` | 2026-08-01 | published | Kadence |
| 2 | `2026-08-nr2` | 2026-08-08 | published | Kataloget og kikkerten |
| 3 | `2026-08-nr3` | 2026-08-15 | published | To hastigheder i kredsløb |
| 4 | `2026-08-nr4` | 2026-08-29 | published | De fire spor nr. 3 lod stå åbne |
| 5 | `2026-09-nr5` | 2026-09-05 | published | Europæisk rumadgang — og en amerikansk kontrast i skala |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Løfterne indfries: FAA siger ja til Stillehavet, Starmind venter stadig på rampen |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Kunden og raketten: Starshield-skelnen og Starships første kredsler |
| 8 | `2026-11-nr8` | 2026-11-08 | published | IRIS²: Europas svar på Starlink — fra koncession til fabrikken |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Hvem sælger oversigten: det kommercielle SSA-marked |

### pulsen

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-07-nr1` | 2026-07-19 | published | Når maskinen lytter med |
| 2 | `2026-08-nr2` | 2026-08-01 | published | Når tasterne bliver stille |
| 3 | `2026-08-nr3` | 2026-08-08 | published | Når driften taler |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Tre internationale pejlinger: ambient-tal, klinisk AI og genomdrevet forebyggelse |
| 5 | `2026-09-nr5` | 2026-09-05 | published | Opfølgning: Bupa i drift, og AID_NOTE på målstregen |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Mellemåret: AID_NOTE og genomik uden facit — men med pejlemærker |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Delstatus nr. 3: AID_NOTE's mellemtal, DSD-trusaften og DSMG uden adhærens-data |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Delstatus nr. 4: AID_NOTE-rapporten udeblev — i stedet tælles der ned mod Digital Sundhed Danmark |
| 9 | `2026-11-nr9` | 2026-11-21 | published | Delstatus nr. 5: AID_NOTE-rapporten udeblev — bestyrelsen for Digital Sundhed Danmark er sat |

### spaending

| Nummer | issue-slug | published | status | tema |
|---|---|---|---|---|
| 1 | `2026-07-nr1` | 2026-07-19 | published | SPÆNDING nr. 1 · Juli 2026 |
| 2 | `2026-08-nr2` | 2026-08-01 | published | Når watt bliver hverdag |
| 3 | `2026-08-nr3` | 2026-08-08 | published | Køen, kulden og den næste watt |
| 4 | `2026-08-nr4` | 2026-08-29 | published | Sommeren, hvor Europa fulgte med |
| 5 | `2026-09-nr5` | 2026-09-05 | published | Brugtmarkedet finder sine ben — og to robotaxi-forsøg går fra plan til drift |
| 6 | `2026-10-nr6` | 2026-10-03 | published | Europa bygger, tester og designer lavt — Szeged, London og Volvos SPA3-platform |
| 7 | `2026-10-nr7` | 2026-10-18 | published | Roadster Event — hvad Tesla faktisk viste på SpaceX McGregor, dokumenteret vs. show, og hvad Europa kan homologere |
| 8 | `2026-11-nr8` | 2026-11-08 | published | Megawatt Charging System til lastbiler — 45 minutters pause som ny brændstofpause, nettets flaskehals og kampen om arealerne |
| 9 | `2026-11-nr9` | 2026-11-21 | published | De første danske MCS-parker: et net eller 25 øer |

## Kollisioner (skal være tom)

_Ingen — godt._
