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
- `SETS`: vier Kategorien, etwas schwieriger für 4- und 5-Jährige
  - `tf`: Richtig oder falsch (12 Fragen, halb richtig, halb falsch, viel Brandschutz: 112/110, Rauchmelder, krabbeln, kein Aufzug)
  - `need`: Was braucht die Feuerwehr (8 Fragen, je 3 Bilder, der erste Eintrag in `opts` ist richtig)
  - `count`: "Wie viele?" 2 bis 8 Flammen, Helme oder Wassertropfen (`COUNT`), ab 5 in zwei Reihen, die falschen Zahlen liegen nah dran
  - `pups`: Welpen-Fragen zu PawPatrol (11 Fragen)
- Pro Runde höchstens 5 zufällige Fragen
- Jede richtige Antwort löscht eine Flamme. Das Haus hat 5 Fenster (`WINDOWS`). Wer die Rundenlänge ändert, muss die Fenster anpassen.
- `ART`: alle Zeichnungen als SVG, der Filter `#crayon` erzeugt den Buntstift-Look
  - `ART.puppy` ist ein eigener Dalmatiner mit rotem Feuerwehrhelm, braunen Augen und blauem Halstuch (bewusst keine PawPatrol-Figur)
- Ton über Web Audio (`SND`), alles synthetisch, keine Audiodateien:
  - richtig: Wasserstrahl mit Tropfen und Zischen, danach abwechselnd Martinshorn, Feuerglocke, Martinshorn, Glitzer-Töne (`REWARDS`)
  - falsch: freundliches "Boing" (kein Fehlerton)
  - Rundenende: Fanfare und Applaus, Start: Martinshorn, Knöpfe: kurzes "Plopp"
  - Kompressor am Ausgang, damit nichts übersteuert. Auf dem iPhone `navigator.audioSession.type='playback'`, damit der Ton auch bei Stummschalter läuft
- Knopf "Vorlesen" über `speechSynthesis` mit deutscher Stimme, liest Frage und Antwortmöglichkeiten (wird ausgeblendet, wenn das Gerät das nicht kann)
- Die Namen stehen auch fest im HTML (Überschrift, Start- und Endbildschirm), nicht nur in `KIDS`

## Regeln, die bleiben sollen
- Kindgerecht, wie ein Kinderbuch mit Aquarell oder Buntstift
- Große Knöpfe, Bilder statt Text bei den Antworten
- Niemand verliert: Bei einer falschen Antwort darf man es nochmal probieren
- Keine PawPatrol-Figuren oder Logos zeichnen oder einbinden (geschützt). Die Namen kommen nur in Textfragen vor. Der Dalmatiner mit Helm ist eine eigene Figur.
- Ohne Scrollen nutzbar, vor allem im Querformat

## Getestet
In Chromium bei 844×340, 390×700 und 1280×720: alle vier Kategorien durchgespielt, keine Skriptfehler, kein Scrollen beim Spielen.
Alle Töne offline gerendert: kein Übersteuern, Lautstärken aufeinander abgestimmt.
Nicht getestet: echtes Handy, Fernseher, wie die Töne wirklich klingen, Vorlesen.

## Bekannte Einschränkung
Die Schrift "Patrick Hand" lädt von Google Fonts. Ohne Internet erscheint eine Ersatzschrift.
Falls das Quiz offline laufen soll, die Schrift in die Datei einbetten.
