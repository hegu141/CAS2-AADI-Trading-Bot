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
2. SELL: Bestehende Aktie ganz oder teilweise verkaufen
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
