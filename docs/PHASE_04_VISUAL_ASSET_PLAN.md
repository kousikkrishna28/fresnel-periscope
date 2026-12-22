# Phase 04 – Visual Theme & Asset Plan

**Project:** Fresnel Periscope (`G0727`)  
**Visual Direction:** Dark Coastal Lighthouse Horror (2D Top-Down)  
**Rendering Approach:** Crisp HTML5 Canvas 2D vector/procedural sprites + optional pixel-aligned assets, dynamic lighting, and atmospheric fog  
**Status:** Proposed Plan (Awaiting Approval)

---

## 1. Visual Identity & Core Atmosphere

Blackreef Lighthouse feels cold, salt-worn, and claustrophobic. The palette anchors the world in midnight ocean blues while piercing cyan Fresnel beams, warm gold brass hardware, and sharp red danger cones guide the player's eye instantly without clutter.

### Locked Color Palette

| Role | Hex | Usage |
| --- | --- | --- |
| **Background / Abyss** | `#07111F` | Outer void, viewport background, deep wall cutouts |
| **Environment / Deep Blue** | `#102A43` | Lighthouse floors, wet iron grating, structural walls, crates |
| **Light Beam / Highlight** | `#36D6E7` | Primary Fresnel beams, active receiver halos, cyan highlights, interactive rim glow |
| **Important Objects / Gold** | `#F5C76A` | Keys, prism brass frames, beacon coils, exit airlock accents, UI callouts |
| **Shadow Echo** | `#15131D` | 3-second delayed Shadow Replay silhouette, heavy floor shadows, vignette |
| **Sea-Fog** | `#A9BAC8` | Drifting translucent fog banks (`20%–50%` opacity), mist wisps, beam scatter |
| **Warning / Danger** | `#E05252` | Sentry searchlight alert cones, locked door LEDs, danger warnings, low-timer pulse |

*(Supporting neutral tints may be derived by blending opacity against `#07111F` and `#102A43` so the palette stays cohesive.)*

---

## 2. Entity & Interactive Object Designs

| Entity / Object | Size (px) | Visual Design | Silhouette / Readability Rule |
| --- | --- | --- | --- |
| **Player (Mechanic)** | `28 × 28` (circle radius `14`) | Dark oilskin coat over slate shoulders, small brass headlamp rim (`#F5C76A`), tiny cyan visor reflection (`#36D6E7`). | Always surrounded by a subtle personal rim light so they never blend into `#07111F`. |
| **Shadow Echo (3s Delay)** | `28 × 28` | Near-solid `#15131D` wispy silhouette with trailing smoke particles and faint `#F5C76A` / `#E05252` flickering eyes. | Soft pulsing outline + faint ash trail showing where it emerged. |
| **Iron Sentry** | `36 × 36` (radius `18`) | Heavy octagonal brass-and-iron chassis (`#102A43` + `#F5C76A` trim), rotating glass lens turret, sweeping cone (`#E05252` on chase, `#F5C76A` on suspicious). | Larger than the player with sharp angular shoulders to read as a threat. |
| **Mirror Prism** | `36 × 36` | Octagonal `#F5C76A` brass pedestal holding a diagonal beveled cyan-tinted glass mirror (`#36D6E7`). | Distinct 45° reflective face + small rotation notch ticks around base. |
| **Splitter Prism** | `38 × 38` | Gold frame with a Y/T-shaped crystalline core (`#36D6E7`) glowing brighter when energized. | Double-arrow icon etched on the base. |
| **Filter Prism** | `38 × 38` | Gold ring housing a tinted glass disc (shape-coded for colorblind clarity: circle/diamond/triangle). | Bright inner rim matching the output beam tint. |
| **Beacon Receiver** | `40 × 40` | Brass parabolic coil dish mounted on floor/wall. Unpowered = dim `#102A43`/`#A9BAC8` core; Powered = glowing `#36D6E7` core + `#F5C76A` outer ring. | Connected by a faint floor conduit cable leading to its linked exit bulkhead. |

---

## 3. Environment, Doors, Keys & Props

- **Tile Grid:** `48 × 48 px` base tile unit for clean level alignment across all 7 chambers.
- **Floors:** Wet deep-blue slate tiles (`#102A43`) with subtle riveted iron grating, puddle sheen, and dark seam lines (`#07111F`).
- **Walls:** Thick beveled concrete/iron bulkheads with lighter top edges so room bounds pop cleanly from the void.
- **Doors:**
  - *Standard Bulkhead:* Sliding steel double-door (`48 × 16 px`) with status LED (`#E05252` locked, `#36D6E7` open).
  - *Keyed Gate:* Brass-trimmed frame (`#F5C76A`) with an etched keyhole icon.
  - *Glass Grate:* Vertical translucent bars that visibly pass `#36D6E7` light beams while blocking player movement.
- **Keys:** Rotating floating brass key (`20 × 20 px`) in `#F5C76A` with a gentle radial pulse.
- **Exit Airlock:** Circular hatch (`48 × 48 px`) with spinning lantern ring, bright `#F5C76A` threshold when unlocked, and subtle upward arrow indicator.
- **Atmospheric Props (non-blocking or decorative wall mounts):** Rain-streaked portholes, coiled rope, brass pipes, cracked glass shards, dim flickering wall sconces, floor puddles.

---

## 4. Animation Styles & Visual Effects (VFX)

- **Player:** Smooth directional facing, subtle shoulder bob while walking, faster lean when sprinting, tighter compressed silhouette when crouching.
- **Sentry:** Steady mechanical turn sweep on patrol, rapid jitter on suspicious alert, bright strobe flash when stunned by a Fresnel beam (`2.5s`).
- **Shadow Echo:** Frame-delayed position replay with undulating smoke edge and brief static horizontal tear when flickering inside a light beam.
- **Light Beams:** Layered additive strokes — wide soft outer glow (`#36D6E7` at 18% alpha), mid beam (45% alpha), crisp hot core (90% alpha, near-white). Beam dims and widens into a hazy scatter cone when passing through `#A9BAC8` sea-fog.
- **Sea-Fog:** Slowly drifting soft-edged elliptical/banded gradients (`#A9BAC8`) scrolling on sinusoidal paths across the chamber.
- **Interactions & Alerts:**
  - Brief dust/spark burst on prism rotation.
  - Rising ripple rings when a Beacon Receiver powers up.
  - Subtle camera vignette pulse (`#E05252`) when spotted by a sentry or under 30 seconds on the timer (respects Reduced Flash setting).

---

## 5. Planned Asset Folder Organization

```text
assets/
├── images/
│   ├── ui/              # Title logo, key icons, mute/pause/restart SVG icons
│   ├── sprites/         # Optional player, sentry, prism, receiver sprites (PNG/SVG)
│   └── environment/     # Optional seamless floor/wall/fog overlay textures
├── audio/
│   ├── sfx/             # Footsteps, prism click, beam hum, receiver chime, door hiss, sentry klaxon
│   └── music/           # Dark ambient lighthouse drone & tension layer (OGG/MP3)
└── fonts/               # Optional self-hosted monospace/serif display font (WOFF2)
```

> **Note:** For zero-dependency reliability and fast iteration, all core sprites, beams, fog, and SFX can be rendered **procedurally on HTML5 Canvas / Web Audio API** first, with optional drop-in image/audio files in `assets/` later.

---

## 6. Asset List & Licensing Rules

| Asset Group | Format | Source / License Policy |
| --- | --- | --- |
| Core entities, prisms, receivers, walls, doors | Procedural Canvas 2D (original) | 100% original code-generated |
| UI icons (mute, pause, key, arrow, restart) | Inline SVG (original) | 100% original |
| Ambient rain, foghorn, footsteps, chimes | Web Audio API synth (original) or CC0 WAV/OGG | Original or verified CC0 / Public Domain with credit in `README.md` |
| Fonts | System stack fallback or OFL font (e.g., Inter / Cinzel) | SIL Open Font License (OFL) only |

- **No copyrighted or unattributed third-party assets.** Every external asset (if added later) must be logged with its source URL and license in `assets/CREDITS.md`.

---

## 7. Design Rules & Approval Checklist

1. Never use pure `#000000` or pure `#FFFFFF`; anchor darks in `#07111F` / `#15131D` and highlights in `#36D6E7` / `#F5C76A`.
2. Keep interactive objects visually distinct from background `#102A43` via brass trim (`#F5C76A`) or cyan rim light (`#36D6E7`).
3. Reserve red (`#E05252`) strictly for danger, alerts, locked states, and urgent timers.
4. Maintain colorblind clarity by pairing beam/receiver colors with distinct geometric shapes.

Once approved, we can proceed to **Phase 05** to build the playable core (`index.html`, `css/`, `js/core/`, `js/physics/`, and `js/render/`).
