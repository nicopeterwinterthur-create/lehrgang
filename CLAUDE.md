# Bit & Blende — Projektkonventionen

Lehrgang Informatik × Fotografie für Pablo als installierbare Web-App.
Statisches HTML/CSS/vanilla-JS in `index.html`, kein Build-Tool.
Live über GitHub Pages: https://nicopeterwinterthur-create.github.io/lehrgang/
(Push auf `main` → live nach 1–2 Minuten).

## Wichtigste Regel: Fortschritt erhalten

Pablos Fortschritt liegt im `localStorage` (`LKEY = "bit-und-blende-v2"`).
`LKEY` nie ändern, Aufgaben in `W[…].tasks` nur hinten anhängen, nie umsortieren
oder löschen. Details: `.claude/skills/lektion-erstellen/SKILL.md`.

## Skills in diesem Repository

- `lektion-erstellen` – Kursstandard, Datenmodell und Fortschrittsregeln. Bei jeder
  inhaltlichen Änderung verwenden.
- `webapp-testing` – Playwright-Tests der App (Routen, Mobilansicht, Fortschritt).
- `frontend-design` – bei Änderungen an Optik und Layout.
- `xlsx` – Excel-Vorlagen und Musterlösungen zu den Excel-Lektionen erstellen.

## Optik

«Dunkelkammer & Film»: Hopper-Grün (#5A6E48) als Leitfarbe, Ocker für Licht,
heller Hintergrund, gebrochenes Weiss (#EEF0E5) auf dunklen Flächen.
Schriften: Outfit (Titel), Figtree (Text, Zahlen), DM Mono nur für Formeln und Excel.

## Sprache

Inhalte, Commits und PR-Texte auf Deutsch (Schweiz, ss statt ß).

Die Skills `frontend-design`, `webapp-testing` und `xlsx` stammen aus https://github.com/anthropics/skills (Commit e4bb5d9, Apache-2.0, siehe jeweilige LICENSE.txt).
