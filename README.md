# 🎄 Weihnachtskino für unsere Schule

Eine weihnachtliche Webseite für das Kollegium und die Klassen:

- **Filmprogramm** – 28 Weihnachtsfilme, Märchen und Familienfilme, die kostenlos in der ARD Mediathek, der ZDF Mediathek und bei KiKA laufen. Filter nach Zielgruppe (Grundschule & Kl. 5/6, Kl. 7–10, Kollegium), Sender und „jetzt online“. Jede Karte zeigt automatisch, ob der Film schon online ist, ab wann er kommt oder bis wann er verfügbar ist.
- **Spieleabteilung** für Beamer/Smartboard, die Lehrkraft ist Spielleitung:
  - Stundenablauf: Vorschlag für eine 45-Minuten-Weihnachtsstunde
  - Weihnachtsquiz: 4 Runden à 8 Fragen plus „Bunte Mischung“
  - Glücksrad mit Aufgaben für Teams (inkl. Quizfragen und Buchstabensalat)
  - Weihnachts-Tabu mit 60-Sekunden-Runden
  - Kim-Spiel „Was fehlt am Baum?“ in drei Stufen
  - Memory für Teams (Karten mit Koordinaten zum Ansagen)
  - Buchstabensalat mit Tipps
  - Flockenzähler (Schätzspiel)
  - Einfrieren! – Stopptanz mit Musik
  - Weihnachts-Bingo mit Zettel und Stift
  - Wahr oder gelogen?, Emoji-Filmrätsel, Activity
- **Punktetafel** für 2–4 Teams mit „Team ist dran“-Anzeige, gilt für alle Spiele; Vollbild-Knopf für den Beamer.
- **Hintergrundmusik** zum Ein- und Ausschalten (unten rechts): Stille Nacht, Jingle Bells, We Wish You a Merry Christmas – live im Browser gespielt, mit Lautstärkeregler.
- **Wichtel-Auslosung** – Namen eingeben, jedes Kind sieht geheim, wen es beschenkt.

Alles steckt in einer einzigen Datei (`index.html`) – kein Build, keine Abhängigkeiten.

## Veröffentlichen mit GitHub Pages

1. Auf GitHub ein neues Repository anlegen (hier: `WeihnachtskinoWKSV`, öffentlich).
2. `index.html`, `README.md` und `.nojekyll` hochladen („Add file → Upload files“).
3. **Settings → Pages → Source: Deploy from a branch**, Branch `main`, Ordner `/ (root)` → Speichern.
4. Nach ein bis zwei Minuten ist die Seite erreichbar unter
   https://jubitwo.github.io/WeihnachtskinoWKSV/
   Diesen Link an die Kolleginnen und Kollegen weiterleiten.

## Filme ergänzen oder ändern

In `index.html` steht oben im Skript die Liste `FILMS`. Ein Eintrag sieht so aus:

```js
{t:"Filmtitel", y:2026, src:"ARD", k:"Märchen", age:6, g:["gs","mit"],
 from:"2026-12-10", until:"2027-01-13", ok:true,
 url:"https://www.ardmediathek.de/video/…",
 d:"Kurze Beschreibung."}
```

- `src`: `ARD`, `ZDF` oder `KiKA` (bei KiKA mit `via:"ARD"` oder `via:"ZDF"` angeben, in welcher Mediathek gesucht wird)
- `g`: Zielgruppen – `gs` (Grundschule & Kl. 5/6), `mit` (Kl. 7–10), `koll` (Kollegium)
- `from` / `until`: Abrufzeitraum (optional); `ok:true` = Verfügbarkeit geprüft
- `url`: direkter Link (optional). Ohne `url` öffnet der Button die Suche in der Mediathek – das funktioniert auch dann, wenn sich die Adresse eines Films ändert.

Fragen für Quiz und „Wahr oder gelogen?“ stehen in `QUIZ` und `TF`, die Activity-Begriffe in `WORDS`, die übrigen Spielinhalte in `WHEEL`, `TABU`, `SALAT`, `BINGO`, `POSES` und `ORN`.

## Hinweise

- Stand der Filmrecherche: 26. November 2026. Mediatheken ändern Abrufzeiten – Links vor der Stunde kurz testen.
- Mediatheken sind für den privaten Abruf gedacht. Im eigenen Klassenverband im Unterricht gilt das Zeigen meist als unproblematisch; für Vorführungen vor mehreren Klassen, Eltern oder Gästen ist in der Regel eine Vorführlizenz nötig. Im Zweifel beim Kreismedienzentrum nachfragen.
- Punktestand und Wichtelnamen werden nur lokal im Browser gespeichert.
