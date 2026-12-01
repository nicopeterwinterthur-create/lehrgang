---
name: lektion-erstellen
description: Neue Lektionen, Wochen oder Module für den Lehrgang «Bit & Blende» (Informatik × Fotografie) erstellen oder bestehende überarbeiten. Verwenden, wenn in diesem Repository Inhalte in index.html ergänzt werden – Theorie- oder Excel-Lektionen, Aufgaben, Schaubilder, Experimente, Selbstchecks. Enthält den Kursstandard und die Regeln, damit Pablos gespeicherter Fortschritt bei Updates erhalten bleibt.
---

# Lektionen für «Bit & Blende» erstellen

Die ganze App steckt in `index.html` (statisch, kein Build). Inhalte sind Daten-Objekte,
die von einer gemeinsamen Darstellung gerendert werden. Neue Inhalte = neue Daten,
nicht neues Layout.

## 1. Fortschritt schützen (zuerst lesen)

Der Fortschritt liegt im `localStorage` des Geräts unter `LKEY = "bit-und-blende-v2"`.
Aufgaben-IDs entstehen aus Woche und Position: `w{Woche}-{Index}`.

- `LKEY` nie ändern.
- In `W[woche].tasks` Aufgaben **nur hinten anhängen**. Nie umsortieren, löschen oder
  dazwischen einfügen – sonst springen Häkchen auf andere Aufgaben.
- Eine Aufgabe, die wegfallen soll, umformulieren statt löschen.
- Wochennummern 1–20 und Modulnummern nie neu vergeben.
- Lektionsschlüssel in `LESSON` (`"w6-A"`, `"w6-B"`) bleiben stabil, weil Routen
  (`#theorie-w6-a`) daraus entstehen.

## 2. Wo was steht

| Objekt | Inhalt |
|---|---|
| `MODULES` | 4 Module: Name, Leitfrage, Wochen, Ziel, Präsentationsstufe |
| `W` | 20 Wochen: Titel, Fokus, optional Formel `m`, Aufgaben `tasks`, Journal-Frage `j` |
| `PARTS` | 8 Bausteine des Photography Calculators und ihre Woche |
| `LESSON` | Theorielektionen, Schlüssel `w{Woche}-A` (Lektion 1) und `w{Woche}-B` (Lektion 2) |
| `FIG` | Diagramme als SVG-Funktionen (Hilfen in `SV`) |
| `WID` | interaktive Experimente («Ausprobieren») |

Aufgabe: `["A"|"B"|"S", art, text]` – A = Lektion 1, B = Lektion 2, S = selbständig.
Arten: `theorie`, `foto`, `excel`, `word`, `ppt`, `praes`, `vertiefung`
(Vertiefungen zählen nicht für die Freischaltung).

Sobald es `LESSON["w6-A"]` gibt, erscheint in Woche 6 automatisch «Theorie öffnen».

## 3. Kursstandard für jede Lektion (45 Min.)

Reihenfolge fix:
1. **Kopf:** `title`, `q` (Leitfrage als echte Frage), `dur`, 3–4 `goals` («Pablo kann …», beobachtbar).
2. **Einstieg mit Phänomen:** Beobachtung, Bild oder Experiment. Nie mit einer Definition beginnen.
3. **3–4 Erklärteile:** je Schaubild → kurzer Text (max. ca. 150 Wörter) → `merk`.
4. **Mindestens ein `explore`** (Pablo verändert einen Wert und sieht die Wirkung).
5. **Jede Formel mit `calc`-Beispielrechnung** und echten Kamerawerten (24 MP, 14 Bit, 64 GB …).
6. **`praxis`:** Auftrag am Gerät oder mit eigenen Fotos.
7. **`deep`** («Genauer hingeschaut»): freiwillige Vertiefung.
8. **Sicherung:** 5–6 `quiz`-Fragen mit Erklärung `e`, `summary` (4 Punkte), `gloss`, `material`.

Excel-Lektionen zusätzlich: `sheet` (Ziel-Arbeitsblatt mit `f`-Formeln, Eingaben `c:"in"`,
Ergebnis `c:"out"`), `steps` (Schritt für Schritt), `fehler` (typische Fehler + Lösung).
Formeln mit `;` als Trennzeichen, deutsche Funktionsnamen (SUMME, RUNDEN, WENN …).

Sections: `{min:"7–20 Min. · Teil 1", title:"…", blocks:[…]}`. Die Minuten müssen
lückenlos bis zu `checkMin` aufgehen.

### Block-Typen
`["p",text]` (mit `**fett**`), `["h3",t]`, `["merk",t,eyebrow?]`, `["deep",titel,[absätze]]`,
`["praxis",eyebrow,[text|block]]`, `["formula",t]`, `["calc",[[label,wert]],eyebrow?]`,
`["table",kopf,zeilen]`, `["list",[…]]`, `["steps",[[titel,text]]]`, `["fehler",[[problem,lösung]]]`,
`["flow",[[klasse,titel,text]]]`, `["fig",FIG-name,titel,aussage,schmal?]`,
`["explore",titel,WID-name,hinweis?]`, `["figw",WID-name,titel,aussage]`,
`["sheet",{title,cols,rows,note}]`, `["rubric",zeilen]`.

## 4. Grafiken

- Farbcodes: Ocker (`--amber`) = Licht/Physik, Hopper-Grün (`--accent`) = Daten/Informatik,
  Grau = Geräteteile, Rot/Grün/Blau nur für Farbkanäle.
- Nur Klassen aus `.dg` verwenden, keine festen Farben (Ausnahme: echte Bildfarben).
  Helle Schrift auf dunklen Flächen in `--on-dark`, nie Reinweiss.
- Beschriftung direkt in der Grafik, Titel und Aussage in der Bildunterschrift.
- Echte Grössenordnungen; Vereinfachungen als solche benennen.
- `&` in SVG-Text als `&amp;` schreiben.
- Neue CSS-Klassen vorher mit `grep` auf Kollisionen prüfen. Kurze Namen sind schon belegt,
  z. B. `fr` (Filmstreifen im Kopf), `ferr` (Zeile in «Typische Fehler»), `row`, `num`.

## 5. Sprache

Schweizer Hochdeutsch (ss statt ß), Du-Form, kurze Sätze, aktive Verben.
Erst das Phänomen, dann der Fachbegriff. Fachbegriff beim ersten Auftreten **fett** und
in `gloss`. Jede Lektion verweist auf frühere und spätere Wochen (roter Faden).

## 6. Prüfen vor dem Push

1. Skript-Syntax: Inhalt zwischen `<script>` und `</script>` mit `node --check` prüfen.
2. Mit dem Skill `webapp-testing` (Playwright): jede neue Route `#theorie-w…` öffnen,
   keine Konsolenfehler, bei 390 px Breite kein horizontales Scrollen.
3. Fortschritt-Test: Häkchen setzen, Seite neu laden, Häkchen sind noch da.
4. `APP_VERSION` in `index.html` auf das heutige Datum setzen.

Auf `main` gepusht ist die Änderung nach 1–2 Minuten live (GitHub Pages).
