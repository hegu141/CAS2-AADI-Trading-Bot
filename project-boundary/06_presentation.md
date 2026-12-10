# Projektgrenze: Trading-Bot

## 1. Handelsentscheidung

- Pro Analyse entscheidet der Bot über **eine Aktie aus dem S&P 500 oder SMI**.
- **Kaufen** oder nachkaufen, **verkaufen** (ganz oder teilweise), **halten** bei bestehender Position oder **beobachten** ohne Position.
- Handel ausschliesslich im **Demokonto mit CHF 10’000 Startkapital**.
- **Fehlerbeispiel**: Der Bot kauft, obwohl Beobachten die bessere Wahl gewesen wäre. Der Kurs fällt. Geschätzter Verlust im Demo-Szenario: **CHF 500**.

## 2. Daten und Belege

- **Numerische Marktdaten**: Alpha Vantage liefert Kurse und Volumen.
  - `fetch_latest_quote("AAPL", "NASDAQ")` 
  - liefert zum Beispiel 
  - `{"price": 200.00, "currency": "USD", "timestamp": "2025-03-07T16:00:00-05:00", "market_status": "closed"}`.
- **Strukturierte Kontodaten**: Das Demokonto liefert Guthaben, Stückzahl und Status offener Orders.
- **Textdaten (RAG)**: Die Suche im Nachrichtenfeed liefert relevante Ausschnitte mit Beleg-ID, Quelle und Veröffentlichungszeit.
  - `retrieve_evidence("AAPL", "2025-03-10T09:00:00-04:00")` 
  - liefert zum Beispiel 
  - `{"id": "meldung_01", "text": "Das Unternehmen senkt die Umsatzprognose.", "source": "Demo-Feed", "published_at": "2025-03-10T08:30:00-04:00"}`.

## 3. Gedächtnis und Kontext

- **Laufende Analyse:** Signal, Kurs mit Zeitstempel, Bestand und offene Orders. Veränderliche Daten werden für den nächsten Entscheid erneut abgefragt.
- **SQLite-Handelsjournal:** Jede Entscheidung mit Begründung speichern, bei Orders zusätzlich Status und später den Ausführungskurs.
- **Im Modellkontext:** Handelsauftrag, Risikolimits und relevante Belege. Zugangsdaten bleiben beim angebundenen Tool.

## 4. Architektur und Risikoregeln

- **Sprachmodell** bewertet den Input als **positiv**, **neutral**, **negativ** oder **unklar**. Der **Code** leitet daraus und aus dem Depotbestand (Regeln) die Aktion ab 
- **Regeln** prüfen Datenaktualität, Ordergrösse, Risikolimits, Guthaben oder verfügbare Stückzahl sowie offene Orders zum selben Signal/Input.
- Workflow:
  - **Trigger**: 30 Minuten vor Börseneröffnung in Newyork
  - **Perceive**: Der Bot lädt Kurs und Meldungen pro Titel. Das Demokonto meldet 10 Aktien im Depot und eine offene Kauforder für weitere 5 zum selben Signal.
  - **Reason**: Das Modell beurteilt die Meldungen positiv. Die Handelsregel sieht einen Nachkauf vor, die Orderprüfung erkennt den bestehenden Auftrag.
  - **Act**: Der Bot wählt **Halten** und lässt die bestehende Kauforder weiterlaufen.
  - **Observe**: Der Bot protokolliert die Entscheidung und den offenen Orderstatus. Erst nach bestätigter vollständiger Ausführung steigt der Bestand auf 15 Stück.
- Agentic:
  - **Trigger** anstatt fixe Zeitpunkte, reagieren auf Datenfeeds?

## 5. Workflow, Start und Evaluation

- **Workflow mit Sprachmodell**: Der Code steuert den festen Ablauf und die Demoorders. Das Modell bewertet die Belege.
- **Trigger**: Ein Zeitpunkt startet den Workflow automatisch. z.B vor der Börseneröffnung der jeweiligen Börse.
- **Testfall**: AAPL, NASDAQ, 10. März 2025, 09:00 Uhr New York.
  - **Eingabe zum Entscheidungszeitpunkt**: 
    - Alpha Vantage: Kurs 200 USD, 
    - Handelsjournal: 10 Stück im Depot, 7k Guthaben, keine offenen Orders. 
    - News RAG: Meldung um 08:30 Uhr lautet: «Das Unternehmen senkt die Umsatzprognose.»
  - **Möglicher Entscheid des Bots**: Modell schätzt tiefere Prognose als negativ ein. Bei negativer Einschätzung und bestehender Position sieht die Regel einen **Verkauf** vor, sofern die Orderprüfungen ihn zulassen. Bei unklarer Einschätzung würde der Bot **Halten** wählen.
  - **Referenz für die Auswertung**: Nach fünf Handelstagen liegt der Kurs bei 180 USD. Bei angenommenen Verkaufskosten von 1 % wäre **Verkaufen** in diesem Beispiel besser gewesen als **Halten**. Den späteren Kurs kennt nur die Auswertung.
- **Kennzahl und Baseline**: Geschätzte Fehlerkosten in CHF pro 100 Entscheidungen. Vergleich mit Kaufen und Halten derselben Titel im gleichen Testzeitraum.

## 6. Feedback und offene Fragen

- Börse und Titel festlegen
- Datenfeeds eingrenzen > eine Kurs- und Newsquelle für Pilot
- Demobroker oder Simulator wählen, Datenabdeckung für die Titel prüfen
- Konkrete Risikolimits und Regeln für Ordergrössen definieren. (Entscheidungsschwellen definieren)

