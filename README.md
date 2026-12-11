# Living Miniature World · Angels Knoll, Downtown Los Angeles

Walk a living miniature of Downtown Los Angeles around the Angels Knoll site, in the browser. Nothing to install.

**Open:** https://rayyang200421-netizen.github.io/living-world-web-demo/

- On a phone or tablet the page loads the **phone version** (a smaller map around Angels Knoll, touch controls).
- On a computer it loads the **full version** (the whole round map, mouse and keyboard).
- Direct links: `phone/` and `full/`.

The game starts in English. Switch to Chinese with **中文** at the top right (on phones: **Menu**).

Research prototype: residents and their stories are fictional; the Angels Knoll building is the team's concept design (R11), not built.

## Versions

- **2026-12-11**: fix: Theo, an outreach worker, no longer starts inside the planter by the community table, where he shook all day; anyone pushed out of something solid for more than 0.75 s is now moved onto free ground nearby.
- **2026-12-10**: the game itself (101, the residents, traffic, the plaza, shops, community, the language switch) replaces the web tour; English loading page that starts by itself; phone version with the small map.
- **2026-12-06**: web tour, map of 2026-12-04 (commit `0b8c176`).
- **2026-12-03**: first web tour (commit `c69a6b6`).

## Data credits

- Map data © OpenStreetMap contributors, available under the Open Database License (ODbL): https://www.openstreetmap.org/copyright
- Buildings: LARIAC, County of Los Angeles (Pictometry, EagleView).
- Street centrelines and kerbs: City of Los Angeles.
- Elevation: USGS 3D Elevation Program (3DEP) lidar, 2023.
- Angels Knoll R11: team concept design, not built.

## Software

Made with Godot Engine (https://godotengine.org), MIT license. Engine and third-party license texts: `full/LICENSES.txt`; font license (Noto Sans SC, SIL OFL): `full/OFL.txt`.
This repository holds only the exported web builds; the project source, research data and working files are not part of it.
