# Billedkilder — Aktier med Grok nr. 15

## Forside

| Fil | Beskrivelse | Kilde |
|---|---|---|
| `aktier_cover.png` | Forside (600×800), navy baggrund, guld titel, S&P +5,6 %, ROCK-B exit −6,5 %, 24 aktive, 0 nye kandidater | Programmatisk genereret (Python/Pillow) |

## Artikelbilleder

Alle dekorative SVG-motiver er redaktionelle diagrammer skabt af chefredaktionen.
Ingen AI-genererede billeder. Ingen stockfoto, ingen logoer, ingen afbildning af reelle personer.

| Fil | Artikel | Stilart |
|---|---|---|
| `aktier_leder.svg` | Leder | 6-boks grid (S&P +5,6 %, Nasdaq +6,7 %, NVDA +31,5 %, ROCK-B exit, 24 aktive +10,3 %, 0 nye) |
| `aktier_markedet.svg` | Markedet | 6-boks grid (ugens indeks, VIX, SMH chips) |
| `aktier_tallet.svg` | Tallet | 4-boks grid (+31,5 % mandag, +19,9 % uge, −38 % fra top, følger) |
| `aktier_etf.svg` | ETF'erne | 4-boks grid (SPY, QQQ ud af bjørnemarked, SMH, ingen anbefaling) |
| `aktier_portefoelje.svg` | Porteføljen | 6-boks grid (ROCK-B exit, 24 aktive, uge, SGO, FISV, INTU) |
| `aktier_rygter.svg` | Rygtebørsen / Bagsnit | 6-boks grid (NVDA, Vinci, GIS, Prosus, LKQ, GLE.PA) — delt billede |

## 1-års prisgrafer (Yahoo Finance data)

Alle prisgrafer er baseret på daglige lukkekurser fra Yahoo Finance.
Periode: november 2025 – november 2026. **52-ugers top markeret.** **Exit-/prisniveauer markeret med rød stiplet linje hvor relevant.**

| Fil | Ticker | Indhold |
|---|---|---|
| `figur-nvda-pris.svg` | NVDA | 1-års priskurve, 52w top $243,37 (6. okt intradag) / højeste lukke $239,24 (6. okt), laveste lukke $125,53 (20. nov), mandags hop $165,05 (23. nov), lukke $150,49 (27. nov) |
| `figur-rockb-pris.svg` | ROCK-B.CO | 1-års priskurve, 52w høj intradag DKK 235,20 (5. feb) / højeste lukke DKK 235,00 (14. aug), pub DKK 190,40 (nr. 4), prisniveau DKK 165,96, EXIT DKK 178,00 (25. nov rapport-dag), lukke DKK 174,10 (27. nov) |

## Markedsdiagrammer

| Fil | Artikel | Indhold |
|---|---|---|
| `figur-markedet-uge.svg` | Markedet | Søjlediagram: S&P +5,60 %, Nasdaq +6,68 %, Dow +5,46 %, Nasdaq-100 +6,78 %, STOXX 600 +2,91 %, Euro Stoxx 50 +2,48 %, DAX +2,57 %, CAC 40 +2,88 %, OMXC25 +2,82 %, OMXS30 +3,86 % |
| `figur-portefoelje-bar.svg` | Porteføljen | 25 aktive kandidater ved ugens start, % uge-ændring (vandret søjlediagram), 24 i plus (kun ROCK-B −14,3 %), referencelinjer SPY +5,6 %, EUNL +3,7 % |

## Datakilder

- **Yahoo Finance:** Daglige lukkekurser, 52-ugers intervaller, nøgletal. https://finance.yahoo.com/
- Alle tal pr. **lukkekurs fredag 27. november 2026** (US: halv dag pga. Thanksgiving / EU fredag lukke).
- Prisdata fra vedhæftede CSV-filer: `prices/NVDA.csv`, `prices/ROCK-B.CO.csv`, `prices/SGO.PA.csv`, `prices/FISV.csv`, m.fl.
- Portfolio scorecard: `portefoelje_scorecard_2026-11-27.csv`.
- Quote snapshot: `yahoo_quotes_snapshot_2026-11-27.json`.

## Nyheder og rapporter citeret

- Reuters/Investing.com wall st futures: https://www.investing.com/news/stock-market-news/wall-st-futures-surge-as-investors-return-from-holiday-5053052
- T. Rowe Price weekly update: https://www.troweprice.com/en/us/insights/global-markets-weekly-update
- Morningstar market wrap: https://www.morningstar.com/markets/market-wrap-stocks-gain-569-led-by-basic-materials-communication-services
- Dow Jones/Morningstar STOXX: https://www.morningstar.com/news/dow-jones/202611274182/stoxx-europe-600-index-ends-the-week-291-higher-at-64385-data-talk
- CNBC Nvidia CEO: https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html
- Schwab Network week in review: https://schwabnetwork.com/articles/week-in-review-nvidia-told-markets-investigation-will-proceed
- The Guardian Nvidia: https://www.theguardian.com/business/live/2026/nov/23/tech-sell-off-ai-stock-market-support-measures-deployed-south-korea-taiwan-china-ftse-nasdaq-latest-news-updates
- Rockwool Q3 results: https://www.rockwool.com/group/about-us/news/2026/q3-2026-results/
- DR Rockwool: https://www.dr.dk/nyheder/seneste/rockwool-faar-kurskloe-efter-skuffende-regnskab-aktien-falder-over-15-procent
- Le Figaro/AFP Vinci: https://www.lefigaro.fr/flash-eco/budget-le-senat-vote-pour-alourdir-la-taxation-des-exploitants-d-autoroutes-les-plus-rentables-20261127
- Vinci Q3: https://www.vinci.com/en/newsroom/press-releases/further-growth-revenue-and-order-intake
- RTT News Vinci: https://www.rttnews.com/3701950/vinci-q3-revenue-rises-5-fy26-outlook-maintained.aspx
- Investing.com Vinci traffic: https://www.investing.com/news/stock-market-news/vinci-october-motorway-traffic-falls-61-as-high-fuel-prices-weigh-5033722
- Bloomberg/Moneyweb Prosus: https://www.moneyweb.co.za/news/companies-and-deals/prosus-profit-misses-estimates-as-food-delivery-investment-grows/
