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
| **Pult** (unten) | Bedrohungskarten mit Analyse, Feuerleitrechner, Regler für Azimut, Elevation und Mündungsgeschwindigkeit, Munitionsvorrat, Magazin mit vier Plätzen, Anzeige der Aufschaltung und Feuer. |

## Kernschleife (eine Bedrohung)

1. **Warnung.** Alarm, Peilung und Zeit bis zum Einschlag (60 bis 95 s). Auf der Karte steht nur die Radarsignatur, z. B. „starkes Echo unter Gasschweif".
2. **Analyse (3 s).** Klärt Art und Schichten auf, z. B. „Eis 32 t › Metall 41 t". Es läuft immer nur eine Analyse.
3. **Geschütz einstellen.** Azimut, Elevation und Mündungsgeschwindigkeit von Hand. Der Feuerleitrechner zeigt laufend den Fehlabstand am besten Abfangpunkt, wo das Ziel liegt (links/rechts, höher/tiefer), Abfanghöhe, Flugzeit und Streuung.
4. **Aufschaltung.** Liegt der Fehlabstand in der Toleranz (120 m), ist das Ziel analysiert und mit der eingestellten v₀ erreichbar, schaltet der Rechner automatisch auf. Er führt das Geschütz nun selbst nach. Die Regler sind gesperrt. Die Aufschaltung hält 14 s.
5. **Laden unter Druck.** Erst jetzt lassen sich Geschosse laden, in der Reihenfolge, in der sie fliegen sollen (2 bis 2,5 s je Geschoss, 4 Plätze). Läuft die Aufschaltung ab, wird das Magazin entladen und die Analyse geht verloren. Es geht wieder bei Schritt 2 los. Das zwingt dazu, die Munitionsfolge schon während des Einstellens im Kopf zu planen.
6. **Feuern.** Von Hand. Die Salve fliegt mit 0,25 s Abstand. Ob sie wirkt, hängt allein an der Munitionswahl. Reicht eine Salve nicht, kann man in der Restzeit nachladen oder später neu aufschalten.

Während eine Aufschaltung läuft, kann man schon die nächste Bedrohung analysieren. „Freigeben" beendet sie von Hand (Magazin wird entladen, die Analyse bleibt).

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

## Bedrohungen und Schichten

Jede Bedrohung besteht aus einer oder mehreren Schichten. Geschosse wirken immer auf die äußerste. Ist sie abgetragen, kommt die nächste zum Vorschein.

| Schicht | Penetrator | Sprengkopf | Splitter | Thermit | EMP |
|---|---|---|---|---|---|
| Metall | −25 t | prallt ab | prallt ab | −8 t | – |
| Geröll | geht durch | zerlegt (1 Teil je 20 t) | −5 t | – | – |
| Eis | −10 t | zerlegt (1 Teil je 25 t) | −5 t | −30 t | – |
| Wolke | −1 Teil | −2 Teile | −3 Teile | −1 (Eis −3) | – |
| Schild | geschluckt | geschluckt | geschluckt | geschluckt | 2,5 s offen |
| Rumpf | zerstört | zerstört | zerstört | zerstört | – |
| Panzerrumpf | −1 von 2 | prallt ab | prallt ab | prallt ab | – |

| Bedrohung | Radarsignatur | Schichten | Gute Antwort |
|---|---|---|---|
| Eisenmeteorit | starkes, scharfes Echo | Metall 40–75 t | 2–3 Penetratoren |
| Geröllbrocken | breites, diffuses Echo | Geröll 60–100 t | Sprengkopf, dann Splitter |
| Eiskomet | schwaches Echo mit Gasschweif | Eis 50–90 t | 2–3 Thermit |
| Schwarm | viele kleine Echos | Wolke 6–12 Teile | Splitter |
| Angriffsdrohne | aktive Abstrahlung | Schild › Rumpf | EMP, dann ein Treffer in derselben Salve |
| **Eispanzer-Meteorit** (Hybrid) | starkes Echo unter Gasschweif | Eis 25–45 t › Metall 30–55 t | Thermit, dann Penetratoren (oft 2 Salven) |
| **Panzerdrohne** (Hybrid) | aktive Abstrahlung, hartes Echo | Schild › Panzerrumpf (2 Treffer) | EMP, Penetrator, Penetrator |
| **Geleitschwarm** (Hybrid) | viele Echos um ein starkes Echo | Wolke 4–8 › Metall 25–45 t | Splitter, dann Penetratoren |
| **Schuttkomet** (Hybrid) | diffuses Echo mit Gasschweif | Geröll 40–60 t › Eis 30–55 t | Sprengkopf, Splitter, dann Thermit |

Unter 8 t verglüht eine Schicht. **Schaden an der Stadt** (100 Punkte Struktur) ist die Summe aller Schichten: Metall 0,6 je Tonne, Geröll und Eis 0,4 je Tonne, Wolkenteile 3 (Eis 2), Rumpf 30, Panzerrumpf 40. Hybride bringen mehr Punkte.

## Wellen und Steigerung

1. Ein Eisenmeteorit (Lernwelle mit Spielhilfe)
2. Geröllbrocken oder Eiskomet
3. Zwei Bedrohungen, darunter Schwarm oder Drohne
4. und weiter: zwei bis vier Bedrohungen aus verschiedenen Richtungen, versetzt um 16 bis 26 s. Die Zusammensetzung wird jedes Mal neu gewürfelt. Der Anteil der Hybride steigt von 25 % auf bis zu 60 %, die Warnzeit sinkt.

Der Vorrat wird pro Welle passend zur Zusammensetzung aufgefüllt, mit wenig Reserve. Ungenutzte Geschosse bringen Punkte (Effizienz).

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

Enthalten: Himmelsblick, Bahnprofil, Pult, fünf Geschosse, fünf Bedrohungen, Analyse, Aufschaltung, Magazin, Schichten und Hybride, Wellen 1 bis 5 und gemischte Wellen danach, Hauptmenü, Anleitung mit Wirkungstabelle, Einstellungen, Installation als App.

Offen für später: Radarspur mit Unsicherheit, die mit der Beobachtungszeit schrumpft. Luftreibung und Wind. Ausweichende Drohnen. Mehrere Geschütze im Verbund. Rohrverschleiß und Überhitzung. Kampagne mit Städten und Forschung.
