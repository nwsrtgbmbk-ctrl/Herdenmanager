HERDENMANAGER – erste iPhone-Web-App

Enthalten:
- Tierbestand mit Übersicht und Suche
- Aufnahme und Bearbeitung von Tieren
- Tierakte
- Filter nach Tierkategorie
- JSON-Datensicherung und Import
- PWA-Grundlage mit Offline-Cache

WICHTIG:
Die App speichert Daten lokal im Browser (localStorage). Browserdaten nicht löschen, bevor eine Sicherung exportiert wurde.
Für Installation als Home-Bildschirm-App und Offline-Cache muss der Ordner über eine HTTPS-Adresse veröffentlicht werden. Danach in Safari öffnen > Teilen > Zum Home-Bildschirm.
Diese erste Version ist ein Prototyp und noch keine validierte gesetzliche Bestands- oder Arzneimitteldokumentation.


Version 0.2: Tiername kann bereits bei der Tieraufnahme vergeben werden. Der Name bleibt am selben Tierdatensatz, kann bei Kategorienwechseln beibehalten werden und ist über die Suche auffindbar.

Version 0.3: Reproduktionsakte je Tier mit Besamungen (Datum, Bullenname, Bullennummer, Eigenbestandsbesamung oder Besamungstechniker, Bemerkung) sowie Trächtigkeitsuntersuchungen (Datum, Ergebnis, Bemerkung). Bestehende Tierdatensätze bleiben kompatibel; neue Felder werden bei Bedarf ergänzt.
