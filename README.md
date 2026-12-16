# SORA-Helper

Web-App, die auf der Anfahrt zum Einsatz die Angaben für den SORA-Papierbogen sammelt.

**App öffnen:** https://sb-511.github.io/SORA-Helper/ – läuft im Browser (Handy oder PC), ohne Installation und ohne Anmeldung.

> **Privates Projekt** – kein offizielles Werkzeug einer Organisation oder Drohnenstaffel.
> Hilfsmittel zur Vorbereitung, keine amtliche Auskunft. Maßgeblich sind dipul/DFS, die Lage vor Ort
> und die Entscheidung von Pilot bzw. Flugleiter.

## Funktionen

### Einsatzort festlegen
- Adresse suchen, Punkt auf der Karte antippen oder Marker ziehen
- eigener Standort per GPS-Button (mit Genauigkeit)
- Koordinaten direkt ins Suchfeld: Dezimalgrad, Grad/Min/Sek, Grad + Dezimalminuten, UTMREF/MGRS
- Vorschlag schon beim Tippen: wie die Koordinate verstanden wird, mit UTMREF-Gegenprobe
- Genauigkeit der Eingabe (± m); bei ungenauen Eingaben wird der mögliche Bereich auf der Karte eingezeichnet
- Schutz vor Tippfehlern: Hinweis bei vertauschter Breite/Länge und bei unvollständigem UTMREF
- letzter Einsatzort bleibt nach dem Neuladen erhalten

### Karte
- Grundkarte BKG TopPlusOpen (farbig oder grau), dazu dipul-Geozonen als Overlay
- 1-km-Nahbereich als gestrichelter Kreis um den Einsatzort
- Vollbild-Button (Android/PC echtes Vollbild, iPhone seitenfüllend)
- springt bei Ladeproblemen automatisch auf eine andere Karte bzw. Zoomstufe

### SORA-Übersicht (Reihenfolge wie Papierbogen)
- Datum/Uhrzeit, Straße, PLZ/Ort, Landkreis
- Koordinaten (Dezimalgrad + UTMREF) zur Kontrolle
- Flugverbotszone ja/nein/Nahbereich, Flugplatz ≤ 1,5 km
- Niederschlag, Wind, Sichtflug, Tageszeit, Temperatur, KP-Index als Ampel
- nächstgelegenes METAR
- „›“ an jeder Zeile springt zu den Details
- „Alles als Text kopieren“ (z. B. für Messenger oder Einsatzprotokoll)

### Luftraum & Geozonen (dipul)
- Luftraumzonen bis 5 km: Kontrollzonen, Flugbeschränkungsgebiete, temporäre Einschränkungen
- Hängegleiter- und Modellflugplätze im Umkreis von 500 m
- Entfernung und Richtung zu jeder Zone; rot = Einsatzort liegt drin, gelb = unter 1 km
- Ober- und Untergrenzen; Hinweis „gilt erst ab … m über Grund“ (z. B. CTR-Zonen 2–4)
- Boden-Geozonen bis 1 km (Verkehrswege, sensible Objekte), nur nach Entfernung sortiert; ohne Wohngebiete und Naturschutz
- max. Flughöhe am Ort in ft MSL
- Link ins dipul Map-Tool an genau dieser Stelle

### Flugplätze & Flugverkehr
- die 3 nächsten Flugplätze laut dipul mit Entfernung und Richtungspfeil
- jeder Flugplatz anklickbar → dipul Map-Tool an seiner Position
- Link zu Live-Luftverkehr (ADS-B, adsb.fi) für den Einsatzort

### Wetter & KP
- Tabelle: jetzt + nächste 3 Stunden
- Wind in 10 / 80 / 120 / 180 m, Böen, Niederschlag, Temperatur, Sicht, Wetterlage, KP-Index
- Ampel nach den offiziellen Grenzen von DJI M350 RTK / M400 (z. B. Wind 12 m/s, −20 bis 50 °C, IP55); unter 5 °C orange
- Sonnenuntergang und Ende der bürgerlichen Dämmerung
- Flughöhe wählbar (50 / 120 / 300 m) – Wind und Wolkenbewertung passen sich an

### METAR
- die 3 nächsten Stationen mit Entfernung, Richtung und Alter der Meldung
- kritische Gruppen gelb/rot eingefärbt (Wind, Sicht, Wetter, Wolken)
- Wolkenuntergrenze bewertet gegen Startplatzhöhe + gewählte Flughöhe
- Klartext jeder Gruppe per Hover bzw. Antippen

### Koordinaten & Höhe
- UTMREF und Dezimalgrad mit Kopier-Button
- Geländehöhe in m und ft MSL
- Uhrzeit lokal und UTC

### Robustheit
- jede Quelle lädt für sich; fällt eine aus, steht dort ein Hinweis statt falscher „alles frei“-Angaben
- dipul-Ausfall: Ersatzabfrage ohne genaue Entfernung, deutlich gekennzeichnet
- Funklöcher auf der Anfahrt verschlechtern die Karte nicht dauerhaft

## Datenquellen
dipul/DFS (Geozonen, Flugplätze) · Open-Meteo (Wetter, Geländehöhe) · NOAA SWPC (KP-Index) ·
metar.vatsim.net (METAR, Spiegel der echten Meldungen) · OpenStreetMap/Nominatim (Adressen) · BKG TopPlusOpen (Karte)

## Pflege
Grenzwerte stehen im `CONFIG`-Block in `index.html`. Entwicklung im Zweig `dev`, freigegebene Stände
gehen nach `main` – GitHub Pages veröffentlicht `main` nach ein bis zwei Minuten.
