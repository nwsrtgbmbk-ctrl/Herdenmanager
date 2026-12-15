Herdenmanager – Version 6

Vor dem Update unbedingt in der bisherigen App eine JSON-Datensicherung exportieren.

Update auf dem iPhone / GitHub Pages:
1. ZIP-Datei entpacken.
2. Alle Dateien aus dem Ordner „Herdenmanager“ in das GitHub-Repository hochladen und vorhandene Dateien ersetzen.
3. Prüfen, dass sw.js den Cache-Namen herdenmanager-v5 enthält.
4. Änderungen auf GitHub committen und warten, bis „pages build and deployment“ grün ist.
5. Die Seite in Safari neu laden. Falls die Home-Bildschirm-App noch die alte Version zeigt, nach erfolgreicher Datensicherung das Home-Bildschirm-Symbol entfernen und die Seite erneut über Safari zum Home-Bildschirm hinzufügen.
6. Nach dem Update die JSON-Sicherung bei Bedarf importieren. Der lokale Speicher-Schlüssel bleibt gleich; vorhandene Tierakten bleiben bei einem normalen Update erhalten. Beim Import werden Tiere mit bereits vorhandener Ohrmarke bzw. Stallnummer übersprungen.

Neu in Version 6:
- Nach positiver TU werden Trockenstelltermin und Kalbetermin als Aufgaben angezeigt.
- Besamungshistorien bleiben vollständig erhalten; für Aufgaben und Kennzahlen wird nach jeder Kalbung ein neuer Fruchtbarkeitszyklus berücksichtigt.
- 21 Tage nach der letzten Besamung erscheint die Aufgabe Brunstkontrolle; „Besamung möglich“ verschwindet nach der ersten Besamung des Zyklus.
- Bei weiblichen Kälbern werden Vatername und Bullennummer übernommen und das Kalb automatisch als Tier angelegt. Bullenkälber werden nicht als eigene Tiere angelegt, bleiben aber in der Kalbungshistorie der Mutter dokumentiert.
- Automatischer Wechsel: Kalb ab 91 Tagen zu Jungrind, Jungrind ab 15 Monaten zu Färse.
- Besamungen und TU-Einträge sind erst ab Kategorie Färse möglich.
- Individuelle Fruchtbarkeitskennzahlen in jeder Tierakte: Zwischenkalbezeit, Besamungsindex und Güstzeit sowie aktuelle Zyklusdaten.
- Bestehende Tierdaten und bisherige Historien bleiben kompatibel.

Wichtig: Daten werden lokal im Browser gespeichert. Regelmäßig JSON-Sicherungen exportieren. Aufgaben und Kategorien werden aktualisiert, sobald die App geöffnet wird. Es gibt weiterhin keine Cloud-Synchronisierung und keine automatischen Push-Mitteilungen.
