LEONIDA EXPLORER — GTA VI FAN MAP TRACKER

Contents
- index.html: the map and discovery tracker
- manifest.json: iPhone home-screen app metadata
- sw.js: offline shell and viewed-map tile/data cache
- icon.svg and icon.png: app icons

Run locally
The app loads its map data and tiles from the Open GTA 6 Map public GitHub Pages site. It must be served over HTTP/HTTPS; opening index.html directly as a file will not work reliably.

iPhone install
1. Publish these files to an HTTPS website (GitHub Pages is one option).
2. Open the published URL in Safari on the iPhone.
3. Tap Share, then Add to Home Screen.
4. Launch Leonida Explorer from the new Home Screen icon.

Features
- Interactive Leonida map with day/night base tiles
- Search across names, categories, districts and descriptions
- Category-group and district filters
- Mark supported discoveries as found
- Overall completion percentage and district progress summary
- Progress saved locally in this browser/device
- Service worker caches the app shell and map tiles/data as viewed

Data source and attribution
Map data from Open GTA 6 Map by fbritoferreira and contributors:
https://github.com/fbritoferreira/gta6
Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0):
https://creativecommons.org/licenses/by/4.0/

This is an unofficial fan project and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft Auto and related names and artwork belong to their respective owners.
