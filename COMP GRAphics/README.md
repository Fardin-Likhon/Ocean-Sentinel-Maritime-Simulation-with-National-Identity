# OpenGL Maritime Day/Night Lab Project

This project is a C++ OpenGL/GLUT simulation of a maritime environment with:

- Automatic **Day/Night** switching every **15 seconds** (no keyboard toggle required)
- Smooth sky gradient, clouds (day), stars and moon (night), lighting transition
- Denser **wavy ocean mesh** with foam streaks
- Lighthouse on rocky shore with rotating **spotlight + cone mesh** at night
- Main sailing ship (hierarchical hull / mast / sails) with **deck crew** (`drawCrew`)
- **Birds** during the day (`drawBirds`)
- **Multiple distant ships** on the horizon for depth (`drawDistantShips`)
- Automatic **cinematic camera** (slow orbit/track for demo framing)
- **Double-buffered** rendering (`GLUT_DOUBLE`)

## File

- `main.cpp` - Complete source code (scene, animation, lighting, callbacks)

## Build and Run (macOS)

### Terminal

From the project folder:

```bash
clang++ -std=c++17 main.cpp -o maritime_sim \
  -isystem /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/c++/v1 \
  -framework OpenGL -framework GLUT
./maritime_sim
```

If your compiler reports missing standard C++ headers (for example, `cmath` not found), install/reinstall Apple Command Line Tools:

```bash
xcode-select --install
```

### VS Code Task

Use the provided task:

- `OpenGL/GLUT: build+run active file`

This task compiles with:

- `-framework OpenGL`
- `-framework GLUT`

## Controls and Behavior

- The simulation starts in daytime; transitions are driven only by the timer.
- Every **15 seconds**, the target toggles between day and night.
- Transitions are smoothed over several seconds via `gDayNightBlend`.
- The main ship **drifts horizontally** and **rocks** on the waves; background ships sway gently.
- The lighthouse beam **spins faster as night increases**; the cone is drawn only when night blend is nonzero.
- **Birds** fly across the sky when the scene is mostly day.
- Camera is automatic (no manual controls), tuned to keep lighthouse, beam, water, and ships in frame.

## Modular Draw Functions (lab organization)

- `drawSkybox()` - Gradient sky, sun/moon, stars, daytime clouds
- `drawOcean()` - Wavy triangle-strip mesh grid
- `drawLighthouse()` - Terrain + tower
- `drawShip()` - Hierarchical ship (calls `drawCrew`)
- `drawCrew()` - Simple deck figures
- `drawBirds()` - Daytime flock animation
- `drawDistantShips()` - Horizon silhouettes

Supporting: `drawLighthouseBeamCone()`, lighting in `setupLighting()`.

## Technical Notes

- Callbacks: `glutDisplayFunc`, `glutIdleFunc`, `glutTimerFunc`.

