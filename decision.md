
# Projektarbeit: Trading Agent - Teil 1: Decision


**Frage 1:** Welche eine Entscheidung trifft der Agent? Schreibt sie als Frage auf, die feste Antworten hat.

Welche Handelsaktion soll der Trading-Agent selbstständig nach dem ausführlichen Analysieren einer Aktie (S&P 500 sowie SMI) durchführen: Kaufen, verkaufen, halten oder weiter beobachten?


**Frage 2:** Zwischen welchen Handlungen wählt er? Zählt alle auf. Es sollten zwei bis fünf sein.

1. Aktie kaufen / Bestehende Position nachkaufen

2. Bestehende Aktie ganz oder teilweise verkaufen

3. Bestehende Aktie unverändert halten

4. Aktie beobachten und auf einen besseren Einstiegspunkt warten → keine Aktion durchführen


**Frage 3:** Was kostet eine falsche Entscheidung? Gebt jedem möglichen Fehler eine grobe Zahl, zum Beispiel in Franken, in Stunden oder in Punkten von 1 bis 10.

| Fehler | Kosten (geschätzt) |
|---|---|
| Aktie kaufen anstatt beobachten → Kurs fällt. | CHF 500 Verlust |
| Aktie beobachten anstatt Kaufen → Kurs steigt | CHF 200 entgangener Gewinn |
| Aktie halten anstatt Aktie verkaufen → Kurs fällt | CHF 400 Verlust |
| Aktie verkaufen anstatt Aktie halten → Kurs steigt | CHF 200 entgangener Gewinn |
| Aktie mit erhöhtem Risiko kaufen (Guardrails) | CHF 500 Verlust |

*Annahme Demo-Trading-Konto mit CHF 10'000 Kapital. Die Zahlen sind Schätzwerte pro Fehlentscheidung.*


**Frage 4:** Was weiss der Agent im Moment der Entscheidung nicht sicher?

- Wie sich der Aktienkurs zukünftig entwickelt. Der Agent ist kein Hellseher.
- Wie sich das allgemeine Marktumfeld verändert
- Unerwartete Ereignisse (z.B. Betriebsergebnisse, politische Entscheidungen oder auch Skandale)
- Wie Nachrichten / Medien den Kurs einer Aktie nachhaltig beeinflussen
- Ob die erhaltenen Daten fehlerhaft oder verzögert/veraltet sind → Quellen checken (Fake-News etc.)

