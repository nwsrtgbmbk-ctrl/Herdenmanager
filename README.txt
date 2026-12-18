HERDENMANAGER – VERSION 10

Diese Version baut auf Version 9 auf. Die Tierdatenstruktur und der lokale Speicher-Schlüssel bleiben unverändert: herdenmanager_animals_v1

NEU IN VERSION 10
- TU-Liste wird direkt als PDF erzeugt; kein separates Druckfenster erforderlich.
- DIN-A4-Querformat mit wiederholter Tabellenüberschrift auf jeder PDF-Seite.
- Ankreuzfelder für „Tragend“ und „Nicht tragend“.
- Großzügige Bemerkungsspalte zum handschriftlichen Ausfüllen.
- PDF-Erstellung direkt im Browser ohne Internetverbindung und ohne externe Bibliotheken.
- Neuer eigener Kontrollabschnitt: aktive Milchkühe ab einschließlich 150. Laktationstag ohne Besamung im aktuellen Laktationszyklus.
- Anzeige von Name, Ohrmarke, Stallnummer und aktuellem Laktationstag sowie freiem Bemerkungsfeld.
- Die Erkennung erfolgt anhand der letzten Kalbung und der Besamungsdaten seit dieser Kalbung.

UPDATE
1. Vor dem Update in der App eine JSON-Datensicherung exportieren.
2. ZIP-Datei entpacken.
3. Dateien aus dem Ordner Herdenmanager in das Hauptverzeichnis des GitHub-Repositorys hochladen und vorhandene Dateien ersetzen.
4. Commit durchführen und Veröffentlichung abwarten.
5. App online öffnen und die Aktualisierung abwarten.

DATEN
Der Speicher-Schlüssel wurde nicht geändert. Die Tierdaten bleiben im lokalen Browser gespeichert. Der Service Worker löscht nur alte App-Caches, keine Tierdaten. Trotzdem vor dem Update eine Sicherung erstellen.
