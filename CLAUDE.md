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

- Bildschirme: `start`, `who` (Bild und Farbe aussuchen), `menu`, `play`, `end`, `pause`, `final`
- `KIDS`: Namen. Reihum sucht ein Kind die Kategorie aus (`chooser`, Menütitel "Emil sucht aus!") und ist in der Runde zuerst dran, danach abwechselnd
- `LOOK`: was sich jedes Kind nach "Los geht's" aussucht, ein Bild aus `SYMS` und eine Farbe aus `COLORS` (8 Farben)
  - `SYMS`: 8 Feuerwehr-Bilder, in der Wunschfarbe gemalt: Feuerwehrauto, Löschhubschrauber, Löschboot, Dino (Helm und Schlauch), Katze (Helm), Elefant (Helm, spritzt mit dem Rüssel), Bär (Helm), Roboter (Helm und Schlauch)
  - Helfer `fhelm`, `hoseLine`, `nozzle`, `spray`. Der Helm ist rot, bei der Farbe Rot gelb
  - Das gleiche Bild in der gleichen Farbe kann nur ein Kind haben, das Bild allein schon
  - Im Menü auf ein Kind tippen, um neu auszusuchen
  - Beim Spielen steht das Bild neben "… ist dran!", im Querformat zusätzlich groß neben dem Dach
- `SETS`: acht Kategorien (Menü im Querformat 4×2), etwas schwieriger für 4- und 5-Jährige. Es gibt bewusst mehr, als in 20 Minuten passt (Reserve)
  - `tf`: Richtig oder falsch (12 Fragen, halb richtig, halb falsch, viel Brandschutz: 112/110, Rauchmelder, krabbeln, kein Aufzug)
  - `need`: Was braucht die Feuerwehr (8 Fragen, je 3 Bilder, der erste Eintrag in `opts` ist richtig)
  - `count`: "Wie viele?" 2 bis 8 Flammen, Helme oder Wassertropfen (`COUNT`), ab 5 in zwei Reihen, die falschen Zahlen liegen nah dran
  - `move`: Feuerwehr-Training (7 Aufgaben zum Mitmachen, `MOVE`). Ein Kind macht vor, alle machen mit, nur ein Knopf "Geschafft!"
  - `pups`: Welpen-Fragen zu PawPatrol (11 Fragen)
  - Die drei Bilder-Spiele sind Teamspiele (`team: true`): Statt eines Kindes steht "Alle zusammen!" mit allen drei Bildern da, das Lob heißt "Super, ihr drei!"
  - Dort tippt man direkt ins Bild (`.hit`, `data-hit="1"` ist richtig, gefunden gibt einen grünen Kreis). Liegen Dinge übereinander, zählt das gesuchte (`elementsFromPoint`). Das Haus ist dabei schmaler (`wide`)
  - `wim`: Wimmelbild, ein Feuerwehreinsatz im Dorf (`TOWN`, `townBg`, `wimPic`, Vorbild war ein echtes Wimmelbuch, aber nur der Stil, nichts abgezeichnet): brennendes Haus mit Drehleiter und Katze auf dem Dach, Feuerwache, Schlauchtrupp, Krankenwagen, Polizist hält die Autos für Hühner an, Bauernhof, Teich mit Angler, Zuschauer hinter Absperrband, Picknick, Spielplatz, überall Hühner zum Ablenken. 26 Dinge mit Frage "Wo ist …?", jedes gibt es nur einmal. Pro Runde 6 davon, Gefundenes bleibt markiert. Figuren mit `fig()`, eigene kleine Zeichnungen in `OWN`
  - `maze`: Welcher Weg? (`mazePic`): Von der Feuerwache mit drei farbigen Toren führen drei lange, verschlungene Straßen zu drei Häusern, eines brennt. Man tippt das richtige Tor an, das Feuerwehrauto fährt hin (`drive`) und löscht
  - `diff`: Fehlerbild (`FB`, `fbState`, `fbPic`): zwei große Bilder mit einem Feuerwehrauto, im zweiten fehlen 6 Dinge oder haben eine andere Farbe. Man tippt in eines der beiden Bilder, jeder Fund löscht eine Flamme, ohne "Weiter" dazwischen. Jedes Bild ist ein eigenes SVG, damit der Buntstift-Filter in beiden gleich aussieht
- Pro Runde 6 zufällige Fragen, so viele wie das Haus Fenster hat (`WINDOWS`). Bei 3 Kindern ist so jedes genau zweimal dran. Jede Kategorie braucht mindestens 6 Einträge.
- Knöpfe zum Gedrückthalten (0,9 s, `holdBtn`, sonst erscheint "Gedrückt halten"):
  - "Zurück": Runde abbrechen, zählt nicht, dasselbe Kind sucht nochmal aus
  - "Runde beenden" (beim Spielen oben rechts, `endEarly`): alle restlichen Flammen gehen aus, das Haus zählt als gelöscht
  - "Finale" (im Menü neben "Pause"): sofort zum Finale, wenn die Zeit um ist oder die Kinder nicht mehr mögen
- Rundenende (`end`): "Alles gelöscht!", Lob für alle drei, "Schon N Häuser sind gelöscht." (ohne "von 8", weil man meist vorher aufhört) und die Kategorien mit Häkchen (`progress`, das neue Häkchen ploppt auf). Es gibt keine Stempel oder andere echte Belohnungen, der Fortschritt steckt nur im Spiel
- Im Menü haben geschaffte Kategorien ein grünes Häkchen
- Spielstand (Bilder, geschaffte Kategorien, wer aussucht, Pause) wird in `localStorage` (`KEY`) gemerkt, aber nur am selben Tag, damit ein Probelauf nicht in die Feier rutscht. Gibt es einen Spielstand, steht auf dem Start "Neu anfangen" neben "Los geht’s!". In der claude.ai-Ansicht kommt zusätzlich `window.claude.hot` zum Zug
- Finale (`final`), über den Knopf "Finale" oder wenn alle acht Kategorien geschafft sind: Konfetti, Fanfare, Applaus, danach "Zum Geburtstag viel Glück" als Spieluhr (Melodie ist gemeinfrei). Knöpfe "Lied nochmal" und "Nochmal spielen" (setzt die erledigten Kategorien zurück)
- Pause (`pause`): drei hüpfende Muffins ohne Kerzen (`muffinSvg`, die Förmchen in den Farben der Kinder, `CUPS` als Ersatz) neben dem Dalmatiner, Text "Zeit für Muffins! Schon 3 Häuser sind gelöscht.", dazu die Kategorien mit Häkchen. Pausengong beim Öffnen, Tatütata bei "Weiter geht’s!"
  - Kommt einmal automatisch nach `PAUSE_AFTER` = 3 Runden: auf dem Endbildschirm heißt der Knopf dann "Zur Pause"
  - Jederzeit über den Knopf "Pause" im Menü (neben den Kindern). Danach kommt keine automatische Pause mehr. "Nochmal spielen" im Finale setzt das zurück
- Der Bildschirm bleibt an (Wake Lock), damit die Spiegelung zum Fernseher nicht abbricht. In der claude.ai-Ansicht blockiert claude.ai das (geprüft), dort am Handy den Bildschirm-Timeout hochstellen
- Vollbild: "Los geht's!" schaltet es ein (`goFS`). Der Knopf "Vollbild" unten rechts erscheint nur, wenn das Gerät Vollbild kann und man gerade nicht drin ist, nie beim Spielen selbst (`fsBtn`). Klappt in Chrome (Android, Computer), auf dem iPad und in der claude.ai-Ansicht. iPhone-Safari erlaubt Webseiten kein Vollbild, dort bleibt der Knopf weg
  - Im Vollbild wird das Querformat festgehalten (`lockLand`), wo der Browser das erlaubt. Achtung: `screen` ist im Spiel eine eigene Variable für den aktuellen Bildschirm, für die Browser-Schnittstelle `window.screen` schreiben
- Jede richtige Antwort löscht eine Flamme
- `ART`: alle Zeichnungen als SVG, der Filter `#crayon` erzeugt den Buntstift-Look
  - `ART.puppy` ist ein eigener Dalmatiner mit rotem Feuerwehrhelm, braunen Augen und blauem Halstuch (bewusst keine PawPatrol-Figur)
- Ton über Web Audio (`SND`), alles synthetisch, keine Audiodateien. Echte Aufnahmen (Wikimedia Commons, Sammlung Beeld en Geluid, CC BY-SA) lagen zur Auswahl auf einer Probeseite, eingebaut ist noch keine. Ein Spiel "Geräusche raten" ist bewusst nicht gewünscht:
  - richtig: fröhliches "Ta-da-diiing" (`yay`: drei Xylophon-Töne aufwärts, dann ein heller Dur-Akkord), danach abwechselnd Martinshorn und Feuerglocke (`REWARDS`). Kein Wassergeräusch mehr, das war als Ton schwer zu erkennen
  - Welcher Weg: Kommt das Feuerwehrauto an, klingen Glitzer-Töne
  - falsch: freundliches "Boing" (kein Fehlerton)
  - Rundenende: Fanfare und Applaus, Start: Martinshorn, Knöpfe: kurzes "Plopp"
  - Kompressor am Ausgang, damit nichts übersteuert. Auf dem iPhone `navigator.audioSession.type='playback'`, damit der Ton auch bei Stummschalter läuft
- Kein Vorlesen durch das Gerät: Die Computerstimme klang zu künstlich, der Erwachsene liest selbst vor
- Die Namen stehen auch fest im HTML (Überschrift, Start-, End- und Finalbildschirm, dort auch das Alter), nicht nur in `KIDS`

## Regeln, die bleiben sollen
- Gespielt wird etwa 20 Minuten. Der Erwachsene kürzt mit "Runde beenden" und "Finale", der Rest ist Reserve
- Auf der Feier gibt es Muffins ohne Kerzen, keinen Kuchen: nichts mit Kuchen, Kerzen oder Pusten einbauen
- Kindgerecht, wie ein Kinderbuch mit Aquarell oder Buntstift
- Große Knöpfe, Bilder statt Text bei den Antworten
- Niemand verliert: Bei einer falschen Antwort darf man es nochmal probieren
- Keine PawPatrol-Figuren oder Logos zeichnen oder einbinden (geschützt). Die Namen kommen nur in Textfragen vor. Der Dalmatiner mit Helm ist eine eigene Figur.
- Ohne Scrollen nutzbar, vor allem im Querformat

## Getestet
In Chromium bei 891×412 und 891×356 (Galaxy S24 Ultra quer, mit und ohne Browserleiste), 412×891 (hochkant), 844×340, 390×700 und 1280×720: Bilder und Farben ausgesucht, alle acht Kategorien bis zum Finale durchgespielt (je Runde jedes Kind zweimal, Aussucher fängt an, bei den Bilder-Spielen erst falsch, dann richtig getippt), jedes Ding im Wimmelbild einzeln angetippt, Spielstand nach Neuladen, "Neu anfangen", Spielstand vom Vortag wird ignoriert, "Runde beenden" und "Finale" kurz und lang gedrückt, Querformat-Sperre wird angefragt, "Zurück" kurz und lang gedrückt, Pause nach Runde 3 und über den Menüknopf, Vollbild ein und aus (auch in der claude.ai-Ansicht), keine Skriptfehler, kein Scrollen.
Alle Töne offline gerendert: kein Übersteuern, Lautstärken aufeinander abgestimmt.
Nicht getestet: echtes Handy, Fernseher, wie die Töne wirklich klingen.

## Schrift
"Patrick Hand" (SIL Open Font License 1.1) ist als woff2 in die Datei eingebettet (nur Latin, inklusive Umlaute). Das Quiz braucht kein Internet.
