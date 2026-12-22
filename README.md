# Mouse-Reactive Fluid / Ripple Shader

**Interactive Real-Time WebGL Experience**

A real-time WebGL shader that tracks the mouse cursor through the `uMouse` uniform and draws neon fluid waves, expanding ripples and a glowing trail. Built for the *Fundamentals of Computer Graphics (BCS501)* course.

- **Student:** Anmol Singh
- **USN:** 1DT24CS027
- **Class:** CSE-5A, Department of Computer Science and Engineering
- **College:** Dayananda Sagar Academy of Technology & Management

## Features

- Animated neon fluid background computed per pixel in a GLSL fragment shader
- Real-time cursor tracking with smoothing (`uMouse`), animation clock (`uTime`) and canvas size (`uResolution`)
- Ripples around the cursor, plus extra ripples on click and fast swipes
- Fluid-like sine-wave distortion that bends most strongly near the cursor
- Glowing trail built from the last 32 cursor positions
- Control panel: colour presets and two colour pickers, ripple intensity, wave speed, glow intensity, toggles for ripples / trail / waves / glow, Reset, Pause / Resume, Fullscreen
- Responsive full-screen canvas and `requestAnimationFrame` animation loop
- Friendly message if WebGL or the shaders cannot be created

## Technologies

HTML5 canvas, CSS3, JavaScript (ES6), WebGL 1.0, GLSL ES 1.00 vertex and fragment shaders. No external libraries or network access.

## How to run

1. Download `fcg.html`.
2. Double-click it to open in a recent desktop Chrome, Edge or Firefox.

Optional local server:

```
python -m http.server 8000
```

then open <http://localhost:8000/fcg.html>.

## Controls

| Control | Action |
|---|---|
| Move the mouse | Bends the waves and leaves a glowing trail |
| Click | Creates a ripple at the cursor |
| Palette / Colour A / Colour B | Change the neon colours |
| Ripple intensity, Wave speed, Glow intensity | Adjust the effect strength and animation speed |
| Ripples / Trail / Waves / Glow | Switch each effect on or off |
| Reset | Reset time, cursor, trail and ripples |
| Pause / Resume | Freeze or continue the animation clock |
| Fullscreen | Enter or leave full-screen mode |

## Testing

Automated tests were run in Chromium 158 (headless, software WebGL). Initialisation, mouse tracking, ripples, wave distortion, colour changes, responsive canvas, reset and all controls passed. Frame rate on a real GPU and Edge / Firefox / Safari were **not** tested. Details are in the project report.
