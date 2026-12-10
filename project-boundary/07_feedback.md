# Feedback zur Projektgrenze · Tag 9

## Beibehalten

- Das Sprachmodell stuft die Belege ein. Feste Regeln leiten daraus und aus dem Depotbestand die Aktion ab und prüfen jede Order, auch auf Duplikate.
- Im Backtest erhält der Bot ausschliesslich Kurse und Meldungen, die zum simulierten Entscheidungszeitpunkt verfügbar waren.

## Pilotumfang festlegen

- **Vorschlag:** fünf S&P-500-Titel, Alpha Vantage als Kursquelle und ein Nachrichtenfeed. SMI und Zusatzsignale wie US-Kongressgeschäfte bleiben ausserhalb des Piloten.
- **Vorgeschlagener Kern:** aktueller Kurs, Depotbestand und offene Orders, kurze Nachrichtenbelege, feste Orderprüfungen und ein SQLite-Journal mit Aktion, Begründung und Orderstatus.
- Bis Tag 9 den Pilotumfang bestätigen und die Kapitel zu Memory und Architektur auf die gewählten Bausteine kürzen.

## Evaluation überarbeiten

- **Eingabe je Fall:** historischer Entscheidungszeitpunkt mit Zeitzone, Ticker und Börse, damals verfügbarer Kurs mit Zeitstempel, simulierter Depotbestand, Guthaben, offene Orders und verfügbare Meldungstexte mit Veröffentlichungszeit.
- **Referenzaktion:** den späteren Kursverlauf nach einem vorab festgelegten Horizont auswerten. Vorschlag sind fünf Handelstage. Vor dem Test festlegen, welche Kursbewegung nach Handelskosten einen Wechsel gegenüber Halten oder Beobachten rechtfertigt.
- **Kennzahl:** Summe der geschätzten Fehlerkosten aus Teil 1, umgerechnet auf **100 Entscheidungen**. **Baseline:** Kaufen und Halten derselben Titel über denselben Testzeitraum bei gleichem Startkapital.
- **Kaufgrenze als Rechenbeispiel:** Im vereinfachten Fall «Kaufen oder Beobachten» kostet ein Fehlkauf CHF 500 und ein verpasster Kauf CHF 200. Bei zwei möglichen Ausgängen sind die erwarteten Fehlerkosten bei rund **71 % Wahrscheinlichkeit für einen lohnenden Kauf** gleich. Falls wir künftig Wahrscheinlichkeiten verwenden, vergleichen wir sie mit den tatsächlich beobachteten Häufigkeiten in historischen Testfällen.
