# Memory & Context beim Trading-Bot

Teil 3 erklärt, was der Bot während einer Handelsentscheidung im Blick behält, was er später noch wissen soll und welche Informationen das Sprachmodell dafür erhält. Am Beispiel einer offenen Kauforder lässt sich zeigen, welche Angaben zwischen zwei Abfragen veralten und welche als Begründung im Journal nützlich bleiben.

## 1. Was muss der Bot innerhalb einer Aufgabe behalten?

Im Kurzzeitgedächtnis hält der Bot den Stand der laufenden Entscheidung fest. Dazu gehören das Wertpapier, das Signal, der letzte abgefragte Kurs samt Zeitstempel, die Depotposition und der Status bereits erteilter Orders.

Im Beispiel meldet der Broker 10 Stück im Depot und eine offene Kauforder für weitere 5 Stück. Der Bot muss beides auseinanderhalten. Die 5 bestellten Stück sind noch kein Bestand. Die offene Order deckt das Signal aber bereits ab.

## 2. Was soll der Bot am nächsten Handelstag noch wissen?

Als Langzeitgedächtnis schlagen wir ein Handelsjournal in SQLite vor. Pro Entscheidung hält der Bot Zeitpunkt, Wertpapier, Signal, gewählte Aktion und eine kurze Begründung fest. Erteilt er eine Order, verknüpft er den Eintrag mit ihrer ID und ergänzt später, ob und zu welchem Kurs sie ausgeführt wurde.

Auch «keine weitere Order» ist ein sinnvoller Eintrag. So lässt sich später nachvollziehen, ob der Bot ein Signal übersehen oder bewusst auf eine zweite Order verzichtet hat.

## 3. Welche Informationen gehören in den Prompt?

In jedem Prompt stehen die Rolle des Bots, der Handelsauftrag und die geltenden Risikolimits. Für unser Beispiel ergänzen wir eine konkrete Regel: «Liegt für dasselbe Signal bereits eine offene Order vor, erteile keine zweite.»

Bei Bedarf kommen die Daten für genau diesen Entscheid hinzu. Hier genügen die aktuelle Position und die offene Order mit Bezug zum Signal. Hängt das Signal von einer Meldung ab, kann der Bot zusätzlich die relevante Textstelle mit Quelle und Zeitpunkt laden.

## Wie der Bot seinen Kontext zusammenstellt

```mermaid
flowchart TD
    K["Kurzzeitgedächtnis: Signal, Kurs mit Zeitstempel, Position und offene Orders"] --> L{"Verlauf zu lang?"}
    L -->|Ja| S["Ältere Analysen und offene Fragen zusammenfassen"]
    L -->|Nein| V["Relevante Schritte im Wortlaut behalten"]
    J["Langzeitgedächtnis: Entscheidungen, Begründungen und Trades im SQLite-Journal"] --> B["Bei Bedarf passende Journaleinträge abrufen"]
    T["Relevante Textstellen und aktuelle Toolergebnisse"] -->|Bei Bedarf| P["Prompt für den nächsten Schritt"]
    F["Rolle, Handelsauftrag und Risikolimits"] -->|Immer| P
    S --> P
    V --> P
    B --> P
```

**Für alle Schritte gilt:** API-Schlüssel, Passwörter und persönliche Kontodaten bleiben aus Prompt, Journal und Protokollen.

## 4. Welche Daten darf der Bot nicht speichern?

Passwörter, API-Schlüssel und persönliche Kontodaten gehören weder in den Prompt noch ins Handelsjournal oder in technische Protokolle. Für den Brokerzugriff verwendet das angebundene Tool den Schlüssel separat. Das Sprachmodell erhält nur die für die Entscheidung benötigten Angaben, etwa Stückzahl und Orderstatus.

## 5. Was passiert bei einem langen Verlauf?

Ältere Analysen fasst der Bot mit Signal, Entscheidung, Begründung und offenen Punkten zusammen. Die ursprünglichen Entscheidungen bleiben im Handelsjournal nachvollziehbar. Vor der nächsten Entscheidung fragt er veränderliche Werte wie Kurs, Position und offene Orders erneut ab.

Wurde die Kauforder inzwischen vollständig ausgeführt, meldet der Broker bei sonst unverändertem Depot jetzt 15 Stück. Die Zusammenfassung erklärt, warum der Bot damals abgewartet hat. Die neue Abfrage zeigt, worüber er heute entscheidet.
