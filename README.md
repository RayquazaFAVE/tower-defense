# Spike Chimp Defense

A lightweight, browser-based tower-defense prototype. The first milestone is the tower placement engine, using the **Spike Chimp** as its test tower.

## Run it
Open `index.html` in a modern browser. There are no dependencies, build tools, or install steps.

## Current placement features
- Grid-snapped tower placement.
- Placement validation against the path, board edges, and existing towers.
- Live placement preview with valid/invalid tile coloring and attack-range preview.
- Cash cost and placed-tower count.
- Placement mode can be cancelled and reselected.

## Next engine milestones
1. Add enemies following the path.
2. Add tower targeting and attack behavior.
3. Move tower definitions into data so new tower types can be added without changing placement logic.
