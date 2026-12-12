# Emils Feuerwehr-Quiz

## Worum es geht
Kleines Quiz für Emils 4. Geburtstag am Samstag, 19.12.2026, zu Hause.
Es spielen drei Kinder: Emil, Julius und Marten. Sie können noch nicht lesen.
Ein Erwachsener liest vor und tippt auf dem Handy, das auf den Fernseher gespiegelt wird.

Antworte auf Deutsch. Frag zuerst, was geändert werden soll, falls unten nichts steht.

## Änderungswünsche
(hier eintragen)

## Aktueller Stand
Alles steckt in `index.html` (HTML, CSS, JavaScript, SVG). Kein Build, keine Pakete.
Zum Starten die Datei im Browser öffnen.

- Bildschirme: `start`, `menu`, `play`, `end`
- `KIDS`: Namen, abwechselnd dran, auch über Runden hinweg
- `SETS`: vier Kategorien
  - `tf`: Richtig oder falsch (8 Fragen)
  - `need`: Was braucht die Feuerwehr (5 Fragen, der erste Eintrag in `opts` ist richtig)
  - `count`: Flammen zählen (1 bis 5)
  - `pups`: Welpen-Fragen zu PawPatrol (6 Fragen)
- Pro Runde höchstens 5 zufällige Fragen
- Jede richtige Antwort löscht eine Flamme. Das Haus hat 5 Fenster (`WINDOWS`). Wer die Rundenlänge ändert, muss die Fenster anpassen.
- `ART`: alle Zeichnungen als SVG, der Filter `#crayon` erzeugt den Buntstift-Look
- Ton über Web Audio, Knopf "Vorlesen" über `speechSynthesis` (wird ausgeblendet, wenn das Gerät das nicht kann)
- Die Namen stehen auch fest im HTML (Überschrift, Start- und Endbildschirm), nicht nur in `KIDS`

## Regeln, die bleiben sollen
- Kindgerecht, wie ein Kinderbuch mit Aquarell oder Buntstift
- Große Knöpfe, Bilder statt Text bei den Antworten
- Niemand verliert: Bei einer falschen Antwort darf man es nochmal probieren
- Keine PawPatrol-Figuren oder Logos zeichnen oder einbinden (geschützt). Die Namen kommen nur in Textfragen vor. Der Welpe mit Helm ist eine eigene Figur.
- Ohne Scrollen nutzbar, vor allem im Querformat

## Getestet
In Chromium bei 844×340, 390×700 und 1280×720: keine Skriptfehler, kein Scrollen beim Spielen.
Nicht getestet: echtes Handy, Fernseher, Ton und Vorlesen.

## Bekannte Einschränkung
Die Schrift "Patrick Hand" lädt von Google Fonts. Ohne Internet erscheint eine Ersatzschrift.
Falls das Quiz offline laufen soll, die Schrift in die Datei einbetten.
