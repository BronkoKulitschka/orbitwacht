# Assets

- `cannon.png` (optional): Pixel-Sprite-Sheet der Kanone. 6 Spalten × 4 Zeilen gleich großer Frames, transparenter Hintergrund.
  Zeile 1 Leerlauf, 2 Laden, 3 Schuss mit Rückstoß, 4 Schwenken. Die Kanone steht rechts unten, das Rohr zeigt nach links oben.
  Fehlt die Datei, zeichnet das Spiel die einfache Kanone.
- `projectiles.png`: Pixel-Sprite-Sheet der Geschosse (aus ChatGPT, auf 64-px-Frames verkleinert und zeilenweise zentriert). 4 Spalten (Flug-Loop) × 6 Zeilen quadratischer Frames
  (z. B. 1024 × 1536 px mit 256-px-Frames), transparenter Hintergrund, Geschossspitze zeigt nach rechts, Geschoss mittig im Frame.
  Zeilen: 1 Penetrator, 2 Sprengkopf, 3 Splitter, 4 Thermit, 5 EMP, 6 Mündungsfunke.
  Das Spiel dreht die Frames selbst in Flugrichtung und zeichnet die farbige Leuchtspur dazu.
  Fehlt die Datei oder passt das Raster nicht, nutzt das Spiel eingebaute Pixel-Platzhalter im selben Format.
