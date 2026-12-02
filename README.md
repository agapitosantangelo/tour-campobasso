# Campobasso on foot · Walking tour of Campobasso

A 14-stop walking tour of Campobasso's old town (1.7 km), for international students.
Live page: https://agapitosantangelo.github.io/tour-campobasso/

- `index.html` — map (MapLibre + OpenFreeMap) with the route, stop cards and live GPS position
  (the position never leaves the device). "Start the tour" turns on a compass arrow that follows the
  walking route to the next stop; the walker confirms each arrival. Languages: en (default), it, es, fr, de (`?lang=`).
  A final quiz (10 of the 14 questions in `data/quiz.json`, 8 correct to win) unlocks when all stops are
  completed and ends with a prize screen to show to the organisers; `?quiz` opens it for a preview.
- `locandina.html?lang=xx` — printable A3 poster; `locandina-xx.pdf` are the printed versions.
- `data/stops.json` — stop coordinates, address, texts, key facts, what to look for and links, in five languages; `data/route.geojson` — walking route
  (shortest path on OpenStreetMap ways); `data/credits.json` — photo authors and licences.

Photos: Wikimedia Commons (CC BY-SA / CC BY / public domain, see `data/credits.json`), except three images
supplied by the tour organiser (marked `supplied` in `data/credits.json`), which are not freely licensed.
Map data © OpenStreetMap contributors.
