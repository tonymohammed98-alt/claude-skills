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

## 3. Build the 3D model (free, in-chat)
Three.js r128 from cdnjs, plus from jsdelivr three@0.128.0: OrbitControls, environments/RoomEnvironment, geometries/RoundedBoxGeometry.
- Coordinates in metres, y up, wall height 2.9, wall thickness 0.12.
- Helpers: `wallX(z,x1,x2,openings)` / `wallZ(x,z1,z2,openings)` build solid segments around openings `{s,e,b,t}` (door b=0, window b=0.9 t=2.1, pass-through b=1.05) and push collision boxes for segments starting below 1.5 m. Door frames in dark grey trim; windows with white frames and glass.
- Realism: PMREM RoomEnvironment for reflections (envMapIntensity ~0.45, metals 0.9), ACES tone mapping, sRGB output, PCF soft shadows from one directional sun, warm point lights per room, emissive downlights and LED strips; canvas textures for marble tiles, plaster, wood grain, parquet and fabric bump; rounded boxes for soft furniture; fake contact shadows (radial-gradient planes) under furniture; skirting, cornice, wavy curtains, plants, art, rugs.
- Navigation: room buttons that glide the camera (900 ms ease), first-person walking at eye height 1.6 m with drag-to-look, on-screen forward/back/turn buttons, WASD, and AABB collision against walls and large furniture. An Overview button switches to OrbitControls from above with ceilings hidden and room labels shown.
- After each change, rebuild the whole model and keep every layout decision the user already confirmed. If a change breaks another room (for example a window landing on an interior wall), extend that room outward and tell the user.

## 4. Share
- Write the final page to a file (full HTML, title, viewport meta, ResizeObserver for the canvas, room buttons, a footer note that sizes are estimates) and publish it as a shareable web page. Tell the user how to share the link; viewers need no account.
- Credit the page "Design concept by Mohamed Tony".

## 5. Also useful along the way
- When the photos show wiring or plumbing, flag safety points before finishing: joints in accessible boxes, earth wire, separate circuit + RCD for an instant water heater, sockets away from shower and sink, waterproofing before tiling.
- Reply in the user's language; keep each reply short and list what changed per room.
