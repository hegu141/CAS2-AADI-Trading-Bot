# Knowledge and Data

## Daten für den PoC

| Eingabe | Quelle | Inhalt und Verwendung |
|---|---|---|
| Kurs | Alpha Vantage `GLOBAL_QUOTE` über `fetch_latest_quote(ticker, exchange)` | Der Adapter liefert den letzten verfügbaren Kurs in USD und dessen Zeitstempel oder Handelstag. Der PoC kann mit dem Schlusskurs der letzten regulären Sitzung arbeiten. Vor der Freigabe prüft der Workflow die Aktualität anhand der Sitzung und des Zeitstempels. |
| Depot und offene Orders | Demokonto über `get_portfolio_state(ticker)` | Freies Guthaben, gebuchter und frei verkaufbarer Bestand, offene Orders mit Stückzahl, Richtung und Status. Gebuchte Stücke ändern sich nach bestätigter Ausführung. |
| Ein Nachrichtenfeed für RAG | Alpha Vantage `NEWS_SENTIMENT` über `retrieve_evidence(ticker, as_of)` | Der Importer speichert pro Meldung Beleg-ID, Titel, verfügbare Zusammenfassung, Quelle, URL, Veröffentlichungszeit und zugeordnete Ticker. Die Suche filtert nach Relevanz und Veröffentlichungszeit. Sie gibt die betreffenden Ausschnitte an das Modell weiter. |

`GLOBAL_QUOTE` wird standardmässig zum Tagesende aktualisiert. Der gewünschte Datenzugang und die Abdeckung aller fünf Ticker werden vor dem ersten Demo-Lauf geprüft. Der Workflow liefert dem Modell die Textbelege aus dem Feed. Die Einschätzung stammt aus dem Sprachmodell. [Alpha-Vantage-Dokumentation zu Kursen und Nachrichten](https://www.alphavantage.co/documentation/)

Für den historischen Backtest lädt `fetch_historical_prices(ticker, exchange, start_date, end_date)` Tagesdaten aus Alpha Vantage. Der Replay-Adapter liefert den damals verfügbaren Kurs und die eingefrorenen Meldungen über dieselben PoC-Schnittstellen. Kursdaten nach dem Entscheid bleiben beim Auswerter. Die datierten Nachrichtenbelege in der Evaluation bilden zusammen einen Replay-Feed. [Replay und Erfolgskriterien](05_evaluation.md#replay-und-erfolgskriterien)

## Mögliche Erweiterungen

| Erweiterung | Zweck und Datenquelle |
|---|---|
| Technische Analyse | Alpha Vantage liefert etwa SMA über 20 Tagesperioden für den Trend und RSI über 14 Tagesperioden für das Momentum. Ein Adapter liefert pro Wert Ticker, Indikator, Intervall, Periodenlänge, Wert und Zeitstempel. Im Backtest werden nur Werte aus bis zum Entscheid abgeschlossenen Sitzungen verwendet. Bei rückwirkend angepassten Reihen braucht der Replay einen zum Entscheid verfügbaren Stand oder eine Berechnung aus entsprechend eingefrorenen Kursen. Die Indikatoren ergänzen die Analyse. [Alpha-Vantage-Dokumentation zu technischen Indikatoren](https://www.alphavantage.co/documentation/#technical-indicators) |
| Fundamentaldaten und Unternehmensberichte | Kennzahlen wie das KGV sowie Meldungen und Geschäftsberichte aus SEC EDGAR oder Investor Relations können den Nachrichtenbeleg ergänzen. Für den Replay zählen der Berichtszeitraum und der Zeitpunkt der Veröffentlichung. |
| Weitere Quellen und Marktsignale | Weitere Nachrichtenfeeds wie NZZ RSS, Yahoo Finance als zusätzliche Kursquelle, Markt- und Branchenindizes, Wirtschaftsindikatoren sowie Analystenberichte. US-Kongressgeschäfte wären ein eigenes Zusatzsignal mit separater Prüfung der Veröffentlichungszeit. Literatur kann den Kontext zur Strategie dokumentieren. |
| Grösseres Aktienuniversum | Eine Titelsuche und zusätzliche Handelsplätze wie die SIX für SMI-Titel erfordern eigene Tickerzuordnungen, Handelskalender und Datenzugänge. |
