# Billedkilder — Aktier med Grok nr. 16

## Forside

| Fil | Beskrivelse | Kilde |
|---|---|---|
| `aktier_cover.png` | Forside (600×800), navy baggrund, guld titel, S&P −0,01 %, NVDA −7,8 %, FISV exit, GLE.PA ind, 24 aktive | Programmatisk genereret (Python/Pillow) |

## Artikelbilleder

Alle dekorative SVG-motiver er redaktionelle diagrammer skabt af chefredaktionen.
Ingen AI-genererede billeder. Ingen stockfoto, ingen logoer, ingen afbildning af reelle personer.

| Fil | Artikel | Stilart |
|---|---|---|
| `aktier_leder.svg` | Leder | 6-boks grid (S&P −0,01 %, NVDA −7,8 %, FISV exit, GLE ind, 23 aktive +12,0 %, STOXX +1,98 %) |
| `aktier_markedet.svg` | Markedet | 6-boks grid (ugens indeks, chips, VIX, makro) |
| `aktier_tallet.svg` | Tallet | 4-boks grid (−7,8 % fredag, −43 % fra top, +10,6 % over bund, følger) |
| `aktier_kandidat.svg` | Kandidaten | 4-boks grid (pris, P/B, fwd P/E, invalidation) |
| `aktier_portefoelje.svg` | Porteføljen | 6-boks grid (FISV exit, aktive, uge, niveauer) |
| `aktier_etf.svg` | ETF'erne | 4-boks grid (SPY, QQQ, SMH, EXSA, ingen anbefaling) |
| `aktier_rygter.svg` | Rygtebørsen / Bagsnit | 6-boks grid (NVDA, Vinci, PRX, GIS, BOL, LKQ) — delt billede |

## 1-års prisgrafer (Yahoo Finance data)

Alle prisgrafer er baseret på daglige lukkekurser fra Yahoo Finance.
Periode: december 2025 – december 2026. **52-ugers top markeret.** **Exit-/prisniveauer markeret med rød stiplet linje hvor relevant.**

| Fil | Ticker | Indhold |
|---|---|---|
| `figur-nvda-pris.svg` | NVDA | 1-års priskurve, 52w top $243,37 (6. okt intradag) / højeste lukke $239,24 (6. okt), laveste lukke $125,53 (20. nov), mandags hop $165,05 (23. nov), lukke $138,81 (4. dec) |
| `figur-fisv-pris.svg` | FISV | 1-års priskurve, 52w høj $70,41 intradag (8. jan) / højeste lukke $69,85 (9. jan), pub $62,88 (nr. 12), prisniveau $54,50, EXIT $54,01 (4. dec), 52w lukkebund $44,36 (2. okt) |
| `figur-gle-pris.svg` | GLE.PA | 1-års priskurve, 52w top €84,82 (6. aug intradag) / højeste lukke €84,23 (6. aug), laveste lukke €59,66 (23. okt), højere lav €61,33 (25. nov), pub €67,85 (4. dec), invalidation €59,60 |

## Markedsdiagrammer

| Fil | Artikel | Indhold |
|---|---|---|
| `figur-markedet-uge.svg` | Markedet | Søjlediagram: S&P −0,01 %, Nasdaq +0,24 %, Dow −0,03 %, NDX +0,63 %, STOXX 600 +1,98 %, Euro Stoxx 50 +1,84 %, DAX +1,87 %, CAC 40 +2,35 %, OMXC25 +3,59 %, OMXS30 +1,87 %, OBX +2,66 %, SMH +0,2 % |
| `figur-portefoelje-bar.svg` | Porteføljen | 24 aktive kandidater ved ugens start, % uge-ændring (vandret søjlediagram), 15 i plus, referencelinjer SPY −0,03 %, EUNL +1,9 % |

## Datakilder

- **Yahoo Finance:** Daglige lukkekurser, 52-ugers intervaller, nøgletal. https://finance.yahoo.com/
- Alle tal pr. **lukkekurs fredag 4. december 2026**.
- Prisdata fra vedhæftede CSV-filer: `prices/NVDA.csv`, `prices/FISV.csv`, `prices/GLE.PA.csv`, m.fl.
- Portfolio scorecard: `portefoelje_scorecard_2026-12-04.csv`.
- Quote snapshot: `yahoo_quotes_snapshot_2026-12-04.json`.

## Nyheder og rapporter citeret

- AP stock market: https://apnews.com/article/stocks-dow-nasdaq-wall-street-3bc4ddd96bd53fd0f3b81dafae86ad06
- Reuters/Investing.com OpenAI: https://www.investing.com/news/economy-news/wall-st-futures-retreat-as-openai-report-rekindles-ai-concerns-5066825
- Semafor Nvidia 10-Q: https://www.semafor.com/article/12/04/2026/nvidia-likely-to-delay-quarterly-filing-in-midst-of-ceo-jensen-huangs-dc-testimony
- Nvidia Form 12b-25: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm
- Reuters/Investing.com Nvidia: https://www.investing.com/news/stock-market-news/nvidia-likely-to-delay-its-quarterly-financial-report-semafor-reports-5067539
- CNBC Nvidia 10-Q: https://www.cnbc.com/2026/12/05/nvidia-10-q-delay-investors.html
- T. Rowe Price weekly update: https://www.troweprice.com/en/us/insights/global-markets-weekly-update
- Morningstar market wrap: https://www.morningstar.com/markets/weekly-markets-wrap-stocks-flat-industrials-rise-financial-services-fall
- CNBC stock market: https://www.cnbc.com/2026/12/03/stock-market-today-live-updates.html
- MarketWatch stock slide: https://www.marketwatch.com/story/u-s-stocks-slide-as-openai-revenue-nvidia-controversy-weigh-be063cec
- Dow Jones/Morningstar STOXX: https://www.morningstar.com/news/dow-jones/202612045542/stoxx-europe-600-index-ends-the-week-198-higher-at-65660-data-talk
- Société Générale Q3: https://www.societegenerale.com/sites/default/files/resultats-publication/en/2026-10/q3-2026-press-release-en.pdf
- Ideal-Investisseur SocGen: https://www.ideal-investisseur.fr/en/stock-news/societe-generale-shares-hit-resistance-at-eur68-07-after-a-10-rebound-in-one-month/30921.html
- KPMG French budget: https://kpmg.com/av/fr/avocats/eclairages/2026/12/plf-2027-1e-lecture-les-senateurs-adoptent-la-partie-recettes.html
- Trefis Fiserv: https://www.trefis.com/stock/fisv/articles/631644/fiserv-stock-slides-12-over-5-straight-down-days/2026-12-05
- Investing.com Guggenheim Fiserv: https://au.investing.com/news/stock-market-news/guggenheim-initiates-fiserv-stock-coverage-with-neutral-rating-93CH-4802247
- Motley Fool Fiserv: https://www.fool.com/investing/2026/11/30/why-fiserv-stock-suffered-from-a-case-of-the-mondays/
- Zacks/Yahoo Fiserv: https://finance.yahoo.com/markets/stocks/articles/fiserv-fisv-down-7-8-153012621.html
- Business Wire Adobe: https://www.businesswire.com/news/home/20261130782590/en/Adobe-to-Announce-Q4-FY2026-Earnings-Results-on-Dec.-9-2026
- Accenture Newsroom: https://newsroom.accenture.com/news/2026/accenture-and-jio-to-establish-a-new-business-to-bring-autonomy-to-enterprises-worldwide
- AktienCheck Capgemini: https://aktiencheck.de/artikel/capgemini-aktie-cac40-gewinner-der-woche-kw49-2026
- AktienCheck Adobe: https://aktiencheck.de/artikel/adobe-aktie-nasdaq100-verlierer-der-woche-kw49-2026
- AktienCheck Comcast: https://aktiencheck.de/artikel/comcast-aktie-nasdaq100-verlierer-der-woche-kw49-2026
- Longbridge PepsiCo: https://longbridge.com/en/news/307824469
- Le Figaro/AFP Vinci: https://www.lefigaro.fr/flash-eco/budget-le-senat-vote-pour-alourdir-la-taxation-des-exploitants-d-autoroutes-les-plus-rentables-20261127
- General Mills IR: https://investors.generalmills.com/press-releases/press-release-details/2026/General-Mills-to-Webcast-Fiscal-2027-Second-Quarter-Earnings-Results-on-December-17-2026/default.aspx
- LKQ Corporation Q3: https://investor.lkqcorp.com/news/news-details/2026/LKQ-Corporation-Announces-Results-For-Third-Quarter-2026/default.aspx
- Accenture Q1 FY27: https://newsroom.accenture.com/news/2026/accenture-to-announce-first-quarter-fiscal-2027-results
- IG Carnival Q4: https://www.ig.com/uk/news-and-trade-ideas/carnival-q4-earnings-preview-can-the-2027-outlook-keep-the-rally-alive-261204
