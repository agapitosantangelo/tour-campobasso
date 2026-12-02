# Campobasso a piedi · Walking tour of Campobasso

A 14-stop walking tour of Campobasso's old town (1.7 km), for international students.
Live page: https://agapitosantangelo.github.io/tour-campobasso/

- `index.html` — map (MapLibre + OpenFreeMap) with the route, stop cards and live GPS position
  (the position never leaves the device). "Start the tour" turns on a compass arrow that follows the
  walking route to the next stop; the walker confirms each arrival. Languages: it, en, es, fr, de (`?lang=`).
- `locandina.html?lang=xx` — printable A3 poster; `locandina-xx.pdf` are the printed versions.
- `data/stops.json` — stop coordinates, address, texts, key facts, what to look for and links, in five languages; `data/route.geojson` — walking route
  (shortest path on OpenStreetMap ways); `data/credits.json` — photo authors and licences.

Photos: Wikimedia Commons (CC BY-SA / CC BY / public domain, see `data/credits.json`).
Map data © OpenStreetMap contributors.
