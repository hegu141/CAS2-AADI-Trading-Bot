# Teil 4 · Architektur des Trading-Bots

Der Bot beurteilt eine Aktie aus dem S&P 500 oder dem SMI und wählt **Kaufen, Verkaufen, Halten oder Beobachten**. Die Ausführung erfolgt im Demokonto mit CHF 10’000 Startkapital. Das Sprachmodell ordnet die verfügbaren Belege ein. Eine Regel im Programm übersetzt diese Einschätzung zusammen mit dem Depotbestand in eine zulässige Aktion.

Grundlage sind eure drei Abschnitte *Decision*, *Knowledge and Data* und *Memory & Context*. Manueller Start, Modellformat, Handelsregel und Schnittstellen zum Demokonto sind Vorschläge für Teil 4.

## Ablauf vom Auslöser bis zum Journal

```mermaid
flowchart TD
    A["Aktie und Analysezeitpunkt wählen"] --> B["Kurs via Alpha Vantage, Bestand und Orders via Demokonto"]
    N["Nachrichten und Unternehmensberichte"] --> R["RAG: passende Textstellen mit Datum und Quelle"]
    R --> C
    B --> P{"Depotbestand bekannt?"}
    P -->|Nein| X["Technisch abbrechen und Grund protokollieren"]
    P -->|Ja| C["Analysekontext zusammenstellen"]
    Q["Bei Bedarf: frühere Entscheidungen aus dem Journal"] --> C
    C --> D["Sprachmodell bewertet die Beleglage"]
    D --> E{"Daten und Modellausgabe verwendbar?"}
    E -->|Ja| F["Handelsregel auf Einschätzung und Bestand anwenden"]
    E -->|Nein| H["Halten oder beobachten, Grund vermerken"]
    F --> G{"Order vorgesehen und zulässig?"}
    G -->|Ja| I["Orderabsicht speichern und Demoorder übermitteln"]
    G -->|Nein| H
    I --> J["Aktion, Begründung und Status protokollieren"]
    H --> J
```

### 1. Was löst den Bot aus?

Für die Demo startet die Gruppe einen Durchlauf mit einem Wertpapier und einem Analysezeitpunkt. Ein späterer Zeitplan kann denselben Ablauf aufrufen. Pro Durchlauf verwendet der Bot nur Informationen, die bis zu diesem Zeitpunkt vorlagen.

### 2. Was beurteilt das Sprachmodell?

Bei einem US-Firmennamen löst das Programm den Ticker mit `search_company(query)` über SEC EDGAR auf. Für SMI-Aktien startet die Demo mit einer gepflegten Zuordnung von Name, Ticker und Börse (Vorschlag). Das Programm holt den Kurs über Alpha Vantage und den Depotbestand samt offenen Orders aus dem Demokonto. Wenn eine Nachricht für den Fall relevant ist, erhält das Modell den passenden Textausschnitt mit Quelle und Veröffentlichungszeit. Frühere Entscheidungen kann es aus dem Journal als Kontext erhalten. Vor jeder neuen Order fragt das Programm den aktuellen Brokerstatus erneut ab.

Das Modell stuft die Beleglage als positiv, neutral, negativ oder unklar ein und nennt den Grund. Beispiel für eine strukturierte Ausgabe bei widersprüchlichen Meldungen:

```json
{
  "einschaetzung": "unklar",
  "begruendung": "Die beiden Meldungen widersprechen sich bei der Umsatzprognose.",
  "beleg_ids": ["meldung_01", "meldung_02"]
}
```

Das Programm prüft, ob der Wert zulässig ist und ob die genannten Belege im bereitgestellten Kontext vorkommen. Im Backtest stammen Kurs und verfügbare Meldungen vom simulierten Analysezeitpunkt. Für Congress Trades zählt der Zeitpunkt der öffentlichen Meldung.

### 3. Welche Regel entscheidet?

**Vorschlag für den Prototyp:** Das Programm bestimmt zuerst eine mögliche Aktion aus Einschätzung und Bestand. Danach prüft es jede vorgesehene Order gegen die Ausführungsregeln.

| Einschätzung | Keine Position im Depot | Bestehende Position |
|---|---|---|
| Positiv | Kaufen | Nachkaufen, sofern das Positionslimit es erlaubt |
| Neutral oder unklar | Beobachten | Halten |
| Negativ | Beobachten | Ganz oder teilweise verkaufen |

Eine Order ist nur zulässig, wenn aktuelle Pflichtdaten vorliegen, die Ordergrösse feststeht, die hinterlegten Risikolimits eingehalten sind und für dasselbe Signal keine offene Order besteht. Beim Kauf prüft das Programm auch das verfügbare Guthaben, beim Verkauf die verfügbare Stückzahl. Ist eine Prüfung negativ, bleibt die bestehende Position unverändert (**Halten**). Ohne Position bleibt die Aktie auf der Beobachtungsliste (**Beobachten**). Ist bereits der Depotbestand unbekannt, endet der Lauf mit dem technischen Status «Bestand unbekannt» und ohne Order. Die vier fachlichen Aktionen bleiben damit eindeutig.

Die geschätzten Fehlerkosten aus Teil 1 können später zur Bewertung der Entscheidungen dienen. CHF 500 geschätzter Verlust bei einem Fehlkauf ist kein festgelegtes Orderlimit. Positionslimit, Datenalter und Stückzahlregel für Kauf, Teilverkauf oder vollständigen Verkauf sind noch festzulegen.

### 4. Welche Tools führen die Aktionen aus?

Marktdatenfunktionen und Quellen stammen aus Teil 2. Für das Demokonto, die Textsuche und das Journal schlagen wir ergänzende Schnittstellen vor.

| Schnittstelle | Aufgabe |
|---|---|
| `search_company(query)` | Ordnet US-Firmennamen über SEC EDGAR einem Ticker und einer Börse zu. |
| `fetch_latest_quote(ticker, exchange)` | Liefert gemäss Teil 2 Kurs, Währung, Zeitstempel und Handelsstatus über Alpha Vantage. |
| `fetch_historical_prices(ticker, exchange, start_date, end_date)` | Lädt historische Kurse und Volumen für den Backtest. Optional dient dieselbe Funktion zum Vergleich mit einem Marktindex. |
| `fetch_latest_congress_trades(exchange)` | In Teil 2 vorgesehenes Zusatzsignal. Vor dem Einsatz Felder, US-Abdeckung und Veröffentlichungszeit im tatsächlichen Datenzugang prüfen. |
| `get_portfolio_state(symbol)` | Liefert verfügbares Guthaben, verfügbare Stückzahl und offene Orders mit ihrem Status. |
| `retrieve_evidence(symbol, as_of)` | Liefert bei Bedarf relevante Textabschnitte mit Beleg-ID, Quelle und Zeitpunkt. |
| `submit_demo_order(symbol, side, quantity, signal_id)` | Übermittelt einen zulässigen Kauf oder Verkauf an das Demokonto und meldet Order-ID und Status zurück. |
| `write_journal(entry)` | Speichert alle vier Aktionen. Bei Halten oder Beobachten genügt der Journaleintrag. |

**Dokumentenpfad für RAG.** Ein Importer zerlegt Nachrichten aus den vorgesehenen Feeds (Alpha Vantage, NZZ RSS als Kandidat) nach Absätzen und Unternehmensberichte nach Überschriften. Er speichert Ticker, Quelle, URL, Veröffentlichungszeit und bei Berichten den Berichtszeitraum. Die Suche filtert zuerst nach Unternehmen und Zeit und liefert dann relevante Textstellen. US-Berichte stammen im Konzept aus SEC EDGAR. Für Schweizer Titel sind die Investor-Relations-Seiten je Unternehmen zu prüfen.

**Für die erste Demo offen:** Datenzugang und Aktualität für die gewählten US- und SMI-Titel, Umrechnung von USD in die Kontowährung CHF, Demobroker bzw. Simulator und konkrete Risikolimits. Yahoo Finance ist in Teil 2 als mögliche weitere Kursquelle genannt. UBS-Research, Literatur und Branchenindizes sind optionale Ergänzungen. Für den ersten Durchlauf reichen Kurs, Depotzustand und die für den Fall benötigten Belege.

Sind nach einer Übermittlung Bestätigung oder Order-ID unklar, gleicht der Bot den Auftrag anhand einer stabilen Auftragskennung beim Demobroker ab, bevor er erneut sendet.

### 5. Was wird protokolliert?

Das Journal verknüpft Lauf-ID, Signal-ID, Wertpapier, Zeitstempel, verwendeten Kurs, damaligen Bestand und Quellen mit der Modellausgabe, der Regelversion und der endgültigen Aktion. Der Bot hält auch den Grund für eine blockierte Order fest. Bei Käufen und Verkäufen ergänzt er Stückzahl, Auftragskennung, Orderstatus und später den tatsächlichen Ausführungskurs. API-Schlüssel, Passwörter und persönliche Kontodaten bleiben aus Journal und Prompt. SQLite ist ein Vorschlag für den lokalen Prototyp.

**Beispiel:** Im Depot liegen 10 Aktien. Für dasselbe Signal ist ein Kauf von weiteren 5 Stück offen. Das Modell bewertet die Belege positiv. Die Regel erkennt die offene Order, der Bot protokolliert «Halten» mit dem Grund «Order für dieses Signal bereits offen». Die bestellten 5 Stück zählen erst nach Ausführung zum Bestand.

### 6. Workflow oder Agent?

Für den Prototyp wählen wir einen **Workflow mit Sprachmodell**. Das Programm legt die Reihenfolge von Datenabruf, Analyse, Prüfung, Ausführung und Protokoll fest. Der Bot kann im Demokonto selbstständig handeln. Das Modell übernimmt innerhalb dieses Ablaufs die inhaltliche Bewertung.
