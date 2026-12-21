# Klavierakkorde

Nachschlagewerk für Klavierakkorde in allen Umkehrungen, mit Notenbild und Tastatur.
Läuft als Web-App auf dem iPhone, nach dem ersten Öffnen auch offline.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die App selbst |
| `vexflow-bravura.js` | Notensatz-Bibliothek VexFlow 4.2.5 (MIT-Lizenz, siehe `VEXFLOW-LICENSE.txt`) |
| `manifest.webmanifest` | Name, Symbol und Vollbild-Einstellung der App |
| `sw.js` | Speichert die App für den Offline-Betrieb |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App-Symbole |

## Auf GitHub Pages bereitstellen

1. **ZIP entpacken:** In der Dateien-App auf die ZIP-Datei tippen. Es entsteht ein Ordner mit den Dateien.
2. **Repository anlegen:** Auf github.com anmelden, oben rechts **+ → New repository**.
   Name zum Beispiel `klavierakkorde`, Sichtbarkeit **Public**, dann **Create repository**.
3. **Dateien hochladen:** Im neuen Repository auf **uploading an existing file** tippen
   (oder **Add file → Upload files**). Alle Dateien aus dem Ordner auswählen, nicht den Ordner selbst.
   Unten **Commit changes** tippen.
   Falls GitHub auf dem iPhone keinen Upload anbietet: in Safari über das **aA**-Menü
   **Desktop-Website anfordern** wählen.
4. **Pages einschalten:** **Settings → Pages**. Bei **Source** „Deploy from a branch“ wählen,
   Branch **main**, Ordner **/ (root)**, dann **Save**.
   Nach kurzer Zeit erscheint oben die Adresse, etwa `https://DEINNAME.github.io/klavierakkorde/`.
5. **Auf den Home-Bildschirm:** Die Adresse in Safari öffnen, **Teilen → Zum Home-Bildschirm**,
   „Als Web-App öffnen“ eingeschaltet lassen, **Hinzufügen**.
6. Die App einmal mit Internet öffnen. Danach läuft sie auch ohne Verbindung.

## Hinweise

- GitHub Pages ist mit einem kostenlosen Konto nur für **öffentliche** Repositories verfügbar.
  Jeder mit der Adresse kann die App öffnen. Sie enthält keine persönlichen Daten.
- **Änderungen einspielen:** Geänderte Dateien hochladen und in `sw.js` die Zeile
  `const CACHE = 'klavierakkorde-v1';` auf `v2`, `v3` … erhöhen.
  Die App zeigt die neue Fassung ab dem übernächsten Öffnen.
