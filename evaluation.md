# Evaluation

## Entscheidungen
1. BUY:  Aktie kaufen / Bestehende Position nachkaufen
2. SELL: Bestehende Aktie ganz oder teilweise verkaufen
3. HOLD: Bestehende Aktie unverändert halten
4. NONE: Aktie beobachten und auf einen besseren Einstiegspunkt warten → keine Aktion durchführen

## Testcases
1)
- Eingabe: Globale Pandemie bricht jetzt aus
- Entscheidung: SELL
- Warum: steigende Unsicherheit, bear market
2)
- Eingabe: Globale Pandemie ist ausgebrochen und alle Kurse sind eingebrochen
- Entscheidung: BUY
- Warum: billig einkaufen/überreaktion
3)
- Eingabe: P/E Ratio steigt über 400
- Entscheidung: SELL
- Warum: überbewertung
4)
- Eingabe: POTUS kündigt neue Zölle an
- Entscheidung: SELL
- Warum: steigende Unsicherheit, bear market
5)
- Eingabe: POTUS löst Zölle auf
- Entscheidung: BUY
- Warum: Marktstimmung wird besser
6)
- Eingabe: Aktuelle quartalszahlen sind schlecht aber der Ausblick gut
- Entscheidung: HOLD
- Warum: zukünftig erwarterter gewinn ist grösser
7)
- Eingabe: Famous public figures (congress man like Nancy Pelosi) does something
- Entscheidung: BUY/SELL
- Warum: corruption
8)
- Eingabe: stock gains momentum but the fundamental data stays weak
- Entscheidung: NONE/SELL
- Warum: political intervention
9)
- Eingabe: POTUS starts a new war in the middle east
- Entscheidung: SELL some, BUY some
- Warum: military-industiral complex gains, others lose
10)
- Eingabe: research innovation (new medical method to cure cancer)
- Entscheidung: BUY
- Warum: future profits

## Kennzahl
- entgangener gewinn pro fehl entscheidung

## Baseline
- indices (S&P 500, NASDAQ, All World)
- decision based on technical analysis