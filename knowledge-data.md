# Knowledge and Data

## Leitfragen

- Was muss der Agent wissen, das nicht im Sprachmodell steht?
- Woher kommt jede Information: aus Dokumenten oder aus Daten?
- Bei Dokumenten: Wie werden sie in Chunks aufgeteilt und welche Metadaten werden gespeichert?
- Bei Daten: Welche Funktion ruft der Agent mit welchen Argumenten auf, und was gibt sie zurück?
- Ist der Zugriff auf die Quelle vorhanden, öffentlich verfügbar oder noch offen?

## Datenquellen

### Alpha Vantage
- realtime & historic data
- options, indices, forex, commodoties
- technical and economicall indicators
- market news
- mcp support
- returned as JSON or Excel

### SEC EDGAR
- US Company full text search register

### Yahoo Finance
- kurse etc.

### Literatur (Context)
- Warren Buffet "Invest for Dummies"

### Aktuelle Aktienkurse

- **Quelle:** Alpha Vantage
- **Art:** Numerische Marktdaten.
- **Tool:** `fetch_latest_quote(ticker, exchange)`.
- **Rückgabe:** Kurs, Währung, Zeitstempel und Handelsstatus.
- **Zugriff:** Public

### Historische Aktienkurse und Handelsvolumen

- **Quelle:** Alpha Vantage
- **Art:** Numerische Marktdaten für den Backtest.
- **Tool:** `fetch_historical_prices(ticker, exchange, start_date, end_date)`, mit Datumsformat `YYYY-MM-DD`.
- **Rückgabe:** OHLCV (Eröffnung, Hoch, Tief, Schluss und Volumen), Währung, Zeitstempel und – sofern verfügbar – um Splits und Dividenden bereinigte Kurse.
- **Zugriff:** Public

### Congress Trades

- **Quelle:** Alpha Vantage
- **Art:** Numerische Marktdaten.
- **Tool:** `fetch_latest_congress_trades(exchange)`.
- **Rückgabe:** Kurs, Währung, Zeitstempel, Handelsstatus, Person.
- **Zugriff:** Public

### Firmen- und Tickerzuordnung

- **Quelle:** SEC EDGAR
- **Art:** Strukturierte Unternehmensdaten.
- **Tool:** `search_company(query)`.
- **Rückgabe:** Firmenname, Ticker, Börse und – falls verfügbar – SEC CIK.
- **Zugriff:** Public, nur US-Unternehmen.

### Nachrichten und Marktberichte

- **Quelle:** Alpha Vantage // NZZ RSS Feed // ??
- **Art:** Artikeltexte, die über RAG durchsucht werden. Ein Feed-Importer kann neue Artikel abrufen; der Agent sucht anschliessend über RAG darin.
- **Chunking und Metadaten:** Nach Absätzen oder sinnvollen Textabschnitten chunken. Titel, Quelle, URL, Veröffentlichungs- und Abrufzeit, erkannter Ticker/Firmenname und Sprache speichern.
- **Zugriff:** Public

### Unternehmensmeldungen und Geschäftsberichte

- **Quelle:** SEC EDGAR für US-Unternehmen; ergänzend die Investor-Relations-Seite des jeweiligen Unternehmens.
- **Art:** Meldungs- und Berichtstexte über RAG.
- **Chunking und Metadaten:** Nach Überschriften und Abschnitten chunken. Firma/Ticker, Dokumenttyp, Veröffentlichungszeit, URL und Berichtszeitraum speichern.
- **Zugriff:** SEC EDGAR ist öffentlich verfügbar; weitere Länder und Investor-Relations-Seiten je Titel prüfen.

### Analysteneinschätzungen (optional)

- **Quelle:** UBS-Research-Berichte, falls für das Projekt zugänglich.
- **Art:** Berichtstexte über RAG.
- **Chunking und Metadaten:** Nach Firma und Bericht chunken. Analyst/Firma, Veröffentlichungsdatum, Empfehlung, Kursziel und Zeitraum speichern.
- **Zugriff:** Noch offen; mögliche Lizenz- oder Zugriffsbedingungen prüfen.

### Markt- oder Branchenentwicklung (optional)

- **Quelle:** Kursdaten-API für einen passenden Markt- oder Branchenindex.
- **Art:** Numerische Marktdaten.
- **Tool:** `fetch_historical_prices(ticker, exchange, start_date, end_date)`. Rückgabe wie bei historischen Aktienkursen.
- **Zugriff:** Noch offen; Index und Datenabdeckung festlegen.