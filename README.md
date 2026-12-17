# Orbitwacht

Mobile-Spiel (Web/PWA): Verteidige deinen Heimatplaneten mit einer Planetenkanone. Gravitation von Planet, Mond und Brocken, Atmosphärenbremsung, Orbit- und Fluchtgeschwindigkeit, ½mv² und Impulserhaltung bestimmen jeden Schuss.

## Spielen und installieren

- **Online:** https://bronkokulitschka.github.io/orbitwacht/
- **Als App:** Im Hauptmenü auf „App installieren“ tippen (Android/Chrome: Installationsdialog; iPhone: Safari → Teilen → Zum Home-Bildschirm). Danach läuft das Spiel im Vollbild und offline.
- **Lokal:** `index.html` im Browser öffnen. Kein Build-Schritt, keine Abhängigkeiten.

## Dateien

- `index.html` – das komplette Spiel
- `manifest.webmanifest`, `sw.js`, `icon-*.png` – Installierbarkeit und Offline-Betrieb. Bei Änderungen am Spiel `VERSION` in `sw.js` erhöhen.
- `docs/konzept.md` – Spielkonzept
