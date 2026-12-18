# RIVALS Aim Calibrator (Roblox RIVALS, unofficial)

A browser aim trainer in one file, built for **Roblox RIVALS**. Open `index.html` in Chrome or Edge. It uses pointer lock and raw mouse input.

## Features
- **Calibrate**: measure one 360° turn in RIVALS (Shooting Range, a ruler under your mouse). Enter your Roblox Camera Sensitivity, RIVALS Sensitivity, DPI and the distance. After that, the app turns exactly like your game.
- **Converter**: gives the RIVALS Sensitivity with the same cm/360 as Valorant, CS2, Apex, Overwatch 2, or any cm/360 you already know.
- **Sens Finder**: 5 blind rounds of flicks at sensitivities from 0.75× to 1.33×. It fits time-per-hit against cm/360, suggests a RIVALS Sensitivity, and gets more reliable with each run.
- **Drills**:
  - Duel: an ADAD-strafing, jumping bot sized like a Roblox character, with headshots, TTK and hold-to-fire.
  - Flick: reports whether you overshoot or undershoot.
  - Tracking.
  - Gridshot.
- **Settings**: named after the RIVALS and Roblox menus. Field Of View Non-Scoped / Scoped Weapons (Roblox FOV is vertical), While Aiming / While Scoped multipliers, crosshair.

## Assumptions (not published by Roblox or RIVALS)
- How far the camera turns per mouse count is unknown until you calibrate. Before that, it uses a placeholder.
- Turn speed is assumed to scale with Roblox Camera Sensitivity × RIVALS Sensitivity. If you change Roblox sens or DPI, measure one 360° again.
- The aim zoom, scope FOV and the 20 body / 40 head damage on a 100 HP bot are generic stand-ins, not RIVALS weapon data.
- Bot movement uses Roblox's default physics: WalkSpeed 16, JumpPower 50, gravity 196.2. RIVALS may change these.
