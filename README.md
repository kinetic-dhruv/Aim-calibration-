# RIVALS Aim Calibrator (Roblox RIVALS, unofficial)

A browser aim trainer in one file, built for **Roblox RIVALS**. Open `index.html` in Chrome or Edge. It uses pointer lock and raw mouse input.

## Features
- **Calibrate**: measure one 360° turn in RIVALS (Shooting Range, a ruler under your mouse). Enter your Roblox Camera Sensitivity, RIVALS Sensitivity, DPI and the distance. After that, the app turns exactly like your game.
- **Converter**: gives the RIVALS Sensitivity with the same cm/360 as Valorant, CS2, Apex, Overwatch 2, or any cm/360 you already know.
- **Sens Finder**: 5 blind rounds of flicks at sensitivities from 0.75× to 1.33×. It fits time-per-hit against cm/360, suggests a RIVALS Sensitivity, and gets more reliable with each run.
- **Drills**:
  - Duel: a blocky 3D bot with standard Roblox proportions (5.2 studs tall). Its hitboxes match the body parts you see, and only the head counts as a headshot. It strafes ADAD, walks, jumps, slides (body lowered, about 135% speed) and slide-jumps (about 155%). You pick a weapon with RIVALS damage numbers, and it has ammo and reloads (R).
  - Flick: reports whether you overshoot or undershoot.
  - Tracking.
  - Gridshot.
- **Settings**: named after the RIVALS and Roblox menus. Field Of View Non-Scoped / Scoped Weapons (Roblox FOV is vertical), While Aiming / While Scoped multipliers, crosshair.

## Assumptions (not published by Roblox or RIVALS)
- How far the camera turns per mouse count is unknown until you calibrate. Before that, it uses a placeholder.
- Turn speed is assumed to scale with Roblox Camera Sensitivity × RIVALS Sensitivity. If you change Roblox sens or DPI, measure one 360° again.
- Weapon stats from community wiki data (sources disagree in places):
  - Assault Rifle: 12 body damage, 15 headshot, 0.10 s between shots, 20-round magazine, 1.56 s reload.
  - Sniper: 50 damage, x3 on headshot.
  - Shotgun: 10 pellets of 7.5 damage, x1.5 on headshot.
- Placeholders, because no public source lists them: Sniper and Shotgun fire rate, magazine and reload; shotgun spread; player health (100); aim zoom and scope FOV. The settings page labels each stat "wiki" or "placeholder".
- The real RIVALS character and weapon models are the developer's copyrighted assets and aren't used. The bot is drawn from Roblox's standard blocky body proportions.
- Absolute speeds come from Roblox defaults: WalkSpeed 16, JumpPower 50, gravity 196.2, which gives a 6.37-stud jump. RIVALS may change these. Slide and slide-jump speeds are the ratios community guides report.
