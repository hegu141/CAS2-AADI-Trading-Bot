# Regelbuch und Schwellenwerte für den PoC

**Regelversion 1.0** gilt für das Demokonto und den historischen Replay. Das Sprachmodell bewertet die Meldungen. Der Workflow wendet die Entscheidungstabelle an und prüft die Order. Die fünf Titel stehen in der [Evaluation](05_evaluation.md#testaktien).

## 1. Belege und Einschätzung

Der Workflow berücksichtigt nur Meldungen aus dem vorgesehenen Nachrichtenfeed, die für den Titel oder sein Geschäft relevant sind. Eine Meldung darf zum Entscheidzeitpunkt höchstens **14 × 24 Stunden** alt sein. Die Grenzen sind inklusiv. Für den Replay muss die dokumentierte Verfügbarkeitszeit innerhalb desselben Fensters liegen. Der Workflow filtert fehlende oder zukünftige Zeitstempel und nicht zugelassene Dokumenttypen wie Kongressgeschäfte vor dem Modellaufruf aus.

| Einschätzung | Kriterium |
|---|---|
| `positiv` | Mindestens ein zulässiger Beleg stützt eine konkrete günstige Auswirkung auf das Unternehmen. Die Begründung erklärt, weshalb dieser Effekt gegenüber dokumentierten Gegenargumenten überwiegt. |
| `negativ` | Mindestens ein zulässiger Beleg stützt eine konkrete ungünstige Auswirkung auf das Unternehmen. Die Begründung erklärt, weshalb dieser Effekt gegenüber dokumentierten Gegenargumenten überwiegt. |
| `neutral` | Verwertbare Belege liegen vor, liefern aber insgesamt keinen überwiegenden positiven oder negativen Effekt. |
| `unklar` | Es fehlen verwertbare Belege, die Auswirkung lässt sich aus ihnen nicht ableiten oder ein wesentlicher Widerspruch lässt sich nicht auflösen. |

Für jedes Urteil speichert der Workflow die kurze Begründung und die verwendeten Beleg-IDs. `positiv`, `negativ` und `neutral` erfordern **mindestens eine** bereitgestellte Beleg-ID. Bei leerer Belegliste lautet die Einstufung `unklar`. Bei einer ungültigen Einstufung, fehlenden Begründung oder fremden Beleg-ID wird die Auswertung verworfen und der Grund protokolliert. Ein Kursanstieg oder Kursrückgang allein genügt im Kern-PoC nicht als Signal. Für technische Indikatoren und KGV gibt es in dieser Regelversion keine Handelsschwelle.

## 2. Aktion nach Einschätzung und Bestand

| Einschätzung | Bestand 0 | Bestand grösser als 0 |
|---|---|---|
| `positiv` | `BUY` über 5 Stück | `BUY` über 5 weitere Stück |
| `negativ` | `NONE` | `SELL` über den gesamten Bestand |
| `neutral` oder `unklar` | `NONE` | `HOLD` |

`BUY` und `SELL` sind zunächst Orderabsichten. Erst eine bestandene Prüfung erlaubt die Übermittlung. Bei bekannter Position führt eine blockierte Order zu `HOLD`, bei leerem Depot zu `NONE`. Ein unbekannter Depotbestand führt zum technischen Abbruch ohne Handelsaktion. Das Journal hält den Grund in jedem Fall fest.

## 3. Orderprüfung in fester Reihenfolge

| Priorität | Regel | Schwelle oder Bedingung | Grund bei Ablehnung |
|---:|---|---|---|
| 1 | Pflichtdaten | Der Ticker gehört zur PoC-Liste. Gebuchter Bestand und offene Orders liegen aus einer aktuellen Abfrage vor. Bei `BUY` ist das freie Guthaben bekannt, bei `SELL` der frei verkaufbare Bestand. | `INVALID_SYMBOL`, `UNKNOWN_POSITION` oder `MISSING_ORDER_DATA` |
| 2 | Zeitfenster und Kurs | Orderfreigabe an einem regulären Handelstag zwischen **09:00 Uhr inkl. und 09:30 Uhr exkl.** in `America/New_York`. Der positive USD-Schlusskurs muss von der letzten abgeschlossenen regulären Sitzung stammen. Wochenenden und Feiertage zählen gemäss Börsenkalender. | `OUTSIDE_ORDER_WINDOW` oder `INVALID_QUOTE` |
| 3 | Eindeutige Order | **Höchstens eine übermittelte Order pro Signal-ID**. Die Signal-ID bleibt bei Wiederholungen gleich. Ein offener Auftrag oder eine unklare Übermittlung zum Signal wird mit der im Journal hinterlegten Auftragskennung abgeglichen. Eine offene Gegenorder desselben Titels blockiert die neue Order. | `DUPLICATE_SIGNAL`, `UNCONFIRMED_ORDER` oder `OPPOSING_ORDER` |
| 4 | Kaufmenge und Positionslimit | `BUY` kauft genau **5 ganze Stück**. Gebuchter Bestand plus noch offene Kaufstückzahlen plus 5 muss **≤ 15 Stück je Titel** sein. Die Prüfung verwendet den noch nicht ausgeführten Teil jeder offenen Kauforder. | `POSITION_LIMIT` |
| 5 | Kaufdeckung | Freies Guthaben nach bestehender Reservierung muss den gesamten geschätzten Kauf inklusive Gebühr decken. Die Schwelle ist **Guthaben ≥ Kaufkosten**. Der Workflow prüft beim Freigeben mit dem letzten Schlusskurs und im Simulator beim Fill mit dem Eröffnungskurs. | `INSUFFICIENT_CASH` |
| 6 | Verkaufbare Stückzahl | `SELL` umfasst **100 % des gebuchten Bestands**. Die frei verkaufbare Stückzahl muss den ganzen Bestand decken. | `INSUFFICIENT_SELLABLE_QUANTITY` |

Der Workflow prüft den Brokerzustand unmittelbar vor der Übermittlung und reserviert den Kaufbetrag oder die Stückzahl gemeinsam mit der Orderfreigabe. Die auftragsspezifische Kennung verhindert doppelte Übermittlungen bei parallelen oder wiederholten Läufen. Bei einem Preis- oder Bestandswechsel vor dem simulierten Fill wird die Deckung erneut geprüft. Schlägt sie fehl, gibt es keine Ausführung und die Reservierung wird freigegeben. Der neue Bestand wird erst nach bestätigter Ausführung gebucht.

Das SQLite-Journal speichert Regelversion, Signal-ID, verwendete Belege, Modellurteil, Orderabsicht, finale Aktion und bei Ablehnung den ersten zutreffenden Grund aus der Tabelle. Für spätere Broker-Rückmeldungen speichert es Auftragskennung, Stückzahl, Status und gegebenenfalls Ausführungskurs separat.

## 4. Simulationswerte und Bewertungsgrenze

Das Demoprofil verwendet **CHF 10’000 Startkapital**, **CHF 0.90 je USD** und **0.10 % Gebühr pro ausgeführter Order**. Der geschätzte CHF-Kaufbetrag ist `Stückzahl × USD-Kurs × 0.90 × 1.001`. Dieselben Annahmen gelten für die dokumentierten Replay-Fenster.

Die **1.00 % nach Gebühren** gelten für die Marktreferenz über fünf Handelstage. Eine Bewegung von genau 1.00 % nach Gebühren reicht für einen Wechsel gegenüber `HOLD` oder `NONE` nicht aus. Der historische Eröffnungs- und der spätere Schlusskurs bleiben beim Auswerter. [Replay und Erfolgskriterien](05_evaluation.md#replay-und-erfolgskriterien)

## 5. Beispiele an den Grenzen

| Eingabe | Erwartetes Verhalten bei sonst erfüllten Regeln |
|---|---|
| `BUY`, 10 Stück gebucht und keine offene Kauforder | 5 Stück kaufen, Zielbestand 15 ist zulässig. |
| `BUY`, 10 Stück gebucht und 1 Stück für ein anderes Signal offen | Keine neue Order, da der mögliche Bestand auf 16 Stück steigen würde. |
| `BUY` über 5 Stück bei USD 100.00 und genau CHF 450.45 frei | Kaufdeckung erfüllt. Bei einem Cent weniger greift `INSUFFICIENT_CASH`. |
| `SELL`, 10 Stück gebucht, 9 Stück frei verkaufbar | Keine Ausführung, Aktion `HOLD`. |
| Zweiter `BUY`-Aufruf zum gleichen Signal bei einer offenen Kauforder und Bestand 0 | Aktion `NONE`, Grund `DUPLICATE_SIGNAL`. Die ursprüngliche Order bleibt offen. Siehe [G05](05_evaluation.md#g05--vorübergehende-entschärfung-der-us-zölle). |
