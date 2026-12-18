---
name: room-3d-render
description: Build and iterate an interactive three.js 3D render of a room (or floor-plan area) from photos and a floor plan, mainly to compare furniture layouts and seating. Use when the user wants to visualise a room, check clearances, or decide between furniture placements.
---

# Room 3D render: workflow

Goal: a single-file, interactive three.js page that answers a specific layout question, with honest dimensions and live clearance checks.

## 1. Establish the frame before modelling

1. Ask or infer **compass/orientation** from the user ("main door wall = north", "corridor on the east wall"). Fix a coordinate system: metres, `y` up, `+x` east, `+z` south. Write it down in the page notes.
2. Pick **one trusted reference dimension** (a given furniture size, a standard door width) and say so. Derive everything else from it.
3. If a floor plan is supplied, measure pixels against the reference and compute px/m. State the alternative if the reference is wrong (e.g. door 1.0 m instead of 0.9 m → scale ~10 %).
4. Account for photo distortion: phone 0.5× ultra-wide photos exaggerate depth. Do not scale rooms by eye from them.
5. Label every number as **given / measured / estimated / invented**. Surface the one measurement that most affects the decision and ask the user to tape it.

## 2. Build

- One HTML file, three.js via importmap (`three@0.160.0` from jsDelivr, OrbitControls from `three/addons/`). No build step, no minification.
- Walls as single-sided planes facing inward, so the room is cut away when orbiting from outside. Doorways are built from wall segments plus a lintel.
- Helpers: `box()`, `cyl()`, canvas-generated textures (stone veins, marble floor), text sprites for dimension labels, `dimLine()`.
- Group things the user may toggle (room shell, wrap, dimensions, zones). Keep movable furniture in groups driven by one `layout()` function that rebuilds seating, zones, dimension lines and the readout.
- Camera presets as functions of current state, with time-based tweens.
- Include a **Plan** (top-down, north up) view; most layout decisions are readable there.

## 3. Decision aids (what makes it useful)

- Radios/toggles for each option under comparison, seated-people proxies, green/red clearance zones, live gap dimensions, and a verdict list (ok / warn / bad) with the thresholds stated (e.g. chair tuck ≥ 0.31 m, sit ≥ 0.51 m, in/out ≥ 0.78 m; walkway ≥ 0.6 m).
- A nudge slider for the key movable object so the user can see the trade-off.
- Never hide a failure: if an option does not fit, show it red and say by how much.

## 4. Verify

- Headless Chromium via Playwright with SwiftShader; route the CDN URLs to a local `node_modules/three`. Screenshot every view and every option combination you changed, read the images, fix, repeat.
- Check labels are legible (sprite scale ≈ 0.075), nothing is culled wrongly, and the camera presets are not inside geometry.

## 5. Publish

- `publish_files` for the page file (title + icon on create; `slug` + `base_version` on republish). Page needs `<title>` and `<meta name="claude:search">`.
- After publishing say "created/updated the artifact", give the link, list what was and was not verified, and ask for the one measurement that would settle the decision.
