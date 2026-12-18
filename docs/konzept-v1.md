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

## Stand Dezember 2026: Taktik-Update

Inspiration für die Bedienung: das Gefühl, eine schwere Kanone bewusst zu bedienen (Ziel erfassen, Daten lesen, Munition wählen, laden, Bahn rechnen). Alle Namen, Grafiken und Regeln sind eigene.

**Weniger, größere Brocken.** Pro Welle 2 + 0,6·Welle Brocken mit Masse 12 bis 60. Jeder Treffer überträgt Impuls und senkt die Struktur. Ist sie bei 0, zerbricht der Brocken in 2 Teile (Eis in 3). Stücke unter Masse 6 zerfallen zu Staub.

**Materialien**

| Material | Dichte | Struktur je Masse | Typisch |
|---|---|---|---|
| Stein | mittel | 14 | Allrounder |
| Eis | gering (groß) | 8 | spröde, zerspringt in 3 Teile |
| Metall | hoch (klein) | 28 | kaum zu zerstören, besser ablenken |
| Geröll | mittel | 6 | Ringstücke |

**Geschosse** (Ladezeit, Energie ½mv²)

| Geschoss | Masse | v max | Wirkung |
|---|---|---|---|
| Kinetik | 1 | 150 | günstig, solider Impuls |
| Penetrator | 3 | 110 | viel Impuls, stark gegen Metall, ideal zum Ablenken |
| Sprengkopf | 1,5 | 130 | Druckwelle (Radius 24), stark gegen Stein und Eis |
| Zeitzünder | 1,2 | 140 | zerlegt sich nach 0,5 bis 10 s in 16 Splitter, stark gegen Ringe und Eis |

**Trümmerringe entstehen aus gesprengten Zielen.** Zerbricht ein Brocken, wird etwa ein Drittel seiner Masse zu Geröll (3 bis 14 Stücke). Die Stücke fliegen mit der Schwerpunktgeschwindigkeit plus Streuung (bis 22) weiter, der Gesamtimpuls bleibt erhalten. In der Ringzone (bis etwa 4 Planetenradien bzw. 45 um den Mond) dämpfen ständige Stöße zwischen den Trümmern die Abweichung von der Kreisbahn. Die Wolke flacht dann zu einem Ring ab. Vereinfacht wird das über eine Dämpfung zur lokalen Kreisgeschwindigkeit gerechnet, statt jeden Stoß einzeln zu simulieren. Kleine Trümmer bremst die dünne Exosphäre stärker (Bremsung ∝ Fläche/Masse), sodass Ringe über Minuten absinken. Damit Ringe möglich sind, fliegen Brocken mit Drehimpuls an (Ziel-Periapsis 0 bis 95): Etwa die Hälfte trifft, der Rest streift den Planeten. Simulation: Beim Zersprengen nahe dem Planeten bleiben rund 30 bis 40 % der Trümmer nach 30 s im Ring (Radius etwa 100 bis 150).

**Strategisches Zielen**
- Tippen erfasst ein Ziel: Material, Masse, Struktur, Einschlagszeit, volle 15-s-Bahn.
- Nach dem Loslassen baut der Bahnrechner die Flugbahn in etwa 0,8 s auf. Beim Ziehen gibt es nur eine 1-s-Schnellrechnung.
- Die Anzeige nennt die nächste Annäherung des Schusses an das Ziel oder die Trefferzeit.
- Zeitzünder: Der Zerlegungspunkt wird als Kreis angezeigt.
- Ladezeit pro Geschoss. Munitionswechsel lädt neu.

**Installierbar (PWA).** Manifest, Service Worker (Netz zuerst, offline aus Cache), Icons, Button „App installieren“ im Hauptmenü.

**Kanone fest auf dem Planeten.** Bisher startete jeder Schuss senkrecht von der Oberfläche. Ein senkrechter Schuss wird nur gebremst, aber nicht gekrümmt, deshalb war die Gravitation kaum zu sehen. Jetzt steht die Kanone an einem festen Punkt, der sich mit dem Planeten dreht (0,05 rad/s). Das Rohr schwenkt bis 80° zur Senkrechten, und die Bahngeschwindigkeit der Oberfläche kommt zum Schuss dazu. Flache Schüsse krümmen sich stark. Ziele auf der anderen Seite erreicht man nur über eine Bahn um den Planeten.

**Größerer Planet, vier Kanonen.** Planetenradius 90 statt 40 (GM angepasst, Orbit- und Fluchtgeschwindigkeit an der Oberfläche bleiben etwa 58 und 82). Mondbahn 380, Ringzone bis 2,8 R. Vier Kanonen stehen im Abstand von 90° und drehen sich mit dem Planeten. Antippen wählt eine Kanone. Jede behält ihr Ziel, ihre Munition und ihren Ladezustand, angezeigt als Ring (grün = geladen). Man kann also verschiedene Munition vorladen und schnell nacheinander feuern.

**Zielhilfen (Testphase).**
- **Abfangpunkt:** Der Bahnrechner sucht die Stelle, an der sich Schussbahn und Bahn des erfassten Brockens am nächsten kommen. Ohne erfasstes Ziel nimmt er den nächstgelegenen großen Brocken. Ein Fadenkreuz markiert sie, der Text sagt „Schuss x s zu früh/zu spät“ oder „Timing passt“. Ein gestrichelter Kreis zeigt, wo der Brocken ist, wenn der Schuss ankommt.
- **Feinjustierung:** Neigung ±0,5° und Tempo ±1 per Taste, gedrückt halten wiederholt.
- **Magnetisches Einrasten:** Nach dem Loslassen prüft der Rechner ±1,5° um die Zielrichtung. Gibt es dort eine Trefferlösung, rastet das Ziel mit Doppelklick und Vibration ein. Beim Feinjustieren rastet nichts ein.

**Weniger Zeitdruck (nach Test).** Statt vier gibt es zwei Kanonen auf gegenüberliegenden Seiten. Das deckt den ganzen Himmel ab, man wählt aber nur zwischen zwei. Zielmodus: Beim Ziehen, Feinjustieren oder Erfassen läuft die Zeit mit 20 %. Das hält bis 2 s nach der letzten Eingabe an und endet mit dem Schuss. Antippen eines Brockens wählt die nähere Kanone und richtet sie grob aus (Neigung mit der kleinsten Annäherung bei gleichem Tempo). Das Einrasten ist großzügiger: ±3° und Tempo ±3.
