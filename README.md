# Deep Dive – Underwater Treasure Hunt

CSE 402 – Computer Graphics & Image Processing Lab
Metropolitan University, Sylhet
Sadia Bhaks Diya (231-115-331) · Taskia Khanam (231-115-352) · Batch 58, Section I

A 2D underwater adventure game built with **C++ and OpenGL (FreeGLUT)** in **Code::Blocks (MinGW)**.
Steer a submarine, collect treasure chests and gems, refill oxygen with bubbles, and avoid mines,
fish and jellyfish.

## Controls

| Key | Action |
|---|---|
| Arrow keys / W A S D | Move the submarine |
| Enter / Space / left click | Start the next level (Level Complete screen) |
| R / left click | Restart (Game Over / You Win screen) |
| Esc | Quit |

## Rules

- Collect **all treasure chests** on the seabed to finish a level (chest +50, gem +20, oxygen bubble +5).
- Oxygen drains over time (faster at higher levels). Touch a **blue O2 bubble** to refill 25%.
- Oxygen reaching 0 ends the game.
- Mines, fish and jellyfish cost one life (3 lives). You are protected for 2 seconds after a hit.
- Finishing a level gives a bonus of `100 x level + remaining oxygen`.
- 5 levels: each adds more mines, more creatures, faster fish and faster oxygen drain.

## Project folder structure

```
DeepDive/
├── src/
│   └── main.cpp            <- all game code
├── DeepDive.cbp            <- Code::Blocks project file (created in step 3 below)
├── bin/Debug/
│   ├── DeepDive.exe        <- built program
│   └── freeglut.dll        <- copy here so the .exe can run
├── docs/
│   ├── Deep_Dive331_352.pdf   <- your proposal
│   └── screenshots/        <- screenshots for the report/slides
├── demo/                   <- demo video (final submission)
└── README.md
```

## Setup on Windows (Code::Blocks + MinGW + FreeGLUT)

1. **Install Code::Blocks with MinGW** (the installer named `codeblocks-xx.xxmingw-setup.exe`).
2. **Download FreeGLUT for MinGW** (search "freeglut MinGW package", from the Transmission Zero build).
   It contains three folders: `include/GL`, `lib`, `bin`.
3. Copy the files into the MinGW folder (usually `C:\Program Files\CodeBlocks\MinGW`):
   - `include\GL\*`  -> `MinGW\include\GL\`
   - `lib\libfreeglut.a` and `lib\libfreeglut_static.a` -> `MinGW\lib\`
   - `bin\freeglut.dll` -> keep it; you will place it next to your `.exe`
4. In Code::Blocks: **File > New > Project > GLUT project** (name it `DeepDive`).
   When asked for the GLUT location, point to the MinGW folder from step 3.
   Replace the generated `main.cpp` content with `src/main.cpp` from this project.
5. If you made an Empty/Console project instead: **Project > Build options > Linker settings**,
   add these libraries in **exactly this order**:
   ```
   freeglut
   opengl32
   glu32
   winmm
   gdi32
   ```
6. **Build and Run** (F9). If Windows says `freeglut.dll` is missing, copy it into the folder of the `.exe`
   (`bin\Debug`) or into `C:\Windows\System32`.

### Common problems

| Problem | Fix |
|---|---|
| `GL/glut.h: No such file` | The include files were not copied into MinGW `include\GL`. |
| `undefined reference to glutInit` | Linker libraries missing or in the wrong order (see step 5). |
| `freeglut.dll not found` | Copy the DLL next to the `.exe`. |
| Game too fast or slow | Change `glutTimerFunc(16, ...)`; movement already uses real time (`dt`). |

## Code map (src/main.cpp)

| Part | What it does |
|---|---|
| Settings and data structs | Window size, speeds, `Sub`, `Item`, `Mine`, `Creature`, `O2Bubble` |
| `initLevel()` / `newGame()` | Places chests, gems, mines, creatures; scales difficulty by `level` |
| `update(dt)` | Movement, oxygen drain, collision detection, scoring, lives, level end |
| `draw*()` functions | Every object is built from OpenGL primitives (fans, quads, triangles, lines) |
| `drawHUD()` / `drawOverlay()` | Score, level, chests, oxygen bar, lives, Game Over / Level Complete screens |
| `timer()` | Animation loop using `glutTimerFunc` (about 60 FPS) |
| `keyDown/keyUp/special*` | Keyboard input (arrows + WASD, smooth held-key movement) |

## Graphics concepts used (for your viva / report)

- 2D orthographic projection: `gluOrtho2D(0, 1000, 0, 650)`
- Primitives: `GL_TRIANGLE_FAN` (circles/ellipses), `GL_QUADS`, `GL_TRIANGLES`, `GL_LINE_STRIP`, `GL_POLYGON`
- Transformations: `glTranslatef`, `glRotatef`, `glScalef` with `glPushMatrix/glPopMatrix`
- Colour gradient background using per-vertex colours
- Blending (transparency) for jellyfish, bubbles and light rays
- Timer-based, time-step (`dt`) animation
- Collision detection: circle vs circle and circle vs rectangle (bounding shapes)
- Bitmap text for the HUD

## Suggested timeline (from your proposal)

| Date | Work |
|---|---|
| 8 Nov 2026 | Progress update: show the running game with obstacles and oxygen |
| 8–20 Nov | Polish and testing: tune difficulty, screenshots, bug fixing |
| 25 Nov 2026 | Final submission: demo video, source code + README, slides |
