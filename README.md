# Orbitwacht

Mobile-Spiel (Web/PWA): Du bedienst eine schwere Planetenkanone von der Oberfläche aus. Bedrohungen werden angekündigt, du analysierst sie, lädst die passende Munition in der richtigen Reihenfolge und stellst Azimut, Elevation und Mündungsgeschwindigkeit so ein, dass die Wurfparabel sie abfängt.

## Spielen und installieren

- **Online:** https://bronkokulitschka.github.io/orbitwacht/
- **Als App:** Im Hauptmenü auf „App installieren“ tippen (Android/Chrome: Installationsdialog; iPhone: Safari → Teilen → Zum Home-Bildschirm). Danach läuft das Spiel im Vollbild und offline.
- **Lokal:** `index.html` im Browser öffnen. Kein Build-Schritt, keine Abhängigkeiten.

## Dateien

- `index.html` – das komplette Spiel
- `manifest.webmanifest`, `sw.js`, `icon-*.png` – Installierbarkeit und Offline-Betrieb. Bei Änderungen am Spiel `VERSION` in `sw.js` erhöhen.
- `docs/konzept.md` – Spielkonzept v2 (Oberflächenansicht)
- `docs/konzept-v1.md`, `v1/index.html` – altes Konzept und alter Prototyp (Draufsicht auf den Orbit), spielbar unter https://bronkokulitschka.github.io/orbitwacht/v1/
