# Fitness-Check Klasse 6

**Status:** live auf https://fhe86.github.io/fitness/ (Repo Fhe86/fitness), Einsatz 16.12.2026

Eine Doppelstunde mit Note für den Block "Fitness und Kraft" (Halbjahresplan Sport 6). Ca. 10 Schüler, 5 Duos, 6 Stationen à 4 Punkte = 24 Punkte, Notenschlüssel MSUSH. Nur einfache Geräte: Matten, Hallenlinien, Stoppuhr, für das Abschlussspiel Kästen, Medizinbälle, Softball, Hütchen.

| Station | Test | Punkte ab 4 / 3 / 2 (darunter 1) |
|---|---|---|
| 1 Liegestütz | Anzahl in 30 s | 14 / 10 / 6 |
| 2 Sit-ups | Anzahl in 30 s | 24 / 19 / 14 |
| 3 Seitsprung über eine Hallenlinie (hin und zurück = 1) | Anzahl in 30 s | 32 / 26 / 20 |
| 4 Hampelmann (Klatschen über dem Kopf zählt) | Anzahl in 30 s | 38 / 32 / 25 |
| 5 Hockstrecksprung (Klatschen über dem Kopf zählt) | Anzahl in 30 s | 24 / 20 / 15 |
| 6 Pendellauf 4 × 9 m (Volleyballfeld-Breite) | s, Lehrer stoppt | 10,8 / 11,5 / 12,3 |

Eigene Richtwerte für 12-jährige Jungen, keine amtliche Tabelle. 0 Punkte nur bei Verweigerung ("x").

Stationskarten seit 16.12.2026 mit Bildern, Zeile "1 Wdh. =" und Punkte-Treppe (Layout wie Fitness 8).

## Seiten (Reiter)

| Datei | Reiter |
|---|---|
| `index.html` | Stunde: Ablauf 90 min (Ketten-Fangen, Proberunde, Test 12 min, Burgball) |
| `halle.html` | Halle: Aufbauplan Zirkel und Burgball |
| `stationskarten.html` | Stationen: 6 Karten, druckbar 2 pro A4 |
| `timer.html` | Timer: Probe (10 s) und Test (A 30 / Tausch 15 / B 30 / Weiter 45 s), Ton |
| `bewertung.html` | Bewertung: 10 Zeilen (erweiterbar bis 16), rechnet Punkte und Note, speichert nur im Browser; leer als A4 quer druckbar |
| `laufzettel.html` | Laufzettel pro Duo, 2 pro A4 (verlinkt aus Stunde und Stationen) |

## Bauen

- `python3 quellen/build.py` erzeugt alle Seiten außer `timer.html` und `style.css`. Stationen und Richtwerte nur dort ändern.
- `style.css` und `fonts/` stammen von der Fußball-Seite, `fitness.css` (erzeugt) setzt die Sportfarbe.
- Icons: `/opt/homebrew/bin/python3.13 quellen/make_icons.py` (braucht Pillow).
- Veröffentlichen: im Ordner `git add -A && git commit && git push`. `notes/` (Vorschaubilder) bleibt lokal.

## Nach dem Einsatz

- Richtwerte prüfen: Wie viele Schüler lagen in welcher Punktstufe? Grenzen in `build.py` anpassen.
- Timing prüfen: Reichen 45 s zum Eintragen und Weitergehen?
