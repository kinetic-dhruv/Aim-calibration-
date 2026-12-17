# Rivals Aim Calibrator

Single-file browser aim trainer for Marvel Rivals. Open `index.html` in Chrome or Edge (needs pointer lock; raw input is used when available).

- **Calibrate**: measure one 360° turn in Rivals with a ruler and the app solves the real yaw (degrees per count), then everything (cm/360, targets, converter) uses it. Also converts sens from Overwatch 2, Valorant, CS2, Apex.
- **Sens Finder**: 5 blind rounds of flicks at different sensitivities, quadratic fit of ms-per-hit vs log(sens), suggests the sens you perform best at. Results accumulate across runs.
- **Drills**: Flick (reports overshoot/undershoot bias), Gridshot, Tracking (on-target %).
- **Settings**: DPI, sens, yaw, horizontal FOV, target size, ADS, crosshair.

## Accuracy caveats
- Rivals' yaw constant is not officially published; web sources conflict. Default is 0.0175°/count at sens 1 (consistent with the common 0.375x Overwatch 2 conversion). Use the Calibrate step to lock it to your game.
- Default FOV (90, horizontal) is a placeholder; set it to your in-game FOV. ADS multiplier/zoom are generic, not per-hero.
- Browser mouse input cannot match Windows pointer settings exactly; turn off "Enhance pointer precision".
