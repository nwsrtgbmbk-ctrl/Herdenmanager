HERDENMANAGER – VERSION 8.1

Diese Version baut auf der letzten bestätigten funktionierenden Version 7 auf.
Die Datenstruktur und der lokale Speicher-Schlüssel bleiben unverändert:
herdenmanager_animals_v1

WICHTIG VOR DEM UPDATE
1. In Version 7 eine JSON-Datensicherung exportieren.
2. ZIP-Datei entpacken.
3. Dateien aus dem Ordner Herdenmanager in das Hauptverzeichnis des GitHub-Repositorys hochladen und vorhandene Dateien ersetzen.
4. Commit durchführen und auf die Veröffentlichung warten.
5. Die Web-App online öffnen. Die neue Service-Worker-Version aktualisiert den App-Cache.

DIESE VERSION ENTHÄLT
- Modernisierte, schlichte iPhone-Oberfläche.
- Startübersicht mit sechs Fruchtbarkeitskennzahlen.
- Filter für 30, 90, 180 und 365 Tage sowie Gesamtzeitraum.
- Getrennte Auswertung für Kühe und Färsen.
- Aufgabenübersicht und zentrale Termine.
- TU-Druckliste im DIN-A4-Querformat mit wiederholtem Tabellenkopf.
- Verbesserte Navigation zwischen Übersicht, Tiere, Aufgaben und Einstellungen.

DATENSCHUTZ UND DATEN
Die Tierdaten werden weiterhin lokal im Browser gespeichert.
Der Speicher-Schlüssel wurde bewusst nicht geändert.
Der Service Worker löscht ausschließlich alte App-Caches, niemals localStorage.
Vor jedem größeren Update trotzdem eine JSON-Datensicherung erstellen.

HINWEIS
Nach dem Upload kann es je nach GitHub-Pages-Veröffentlichung kurz dauern, bis die neue Version online verfügbar ist.
