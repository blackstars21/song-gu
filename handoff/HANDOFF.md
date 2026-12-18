# Dining room 3D planner: handoff for Claude Code (local)

Paste or attach this file at the start of a local Claude Code chat. Companion files in this folder:

- `dining-3d-index.html`: the full current artifact (single-file three.js page, ~33 KB). **This is the source of truth.**
- `SKILL.md`: reusable "3D room render" skill (workflow + conventions). Install it as a skill, or paste it after this file.

## 1. Goal

Help decide the **optimal placement of the dining table and the choice of seating** in a small apartment dining area:

- Pull the 1.8 × 0.9 m table out from the north wall; its **south-east corner sits at the end of the east wall, where the short corridor to the kitchen begins**, and its east end is flush with the east wall.
- 2 chairs tucked in on the **south** side (fixed decision).
- Open decision: **2 chairs vs a bench on the north side.**
- An upright piano (wrapped in plastic for a move at the time of the photos) stays in the room.

## 2. Where the artifact lives

- Title: "Dining room 3D – table, piano & seating options"
- URL: https://claude.ai/artifact/8mF6quaeCQeSTkacC5SjjL
- Slug: `3edd62ea-a447-4ccb-831c-d327b99b21c7` (last known version `1797608159-8f2a`, owner-only)
- To import it locally, either:
  1. Use the copy in this folder: `dining-3d-index.html` (copy it to your project as `index.html`), or
  2. With the claude-artifacts MCP connector: `read_artifact` with the slug above, then save the HTML to `index.html`.
- To republish changes: `publish_files` (or `edit_version`) with the slug and the current `base_version`. If the artifact is not in the local account, publish as a new artifact.

Stack: one HTML file, **three.js 0.160.0** loaded from `cdn.jsdelivr.net/npm/three@0.160.0` via an importmap (`three` and `three/addons/`, using OrbitControls). No build step. Artifact CSP only allows scripts from cdnjs/jsdelivr/unpkg; no remote images, no `fetch` to other hosts.

## 3. Coordinate system and orientation (use these everywhere)

- Units: metres. `y` up. **+x = East, +z = South, −z = North.** Origin = centre of the dining zone.
- **North wall = the wall with the main door** (also the AC and the original table position). This is the user's convention.
- Room constants in code: `W=3.3` (E–W), `D=2.3` (N–S), `H=2.6`, `X0=-1.65`, `X1=1.65`, `ZB=-1.15` (north wall z), south wall at `z=+1.15`.
- West side is **open** to the living room (no west wall); floor, north wall and south wall extend `EXT=0.9` m west (to x = −2.55).
- Camera presets (`views`): overview, plan (top-down, north up), west perspective, doorway, corridor, piano. They are functions so they follow the table.

## 4. Scene inventory (what is where)

| Item | Position / size | Confidence |
|---|---|---|
| Table | 1.8 × 0.9 × 0.75 m, 4 cm grey stone-look top, black loop (rect-tube) legs inset 12 cm. Centre x = 0.75 (east end flush with east wall). z centre = −0.40 ("pulled out"; south edge z = +0.05) or −0.65 ("against north wall", 5 cm off wall) | **Given by user** |
| Main door | North wall, x −1.45…−0.55 (0.9 m wide, 2.05 m high), 0.2 m in from the dining zone's west edge | Door width assumed 0.9 m |
| Air-con | North wall, x ≈ 0.9, y 2.15 | From photos |
| Pendant lamp | Fixed at (0.3, 1.72, −0.65): stays put when the table moves | From photos |
| Upright piano | ≈1.5 W × 0.6 D × 1.15 H, back to the **south** wall, centre x = −1.30, **east end level with the door's east edge (x = −0.55)**, west end 0.4 m into the open living area. 88 keys modelled | Size is a guess; position per user |
| South doorway | 0.8 m wide (x −0.25…0.55) on the south wall, **east of the piano**, opens to a 1.2 m stub (Bedroom 2 door on the floor plan) | Per user + floor plan |
| Corridor | East wall, **south end**, opening z 0.05…0.95, 0.9 m wide, 1.3 m long, 2.4 m high, 2 brass sconces | Floor plan |
| Kitchen | Beyond the corridor: x 2.95…5.65 (2.7 m), z −1.15…0.95 (2.1 m); grey cabinets, stone top, sink, hob | Floor plan size, contents invented |
| Light switches | North wall x −0.25; east wall z −0.12 | From photos |

Removed on request: everything that was on/under the table, the Soon Seng boxes and drawer stack, the office chair, a digital keyboard (an earlier, wrong reading of the photos), the wrapped sofa.

## 5. Dimension provenance (important for judging trust)

No tape measurements exist. Chain of estimates:

1. **Table 1.8 × 0.9 m**: stated by the user.
2. Photos 3–5 were shot on an iPhone 14 Pro Max **0.5× ultra-wide**, which exaggerates depth, so the first room guess (3.8 × 3.0) was too big. Re-scaled against the 0.9 m door and 1.8 m table: ≈ 3.4 × 2.7.
3. The user then supplied a **floor plan** (Type A unit, stackedhomes). It has no scale; the main-door swing gap ≈ 45 px was taken as 0.9 m → ≈ 50 px/m. Resulting dining zone **≈ 3.3 × 2.3 m**, corridor 1.3 m long × 0.9 m wide, kitchen 2.7 × 2.1 m. If the door is really 1.0 m, scale everything up ~10 % (dining zone ≈ 3.6 × 2.5).
4. The plan matched the user's description: main door on the north wall (west side), corridor on the east wall (south side), Bedroom 2's door on the south wall.

**The single number that decides the seating question is the north-wall gap = 0.30 m** (table pulled out, SE corner at corridor mouth). It comes from the estimated 2.3 m depth (2.3 − 0.9 − 1.1 south of the table). Ask the user to tape-measure **north wall → the line where the table's north edge will sit**.

## 6. Planner logic (in `layout()`)

- State `S = {table:'proposed'|'current', north:'chairs'|'bench'|'none', people:bool, zones:bool, nudge:0…0.5}`.
- `TZ = (proposed ? CZ0 − TDEP/2 : ZB + 0.05 + TDEP/2) + nudge`; `gapN = zN − ZB`, `gapS = D/2 − zS` (rounded to mm).
- Chair assumptions: 0.44 × 0.44 seat at 0.45 m, back edge 0.23 m behind seat centre. Seat-centre offset from table edge: tucked 0.075, in use 0.28, pulled out for getting in/out → chair back at 0.78 m. Thresholds: tuck ≥ 0.305 m, sit ≥ 0.51 m, in/out ≥ 0.78 m.
- Bench assumption: 1.4 × 0.4 m, seat 0.45 m high, front edge 0.10 m under the table edge, needs gap ≥ 0.30 m; entered from the ends. Fits between table leg posts (half-length 0.7 < 0.76).
- Chairs at table-centre x ± 0.4.
- Verdict rows (ok/warn/bad) are rendered into `#ro`; clearance zones are green/red floor rectangles.

## 7. Results so far (user's decision input)

- Table pulled out as planned: north gap **0.30 m**, south gap **1.10 m**.
- **2 chairs on north: don't fit** (need ≥ 0.31 m just to tuck, 0.51 m to sit, 0.78 m to get in/out).
- **Bench on north: fits exactly** (back against the wall, 10 cm under the table edge), sit from the ends.
- South chairs fit, but only ~0.32 m is left to walk behind a pulled-out chair (tight).
- Nudging the table south ~0.5 m gives ~0.8 m behind it, enough for chairs, but loses the corner-at-corridor alignment.

## 8. Known gaps / sensible next steps

- Verify the Overview, Doorway, Corridor and Piano views, the plastic-wrap toggle and the "against north wall" option; only Plan and Perspective were screenshotted with chairs/bench/people.
- Replace the placeholder chair/bench with real product dimensions (ask the user which they are considering). Add a stool/bench-height variant, bench depth slider, and a table-length option.
- Add a "walk-through path" check from the south doorway to the corridor mouth and from the main door to the table (≥ 0.6–0.9 m).
- Add a measurement-input panel so the user can type tape-measured room depth/width and the door width, and have everything rescale.
- Model the corridor-side bath bump and the living-room side if the view across the open west edge matters.
- Piano: confirm real width/depth/height (and whether it stays against the south wall long-term).
- Visual polish: realistic piano (currently low-poly black), better people proxies, lamp position vs. table, shadows are soft-PCF with one directional + point lights.

## 9. Testing recipe (no GPU needed)

`npm i three@0.160.0`, then Playwright (Chromium with `--use-gl=swiftshader --enable-unsafe-swiftshader --no-sandbox`). Intercept `https://cdn.jsdelivr.net/npm/three@0.160.0/**` with `page.route` and serve the file from `node_modules/three/`. Wait for `window.__ready`, click buttons (`[data-v=plan]`, `input[name=nth][value=bench]`, `#tPeople`, …) and screenshot. Animation is time-based, so wait ~1.6 s after a view change.

## 10. Conventions to keep

- Respect the compass convention and the 0.9 m door scale reference.
- Keep it a single, unminified HTML file with plain script, a `<meta name="claude:search">` tag, and the `<title>` in sync with the artifact title.
- Tell the user which parts are measured, assumed or invented. Never present the estimated room size as measured.
