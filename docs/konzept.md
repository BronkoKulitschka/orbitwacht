# Orbitwacht – Konzept v2: Die Batterie

Stand: Dezember 2026. Das alte Konzept (Draufsicht auf Planet und Orbit) liegt in [konzept-v1.md](konzept-v1.md), der alte Prototyp unter `v1/`.

## Vision in einem Satz

Du bedienst eine schwere Planetenkanone am Boden. Eine Bedrohung ist angekündigt, und du hast eine Minute, um herauszufinden, was da kommt, die richtige Munition in der richtigen Reihenfolge zu laden und das Geschütz so einzustellen, dass die Ladung im richtigen Moment am richtigen Ort ist.

Das Spiel ist kein Reaktionstest. Die Spannung kommt aus Vorbereitung, Abwägung und Physik: Du gewinnst durch die richtige Entscheidung vor dem Schuss, nicht durch schnelle Finger.

Inspiration (nur Mechanik und Perspektive): Bedienpult-Simulationen mit Blick von der Oberfläche in den Himmel und einer Reihe von Schritten, die alle stimmen müssen. Optik, Namen, Bedrohungen und Inhalte sind eigenständig.

## Design-Säulen

1. **Lesen, dann handeln.** Jede Bedrohung hat eine Signatur. Wer sie liest, wählt die richtige Munition. Wer rät, verschwendet Vorrat und Zeit.
2. **Die Munition ist das Rätsel.** Es gibt kein bestes Geschoss. Jede Bedrohung verlangt eine bestimmte Art, eine bestimmte Anzahl und oft eine bestimmte Reihenfolge.
3. **Echte Ballistik.** Azimut, Elevation und Treibladung (Mündungsgeschwindigkeit) bestimmen eine echte Wurfparabel mit g = 9,81 m/s². Der Feuerleitrechner sagt dir, wie weit du daneben liegst, aber nicht, wie du es korrigierst.
4. **Rechtzeitig bereit.** Das Geschütz schwenkt nur mit endlicher Geschwindigkeit, Laden dauert. Kommen zwei Bedrohungen aus verschiedenen Richtungen, ist die Reihenfolge eine Entscheidung.
5. **Haptik wie an einem echten Pult.** Jeder Regler rastet hörbar und fühlbar ein, das Laden rumpelt, der Schuss schlägt durch. Große Tasten, eindeutige Zustände, kein Fummeln.

## Perspektive und Bildschirm (Hochformat)

| Bereich | Inhalt |
|---|---|
| **Himmelsblick** (oben, ca. 45 %) | Blick vom Geschützstand in den Himmel, ca. 70° breit, mittig auf die aktuelle Rohrrichtung. Kompassband oben, Elevationsleiter am Rand, Fadenkreuz des Rohrs. Bedrohungen erscheinen als glühende Punkte mit Schweif, außerhalb des Blickfelds als Randpfeil mit Peilung. Die geplante Geschossbahn ist als Punktspur in den Himmel projiziert, der Abfangpunkt als Ring. Ziehen im Himmel schwenkt das Geschütz (fein). |
| **Bahnprofil** (Mitte) | Seitenansicht: Entfernung gegen Höhe. Bahn der gewählten Bedrohung mit Zeitmarken, die Parabel deines Schusses, der Abfangpunkt mit Zünderradius. Hier sieht man, ob man hoch und früh oder tief und spät abfängt. |
| **Pult** (unten) | Bedrohungskarten mit Analyse, Feuerleitrechner, Regler für Azimut, Elevation und Mündungsgeschwindigkeit, Munitionsvorrat, Magazin mit vier Plätzen, Lösung halten und Feuer. |

## Kernschleife (eine Bedrohung)

1. **Warnung.** Alarm, Peilung und ungefähre Zeit bis zum Einschlag (60 bis 90 s). Auf der Karte steht nur die Radarsignatur, z. B. „starkes, scharfes Echo".
2. **Analyse (3 s).** Klärt Art und Masse auf. Es kann immer nur eine Bedrohung gleichzeitig analysiert werden. Man kann auch ohne Analyse schießen, wenn man der Signatur vertraut.
3. **Munition planen.** Geschosse ins Magazin laden, in der Reihenfolge, in der sie fliegen sollen. Jedes Geschoss braucht 2 bis 2,5 s zum Laden. Der Vorrat pro Welle ist knapp.
4. **Geschütz einstellen.** Azimut, Elevation und Mündungsgeschwindigkeit. Der Feuerleitrechner zeigt laufend:
   - **Fehlabstand** am bestmöglichen Abfangpunkt, aufgeteilt in Seite (links/rechts) und Höhe (über/unter der Bahn),
   - **Feuerzeitpunkt** („Feuer in 14,2 s"), Flugzeit, Abfanghöhe,
   - **Streuung** (wächst mit der Flugzeit),
   - ob das Geschütz bis dahin **bereit** ist (Schwenken plus Laden).
5. **Lösung halten und feuern.** Ergibt die Einstellung eine Lösung (Fehlabstand im Zünderradius), kann der Spieler sie festhalten. Das Geschütz führt dann 15 s lang selbst nach, und jeder Schuss in dieser Zeit trifft, sofern das Ziel in Reichweite der eingestellten v₀ ist. Danach geht die Lösung verloren, und es muss neu eingestellt werden. Ein Griff an die Regler oder ein Zielwechsel gibt sie sofort auf. So bleibt das Einstellen die eigentliche Arbeit, das Timing ist kein Reaktionstest, und mehrere Ziele lassen sich nacheinander abarbeiten: einstellen, halten, feuern, nachladen, nächstes Ziel. Die Feuer-Taste zeigt jederzeit, wie weit ein Schuss jetzt danebenginge. Bei gehaltener Lösung wartet sie, bis das Rohr ausgerichtet ist.
6. **Wirkung.** Der Annäherungszünder löst aus, wenn das Geschoss nah genug am Ziel ist (Zünderradius je Munition). Danach wird neu bewertet: Was ist übrig? Reicht eine zweite Salve?

### Die eigentliche Abwägung beim Einstellen

Bei fast jeder Kombination aus Elevation und Geschwindigkeit gibt es einen Punkt, an dem sich Parabel und Bedrohungsbahn kreuzen. Die Frage ist, welcher Punkt gut ist:

- **Hoch und früh abfangen:** lange Flugzeit, also große Streuung. Dafür bleibt Zeit für eine zweite Salve, und Trümmer verglühen.
- **Tief und spät abfangen:** präzise. Unter 3 km Höhe regnen Reste aber zur Hälfte trotzdem auf die Stadt, und es gibt keine zweite Chance.
- **Seitliche Bahn:** Die meisten Bedrohungen fliegen nicht genau auf das Geschütz zu. Der richtige Azimut ist dann nicht die aktuelle Peilung, sondern die Peilung des Abfangpunkts (Vorhalt).

## Munition

| Geschoss | Zünderradius | Ladezeit | Idee |
|---|---|---|---|
| **Penetrator** | 150 m | 2,5 s | Wolframkern, durchschlägt dichtes Material. Zerstört festes Metall Stück für Stück. |
| **Sprengkopf** | 220 m | 2,0 s | Hochexplosiv. Zerlegt lose oder spröde Körper in eine Trümmerwolke. |
| **Splitter** | 320 m | 2,0 s | Großer Splitterkegel. Räumt Wolken und Schwärme, gegen Massives nutzlos. |
| **Thermit** | 170 m | 2,0 s | Brandladung. Schmilzt Eis in Massen, frisst sich langsam durch Metall. |
| **EMP** | 380 m | 2,0 s | Elektromagnetischer Puls. Richtet keinen Schaden an, schaltet aber Schilde für 2,5 s ab. |

## Bedrohungen

| Bedrohung | Radarsignatur | Verhalten | Gute Antwort |
|---|---|---|---|
| **Eisenmeteorit** (40 bis 75 t) | starkes, scharfes Echo | Penetrator −25 t, Thermit −8 t, alles andere prallt ab | 2 bis 3 Penetratoren |
| **Geröllbrocken** (60 bis 100 t) | breites, diffuses Echo | Sprengkopf zerlegt ihn in eine Wolke (1 Teil je 20 t). Penetrator geht glatt durch. Splitter −5 t | Sprengkopf, dann Splitter |
| **Eiskomet** (50 bis 90 t) | schwaches Echo, Gasschweif | Thermit −30 t. Sprengkopf zerlegt ihn (1 Teil je 25 t). Penetrator −10 t | 2 bis 3 Thermit |
| **Schwarm** (6 bis 12 Teile) | viele kleine Echos | ist bereits eine Wolke | Splitter (−3 je Treffer), Sprengkopf (−2) |
| **Angriffsdrohne** | aktive Abstrahlung | Schild schluckt alles. EMP öffnet ihn für 2,5 s, dann zerstört jeder Treffer | EMP, dann Penetrator oder Splitter in derselben Salve |

In Wolken gilt: Splitter −3 Teile, Sprengkopf −2, Penetrator −1, Thermit −3 bei Eis, sonst −1. Unter 8 t verglüht ein Körper in der Atmosphäre.

**Schaden an der Stadt** (100 Punkte Struktur): festes Metall 0,6 je Tonne, Geröll und Eis 0,4 je Tonne, Wolken und Schwärme 3 je Teil (Eis 2), Drohne 30.

Damit ergeben sich echte Planungsfragen: Bei 72 t Metall reichen zwei Penetratoren nicht, drei schon. Bei 90 t Geröll braucht man nach dem Sprengkopf fünf Teile zu räumen, also zwei Splitter. Eine Drohne verlangt EMP vorne in der Salve, sonst ist alles verschwendet.

## Wellen und Steigerung

1. Ein Eisenmeteorit (lange Warnzeit, Lernwelle)
2. Ein Geröllbrocken
3. Ein Eiskomet
4. Ein Schwarm
5. Eine Angriffsdrohne
6. und weiter: zwei bis vier gemischte Bedrohungen aus verschiedenen Richtungen, versetzt um 15 bis 25 s, kürzere Warnzeiten, knapperer Vorrat

Der Vorrat wird pro Welle aufgefüllt. Ungenutzte Geschosse bringen Punkte (Effizienz).

## Physik

- Einheiten in Metern und Sekunden, g = 9,81 m/s², keine Luftreibung im Prototyp.
- Bedrohungen fliegen auf einer geraden, schrägen Bahn mit konstanter Geschwindigkeit von einem Eintrittspunkt (25 bis 30 km entfernt, 18 bis 22 km hoch) zu einem Einschlagpunkt im Stadtgebiet (bis 3 km vom Geschütz).
- Geschosse fliegen ballistisch (Wurfparabel) mit zufälliger Streuung von 0,12° und 0,4 % Geschwindigkeit.
- Geschütz: Azimut 0 bis 360°, Elevation 5 bis 85°, Mündungsgeschwindigkeit 400 bis 1400 m/s. Schwenken 12°/s seitlich und 8°/s in der Höhe.
- Feuerleitrechner: sucht für die aktuelle Einstellung den Feuerzeitpunkt mit dem kleinsten Abstand zwischen Geschoss und Bedrohung. Er berücksichtigt, wann das Geschütz frühestens bereit ist und wann die Bedrohung einschlägt.

## Haptik und Gestaltung

- Kurze Vibration bei jedem Rasterschritt, längere beim Laden, ein harter Stoß beim Schuss, ein Doppelpuls, wenn der Fehlabstand in den Zünderradius fällt („Lösung").
- Halten der Tasten wiederholt mit steigendem Tempo. Ziehen im Himmel stellt fein nach.
- Töne: tiefer Wumms beim Schuss, metallisches Klacken beim Laden, Alarmton bei neuer Warnung.
- Farben: Bernstein für das Geschütz und eigene Bahnen, Cyan für Rechner und Lösung, Rot für Bedrohungen. Große Ziffern in den Anzeigen, nichts unter 11 px.
- Zeitraffer ×3, wenn man fertig ist und warten muss. Er endet automatisch bei neuer Warnung.

## Prototyp v2: Umfang

Enthalten: Himmelsblick, Bahnprofil, Pult, fünf Geschosse, fünf Bedrohungen, Analyse, Magazin, Lösung halten, Wellen 1 bis 5 und gemischte Wellen danach, Hauptmenü, Anleitung mit Wirkungstabelle, Einstellungen, Installation als App.

Offen für später: Radarspur mit Unsicherheit, die mit der Beobachtungszeit schrumpft. Luftreibung und Wind. Ausweichende Drohnen. Mehrere Geschütze im Verbund. Rohrverschleiß und Überhitzung. Kampagne mit Städten und Forschung.
