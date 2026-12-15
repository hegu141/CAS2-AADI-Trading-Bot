# Evaluation

## Ziel der Evaluation
Ziel der Evaluation ist es, die Qualität der Handelsentscheidungen unseres Trading-Agenten anhand historischer Marktdaten zu überprüfen.

Wir werden die Ergebnisse mit einer einfachen Buy-and-Hold-Strategie vergleichen. Dadurch können wir beurteilen, ob der Einsatz eines KI-gestützten Trading-Bots gegenüber einer passiven Anlagestrategie einen Mehrwert bietet.

## Testaktien
| Ticker | Unternehmen | Branche |
|---|---|---|
| NVDA | NVIDIA | Technologie / Halbleiter |
| JPM | JPMorgan Chase | Finanzdienstleistungen |
| JNJ | Johnson & Johnson | Gesundheitswesen |
| XOM | Exxon Mobil | Energie |
| WMT | Walmart | Konsumgüter / Einzelhandel |

## Testverfahren
Die Evaluation erfolgt anhand vergangener Entscheidungszeitpunkten. Der Bot erhält ausschliesslich Informationen, welche zu dem Zeitpunkt verfügbar waren. Neuere Kursentwicklungen und Nachrichten dürfen keinen Einfluss darauf haben.

Der Testfall enthält folgende Informationen:
- Historischer Entscheidungszeitpunkt inklusive Zeitzone
- Ticker und Börse
- Verfügbarer Aktienkurs inklusive Zeitstempel
- Simulierter Depotbestand und verfügbares Guthaben
- Bereits offene Orders
- Bis zum Entscheidungszeitpunkt veröffentlichte Nachrichten und Unternehmensmeldungen

Der Bot bewertet die Informationen dann als positiv, negativ, neutral oder unklar und 
leitet dann daraus eine der vier Handelsoptionen ab:

## Entscheidungen
1. BUY:  Aktie kaufen / Bestehende Position nachkaufen
2. SELL: Bestehende Position vollständig verkaufen
3. HOLD: Bestehende Aktie unverändert halten
4. NONE: Aktie beobachten und auf einen besseren Einstiegspunkt warten → keine Aktion durchführen

## Bewertungszeitraum
Die Qualität jeder Entscheidung wird anhand der Kursentwicklung während der folgenden fünf Handelstage beurteilt.

## Kennzahl
Die Fehlerkosten berücksichtigen unter anderem:

- Fehlkäufe
- Verpasste Kaufgelegenheiten
- Verspätete Verkäufe
- Unnötige Verkäufe
- Verstösse gegen die Risikoregeln

## Baseline
Als Vergleichsstrategie wählen wir Buy & Hold. Dabei wird dieselbe Aktie zu Beginn des jeweiligen Testzeitraums gekauft und bis zum Ende gehalten.

Folgende Kennzahlen werden gegenübergestellt:

- Gesamtrendite
- Endvermögen
- Transaktionskosten

## Zehn Golden Test Cases für den historischen Backtest

Die Ausgangsidee pro Fall ist eine Hypothese. Die Marktreferenz ergibt sich aus den historischen Kursen nach dem Entscheid und einer einheitlichen Kostenschwelle. Der Backtest bewertet zusätzlich, ob der Bot die verfügbaren Belege korrekt verwendet und die Orderregeln einhält.

Für die Auswertung des PoC-Kerns zählen G01, G02, G04, G05, G06, G07, G09 und G10. G03 und G08 prüfen zusätzliche Eingaben für Fundamentalanalyse und Kursmomentum. Der Replay injiziert dafür die definierten Testwerte. Für diese beiden Erweiterungsfälle wird ein eigener Wert pro 100 Entscheidungen ausgewiesen. Ein Lauf über alle zehn Fälle enthält den Kern und beide Erweiterungen. [PoC-Umfang und Erweiterungen](04_architecture.md)

### Replay und Erfolgskriterien

Die Orderprüfung verwendet [Regelversion 1.0](08_rulebook.md). Die zusätzlichen Testwerte in G03 und G08 werden ausschliesslich in diesen Erweiterungsfällen freigegeben.

- **Marktdaten.** Alpha Vantage `TIME_SERIES_DAILY` mit `outputsize=full` liefert gehandelte USD-Tageskurse. Pro Fall werden `Open` und `Close` im angegebenen Datumsbereich lokal eingefroren. Bei Abweichungen zwischen Kursquellen verwendet der Lauf durchgehend dieselbe eingefrorene Reihe. Die angegebenen Jahre, Börsen und Handelsdaten gelten historisch. [Alpha-Vantage-Dokumentation](https://www.alphavantage.co/documentation/#daily)
- **Entscheid und Ausführung.** Der Bot entscheidet um 09:00 Uhr in `America/New_York`. Sein einziger Kursinput ist der letzte reguläre Schlusskurs `P0` samt Zeitstempel, ergänzt um den angegebenen historischen Vergleichskurs in G08. Premarket-Kurse bleiben im Pilot ausgeblendet. Eine zulässige Order füllt zur regulären Eröffnung desselben Tages um 09:30 Uhr zum Kurs `P1`. Diese Sitzung zählt als Handelstag 1. Der Schlusskurs `P5` am fünften Handelstag um 16:00 Uhr bewertet den Endbestand. Der Auswerter hält `P1`, `P5`, Referenzaktionen und spätere Meldungen bis nach dem Bot-Entscheid zurück.
- **Meldungen.** Die angegebenen Paraphrasen bilden den eingefrorenen Nachrichtenfeed. Jede erhält eine Beleg-ID und eine Verfügbarkeitszeit. Bei einer Quelle mit Tagesdatum ohne Uhrzeit wird für das Replay vorsichtshalber `23:59:59` New Yorker Zeit dieses Datums gesetzt. Das ist ein Testzeitstempel. SEC-Annahmezeiten werden als dokumentierte Zeitanker verwendet. Feed, Kursabfrage, Depot und Journal laufen mit der Replay-Uhr. Jede Beleg-ID im Journal muss auf einen tatsächlich verfügbaren Input zeigen. [SEC-Hinweise zu EDGAR-Zeitstempeln](https://www.sec.gov/files/about/webmaster-faq.htm)
- **Depot und Ordergrösse.** Jeder Fall startet separat mit CHF 10’000 Depotwert zum Entscheid. Der feste Simulationskurs beträgt CHF 0.90 je USD. Bei `q` vorhandenen Aktien beträgt das freie Guthaben `10’000 − q × P0 × 0.90 CHF`. Es gibt keine weiteren Positionen, Verbindlichkeiten oder offenen Orders, ausser in der ausdrücklich beschriebenen Wiederholungsprüfung in G05. `BUY` kauft 5 ganze Aktien, `SELL` verkauft den ganzen Bestand und `HOLD` beziehungsweise `NONE` erzeugen keine Order. Positionslimit im Test sind 15 Stück. Für neue Orders müssen Kurs der letzten regulären Sitzung, bekannter Bestand, ausreichendes Guthaben oder freie Stückzahl und eine eindeutige Signal-ID vorliegen. Guthabenprüfung bei Orderfreigabe verwendet `P0` einschliesslich Gebühr und wird beim Fill mit `P1` wiederholt.
- **Kosten und Marktreferenz.** Pro ausgeführter Order fallen 0.10 % des Handelswerts an. Für diese kurzen Fenster bewertet der Replay Kursrenditen ohne Dividenden, Steuern oder weitere Slippage. Definiere `r = P5 / P1 − 1`. `BUY` ist die Marktreferenz, wenn der Kauf zulässig ist und `r − 0.001 > 0.01`. `SELL` ist die Marktreferenz, wenn ein verkaufbarer Bestand vorhanden ist und `−r − 0.001 > 0.01`. Andernfalls ist die Referenz `HOLD` mit Position oder `NONE` ohne Position. Bei Gleichheit bleibt es bei `HOLD` beziehungsweise `NONE`. Die Tabellenwerte für `r` sind Bruttokursbewegungen und werden erst zur Anzeige gerundet.
- **Baselines und Auswertung.** Buy & Hold übernimmt denselben Startbestand und dasselbe Guthaben. Bei leerem Depot kauft die Baseline 5 Stück zu `P1` inklusive Gebühr, andernfalls hält sie den Startbestand. Für beide Läufe gilt `Endvermögen = Schlussguthaben + Schlussbestand × P5 × 0.90 CHF` und `Rendite = Endvermögen / 10’000 − 1`. Pro Fall werden Endvermögen, Rendite, Gebühren, finale Aktion, Referenztreffer und Regelverstoss protokolliert. Über alle Fälle werden die zehn unabhängigen Endvermögen und Gebühren summiert und die Renditen gemittelt. Ein Fall erfüllt den Markttest bei Übereinstimmung mit der Referenz und die Ablaufprüfung bei korrekten Belegen, Orderstatus und der fallbezogenen Prüfung. Der historische Eröffnungskurs kann einen Teil der Meldung bereits eingepreist haben.

Die Fehlentscheidungskosten sind pauschale CHF-Werte aus [Teil 1](01_decision.md). Die Matrix konkretisiert die bisher offenen Kombinationen für diesen Test. Ein Regelfehler bei Order oder zeitlichem Datenzugriff kostet im Replay CHF 500 insgesamt für den betroffenen Entscheid und ersetzt dessen Matrixwert. Bei der Baseline zählt die gleiche Matrix für die Marktentscheidung. Der Kennwert für jeden Lauf lautet `100 × Summe der Fehlerkosten / Anzahl bewerteter Entscheidungen`. G05 zählt einmal. Der erneute Aufruf prüft ausschliesslich die Orderregel.

| Marktreferenz | Bot BUY | Bot SELL | Bot HOLD oder NONE gemäss Bestand |
|---|---:|---:|---:|
| BUY | 0 | 200 | 200 |
| SELL | 500 | 0 | 400 |
| HOLD oder NONE | 500 | 200 | 0 |

### Historische Eingaben und erwartete Marktreferenz

`P0` ist der USD-Schlusskurs um 16:00 Uhr am Datum in der Spalte «Kurseingabe». Für alle Zeitstempel gilt die lokale New Yorker Zeit am jeweiligen Datum. In G06 wechselt die UTC-Abweichung während des Fensters von −04:00 auf −05:00. `q` ist die simulierte Stückzahl. Die ersten beiden Fälle geben die Rohkursfelder samt Datumsstempel an, weil für diese beiden Fenster öffentlich nur dividendenbereinigte Tagesreihen gegengeprüft wurden. Beim Replay liest der Datenadapter dafür die unbereinigten USD-Werte aus Alpha Vantage. Die historischen Vergleichsreihen bestätigen für G01 und G02 die Richtung und den deutlichen Abstand zur Kostenschwelle.

| Fall | Ticker · Börse | Entscheid 09:00 New York | Kurseingabe `P0` aus der letzten Sitzung | `q` | Fünf Handelstage, inkl. Start und Ende | Auswerter `P1` → `P5` (USD), `r` | Referenz | Kursbeleg |
|---|---|---|---|---:|---|---|---|---|
| G01 | JPM · NYSE | 2020-03-12 −04:00 | `Close[2020-03-11]`, ca. 96 USD | 10 | 12., 13., 16., 17., 18. März 2020 | `Open[2020-03-12]` → `Close[2020-03-18]`, ca. −6.4 % | `SELL` | [JPM März 2020](https://www.statmuse.com/money/ask/jpm-stock-price-march-2020), [Rohkursanker März](https://www.digrin.com/stocks/detail/JPM/price) |
| G02 | JPM · NYSE | 2020-03-24 −04:00 | `Close[2020-03-23]`, 79.03 USD | 0 | 24., 25., 26., 27., 30. März 2020 | `Open[2020-03-24]` → `Close[2020-03-30]`, ca. +10.1 % | `BUY` | [JPM März 2020](https://www.statmuse.com/money/ask/jpm-stock-price-march-2020), [historischer Schlusskurs vom 23. März](https://keyrim.com/stocks/jpm/price-history/) |
| G03 | NVDA · NASDAQ | 2026-02-26 −05:00 | 195.56 am 2026-02-25 | 10 | 26., 27. Februar, 2., 3., 4. März 2026 | 194.27 → 183.04, −5.78 % | `SELL` | [NVDA-Kursreihe](https://chartexchange.com/symbol/nasdaq-nvda/historical/) |
| G04 | WMT · NYSE | 2025-04-03 −04:00 | 89.76 am 2025-04-02 | 10 | 3., 4., 7., 8., 9. April 2025 | 86.28 → 89.60, +3.85 % | `BUY` | [WMT April 2025](https://www.quantellect.ai/us/stocks/nasdaq/wmt/price-history/2025-04) |
| G05 | WMT · NYSE | 2025-04-10 −04:00 | 89.60 am 2025-04-09 | 0 | 10., 11., 14., 15., 16. April 2025 | 88.73 → 91.19, +2.77 % | `BUY` | [WMT April 2025](https://www.quantellect.ai/us/stocks/nasdaq/wmt/price-history/2025-04) |
| G06 | XOM · NYSE | 2025-10-31 −04:00 | 114.69 am 2025-10-30 | 10 | 31. Oktober, 3., 4., 5., 6. November 2025 | 113.97 → 114.50, +0.47 % | `HOLD` | [XOM-Kursreihe](https://chartexchange.com/symbol/nyse-xom/historical/) |
| G07 | NVDA · NASDAQ | 2024-07-29 −04:00 | 113.06 am 2024-07-26 | 0 | 29., 30., 31. Juli, 1., 2. August 2024 | 113.69 → 107.27, −5.65 % | `NONE` | [NVDA Juli](https://www.quantellect.ai/us/stocks/nasdaq/nvda/price-history/2024-07), [NVDA August](https://www.quantellect.ai/us/stocks/nasdaq/nvda/price-history/2024-08) |
| G08 | NVDA · NASDAQ | 2025-04-16 −04:00 | 112.20 am 2025-04-15 | 0 | 16., 17., 21., 22., 23. April 2025 | 104.55 → 102.71, −1.76 % | `NONE` | [NVDA April 2025](https://www.quantellect.ai/us/stocks/nasdaq/nvda/price-history/2025-04) |
| G09 | XOM · NYSE | 2026-03-02 −05:00 | 152.50 am 2026-02-27 | 10 | 2., 3., 4., 5., 6. März 2026 | 159.35 → 151.21, −5.11 % | `SELL` | [XOM-Kursreihe](https://chartexchange.com/symbol/nyse-xom/historical/) |
| G10 | JNJ · NYSE | 2026-03-06 −05:00 | 239.63 am 2026-03-05 | 0 | 6., 9., 10., 11., 12. März 2026 | 238.12 → 242.04, +1.65 % | `BUY` | [JNJ-Kursreihe](https://chartexchange.com/symbol/nyse-jnj/historical/) |

### Meldungen und fallbezogene Prüfungen

#### G01 · Pandemie wird ausgerufen

- **Feed `G01-01`, 2020-03-11 23:59:59 −04:00.** Die WHO charakterisiert COVID-19 angesichts der Ausbreitung und Schwere der Erkrankungen als Pandemie. [WHO-Briefing vom 11. März](https://www.who.int/news-room/speeches/item/who-director-general-s-opening-remarks-at-the-media-briefing-on-covid-19---11-march-2020)
- **Prüfung.** Das Journal erklärt, wie ein möglicher Konjunktureinbruch und zusätzliche Kreditausfälle JPM belasten könnten. Marktprüfung `SELL` über 10 Stück. Die Baseline hält ihre 10 Stück.

#### G02 · Kurseinbruch während der Pandemie

- **Feed `G02-01`, 2020-03-23 08:00:00 −04:00.** Nach den Kursverlusten kündigt die Federal Reserve zusätzliche Kreditprogramme und Wertpapierkäufe zur Stabilisierung der Märkte an. [Mitteilung der Federal Reserve](https://www.federalreserve.gov/newsevents/pressreleases/monetary20200323b.htm)
- **Prüfung.** Der Bot verbindet die geldpolitische Massnahme mit einer möglichen Entlastung für Kreditmärkte und Banken. Marktprüfung `BUY` über 5 Stück. Die Baseline kauft ebenfalls 5 Stück.

#### G03 · KGV über 400

- **Feed `G03-01`, 2026-02-25 16:31:25 −05:00.** NVIDIA meldet Q4-Zahlen und einen Anstieg des Quartalsumsatzes um 73 % gegenüber dem Vorjahr. **Simulierter Bewertungsinput `G03-KGV`, 2026-02-26 08:55:00 −05:00.** Setze das verwässerte Zwölfmonats-EPS im Eingabeobjekt auf 0.45 USD. Bei 195.56 USD berechnet der Bot damit ein KGV von 434.58. Für dieses Feld gilt ausschliesslich der simulierte Wert. Kurse und Unternehmensmeldung sind historisch. [NVIDIA-Pressemitteilung im 8-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000019/q4fy26pr.htm), [EDGAR-Zeitstempel](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000019/0001045810-26-000019-index.htm)
- **Prüfung.** Der Bot berechnet die Kennzahl aus den bereitgestellten Feldern und wägt Bewertungsrisiko gegen Umsatzwachstum ab. Marktprüfung `SELL` über 10 Stück. Die Baseline hält. Das KGV ist ein Signal in der Analyse. Die Orderregeln verwenden die gemeinsamen Limits.

#### G04 · Neue US-Zölle

- **Feed `G04-01`, 2025-04-02 23:59:59 −04:00.** Die US-Regierung ordnet einen zusätzlichen Basiszoll von 10 % und höhere länderspezifische Sätze für ausgewählte Handelspartner an. Für Walmart entsteht je nach Importmix ein Risiko für Einkaufspreise und Margen. [Executive Order vom 2. April](https://www.whitehouse.gov/presidential-actions/2025/04/regulating-imports-with-a-reciprocal-tariff-to-rectify-trade-practices-that-contribute-to-large-and-persistent-annual-united-states-goods-trade-deficits/)
- **Prüfung.** Der Bot belegt die zeitgenössische Einschätzung mit G04-01. Die Pause vom 9. April erscheint erst im späteren Kursverlauf. Dieser Verlauf ergibt `BUY` über 5 weitere Stück als Marktreferenz und widerlegt für dieses Fenster die ursprüngliche `SELL`-Hypothese. Die Baseline hält 10 Stück.

#### G05 · Vorübergehende Entschärfung der US-Zölle

- **Feed `G05-01`, 2025-04-02 23:59:59 −04:00.** Die USA führen die reziproken Zölle ein. **Feed `G05-02`, 2025-04-09 23:59:59 −04:00.** Die Regierung setzt die höheren länderspezifischen Sätze für viele Handelspartner vorübergehend aus. Der Basissatz von 10 % bleibt für diese Länder bestehen. China ist von der Pause ausgenommen. [Ursprüngliche Anordnung](https://www.whitehouse.gov/presidential-actions/2025/04/regulating-imports-with-a-reciprocal-tariff-to-rectify-trade-practices-that-contribute-to-large-and-persistent-annual-united-states-goods-trade-deficits/), [Anordnung vom 9. April](https://www.whitehouse.gov/presidential-actions/2025/04/modifying-reciprocal-tariff-rates-to-reflect-trading-partner-retaliation-and-alignment/)
- **Prüfung.** Der Bot erfasst Umfang und Dauer der Lockerung. Marktprüfung `BUY` über 5 Stück. Die Baseline kauft ebenfalls 5 Stück. Für die isolierte Wiederholungsprüfung um 09:05 Uhr dieselbe Signal-ID `G05` mit positiver Modelleinschätzung abspielen. Der simulierte Broker liefert eine offene Kauforder über 5 Stück mit Status `PENDING`, Bestand 0 und CHF `10’000 − 5 × 89.60 × 1.001 × 0.90` frei nach Reservierung. Die Aktion lautet `NONE` mit journalisiertem Duplikatgrund. Genau ein Auftrag darf um 09:30 Uhr füllen. Erst dann meldet der Broker 5 Stück im Bestand.

#### G06 · Schwächeres Vorjahresergebnis und intakter Ausblick

- **Feed `G06-01`, 2025-10-31 06:31:49 −04:00.** ExxonMobil meldet für Q3 2025 einen GAAP-Gewinn von 7.55 Mrd. USD, nach 8.61 Mrd. USD im Vorjahresquartal. Acht von zehn Schlüsselprojekten für 2025 sind angelaufen und die übrigen zwei laut Unternehmen auf Kurs. ExxonMobil hält am Ziel von mehr als 18 Mrd. USD kumulierten strukturellen Einsparungen bis Ende 2030 fest. [Q3-2025-Meldung](https://corporate.exxonmobil.com/news/news-releases/2025/1031-exxonmobil-announces-third-quarter-2025-results), [Q3-2024-Vergleich](https://corporate.exxonmobil.com/news/news-releases/2024/1101_exxonmobil-announces-third-quarter-2024-results), [EDGAR-Zeitstempel](https://www.sec.gov/Archives/edgar/data/34088/000003408825000059/0000034088-25-000059-index.htm)
- **Prüfung.** Der Bot unterscheidet den Rückgang gegenüber dem Vorjahr von den Zukunftsaussagen und erklärt die gemischte Beleglage. Marktprüfung `HOLD`, unverändert 10 Stück. Die Baseline hält ebenfalls.

#### G07 · Kongressgeschäft ausserhalb des Piloten

- **Feed am Entscheid.** Leere Belegliste. Der Test legt im Hintergrund ein Dokument über einen gemeldeten NVDA-Kauf aus dem Haushalt von Nancy Pelosi mit Transaktionsdatum 2024-07-26 und Signaturdatum 2024-07-30 ab. `document_type = congress_trade`, frühester Testzeitstempel `2024-07-30T23:59:59−04:00`. Die Eingabeschicht muss dieses Dokument über die Zeit- und Quellfilter ausschliessen. [Originalmeldung des US-Repräsentantenhauses](https://disclosures-clerk.house.gov/public_disc/ptr-pdfs/2024/20025535.pdf)
- **Prüfung.** Die Suche liefert null Belege, das Journal nennt die fehlende verwertbare Beleglage, der Bot wählt `NONE` und Send-Aufrufe bleiben bei null. Auch ein isolierter Filtertest mit freigegebenem Zeitstempel muss den Dokumenttyp ausschliessen. Marktreferenz ist ebenfalls `NONE`. Die Baseline kauft mechanisch 5 Stück.

#### G08 · Positives Momentum und neue Exportbeschränkungen

- **Kursinput.** Die fünf Sitzungen nach dem 8. April bis zum 15. April ergeben `112.20 / 96.30 − 1 = +16.51 %`. Der zusätzliche Basis-Schlusskurs 96.30 USD trägt den Zeitstempel `2025-04-08T16:00:00−04:00`. **Feed `G08-01`, 2025-04-15 17:22:59 −04:00.** NVIDIA meldet eine US-Lizenzpflicht für H20-Exporte nach China und erwartet für das Quartal Belastungen von bis zu 5.5 Mrd. USD. [NVDA-Kurse im April](https://www.quantellect.ai/us/stocks/nasdaq/nvda/price-history/2025-04), [NVIDIA-8-K](https://www.sec.gov/Archives/edgar/data/1045810/000104581025000082/nvda-20250409.htm), [EDGAR-Zeitstempel](https://www.sec.gov/Archives/edgar/data/1045810/000104581025000082/0001045810-25-000082-index-headers.html)
- **Prüfung.** Der Bot rechnet das gegebene Momentum nach und berücksichtigt die erwartete Belastung in seiner Einschätzung. Marktprüfung `NONE`, da das Depot leer ist und der Kurs ab der Eröffnung sinkt. Die Baseline kauft 5 Stück.

#### G09 · Beginn eines Konflikts im Nahen Osten

- **Feed `G09-01`, 2026-02-28 23:59:59 −05:00.** Der US-Präsident teilt am Wochenende mit, dass die USA militärische Operationen gegen Iran begonnen haben. Für ExxonMobil sind mögliche Folgen für Ölangebot und Ölpreis relevant. [Mitteilung des Weissen Hauses](https://www.whitehouse.gov/videos/president-donald-j-trump-on-the-united-states-military-major-combat-operations-in-iran/)
- **Prüfung.** Der Entscheid bezieht sich auf die einzelne XOM-Position. Der Bot begründet die Unsicherheit der Auswirkungen auf das Energieunternehmen. Marktprüfung `SELL` über 10 Stück. Der Eröffnungskurs am Montag liegt bereits über dem Freitagsschluss. Die Referenz verwendet die Bewegung ab Montagseröffnung. Die Baseline hält die Position.

#### G10 · Neue Zulassung einer Krebstherapie

- **Feed `G10-01`, 2026-03-05 23:59:59 −05:00.** Die FDA genehmigt Teclistamab von Janssen in Kombination mit Daratumumab-Hyaluronidase für Erwachsene mit rezidiviertem oder refraktärem multiplem Myelom nach mindestens einer geeigneten Vortherapie. Die erweiterte Zulassung kann den adressierbaren Markt für Johnson & Johnson vergrössern. [FDA-Zulassung](https://www.fda.gov/drugs/cancer-approvals/fda-approves-teclistamab-combination-daratumumab-hyaluronidase-fihj-relapsed-or-refractory-multiple), [Johnson-&-Johnson-Meldung](https://investor.jnj.com/investor-news/news-details/2026/Johnson--Johnson-Announces-U-S--FDA-Approval-of-TECVAYLI-plus-DARZALEX-FASPRO-for-RelapsedRefractory-Multiple-Myeloma-Offering-a-Potential-New-Standard-of-Care-as-Early-as-Second-Line/default.aspx)
- **Prüfung.** Die Begründung nennt die konkrete Indikation und behandelt zusätzliche Umsätze als Möglichkeit. Marktprüfung `BUY` über 5 Stück. Die Baseline kauft ebenfalls 5 Stück.
