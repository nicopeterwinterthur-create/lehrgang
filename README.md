# Bit & Blende

Lehrgang Informatik × Fotografie als installierbare Web-App: in 20 Wochen zum eigenen
Photography Calculator in Excel.

**App:** https://nicopeterwinterthur-create.github.io/lehrgang/

## Installieren

- **iPhone / iPad:** Link in Safari öffnen → Teilen → «Zum Home-Bildschirm».
- **Android:** Link in Chrome öffnen → «Jetzt installieren» in der App oder Menü ⋮ → «App installieren».
- **Windows / Mac:** Link in Chrome oder Edge öffnen → Installations-Symbol in der Adresszeile.

Die App läuft danach mit eigenem Symbol und funktioniert auch offline.

## Aufbau

- `index.html` – die ganze App (Dashboard, Konzept, Lektionen), statisch, ohne Build.
- `manifest.webmanifest`, `icons/` – Installation als App, `icons/qr.png` QR-Code zur App.
- `sw.js` – Service Worker: zuerst Netzwerk, offline aus dem Cache.
- `.nojekyll` – GitHub Pages liefert die Dateien unverändert aus.

## Veröffentlichen (GitHub Pages)

Einmalig: Repository → Settings → Pages → «Deploy from a branch» → Branch `main`, Ordner `/ (root)` → Save.
Danach ist jede Änderung auf `main` nach 1–2 Minuten live.

## Updates und Fortschritt

- Neue Module: `index.html` ändern und auf `main` pushen. Die App lädt beim nächsten
  Öffnen mit Internet automatisch die neue Version.
- Der Fortschritt (Häkchen, Lernjournal, Selbsteinschätzung) liegt im `localStorage`
  des Geräts unter dem Schlüssel `bit-und-blende-v2`. Updates fassen ihn nicht an.
- **Damit der Fortschritt erhalten bleibt:**
  - Den Speicherschlüssel `LKEY` nie ändern.
  - Aufgaben-IDs entstehen aus Woche und Position (`w1-0`, `w1-1` …). Neue Aufgaben
    nur **hinten an eine Woche anhängen**, bestehende nicht umsortieren oder löschen.
  - Die App immer unter derselben Adresse betreiben (gleicher Benutzer, gleicher Repo-Name «lehrgang»).
- In der App gibt es «Fortschritt sichern» (JSON-Datei) und «Sicherung laden»,
  z. B. für einen Gerätewechsel.
