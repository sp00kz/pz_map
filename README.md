# Project Zomboid — Interactive Map

Static, dynamic map viewer for Project Zomboid (Build 42). Isometric in-game tiles
are streamed live from map.projectzomboid.com's CDN; this site hosts only the
viewer plus our loot-classified building overlays.

## Features
- Vanilla Knox County + 44 mod maps (every render the PZ map CDN hosts), each toggleable and composited at its world location.
- Buildings colored by loot type (parsed from the game's room/loot data), filterable via the legend, hoverable for room details.
- Town/city name labels, live cursor coordinates.

Just static files — open `index.html`, or host on GitHub Pages (Settings → Pages → deploy from branch root).
