# SORA-Helper

Web-App, die auf der Anfahrt zum Einsatz die Angaben für den [SORA](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/specific-category-civil-drones/specific-operations-risk-assessment-sora)-Papierbogen sammelt.

**App öffnen:** https://sb-511.github.io/SORA-Helper/ – läuft im Browser (Handy oder PC), ohne Installation und ohne Anmeldung.

> Hilfsmittel zur Vorbereitung, keine amtliche Auskunft. Maßgeblich sind dipul/DFS, die Lage vor Ort
> und die Entscheidung von Pilot bzw. Flugleiter.

## Funktionen

### 📍 Einsatzort festlegen
- Adresse suchen, Punkt auf der Karte antippen oder Marker ziehen
- eigener Standort per GPS-Button
- Koordinaten direkt ins Suchfeld: Dezimalgrad, Grad/Min/Sek, Grad + Dezimalminuten, [UTMREF/MGRS](https://de.wikipedia.org/wiki/UTM-Referenzsystem)
- Vorschlag schon beim Tippen: wie die Koordinate verstanden wird, mit UTMREF-Gegenprobe
- Genauigkeit der Eingabe (± m); bei ungenauen Eingaben wird der mögliche Bereich auf der Karte eingezeichnet
- Schutz vor Tippfehlern: Hinweis bei vertauschter Breite/Länge und bei unvollständigem UTMREF

### 🗺️ Karte
- Grundkarte [BKG TopPlusOpen](https://gdz.bkg.bund.de/index.php/default/webdienste/topplusopen-produkte.html) (farbig oder grau), dazu [dipul](https://www.dipul.de/homepage/de/)-Geozonen als Overlay
- 1-km-Nahbereich als gestrichelter Kreis um den Einsatzort
- Vollbild-Button

### 📋 SORA-Übersicht (Reihenfolge wie Papierbogen)
- Datum/Uhrzeit, Straße, PLZ/Ort, Landkreis
- Koordinaten (Dezimalgrad + UTMREF) zur Kontrolle
- Flugverbotszone ja/nein/Nahbereich, Flugplatz ≤ 1,5 km
- Niederschlag, Wind, Sichtflug, Tageszeit, Temperatur, KP-Index als Ampel
- nächstgelegenes METAR
- „›“ an jeder Zeile springt zu den Details
- „Alles als Text kopieren“

### 🚫 Luftraum & Geozonen (dipul)
- Luftraumzonen bis 5 km: Kontrollzonen, Flugbeschränkungsgebiete, temporäre Einschränkungen
- Hängegleiter- und Modellflugplätze im Umkreis von 500 m
- Entfernung und Richtung zu jeder Zone; rot = Einsatzort liegt drin, gelb = unter 1 km
- Ober- und Untergrenzen; Hinweis „gilt erst ab … m über Grund“
- Boden-Geozonen bis 1 km (Verkehrswege, sensible Objekte), ohne Wohngebiete und Naturschutz
- max. Flughöhe am Ort in ft MSL
- Link ins [dipul Map-Tool](https://maptool-dipul.dfs.de/) an genau dieser Stelle

### ✈️ Flugplätze & Flugverkehr
- die 3 nächsten Flugplätze laut dipul mit Entfernung und Richtungspfeil
- jeder Flugplatz anklickbar → dipul Map-Tool an seiner Position
- Link zu Live-Luftverkehr (ADS-B, [adsb.fi](https://adsb.fi/)) für den Einsatzort

### 🌦️ Wetter & KP
- Tabelle: jetzt + nächste 3 Stunden
- Wind in 10 / 80 / 120 / 180 m, Böen, Niederschlag, Temperatur, Sicht, Wetterlage, [KP-Index](https://de.wikipedia.org/wiki/Kp-Index)
- Drohne wählbar (Standard: DJI M400 / M350 RTK; außerdem Matrice 4T/4E, Mavic 3T, Mini 5 Pro, Mini 3 Pro, Lito X1, Neo, Spark, Yuneec H520)
- Ampel nach den offiziellen Grenzwerten der gewählten Drohne (Wind, Temperatur, Regen je nach Wasserschutz)
- Sonnenuntergang und Ende der bürgerlichen Dämmerung
- Flughöhe wählbar (50 / 120 / 300 m) – Wind und Wolkenbewertung passen sich an

### 📡 METAR
- [Was ist ein METAR?](https://de.wikipedia.org/wiki/METAR)
- die 3 nächsten Stationen mit Entfernung, Richtung und Alter der Meldung
- kritische Gruppen gelb/rot eingefärbt (Wind, Sicht, Wetter, Wolken)
- Wolkenuntergrenze bewertet gegen Startplatzhöhe + gewählte Flughöhe
- Klartext jeder Gruppe per Hover bzw. Antippen

### 🧭 Koordinaten & Höhe
- UTMREF und Dezimalgrad mit Kopier-Button
- Geländehöhe in m und ft MSL
- Uhrzeit lokal und UTC

## 🔗 Datenquellen
- [dipul/DFS](https://www.dipul.de/homepage/de/) – Geozonen, Flugplätze
- [Open-Meteo](https://open-meteo.com/) – Wetter, Geländehöhe
- [NOAA SWPC](https://www.spaceweather.gov/products/planetary-k-index) – KP-Index
- [metar.vatsim.net](https://metar.vatsim.net/) – METAR (Spiegel der echten Meldungen)
- [OpenStreetMap/Nominatim](https://nominatim.openstreetmap.org/) – Adressen
- [BKG TopPlusOpen](https://gdz.bkg.bund.de/index.php/default/webdienste/topplusopen-produkte.html) – Karte

## 🔧 Pflege
Grenzwerte stehen im `CONFIG`-Block in `index.html`. Entwicklung im Zweig `dev`, freigegebene Stände
gehen nach `main` – GitHub Pages veröffentlicht `main` nach ein bis zwei Minuten.
