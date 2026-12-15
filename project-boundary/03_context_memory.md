# Memory & Context beim Trading-Bot

## Kontext pro Entscheid

Der Workflow liest für den gewählten Titel den letzten verfügbaren Kurs samt Zeitstempel, den aktuellen Depotbestand mit freiem Guthaben und die offenen Orders aus dem Demokonto. Aus einem Nachrichtenfeed lädt die RAG-Suche kurze Belege mit ID, Quelle und Veröffentlichungszeit. Das Modell erhält den Handelsauftrag und diesen Entscheidungskontext. Es gibt seine Einschätzung, eine kurze Begründung und die verwendeten Beleg-IDs zurück. Der Programmcode prüft eine mögliche Order anhand des Depotzustands und der festen Orderregeln. [Datenquellen](02_knowledge-data.md#daten-für-den-poc)

## SQLite-Journal

Jeder Lauf speichert Zeit, Ticker, Signal-ID, Aktion und Begründung. Bei Orders trägt das Journal zusätzlich Order-ID, Stückzahl und Status ein und aktualisiert den Status anhand der Broker-Rückmeldung. Bei Halten oder Beobachten ohne neue Order vermerkt das Journal den Grund sowie gegebenenfalls die bereits offene Order. Die verwendeten Beleg-IDs machen den Entscheid nachvollziehbar.

Der nächste Lauf lädt Kurs, Depot und offene Orders frisch. Das Journal verknüpft eine bereits erteilte Order mit ihrem Signal, damit ein erneuter Lauf denselben Kauf oder Verkauf nicht nochmals auslöst. Zugangsdaten und persönliche Kontodaten bleiben in der Broker-Anbindung und ausserhalb von Prompt und Journal.

**Beispiel.** Das Demokonto meldet 10 Aktien und eine offene Kauforder über 5 weitere Stück zum gleichen Signal. Der Bot hält und protokolliert den Duplikatgrund. Erst nach vollständig bestätigter Ausführung meldet das Demokonto 15 Aktien als Bestand.

## Mögliche Erweiterungen

Ein späterer Workflow kann begründete frühere Entscheidungen gezielt als Kontext laden oder längere Verläufe zusammenfassen. Historische Begründungen geben dem Modell Kontext. Der aktuelle Depot- und Orderstatus stammt weiterhin aus dem Demokonto.
