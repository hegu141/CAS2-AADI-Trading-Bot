# Projektgrenze · Trading-Bot

## 1. Handelsentscheidung · 1:00

- Pro Analyse entscheidet der Bot über **eine Aktie aus dem S&P 500 oder SMI**.
- **Kaufen** oder nachkaufen, **verkaufen** (ganz oder teilweise), **halten** bei bestehender Position oder **beobachten** ohne Position.
- Handel ausschliesslich im **Demokonto mit CHF 10’000 Startkapital**.
- Geschätzte Fehlerkosten im Demo-Szenario: **CHF 500 Verlust** bei einem Fehlkauf, **CHF 200 entgangener Gewinn** bei einem verpassten Kauf.

## 2. Daten und Belege · 0:45

- **Alpha Vantage** für aktuelle und historische Kurse sowie Volumen.
- **Demokonto** für Guthaben, Depotbestand und offene Orders.
- **Nachrichten** aus einem Feed für den Pilot. Der Bot erhält bei Bedarf relevante Textausschnitte mit Quelle und Veröffentlichungszeit.

## 3. Gedächtnis und Kontext · 0:45

- **Laufende Analyse:** Signal, Kurs mit Zeitstempel, Bestand und offene Orders. Veränderliche Daten werden für den nächsten Entscheid erneut abgefragt.
- **SQLite-Handelsjournal:** Jede Entscheidung mit Begründung speichern, bei Orders zusätzlich Status und später den Ausführungskurs.
- **Im Modellkontext:** Handelsauftrag, Risikolimits und relevante Belege. Zugangsdaten bleiben beim angebundenen Tool.

## 4. Architektur und Risikoregeln · 1:30

- **Fester Ablauf:** Daten abrufen → Belege bewerten → Regeln prüfen → gegebenenfalls Demoorder senden → Entscheidung protokollieren.
- Das **Sprachmodell** bewertet die Beleglage als positiv, neutral, negativ oder unklar. Das **Programm** leitet aus Bewertung und Depotbestand die Handelsaktion ab.
- Vor der Order prüft das Programm Datenaktualität, Ordergrösse, Risikolimits, verfügbares Guthaben oder Stückzahl sowie offene Orders zum selben Signal.
- **Beispiel:** 10 Aktien im Depot, Kauforder für weitere 5 offen. Bei demselben Signal bleibt der Bot bei **Halten**. Die 5 Stück zählen erst nach Ausführung zum Bestand.

## 5. Evaluation · 1:15

- **Historische Testfälle** mit Ticker, Entscheidungszeitpunkt, Kurs, Depotbestand, offenen Orders und den damals verfügbaren Meldungen.
- **Referenzaktion** aus dem späteren Kursverlauf ableiten. Vorgeschlagener Horizont: **fünf Handelstage**. Der Bot sieht nur Informationen, die zum Entscheidungszeitpunkt verfügbar waren.
- **Kennzahl:** geschätzte Fehlerkosten in CHF pro 100 Entscheidungen. **Baseline:** Kaufen und Halten derselben Titel im gleichen Testzeitraum.

## 6. Offen für den Prototyp · 0:30

- Demobroker oder Simulator wählen, Datenabdeckung für die Pilottitel prüfen und die USD/CHF-Umrechnung festlegen.
- Konkrete Risikolimits und Regeln für Ordergrössen definieren.

## 7. Konsequenzen aus dem Feedback · 1:15

- **Pilot eingrenzen:** Vorschlag für Tag 9 sind fünf S&P-500-Titel, eine Kursquelle und eine Nachrichtenquelle. SMI und Zusatzsignale folgen nach dem Pilot.
- **Umsetzung festlegen:** Aktueller Kurs und Depotzustand, feste Orderprüfungen und ein SQLite-Journal sind der vorgeschlagene Kern. Diesen Umfang in Memory und Architektur verbindlich dokumentieren.
- **Entscheidungsschwellen aus Fehlerkosten ableiten.** Das Modell liefert weiterhin Kategorien. Falls später Wahrscheinlichkeiten verwendet werden, prüfen wir ihre Kalibrierung an historischen Fällen.

[Feedback und Arbeitsstand für Tag 9](07_feedback.md)
