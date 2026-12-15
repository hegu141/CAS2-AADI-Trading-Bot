# Teil 4 · Architektur des Trading-Bots

## Umfang des PoC

Der PoC verarbeitet pro Lauf einen der fünf US-Titel aus der Evaluation. Die Liste umfasst NVIDIA (`NVDA`), JPMorgan Chase (`JPM`), Johnson & Johnson (`JNJ`), Exxon Mobil (`XOM`) und Walmart (`WMT`). Im Kursadapter gilt die Börsenzuordnung zum jeweiligen Datum. Walmart wechselte am 9. Dezember 2025 von der NYSE an die Nasdaq. [Testaktien](05_evaluation.md#testaktien), [Walmart-Geschäftsbericht](https://www.sec.gov/Archives/edgar/data/104169/000010416926000055/wmt-20260131.htm)

Der Lauf startet im PoC manuell für einen Ticker. Er lädt den letzten verfügbaren Alpha-Vantage-Kurs, den Depotbestand mit freiem Guthaben, offene Orders und kurze Belege aus einem Nachrichtenfeed. Die Ausführung erfolgt im Demokonto. Ein SQLite-Journal speichert Aktion, Begründung und Orderstatus.

## Workflow mit Sprachmodell

![Workflow vom Datenabruf über die Bewertung und Orderprüfung bis zum SQLite-Journal. Bei unbekanntem Depotbestand wird der Abbruch protokolliert.](workflow.png)

Ein fester Workflow eignet sich für den PoC, weil Datenabruf, Prüfung und Ausführung dadurch reproduzierbar bleiben. Das Sprachmodell übernimmt die inhaltliche Aufgabe und liefert `einschaetzung`, `begruendung` und `beleg_ids`. Das Programm kontrolliert die Werte, prüft die IDs gegen die bereitgestellten Belege und wendet die folgende Zuordnung an. Liefert die Suche keine verwertbaren Belege, gilt die Beleglage als unklar.

| Einschätzung | Keine Position im Depot | Bestehende Position |
|---|---|---|
| Positiv | Kaufen | Nachkaufen, sofern zulässig |
| Neutral oder unklar | Beobachten | Halten |
| Negativ | Beobachten | Verkaufen, sofern zulässig |

Vor der Übermittlung prüft das Programm Daten, Zeitfenster, offene Orders, Stückzahl und Deckung in fester Reihenfolge. Das Regelbuch definiert die Kriterien für die Einschätzung, die numerischen Schwellen und das Verhalten bei abgelehnter Orderprüfung. Bei unbekanntem Bestand endet der Lauf mit einem protokollierten technischen Status. [Regelbuch und Schwellenwerte](08_rulebook.md)

Bei einem zulässigen Auftrag vermerkt der Workflow vor dem Senden die Absicht mit einer stabilen Auftragskennung im Journal. Ist die Übermittlung unklar, gleicht der nächste Lauf zuerst diese Kennung mit dem Demokonto ab. Eine offene Order zählt beim Abgleich als Auftrag. Der Bestand ändert sich mit der bestätigten Ausführung. [Memory und Kontext](03_context_memory.md)

## Schnittstellen und Backtest

| Schnittstelle | Aufgabe |
|---|---|
| `fetch_latest_quote(ticker, exchange)` | Liefert den letzten verfügbaren Alpha-Vantage-Kurs mit Zeitstempel und Währung. |
| `get_portfolio_state(ticker)` | Liefert Guthaben, Bestand, frei verkaufbare Stückzahl und offene Orders. |
| `retrieve_evidence(ticker, as_of)` | Liefert relevante Textausschnitte aus dem einzigen Nachrichtenfeed, mit Beleg-ID, Quelle und Veröffentlichungszeit. |
| `submit_demo_order(ticker, side, quantity, signal_id)` | Übermittelt eine geprüfte Order mit stabiler Auftragskennung an das Demokonto. |
| `write_journal(entry)` | Speichert Entscheide, Gründe und Orderstatus in SQLite. |

Der Backtest verwendet denselben Workflow mit historischen Eingaben und simulierter Orderausführung. Das Regelbuch definiert das Orderprofil und die Replay-Konfiguration die historische Marktreferenz. Für den ersten Demo-Lauf sind Broker beziehungsweise Simulator und Datenzugang zu bestätigen. [Replay und Erfolgskriterien](05_evaluation.md#replay-und-erfolgskriterien)

## Mögliche Erweiterungen

- **Automatische Starts.** Zeitgesteuerte US-Läufe oder ereignisgesteuerte Starts aus einem Feed können den manuellen Start ergänzen. Bei grösserem Titeluniversum kann ein Orchestrator mehrere titelbezogene Worker koordinieren.
- **Weitere Analyseeingaben.** Technische Analyse mit Alpha Vantage, Fundamentaldaten, zusätzliche Nachrichtenquellen, Markt- und Branchenindizes und US-Kongressgeschäfte können als eigene Datenadapter ergänzt werden. [Datenquellen und Erweiterungen](02_knowledge-data.md#mögliche-erweiterungen)
- **Weitere Märkte und Orderarten.** SMI-Titel und weitere Handelsplätze erfordern zusätzliche Börsenkalender und Währungslogik. Teilverkäufe können später mit einer eigenen Stückzahlregel ergänzt werden.
- **Erweiterter Modellkontext.** Frühere Journaleinträge oder Zusammenfassungen längerer Verläufe können dem Modell bei Folgeentscheiden zusätzlichen Kontext geben. [Memory-Erweiterungen](03_context_memory.md#mögliche-erweiterungen)
