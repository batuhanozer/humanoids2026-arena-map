# Humanoids 2026 Arena Map

Interactive 3D, task-by-task map of the arena for the **IEEE Humanoids 2026 Loco-Manipulation Challenge**.

Live: https://humanoids2026.polydesign3d.com

- Three trials: Loco-Manipulation, Manipulation and Mobility, each with its route, target regions and task order.
- The four unscored demonstration tasks (tote moving, drawers and cabinets, object pick and place, hand drill) under Overview.
- Every task shows its location in the arena and key dimensions measured from the CAD model (heights above the floor, step sizes, clearances).
- 3D and top-down views; works on phones.

## Source data

Geometry comes from `CAD-Files/LocoManipulationTestbed.dae` in the
[official competition repository](https://github.com/peterso/ieee-humanoids-2026-loco-manipulation-challenge)
(SketchUp export, 22 October 2026). The organisers note it is not the final version: tasks stay the same, dimensions and layout may change.
The model was simplified to about 150k triangles and stored as a base64-encoded GLB in `arena.json`.

Target regions, start/end circles, crates and routes are not part of the CAD model; they are placed approximately from the drawings in the rules document.

This is an unofficial reference and is not affiliated with the competition organisers.

## Running locally

It is a static page with no build step:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

three.js is loaded from jsDelivr.
