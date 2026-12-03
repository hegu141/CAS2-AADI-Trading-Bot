# Knowledge and Data

## Fragen:
1. Was muss der Agent wissen, das nicht im Sprachmodell steht? Schreibt jede Sache in eine eigene
Zeile.
2. Woher kommt jede dieser Sachen? Aus Dokumenten (Texte, PDFs, Wiki-Seiten) oder aus Daten
(eine API, eine Datenbank, eine Datei mit Zahlen)?
3. Für Dokumente: Wo schneidet ihr sie in Chunks, zum Beispiel an Überschriften oder Absätzen?
Welche Metadaten bekommt jeder Chunk, zum Beispiel Quelle, Datum, Status?
4. Für Daten: Wie heisst die Funktion, die der Agent aufruft? Welche Argumente bekommt sie, und
was gibt sie zurück?
5. Habt ihr den Zugriff schon? Schreibt zu jeder Quelle: vorhanden, öffentlich verfügbar oder noch
offen.

### Aktuelle Aktienkurse
- Zahlen
- API
- Metadaten: Datum, Quelle
- Tool: fetch_stock(ticker)
    - fetch_stock("ONS")

### Historische Aktienkurse
- Zahlen
- Database/API
- Metadaten: Datum, Quelle
- Tool: fetch_stock(ticker, startAt, endAt)
    - fetch_stock("ONS", "1960",  "2026")

### Register aller Firmen
- Text
- API/Dokument
- Chunks: pro Firmenteintrag
- Metadaten: Datum, Quelle
- Tool: search_company(name)
    - fetch_stock("Nvidia")

### News Feed
- Text
- API/RSS Feeds
- Chunks: Überschriften/Absätze/Themen
- Metadaten: Datum, Quelle
- Tool: fetch_feed(source, datetime)
    - fetch_feed("NZZ", "today")


### Analysten Einschätzungen
- Text
- API/RSS Feeds/Dokumente
- Chunks pro Firma
- Metadaten: Datum, Quelle
- Tool: fetch_analysis(ticker, analystName)
    - fetch_analysis("ONS", "UBS")