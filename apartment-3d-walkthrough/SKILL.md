---
name: apartment-3d-walkthrough
description: Turn renovation site photos, a walkthrough video or a floor plan into a walkable, realistic 3D model of the finished apartment, then publish a shareable link.
---

# Apartment 3D walkthrough

Use when the user sends construction or renovation photos (or a video or floor plan) and wants to see the finished flat in 3D, walk through it, change the layout room by room, or share it.

## 1. Gather the layout before building
- Read every photo. Note per room: walls, doors, windows, wiring points (paired points on one wall = bed or TV wall), water pipes (sink, washer, dishwasher), the brick half-wall (pass-through / bar).
- Video: pull frames with ffmpeg into contact sheets, e.g. `ffmpeg -i in.MOV -vf "fps=1/4,scale=320:-1,tile=5x5" -frames:v 1 sheet.jpg`, and one frame per second for any room in doubt. Use them for room order and which wall holds what. Camera motion makes sizes unreliable.
- Floor plan: crop and rotate it upright, read the room arrangement. Only follow it if the user wants the plan; the user's own described layout wins.
- Collect the user's placements in one running table (room → wall → item). Repeat it back before building. Ask for rough room sizes in metres; they matter more than anything else.
- Common relationships to confirm: bed faces the door, headboard between the two wiring points; which wall the window is on relative to the door; wardrobe vs window/dresser side; whether a hall has doors straight off it (no empty corridor).

## 2. Photoreal render (only if credits exist)
- Try an image model with the site photo as base. Chat sandboxes often cannot upload files directly; use the tool's own upload card so the user re-picks the photo.
- If credits are 0 or upload is blocked, say so once and move on to the free 3D model. Never invent a render.

## 3. Build the 3D model (HD mode, free)
Start from `template/index.html` in this folder: it is a finished, tested walkthrough page to adapt room by room.
- Stack: three.js 0.170 as ES modules through an import map (`three` → `https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js`, `three/addons/` → `https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/`). Addons: OrbitControls, RoomEnvironment, RoundedBoxGeometry, RectAreaLightUniformsLib, GLTFLoader, EffectComposer, RenderPass, GTAOPass, UnrealBloomPass, OutputPass. Bind buttons with addEventListener (a module has no globals for onclick).
- Colour pipeline: `renderer.outputColorSpace = SRGBColorSpace`, `texture.colorSpace = SRGBColorSpace` on colour maps, ACES tone mapping, exposure 0.85, pixel ratio capped at 1.75.
- Coordinates in metres, y up, wall height 2.9, wall thickness 0.12.
- Helpers: `wallX(z,x1,x2,openings)` / `wallZ(x,z1,z2,openings)` build solid segments around openings `{s,e,b,t}` (door b=0, window b=0.9 t=2.1, pass-through b=1.05) and push collision boxes for segments starting below 1.5 m. Door frames in dark grey trim; windows with white frames and glass.
- Lighting (physical units): `scene.environment` from PMREM RoomEnvironment with `scene.environmentIntensity = 0.35`; hemisphere 0.35; sun directional 2.0 with PCF soft shadows (2048 map, ±10 m shadow camera); fill directional 1.0; room point lights about 4–8 cd with decay 2, warm 2700–3000 K (#ffd9a8) in living and bedrooms, whiter (#fff4e6) in the kitchen; a RectAreaLight (2.5) in each window and balcony door, facing into the room.
- Materials: MeshPhysicalMaterial with sheen for fabrics (sheen 1, sheenRoughness 0.55, fabric bump); transmission glass for windows and shower (transmission 1, roughness 0.03, ior 1.5, thickness 0.01); low-roughness quartz and marble; canvas textures for tiles, plaster, wood grain and parquet; rounded boxes for soft furniture; radial-gradient contact-shadow planes under furniture; skirting, cornice, wavy curtains, art, rugs, LED strips, emissive downlights.
- Post-processing (HD): RenderPass → GTAOPass (radius 0.35, scale 1.2) → UnrealBloomPass (0.15, 0.4, 0.95) → OutputPass. Use it only while walking; render plainly in Overview (GTAO and bloom haze the top view). Add an "HD on/off" button and a Brightness slider (toneMappingExposure 0.6–1.6); call `composer.setSize` on resize.
- Real furniture: load glTF from Khronos glTF-Sample-Assets via jsdelivr (`https://cdn.jsdelivr.net/gh/KhronosGroup/glTF-Sample-Assets@main/Models/<Name>/glTF-Binary/<Name>.glb`), e.g. GlamVelvetSofa (3.1 MB), DiffuseTransmissionPlant (5.8 MB), SheenChair (4.1 MB), ChairDamaskPurplegold (2.0 MB). Fit by bounding box (scale to target length or height, rest on the floor, centre on the spot, rotate to face the room). Build the simple stand-in first inside a Group and hide it only once the model has loaded, so a failed load still shows furniture. Credit "Khronos glTF Sample Assets (CC BY 4.0)" in the footer.
- Navigation: room buttons that glide the camera (900 ms ease), first-person walking at eye height 1.6 m with drag-to-look, on-screen forward/back/turn buttons, WASD, and AABB collision against walls and large furniture. An Overview button switches to OrbitControls from above with ceilings hidden and room labels shown.
- After each change, rebuild the whole model and keep every layout decision the user already confirmed. If a change breaks another room (for example a window landing on an interior wall), extend that room outward and tell the user.

## 3b. Test before publishing
- The sandbox usually cannot reach the CDNs. Install the same version locally (`npm i three@0.170.0`), point the import map at `/node_modules/three/...`, serve with `python3 -m http.server`, and render with Playwright using `/usr/bin/google-chrome` and `--use-gl=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist`. Collect page errors, screenshot Overview and two rooms, and check the brightness. Remote models will not load there; that is expected.
- After any scripted find-and-replace, run `node --check` on the extracted module script and render again: one typo blanks the whole scene.

## 4. Share
- Write the final page to a file (full HTML, title, viewport meta, ResizeObserver for the canvas, room buttons, a footer note that sizes are estimates) and publish it as a shareable web page. Republish to the same page to keep the link the user already shared. Tell the user how to share the link; viewers need no account.
- Credit the page "Design concept by Mohamed Tony".

## 5. Also useful along the way
- When the photos show wiring or plumbing, flag safety points before finishing: joints in accessible boxes, earth wire, separate circuit + RCD for an instant water heater, sockets away from shower and sink, waterproofing before tiling.
- Reply in the user's language; keep each reply short and list what changed per room.
