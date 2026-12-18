# Orbitwacht – Konzept v2: Die Batterie

Stand: Dezember 2026. Das alte Konzept (Draufsicht auf Planet und Orbit) liegt in [konzept-v1.md](konzept-v1.md), der alte Prototyp unter `v1/`.

## Vision in einem Satz

Du bedienst eine schwere Planetenkanone am Boden. Eine Bedrohung ist angekündigt. Der Feuerleitrechner zielt, aber seine Lösung hält nur kurz. In dieser Zeit musst du herausfinden, was da kommt, die richtige Munition in der richtigen Reihenfolge laden und den Moment wählen, in dem die Geschosse ihre volle Wirkung entfalten.

Das Spiel ist kein Zielspiel. Die Spannung kommt aus Zeitdruck, Abwägung und Physik: Du gewinnst durch die richtige Munition und den richtigen Moment.

Inspiration (nur Mechanik und Perspektive): Bedienpult-Simulationen mit Blick von der Oberfläche in den Himmel und einer Reihe von Schritten, die alle stimmen müssen. Optik, Namen, Bedrohungen und Inhalte sind eigenständig.

## Design-Säulen

1. **Lesen, dann handeln.** Jede Bedrohung hat eine Signatur. Wer sie liest, wählt die richtige Munition. Wer rät, verschwendet Vorrat und Zeit.
2. **Die Munition ist das Rätsel.** Es gibt kein bestes Geschoss. Jede Bedrohung verlangt eine bestimmte Art, eine bestimmte Anzahl und oft eine bestimmte Reihenfolge.
3. **Echte Ballistik.** Treibladung und Schussmoment bestimmen Wurfparabel, Abfanghöhe, Aufprallgeschwindigkeit und Streuung (g = 9,81 m/s²). Davon hängt ab, wie gut jedes Geschoss wirkt.
4. **Begrenzte Lösung.** Aufschalten, Rechnen, Laden und Schwenken kosten Zeit, und eine Lösung hält nur 15 s. Kommen mehrere Bedrohungen, ist die Reihenfolge eine Entscheidung.
5. **Haptik wie an einem echten Pult.** Jeder Regler rastet hörbar und fühlbar ein, das Laden rumpelt, der Schuss schlägt durch. Große Tasten, eindeutige Zustände, kein Fummeln.

## Perspektive und Bildschirm (Hochformat)

| Bereich | Inhalt |
|---|---|
| **Himmelsblick** (oben, ca. 45 %) | Blick vom Geschützstand in den Himmel, ca. 70° breit, mittig auf die aktuelle Rohrrichtung. Kompassband oben, Elevationsleiter am Rand, Fadenkreuz des Rohrs. Bedrohungen erscheinen als glühende Punkte mit Schweif, außerhalb des Blickfelds als Randpfeil mit Peilung. Die geplante Geschossbahn ist als Punktspur in den Himmel projiziert, der Abfangpunkt als Ring. Tippen auf eine Bedrohung schaltet auf sie um. |
| **Bahnprofil** (Mitte) | Seitenansicht: Entfernung gegen Höhe. Bahn der gewählten Bedrohung mit Zeitmarken, die Parabel deines Schusses, der Abfangpunkt mit Zünderradius. Hier sieht man, ob man hoch und früh oder tief und spät abfängt. |
| **Pult** (unten) | Bedrohungskarten mit Analyse, Feuerleitrechner, Treibladung v₀, Taste „Lösung berechnen“ mit Restzeit, Munitionsvorrat, Magazin mit vier Plätzen, Feuer. |

## Kernschleife (eine Bedrohung)

1. **Warnung.** Alarm, Peilung und Zeit bis zum Einschlag (60 bis 95 s). Auf der Karte steht nur die Radarsignatur.
2. **Aufschaltung.** Der Feuerleitrechner schaltet automatisch auf die gewählte Bedrohung auf (2 s, im Arsenal bis 0,6 s verbesserbar).
3. **Feuerleitlösung per Taste.** Der Spieler wählt die Treibladung v₀ und lässt die Lösung berechnen (3 s). Danach führt der Rechner Azimut und Elevation selbst nach. Die Lösung hält 15 s. Danach ist sie verloren, das Magazin wird entladen, und es muss neu gerechnet werden. Eine andere Treibladung verwirft die Lösung.
4. **Material analysieren (3 s).** Zeigt Art und Schichten. Kann schon während Aufschaltung und Berechnung laufen.
5. **Passende Geschosse laden.** Nur bei stehender Lösung, in der Reihenfolge, in der sie fliegen sollen (2 bis 2,5 s je Geschoss, 4 Plätze).
6. **Von Hand feuern, im richtigen Moment.** Der Rechner zeigt, was ein Schuss jetzt bedeuten würde: Abfanghöhe, Flugzeit, Aufprallgeschwindigkeit, Streuung. Die Wirkung der Geschosse hängt von genau diesen Werten ab (Wirkungsfenster).

Der Druck entsteht doppelt. In den 15 s der Lösung muss die richtige Munition in der richtigen Anzahl und Reihenfolge geladen sein. Und der Schuss muss in einem Moment fallen, in dem die Geschosse ihre volle Wirkung entfalten.

### Wirkungsfenster

| Geschoss | Hängt ab von | Volle Wirkung | Schwach |
|---|---|---|---|
| Penetrator | Aufprallgeschwindigkeit | ab 1500 m/s | unter 700 m/s keine, Panzer erst ab 1100 m/s |
| Thermit | Abfanghöhe (Brennzeit) | über 12 km | 30 % bei 3 km |
| Splitter | Flugzeit (Kegel weitet sich) | bis 10 s: −3 Teile | über 18 s: −1 Teil |
| Sprengkopf | Abfanghöhe | zerlegt immer, über 10 km verglühen bis 40 % der Bruchstücke | – |
| EMP | Salvenfolge | Schild 2,5 s offen | – |

Dazu kommt die Streuung (0,16° und 0,5 % v₀), die mit der Flugzeit wächst. Früh schießen heißt hoch abfangen, aber ungenauer und mit weniger Aufprallgeschwindigkeit. Spät schießen ist präzise und schnell, doch unter 3 km fallen Reste auf die Stadt. Gemischte Salven (z. B. Thermit und Penetrator gegen den Eispanzer-Meteoriten) haben widersprüchliche Fenster. Genau das ist die Entscheidung.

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

Der Vorrat wird pro Welle passend zur Zusammensetzung aufgefüllt, mit wenig Reserve (das Munitionslager im Arsenal legt etwas drauf). Ungenutzte Geschosse bringen Punkte und Credits (Effizienz).

## Ökonomie und Arsenal (Upgrades)

Jede Partie ist ein Durchlauf: Upgrades gelten bis zum Verlust der Stadt und starten dann wieder bei null. Das macht jede Welle zu einer kleinen Investitionsentscheidung.

### Credits verdienen

| Quelle | Credits |
|---|---|
| Abschuss Eisenmeteorit, Geröllbrocken, Eiskomet | 50 |
| Abschuss Schwarm, Angriffsdrohne | 60 |
| Abschuss Hybrid | 90 |
| Höhenbonus | +2 je km Abfanghöhe über 3 km (Abfang in 15 km: +24) |
| Abfang unter 3 km | Belohnung halbiert |
| Wellenprämie | 20 + 5 × Welle |
| Restmunition | 3 je ungenutztes Geschoss |
| Stadt unversehrt | 30 |

Das Geld kommt überwiegend aus Abschüssen. Der Höhenbonus belohnt gute Feuerleitarbeit, die Restmunition sparsames Laden. Richtwerte: Welle 1 bringt etwa 150 Credits, ab Welle 4 etwa 300 bis 500.

### Das Arsenal

Nach jeder abgewehrten Welle öffnet sich das Arsenal: oben die Abrechnung und der Kontostand, darunter die Upgrades in drei Gruppen. Auf dem Handy sind die Gruppen Reiter (mit Zähler, wie viele man sich gerade leisten kann), am PC stehen sie als drei Spalten nebeneinander. Jede Karte zeigt Stufe, aktuellen und nächsten Wert und den Preis auf einer großen Kauftaste. Käufe lassen sich bis zum Start der nächsten Welle zurücknehmen.

| Gruppe | Upgrade | Stufen (Grundwert › Ausbau) | Preise |
|---|---|---|---|
| Feuerleitrechner | Zielerfassung (Aufschaltzeit) | 2 › 1,5 › 1 › 0,6 s | 80 / 160 / 280 |
| Feuerleitrechner | Rechenkern (Rechenzeit der Lösung) | 3 › 2,2 › 1,5 › 0,9 s | 90 / 180 / 320 |
| Feuerleitrechner | Lösungsspeicher (Haltezeit der Lösung) | 15 › 19 › 23 › 28 s | 100 / 200 / 340 |
| Feuerleitrechner | Spektrometer (Analysezeit) | 3 › 2 › 1,2 › 0,6 s | 60 / 130 / 240 |
| Geschütz | Ladeautomat (Ladezeit) | 100 › 85 › 72 › 60 % | 110 / 220 / 380 |
| Geschütz | Richtantrieb (Schwenktempo) | 12 › 16 › 20 › 24 °/s | 70 / 150 / 260 |
| Geschütz | Rohrstabilisierung (Streuung) | 100 › 80 › 62 › 45 % | 120 / 240 / 400 |
| Geschütz | Verstärkte Treibladung (höchste v₀) | 1400 › 1550 › 1700 › 1850 m/s | 100 / 210 / 360 |
| Geschütz | Magazinerweiterung | 4 › 5 › 6 Plätze | 260 / 520 |
| Versorgung | Annäherungszünder (Zünderradius) | +0 › +15 › +30 % | 120 / 260 |
| Versorgung | Munitionslager (Vorrat je Welle) | +0 › +1 › +2 › +3 je Sorte | 80 / 170 / 300 |
| Versorgung | Stadt reparieren | +20 % Struktur | 50, jedes Mal +30 |

Designabsicht: Die Rechner-Upgrades kaufen Zeit in der 15-s-Lösung, die Geschütz-Upgrades verschieben die Wirkungsfenster (mehr v₀ und weniger Streuung machen hohe Abfänge mit Penetratoren möglich), die Versorgung verzeiht Fehler. Alles voll auszubauen kostet rund 6500 Credits, also etwa 15 bis 20 Wellen. Es gibt keine beste Reihenfolge, nur eine, die zum eigenen Spielstil passt.

### Haptik im Arsenal

- Credits zählen beim Öffnen hörbar hoch, beim Kauf zählt der Kontostand herunter.
- Kauftaste wie eine echte Taste: Druckweg, kurzer Tastimpuls beim Antippen, beim Kauf Klacken plus Glockenton und Doppelvibration. Die Karte leuchtet in ihrer Gruppenfarbe auf, die neue Stufe springt ein.
- Zu wenig Geld: Karte und Kontostand schütteln sich, tiefer Doppelton, dreifacher Vibrationspuls.
- Gold für alles, was mit Geld zu tun hat (Kontostand, leistbare Kauftasten, Credits im HUD und bei jedem Abschuss). Unbezahlbare Tasten bleiben dunkel, ausgebaute zeigen MAX.
- Tastatur: Enter startet die nächste Welle, Z oder ⌫ nimmt den letzten Kauf zurück.

## Physik

- Einheiten in Metern und Sekunden, g = 9,81 m/s², keine Luftreibung im Prototyp.
- Bedrohungen fliegen auf einer geraden, schrägen Bahn mit konstanter Geschwindigkeit von einem Eintrittspunkt (19 bis 28 km entfernt, 21 bis 29 km hoch) zu einem Einschlagpunkt im Stadtgebiet (bis 3 km vom Geschütz).
- Geschosse fliegen ballistisch (Wurfparabel) mit zufälliger Streuung von 0,16° und 0,5 % Geschwindigkeit.
- Geschütz: Azimut 0 bis 360°, Elevation 5 bis 85°, Mündungsgeschwindigkeit 400 bis 1400 m/s. Schwenken 12°/s seitlich und 8°/s in der Höhe.
- Feuerleitrechner: löst für die gewählte v₀ die flache Bahn zum frühesten Treffpunkt eines Sofortschusses und führt Azimut und Elevation 20-mal pro Sekunde nach.

## Haptik und Gestaltung

- Kurze Vibration bei jedem Rasterschritt, längere beim Laden, ein harter Stoß beim Schuss, ein Doppelpuls, wenn die Lösung steht, ein Warnpuls, wenn sie verloren geht.
- Halten der Treibladungstasten wiederholt mit steigendem Tempo.
- Töne: tiefer Wumms beim Schuss, metallisches Klacken beim Laden, Alarmton bei neuer Warnung.
- Farben: Bernstein für das Geschütz und eigene Bahnen, Cyan für Rechner und Lösung, Rot für Bedrohungen. Große Ziffern in den Anzeigen, nichts unter 11 px.
- Zeitraffer ×3, wenn man fertig ist und warten muss. Er endet automatisch bei neuer Warnung.

## Prototyp v2: Umfang

Enthalten: Himmelsblick, Bahnprofil, Pult, fünf Geschosse, fünf Bedrohungen, Aufschaltung, Lösung mit Haltezeit, Analyse, Magazin, Wirkungsfenster, Schichten und Hybride, Lernwellen 1 bis 3 und gewürfelte Wellen danach, Hauptmenü, Anleitung mit Wirkungstabelle, Einstellungen, Installation als App, Credits pro Abschuss und Arsenal mit zwölf Upgrades zwischen den Wellen.

Offen für später: Radarspur mit Unsicherheit, die mit der Beobachtungszeit schrumpft. Luftreibung und Wind. Ausweichende Drohnen. Mehrere Geschütze im Verbund. Rohrverschleiß und Überhitzung. Kampagne mit Städten und dauerhafter Forschung über mehrere Partien. Mehrfachaufschaltung als spätes Rechner-Upgrade.
