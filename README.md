# Humanoids 2026 Arena Map

Interactive 3D, task-by-task map of the arena for the **IEEE Humanoids 2026 Loco-Manipulation Challenge**.

Live: https://humanoids2026.polydesign3d.com

- Three trials (Loco-Manipulation, Manipulation, Mobility), each with its route, target regions and task order.
- Every task is shown in place with dimension lines measured from the CAD model: heights above the floor, step sizes, clearances.
- A plan strip shows where you are and lets you jump to any task; "Play route" walks through a trial.
- The four unscored demonstration tasks (tote moving, drawers and cabinets, object pick and place, hand drill) are under Overview.
- "Rules" gives a one-page summary of the rules document.
- Links go straight to a task, e.g. `#loco-3`, `#manip-1`, `#mob-4`, `#overview-10`.
- A Unitree G1 stands at the start as a static size reference (1.32 m).

## Source data

Geometry comes from `CAD-Files/LocoManipulationTestbed.dae` in the
[official competition repository](https://github.com/peterso/ieee-humanoids-2026-loco-manipulation-challenge)
(SketchUp export, 22 October 2026). The organisers note it is not the final version: tasks stay the same, dimensions and layout may change.
The model was simplified to about 510k triangles including the G1, compressed with meshopt and stored as a base64-encoded GLB in `arena.json`.

Target regions, start/end circles, crates and routes are not part of the CAD model; they are placed approximately from the drawings in the rules document.

The Unitree G1 model is from [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie/tree/main/unitree_g1), © Unitree Robotics, BSD-3-Clause (see `licenses/unitree-g1-LICENSE.txt`). It is baked into `arena.json` in its zero pose.

This is an unofficial reference and is not affiliated with the competition organisers.

## Running locally

It is a static page with no build step:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

three.js is loaded from jsDelivr.
