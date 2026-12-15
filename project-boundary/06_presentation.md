# Projektgrenze: Trading-Bot

## 1. Handelsentscheidung

- Pro Analyse entscheidet der Bot über **einen von fünf US-Titeln** (`NVDA`, `JPM`, `JNJ`, `XOM`, `WMT`).
- **Kaufen** oder nachkaufen, die Position **verkaufen**, bei bestehender Position **halten** oder ohne Position **beobachten**.
- Handel ausschliesslich im **Demokonto mit CHF 10’000 Startkapital**.
- **Fehlerbeispiel**: Der Bot kauft, obwohl Beobachten die bessere Wahl gewesen wäre. Der Kurs fällt. Geschätzter Verlust im Demo-Szenario: **CHF 500**.
- **Risikomanagement**: (Guardrails): Der Bot darf nicht jede Handelsentscheidung ungeprüft ausführen. Es gelten definierte Risikolimits, beispielsweise maximale Positionsgrösse und verfügbares Kapital.
- **Nachvollziehbarkeit**: Jede Entscheidung muss mit einer kurzen Begründung dokumentiert werden.

## 2. Daten und Belege

- **Kursdaten** kommen von Alpha Vantage, mit Kurs, Währung und Zeitstempel.
- **Strukturierte Kontodaten**: Das Demokonto liefert Guthaben, Stückzahl und Status offener Orders.
- **Textdaten (RAG)** stammen aus einem Nachrichtenfeed. Die Suche liefert Ausschnitte mit Beleg-ID, Quelle und Veröffentlichungszeit.
- **Datenqualität**: Prüfung auf fehlende, veraltete oder widersprüchliche Daten.
- **Aktualität**: Kursdaten und Nachrichten müssen einen Zeitstempel besitzen. Der Bot muss wissen, ob der Markt gerade geöffnet oder geschlossen ist.
- **Quellenvalidierung**: Nachrichten sollen möglichst aus nachvollziehbaren Quellen stammen. Veröffentlichungszeitpunkt und Quelle müssen bei der Analyse berücksichtigt werden.

## 3. Gedächtnis und Kontext

- **Laufende Analyse:** Signal, Kurs mit Zeitstempel, Bestand und offene Orders. Veränderliche Daten werden für den nächsten Entscheid erneut abgefragt.
- **SQLite-Handelsjournal:** Jede Entscheidung mit Begründung speichern, bei Orders zusätzlich Status und später den Ausführungskurs.
- **Im Modellkontext:** Handelsauftrag, Risikolimits und relevante Belege. Zugangsdaten bleiben beim angebundenen Tool.
- **Vermeidung von Doppelorders**: Bereits offene Orders müssen berücksichtigt werden, damit der Bot nicht aufgrund desselben Signals mehrfach kauft oder verkauft.
- **Entscheidungshistorie**: Frühere Entscheidungen sollen später ausgewertet werden können, um die Qualität der Handelsstrategie zu beurteilen.

## 4. Architektur und Risikoregeln

- **Sprachmodell** bewertet den Input als **positiv**, **neutral**, **negativ** oder **unklar**. Der **Code** leitet daraus und aus dem Depotbestand (Regeln) die Aktion ab 
- **Regeln** prüfen Datenaktualität, Ordergrösse, Risikolimits, Guthaben oder verfügbare Stückzahl sowie offene Orders zum selben Signal/Input.
- Workflow:
  - **Start** erfolgt im PoC manuell pro Titel. Im Replay gibt die simulierte Uhr den Zeitpunkt vor.
  - **Perceive**: Der Bot lädt Kurs und Meldungen pro Titel. Das Demokonto meldet 10 Aktien im Depot und eine offene Kauforder für weitere 5 zum selben Signal.
  - **Reason**: Das Modell beurteilt die Meldungen positiv. Die Handelsregel sieht einen Nachkauf vor, die Orderprüfung erkennt den bestehenden Auftrag.
  - **Act**: Der Bot wählt **Halten** und lässt die bestehende Kauforder weiterlaufen.
  - **Observe**: Der Bot protokolliert die Entscheidung und den offenen Orderstatus. Erst nach bestätigter vollständiger Ausführung steigt der Bestand auf 15 Stück.

## 5. Workflow, Start und Evaluation

- **Workflow mit Sprachmodell**: Der Code steuert den festen Ablauf und die Demoorders. Das Modell bewertet die Belege.
- **Replay-Beispiel G06.** ExxonMobil meldet einen Gewinnrückgang gegenüber dem Vorjahresquartal und macht positive Angaben zu geplanten Projekten. Mit bestehender Position und gemischter Beleglage ist Halten plausibel. Die Fünf-Tage-Marktreferenz ergibt `HOLD`, weil die Kursänderung nach Gebühren unter der Schwelle bleibt. [Testfall G06](05_evaluation.md#g06--schwächeres-vorjahresergebnis-und-intakter-ausblick)
- Die Auswertung vergleicht die geschätzten Fehlerkosten in CHF pro 100 Entscheidungen und die erzielte Rendite mit Buy & Hold für dieselben Titel und Zeiträume.

## 6. Demo und Erweiterungen

- Das [Regelbuch](08_rulebook.md) definiert das Orderprofil und seine Schwellenwerte. Für die Demo sind Demobroker oder Simulator und Datenzugang zu bestätigen.
- Als Erweiterungen sind technische Analyse mit Alpha Vantage, weitere Datenquellen und Märkte sowie zeit- oder ereignisgesteuerte Läufe möglich. Bei grösserem Titeluniversum kann ein Orchestrator titelbezogene Worker koordinieren. [Architektur und Erweiterungen](04_architecture.md#mögliche-erweiterungen)

