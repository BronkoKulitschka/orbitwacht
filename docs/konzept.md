# Orbitwacht – Kurzkonzept

Arbeitstitel. Ein Mobile-Spiel, in dem du deinen Heimatplaneten mit einer Planetenkanone verteidigst. Du gewinnst nicht durch schnelles Zielen, sondern durch Verständnis von Gravitation, Bahnen und Impuls.

## Kernloop

1. **Welle kommt:** Asteroiden (später auch Schiffe) fliegen von außen ein und werden vom Planeten angezogen.
2. **Zielen:** Durch Ziehen Winkel und Tempo einstellen, eine gepunktete Vorschau zeigt die gekrümmte Flugbahn. Geschossen wird per Feuer-Button.
3. **Schießen:** Jeder Schuss kostet Energie aus einem Kondensator, der sich langsam auflädt.
4. **Wirkung:** Kleine Brocken zerbrechen, große werden nur abgelenkt.
5. **Welle geschafft:** Du wählst 1 von 3 Upgrades, dann kommt die nächste, härtere Welle.

## Physik im Gameplay

| Prinzip | Wie es ins Spiel eingeht |
|---|---|
| **Gravitation (1/r²)** | Planet und Mond ziehen Geschosse und Angreifer an. Kein Schuss fliegt gerade, man muss vorhalten und Kurven nutzen. |
| **Orbit- und Fluchtgeschwindigkeit** | Unter v_Orbit fällt die Granate zurück, darüber kreist sie und wirkt als Mine, über v_Flucht verlässt sie das System. Die Anzeige beim Zielen sagt, in welchem Bereich du bist. |
| **Kinetische Energie ½mv²** | Energiekosten steigen quadratisch mit der Geschwindigkeit. Doppelt so schnell heißt viermal so teuer. Langsame, clevere Bögen sparen Energie. |
| **Impulserhaltung** | Treffer sind inelastische Stöße. Ein schwerer Brocken (Masse 20) zerbricht nicht, bekommt aber ein Δv. Früh und quer zur Flugbahn getroffen, verfehlt er den Planeten. |
| **Bruchschwelle** | Brocken zerbrechen, wenn der übertragene Impuls größer als ein Vielfaches ihrer Masse ist. Mittlere Brocken teilen sich in zwei Hälften mit eigenen Bahnen. |
| **Einschlagsenergie** | Schaden am Planeten = kinetische Energie des Brockens beim Aufprall. Schnelle, schwere Brocken sind am gefährlichsten. |
| **Gravitation der Brocken** | Mittlere und schwere Brocken ziehen selbst (GM = m·150, geglättet). Sie lenken Granaten und andere Brocken ab. Ein Schuss knapp an einem schweren Brocken vorbei kann in ihn hineinkurven. |
| **Zweikörper-Effekte** | Der kreisende Mond lenkt Bahnen ab (Swing-by) und fängt Brocken ab. |

## Steuerung (Touch)

- **Zielen durch Ziehen** wie bei einer Schleuder: Die Gegenrichtung des Zugs gibt den Winkel vor, die Länge das Tempo. Beim Ziehen läuft die Zeit in Zeitlupe.
- Das Ziel bleibt nach dem Loslassen stehen. Geschossen wird nur mit dem **Feuer**-Button, also kann man mehrmals mit derselben Einstellung feuern.
- Die Flugbahnvorschau zeigt live die gekrümmte Bahn. Unten stehen Winkel, Tempo, Bahnbereich (fällt zurück, Orbit, Flucht) und Energiekosten.
- Angreifer außerhalb des Bildes zeigen Pfeile am Rand mit Ankunftszeit und Abstand (rot = schwer, lila ↩ = Rückkehrer).
- **Hilfslinien der Brocken:** Gestrichelte Bahn für 15 s im Voraus, inklusive Mond und gegenseitiger Anziehung, mit einem Punkt pro Sekunde. Rot mit X: Diese Bahn schlägt auf dem Planeten ein. Beige: verfehlt.
- **Schussvorschau mit Zeitmarken:** kleine Punkte alle 0,25 s, große jede volle Sekunde. Liegen ein großer Schusspunkt und ein Brockenpunkt mit gleicher Sekunde aufeinander, trifft der Schuss. Ein pulsierender Ring zeigt den vorhergesagten Treffer.
- Dynamischer Zoom: Die Kamera fährt bis 1,5× raus, wenn schwere Brocken, Rückkehrer oder bald ankommende Ziele knapp außerhalb sind.

## Ziele außerhalb des Bildes

- **Fluchtgeschwindigkeit** (Bahnenergie > 0) beim Verlassen des Bildes: abgewehrt, mit kurzem Hinweis am Rand.
- **Gebundene Bahn:** Die Periapsis rp = h²/(GM·(1+e)) entscheidet. Liegt sie sicher über dem Planeten, zählt der Brocken als „sichere Umlaufbahn“. Sonst kehrt er als Gefahr zurück und bleibt als ↩-Pfeil sichtbar.

## Menüs

- Hauptmenü mit Spielen, Anleitung und Einstellungen (Ton, Vibration, Spieltempo Ruhig/Normal/Schnell), Rekord.
- Pause-Taste im Spiel (Weiter, Neu starten, Hauptmenü). Das Spiel pausiert automatisch, wenn die App in den Hintergrund geht.

## Progression

- **Wellen:** mehr Angreifer, höherer Anteil schwerer Brocken, schnellere Anflüge.
- **Upgrades nach jeder Welle (1 aus 3):** größerer Kondensator, schwerere Granaten (mehr Impuls, aber teurer), längere Bahnvorschau, Atmosphärenschild, Reparatur.
- **Später denkbar:**
  - Neue Angreifer: Schiffe mit Triebwerken, die gegensteuern; Kometen auf stark elliptischen Bahnen; Schwärme.
  - Neue Werkzeuge: Orbitalminen, Gravitationsanker, Satelliten-Relais, Planetenrotation, die Geschossen Schwung mitgibt.
  - Sonnensysteme als Kampagne mit unterschiedlicher Gravitation, Planetengröße und mehreren Monden.
  - Ein „Labor“-Modus, der die Physik erklärt und Formeln einblendet.

## Prototyp (Stand jetzt)

Enthält: Gravitation von Planet und Mond, Zielen per Ziehen, Schießen per Feuer-Button, Live-Vorschau, Energiekosten ½mv², Impulsübertrag mit Ablenken und Zerbrechen, Einschlagsschaden, Wellen und Upgrades. Läuft im Handy-Browser, ohne Build-Schritt.
