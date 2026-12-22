# Phase 03 – Game Architecture & Folder Structure

**Project:** Fresnel Periscope (`G0727`)  
**Tech Stack:** Vanilla JavaScript (ES Modules), HTML5 Canvas 2D, CSS3  
**Dependencies:** None (zero external libraries)  
**Status:** Proposed Plan (Awaiting Approval)

---

## 1. Architecture Goals

- **Clean Separation of Concerns:** Separate rendering, simulation, input, state management, entities, puzzles, levels, audio, and UI.
- **Maintainable Vanilla JS:** Use native ES modules (`type="module"`) so code stays modular without bundlers or unnecessary libraries.
- **Deterministic Simulation:** Fixed/clamped delta-time update loop with a 3-second (`180` tick at 60 Hz) ring buffer for the Shadow Replay mechanic.
- **Data-Driven Levels:** All 7 chambers are defined as reusable JSON-like JS configuration objects loaded by a single `LevelManager`.
- **Preservation:** No existing files (`README.md`, `docs/PHASE_01_PROJECT_AUDIT.md`, `docs/GAME_DESIGN_DOCUMENT.md`) will be deleted or duplicated.

---

## 2. Proposed Folder & File Structure

```text
fresnel-periscope/
├── index.html                    # Main entry point (canvas + HUD/menu markup)
├── README.md                     # Project overview, controls & run instructions
├── css/
│   ├── main.css                  # Layout, typography, color palette variables
│   ├── hud.css                   # In-game HUD, timer, warnings, control hints
│   └── menus.css                 # Title screen, pause, complete & game over overlays
├── assets/
│   ├── audio/                    # Optional SFX & ambient loops (or Web Audio synth)
│   ├── images/                   # Logo, icons, optional textures/sprites
│   └── fonts/                    # Optional self-hosted UI fonts
├── docs/
│   ├── PHASE_01_PROJECT_AUDIT.md
│   ├── GAME_DESIGN_DOCUMENT.md
│   └── PHASE_03_ARCHITECTURE.md
└── js/
    ├── main.js                   # Bootstraps engine, wires modules, starts loop
    ├── core/
    │   ├── config.js             # Constants, palette, tile size, timings
    │   ├── gameLoop.js           # requestAnimationFrame loop with clamped dt
    │   ├── gameState.js          # State machine (TITLE, PLAYING, PAUSED, COMPLETE, GAMEOVER)
    │   ├── input.js              # Keyboard & mouse input tracker + action bindings
    │   └── audio.js              # Web Audio API synth/SFX & adaptive ambience
    ├── physics/
    │   ├── collision.js          # Circle-vs-AABB, wall sliding, line-of-sight checks
    │   └── raycast.js            # 2D ray-segment & ray-circle intersections
    ├── entities/
    │   ├── player.js             # Movement, sprint/crouch, interaction, key inventory
    │   ├── sentry.js             # Iron Sentry 4-state FSM, vision cone, beam stun
    │   └── shadowEcho.js         # 3-second delayed ring-buffer Shadow Replay
    ├── puzzles/
    │   ├── prism.js              # Mirror, Splitter & Color Filter prisms (45° snap)
    │   ├── lightSystem.js        # Recursive beam tracing, color filters, fog attenuation
    │   ├── receiver.js           # Beacon Receivers, charge delay, circuit power state
    │   └── doorSystem.js         # Bulkheads, keyed gates, glass grates, exit airlock
    ├── world/
    │   ├── seaFog.js             # Moving sinusoidal fog banks & light scattering
    │   └── levelManager.js       # Loads/resets chambers, validates completion
    ├── levels/
    │   ├── index.js              # Exports ordered array of all 7 chambers
    │   ├── level01.js            # The Entry Airlock
    │   ├── level02.js            # The Cistern Gallery
    │   ├── level03.js            # The Echo Chamber
    │   ├── level04.js            # The Watchman's Deck
    │   ├── level05.js            # The Fog Gallery
    │   ├── level06.js            # The Twin Engines
    │   └── level07.js            # The Fresnel Summit
    ├── render/
    │   ├── renderer.js           # Main 2D Canvas compositor & camera/viewport scaling
    │   ├── lightingRenderer.js   # Glowing beams, cones, vignette & wet reflections
    │   └── uiRenderer.js         # Minimal canvas overlays (conduits, prompts, debug)
    └── ui/
        ├── hud.js                # DOM HUD updates (chamber, timer, keys, receivers)
        ├── menus.js              # Title, pause, level select, settings & end screens
        └── warnings.js           # Transient alert banners (shadow, sentry, fog, timer)
```

---

## 3. Core System Explanations

### 3.1 Input & Game State (`js/core/`)
- **`gameState.js`:** Central state store tracking current mode (`TITLE`, `PLAYING`, `PAUSED`, `LEVEL_COMPLETE`, `GAME_OVER`), active level index, timer, alert flags, and accessibility settings (Relaxed Mode, colorblind shapes, reduced flash, volume levels).
- **`input.js`:** Tracks pressed/just-pressed keys (`WASD`/Arrows, `Shift`, `C`, `E`/`Space`, `Q`/`R`, `Esc`/`P`, `Backspace`) and mouse coordinates converted to canvas world space.
- **`gameLoop.js`:** Manages `requestAnimationFrame`, caps `dt` to prevent tunneling on tab switches, and calls `update(dt)` / `render()`.

### 3.2 Collision & Physics (`js/physics/`)
- **`collision.js`:** Resolves player/sentry circle-vs-AABB wall collisions with smooth axis-separated sliding, door blocking (respecting glass grates that block movement only), and line-of-sight checks.
- **`raycast.js`:** Shared geometric intersection helpers used by both the **Light System** and **Sentry Vision Cones** to avoid duplicating math.

### 3.3 Player, Sentry & Shadow Systems (`js/entities/`)
- **`player.js`:** Handles velocity, sprint (louder noise radius) vs. crouch (quieter), interaction range detection, and key inventory.
- **`sentry.js`:** Implements the 4-state FSM (`PATROL` → `SUSPICIOUS` → `CHASE` → `RETURN`), waypoint looping, sweeping cone checks, and `2.5s` beam-stun when hit by a Fresnel beam.
- **`shadowEcho.js`:** Records `{ x, y, angle }` into a fixed-length circular buffer (`180` samples ≈ `3.0s` at 60 Hz). After the 3-second grace period, spawns the Shadow Echo reading from the tail of the buffer. Slows/flickers when intersected by a Fresnel beam.

### 3.4 Prism, Light-Beam & Puzzle Systems (`js/puzzles/`)
- **`prism.js`:** Holds prism type (`mirror`, `splitter`, `filter`), position, 45°-snapped angle, and output color filter.
- **`lightSystem.js`:** Traces beams from emitters using `raycast.js` up to a max bounce limit (e.g., 16 bounces) to prevent infinite loops. Handles splitting, color filtering, and sea-fog attenuation.
- **`receiver.js`:** Tracks required color, charge threshold, accumulated charge time (instant or `1.0–1.5s`), and powered state.
- **`doorSystem.js`:** Evaluates circuit links (all receivers powered → bulkhead open), keyed gate unlocks, and exit trigger detection.

### 3.5 Sea-Fog & Level Management (`js/world/` & `js/levels/`)
- **`seaFog.js`:** Updates drifting rectangular/elliptical fog banks on sinusoidal cycles and exposes `getFogDensityAt(x, y)` and `computeSegmentAttenuation(p1, p2)` for the light system.
- **`levelManager.js`:** Clones level definitions on load/restart so entities reset cleanly without mutating the source data, and exposes `loadLevel(index)`, `restartLevel()`, and `nextLevel()`.

### 3.6 Rendering & UI (`js/render/`, `js/ui/`, `css/`)
- **`renderer.js` & `lightingRenderer.js`:** Draw layered visuals: floor/conduits → walls/doors → entities → beams/cones → sea-fog → vignette/prompts.
- **`css/` & `js/ui/`:** Keep all styling in CSS files and all HUD/menu DOM updates in `js/ui/`, completely decoupled from game physics.

---

## 4. Data Flow per Frame

```text
input.js ──► player.js ──► shadowEcho.js (buffer push)
                │
                ▼
         collision.js ◄── doorSystem.js
                │
                ▼
          seaFog.js ──► lightSystem.js ◄── prism.js
                              │
                   ┌──────────┼──────────┐
                   ▼          ▼          ▼
             receiver.js  sentry.js  shadowEcho.js
                   │
                   ▼
            doorSystem.js ──► gameState.js ──► hud.js / warnings.js
                                  │
                                  ▼
                             renderer.js
```

---

## 5. Next Step

Once you approve this architecture plan, we will begin **Phase 04** by scaffolding the core files (`index.html`, `css/`, `js/core/`, `js/physics/`, `js/render/`) and building the playable foundation step by step.
