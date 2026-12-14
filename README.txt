Herdenmanager – Version 5

1. Vor dem Update in der bisherigen App eine Datensicherung (JSON) exportieren.
2. ZIP-Datei entpacken und alle Dateien aus dem Ordner „Herdenmanager“ in das GitHub-Repository hochladen; vorhandene Dateien ersetzen.
3. Prüfen, dass sw.js den Cache-Namen herdenmanager-v4 enthält.
4. Änderungen auf GitHub committen und GitHub Pages aktualisieren lassen.
5. Die App anschließend in Safari neu laden. Falls die Home-Bildschirm-App noch die alte Version zeigt, erst nach erfolgreicher Datensicherung das Home-Bildschirm-Symbol entfernen und die Seite erneut über Safari zum Home-Bildschirm hinzufügen.

Wichtig: Version 5 verwendet weiterhin denselben lokalen Speicher-Schlüssel wie Version 4. Vorhandene Tierdaten bleiben dadurch erhalten. Nach dem Update bei Bedarf die vorhandene JSON-Sicherung importieren; vorhandene Tiere mit gleicher Ohrmarke bzw. Stallnummer werden beim Import übersprungen.

Neu in Version 5:
- Trächtigkeitsuntersuchung frühestens ab 35 Trächtigkeitstagen.
- TU-Übersicht und druckbare TU-Liste mit Ergebnis-Kästchen, Bemerkungsfeld sowie Datum und Unterschrift für Landwirt und Tierarzt.
- Beim Eintragen einer Kalbung wird das Kalb mit eigener Ohrmarkennummer automatisch als Tier angelegt und mit der Mutter verknüpft.
- Bei der ersten Kalbung wird eine noch fehlende Stallnummer für die Kuh abgefragt und das Tier in die Kategorie Milchkuh übernommen.
- Stallnummern sind bei Kälbern und Jungtieren nicht mehr zwingend erforderlich.

Daten werden weiterhin lokal im Browser gespeichert. Regelmäßig Datensicherungen exportieren.
