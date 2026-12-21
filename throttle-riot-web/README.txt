THROTTLE RIOT - Gang War prototype (browser build)

Play locally
  The game must be served over http (opening index.html straight from disk will not load the models).
  In this folder run:   python3 -m http.server 8000
  then open            http://localhost:8000

Upload to itch.io
  1. Create a new project, Kind of project: HTML.
  2. Upload this zip and tick "This file will be played in the browser".
  3. Embed options: set the viewport to 1280 x 720, tick "Mobile friendly" (orientation: Landscape)
     and "Fullscreen button".

Upload to Netlify
  Drag this folder (unzipped) onto app.netlify.com/drop.

Files
  index.html          the game
  vendor/three/       three.js r158 (MIT licence, see vendor/three/LICENSE)
  assets/             textures, skies and models

Credits
  Textures, skies, props, rocks and weapons: Poly Haven (CC0).
  Rider characters: Mixamo (Adobe). Fine to use inside your game; for release, download your own
  copies with a free Adobe account. Do not redistribute them as standalone files.
  Fonts: Rajdhani and Barlow from Google Fonts (loaded online; the game falls back to system fonts offline).
  Bikes, trees and the city are generated in code.
