# Saxophon-Einstieg

Lern-App für Saxophon-Anfänger: zehn Lektionen mit Vorlesestimme, Griffbilder, Lieder zum Mitspielen, Griff-Quiz und Stimmgerät per Mikrofon. Reines HTML/JS ohne Build-Schritt, gemacht für Tablet und Smartphone.

- `index.html`: die ganze App
- `audio/`: vorproduzierte Vorlesetexte (Frauen- und Männerstimme). Die Startzeiten der Abschnitte stehen in `index.html` unter `CUES`. Wer einen Lektionstext ändert, muss die Aufnahme neu erzeugen.
- `fonts/`: Schrift Gabarito (SIL Open Font License), lokal eingebunden

Die Stimmen sind KI-generiert (Supertonic 3). Beim Öffnen werden keine Daten an fremde Server geladen, Lernstand und Bestzeit bleiben im Browser.
