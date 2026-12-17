# Orbitwacht – Kurzkonzept

Arbeitstitel. Ein Mobile-Spiel, in dem du deinen Heimatplaneten mit einer Planetenkanone verteidigst. Du gewinnst nicht durch schnelles Zielen, sondern durch Verständnis von Gravitation, Bahnen und Impuls.

## Kernloop

1. **Welle kommt:** Asteroiden (später auch Schiffe) fliegen von außen ein und werden vom Planeten angezogen.
2. **Zielen:** Winkel und Tempo über Regler einstellen, eine gepunktete Vorschau zeigt die gekrümmte Flugbahn.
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
| **Zweikörper-Effekte** | Der kreisende Mond lenkt Bahnen ab (Swing-by) und fängt Brocken ab. |

## Steuerung (Touch)

- Unten ein Bedienfeld: Regler für **Winkel** (0–359°, 0° = oben, im Uhrzeigersinn) und **Tempo**, je mit −/+ Tasten für Feineinstellung (gedrückt halten wiederholt).
- Großer **Feuer**-Button. Er ist gesperrt, wenn die Energie nicht reicht.
- Die Flugbahnvorschau aktualisiert sich live beim Einstellen, darunter stehen Tempo, Bahnbereich (fällt zurück, Orbit, Flucht) und Energiekosten.
- Die Kamera ist nah am Planeten. Angreifer außerhalb des Bildes werden als Pfeile am Rand angezeigt (rot = schwer).

## Progression

- **Wellen:** mehr Angreifer, höherer Anteil schwerer Brocken, schnellere Anflüge.
- **Upgrades nach jeder Welle (1 aus 3):** größerer Kondensator, schwerere Granaten (mehr Impuls, aber teurer), längere Bahnvorschau, Atmosphärenschild, Reparatur.
- **Später denkbar:**
  - Neue Angreifer: Schiffe mit Triebwerken, die gegensteuern; Kometen auf stark elliptischen Bahnen; Schwärme.
  - Neue Werkzeuge: Orbitalminen, Gravitationsanker, Satelliten-Relais, Planetenrotation, die Geschossen Schwung mitgibt.
  - Sonnensysteme als Kampagne mit unterschiedlicher Gravitation, Planetengröße und mehreren Monden.
  - Ein „Labor“-Modus, der die Physik erklärt und Formeln einblendet.

## Prototyp (Stand jetzt)

Enthält: Gravitation von Planet und Mond, Steuerung über Winkel- und Tempo-Regler mit Feuer-Button und Live-Vorschau, Energiekosten ½mv², Impulsübertrag mit Ablenken und Zerbrechen, Einschlagsschaden, Wellen und Upgrades. Läuft im Handy-Browser, ohne Build-Schritt.
