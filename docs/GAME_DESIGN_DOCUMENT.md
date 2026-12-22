# Game Design Document — Fresnel Periscope (G0727)

**Genre:** 2D Top-Down Horror Puzzle  
**Platform:** Web Browser (HTML5 Canvas, Vanilla JS)  
**Target Session:** 20–40 minutes (7 handcrafted levels)  
**Status:** Phase 02 Draft (Awaiting Approval)

---

## 1. High Concept & Elevator Pitch

Trapped inside the storm-lashed **Blackreef Fresnel Lighthouse**, you are a night-watch mechanic trying to restore the shattered lens network before the fog swallows the coast—and before the lighthouse's own past catches up to you. Route piercing beams of amber light through rotating prisms, energize beacon receivers, unlock sealed bulkheads, and outmaneuver patrolling **Iron Sentries** and your own **3-second-delayed Shadow Echo**.

---

## 2. Setting & Main Story

### The Setting: Blackreef Fresnel Lighthouse
Built in 1894 atop a jagged basalt spire off a forgotten coast, Blackreef Lighthouse houses a monumental multi-tier Fresnel lens chamber stacked over flooded maintenance decks, corroded brass corridors, salt-stained catwalks, and thick glass observation galleries. Outside, a perpetual squall presses against the glass; inside, failing arc lamps throw long, trembling shadows across puddles and iron grating.

### Main Story
After a radio blackout, you arrive to repair the beacon that keeps ships off the reefs. Inside, you find the previous keeper's final log:

> *"The lens doesn't just throw light outward. When the sea-fog rolls in, it remembers where we stood three seconds ago. Keep the beam unbroken—or it will come looking."*

To escape alive, you must descend and re-ascend through **7 sealed chambers**, realigning the Fresnel prisms, collecting brass clearance keys, and powering the master lantern at the summit while avoiding the corrupted mechanical sentries and your own delayed shadow.

---

## 3. Player Objective & Mission

- **Primary Objective:** Realign the prism array in each chamber so the primary light beam reaches all required **Beacon Receivers**, unlock the **Exit Bulkhead** (collecting any required **Keys**), and escape through the open exit.
- **Secondary Objectives:** Clear each chamber within the par time and avoid triggering sentry alerts or shadow collisions.
- **Fail States:**
  - Caught by a **Sentry** (instant capture after a brief lock-on flash).
  - Touched by your **Shadow Replay** (after the 3-second grace period).
  - Running out of time on timed emergency chambers (if the player chooses Standard/Timed mode; Relaxed mode disables fatal timers).

---

## 4. Player Movement & Controls

| Action | Keyboard | Mouse / Alternate | Notes |
| --- | --- | --- | --- |
| Move | `W` `A` `S` `D` or Arrow Keys | — | Smooth 2D top-down movement with wall collision sliding |
| Interact / Pick Up / Use Door | `E` or `Space` | Left-click nearby | Opens unlocked doors, collects keys, toggles switches |
| Rotate Prism Clockwise | `R` or `Q` (CCW) / `E` (CW when near prism) | Left/Right click on prism | Rotates nearest in-range prism in 45° steps |
| Sprint (Cautious) | `Shift` | — | Faster movement, emits louder footsteps (alerts sentries) |
| Crouch / Stealth | `C` | — | Quieter footsteps, slower speed |
| Pause Menu | `Esc` or `P` | Pause button | Freezes game loop, timers, and audio ducking |
| Quick Restart Level | `Backspace` (hold 0.5s) | Restart icon | Instantly resets the current chamber |

---

## 5. Prism Rotation & Light Reflection Puzzles

- **Light Emitters:** Fixed lantern sources emit a continuous, high-intensity **Fresnel Beam** in a cardinal or diagonal direction.
- **Rotating Prisms:**
  - **Mirror Prism (Single Reflection):** Reflects an incoming beam 90° (or 45° depending on orientation).
  - **Splitter Prism (Level 3+):** Splits one incoming beam into two perpendicular beams at reduced intensity.
  - **Filter Prism (Level 5+):** Converts beam color (e.g., **Amber** → **Cyan** or **Crimson**) to match color-coded receivers.
- **Rotation Rules:**
  - Prisms snap cleanly to **45° increments** (8 directions) with a mechanical brass *clack* and brief dust puff.
  - Beams trace instantaneously across the grid/chamber using raycasting until they hit a wall, closed door, prism, fog bank, or receiver.
  - **Line-of-Sight Safety:** Walls and closed opaque doors block beams; glass grates let beams pass through while blocking player movement.

---

## 6. Beacon Receivers & Puzzle-Solving Rules

- **Beacon Receivers** are brass parabolic coils mounted on walls or pedestals.
- **Unpowered State:** Dim slate-blue ring, silent hum.
- **Powered State:** Bright glowing amber (or matching color filter), rising harmonic chime, and particle sparks.
- **Charge Delay:** Some receivers lock instantly; heavy receivers (Level 4+) require **1.0–1.5 seconds** of continuous beam contact to latch.
- **Rule:** *All* required receivers in a chamber must be simultaneously powered (or latched) to power the chamber's Exit Bulkhead circuit. A faint floor conduit cable visually connects each receiver to the exit door so the player can always read the dependency without text clutter.

---

## 7. Doors, Keys, and Exits Mechanics

| Element | Behavior | Visual Signifier |
| --- | --- | --- |
| **Standard Bulkhead** | Opens automatically once its linked circuit (all Beacon Receivers) is powered. | Heavy steel door with status LEDs (Red = locked, Green = open) |
| **Keyed Gate** | Requires a matching **Brass Key** (or **Copper/Cobalt Key** in later levels). | Distinct key icon etched onto the door frame |
| **One-Way / Grate Door** | Blocks player movement but lets light beams pass through. | Vertical iron bars with glowing beam transmission |
| **Exit Airlock** | Glowing staircase/hatch leading to the next chamber once unlocked. | Pulsing warm beacon halo and floor arrow |

---

## 8. Sentry Patrol Behavior

**Iron Sentries** are brass-and-iron clockwork security automatons patrolling flooded corridors with a sweeping cone of cold red light.

### States (Finite State Machine)
1. **Patrol:** Walks a predefined waypoint loop at steady speed, pausing briefly to sweep its searchlight left and right.
2. **Suspicious (Alert Level 1):** Triggered when the player sprints nearby or briefly grazes the edge of the light cone. The cone turns amber-orange; the sentry walks toward the last heard/seen point and searches for 3 seconds.
3. **Chase (Alert Level 2):** Triggered on sustained sightline. The cone flashes crimson, a klaxon sounds, and the sentry pursues at 1.25× player walk speed.
4. **Return:** If the player breaks line of sight for 4 seconds, the sentry returns to its nearest patrol waypoint.

### Interaction with Light
- Direct **Fresnel Beams** temporarily **blind/stun** a sentry for **2.5 seconds** if aimed straight into its lens visor (giving skilled players a tactical tool).

---

## 9. Shadow Replay Mechanic (3-Second Delay)

The signature horror mechanic of Fresnel Periscope:

- Every frame, the game records the player's position and facing angle into a ring buffer covering the last **3.0 seconds** (`180` ticks at 60 Hz).
- After the initial 3-second grace period at level start, a **Shadow Echo**—a translucent, smoky-black silhouette with faint amber eyes—replays the player's exact path **3 seconds behind them**.
- **Rules:**
  - Touching your Shadow Echo deals instant capture/reset (with a brief static distortion flash and whisper sting).
  - You cannot backtrack directly along your own path without planning a loop around pillars or prisms.
  - **Interaction with Light:** If a bright Fresnel beam hits the Shadow Echo directly, it **slows and flickers**, giving you breathing room—it never fully dies, keeping tension high.
  - **Visual Telegraph:** A faint trail of evaporating ash/mist links your feet to where the Shadow Echo will emerge.

---

## 10. Moving Sea-Fog & Its Effects on Light

Drifting banks of **Sea-Fog** roll horizontally or diagonally across chambers on predictable sinusoidal cycles.

- **Light Attenuation:** When a Fresnel beam passes through dense sea-fog, its intensity drops by **50%–70%** and its beam visually scatters into a hazy cone.
  - Heavy/high-threshold receivers will **not** power up through dense fog unless a prism is close enough to reduce the distance through the fog.
- **Visibility:** Fog partially obscures distant sentry cones and walls, heightening the horror atmosphere.
- **Timing Windows:** Because fog moves in predictable cycles, players can watch the fog clear to verify receiver alignment or duck inside fog banks to briefly reduce sentry detection range.

---

## 11. All 7 Playable Levels (Difficulty Curve)

| # | Chamber Name | New Mechanic Introduced | Difficulty | Key Elements |
| --- | --- | --- | --- | --- |
| **1** | *The Entry Airlock* | Movement, rotating mirror prism, 1 Beacon Receiver, Exit | Tutorial / Easy | Safe chamber, no sentry, no shadow; teaches beam alignment |
| **2** | *The Cistern Gallery* | Brass Key + Keyed Gate + 2 Receivers | Easy | First multi-prism reflection chain around a glass grate |
| **3** | *The Echo Chamber* | **Shadow Replay (3s delay)** | Medium | Looping corridors force you to avoid backtracking |
| **4** | *The Watchman's Deck* | **Iron Sentry** patrol + Splitter Prism | Medium | First stealth + beam-stun opportunity; 2 simultaneous receivers |
| **5** | *The Fog Gallery* | **Moving Sea-Fog** + Color Filter Prism | Medium-Hard | Timed fog windows, amber/cyan beam routing, 1 sentry |
| **6** | *The Twin Engines* | 2 Sentries + Shadow Replay + Splitter + Heavy Receivers | Hard | Multi-key maze, overlapping fog banks, tight timing |
| **7** | *The Fresnel Summit* | All mechanics combined (Grand Finale) | Very Hard | Final concentric lens array, 2 sentries, dense fog, Shadow Echo, escape beacon |

---

## 12. Visual Style, Color Palette & Atmosphere

- **Visual Style:** Clean, moody 2D top-down vector/pixel-hybrid aesthetic with dynamic 2D raycast shadows, wet floor reflections, and subtle film grain/vignette.
- **Atmosphere:** Claustrophobic, rainy, maritime industrial horror—creaking brass, dark water sheen, warm hopeful lantern beams cutting through cold slate darkness.

### Color Palette

| Role | Hex | Usage |
| --- | --- | --- |
| Deep Abyss / Walls | `#0B0F14` | Outer void, heavy shadows, structural walls |
| Slate Steel / Floor | `#1C2530` | Wet iron grating, floor tiles, machinery |
| Brass / Prisms | `#B88A44` | Prism frames, keys, beacon housings, pipes |
| Fresnel Amber (Beam) | `#FFD27D` | Primary light beam, powered receivers, warm glow |
| Cyan Filter Beam | `#5CE1E6` | Filtered light beam, secondary receivers |
| Sea-Fog Tint | `#7E93A6` | Translucent drifting fog banks (25%–55% opacity) |
| Sentry Alert Red | `#E63946` | Sentry searchlight cone (chase), locked LEDs, warnings |
| Shadow Echo | `#05070A` | Near-black smoky silhouette with faint `#FFD27D` rim eyes |
| UI Text / Parchment | `#E8E2D5` | HUD labels, keeper logs, menu text |

---

## 13. HUD, Menus, Timer & Warning Messages

### In-Game HUD (Minimal, Diegetic-Inspired)
- **Top-Left:** Level indicator (`CHAMBER 03 / 07`) and key inventory icons.
- **Top-Center:** Optional Chamber Timer (`02:45` — turns red and pulses under 30 seconds).
- **Top-Right:** Receiver progress (`2 / 3 LIT`), Audio mute toggle, Pause button.
- **Bottom-Center (Contextual):** Brief control hint when near an interactable (e.g., `[R] Rotate Prism`, `[E] Take Brass Key`).

### Menus
- **Title Screen:** Live animated lighthouse beam sweeping through fog, title logo, `Play`, `Level Select`, `Settings`, `Controls`.
- **Pause Menu:** `Resume`, `Restart Chamber`, `Settings`, `Return to Title`.
- **Level Complete Overlay:** Clear time, receivers lit, stealth bonus, `Next Chamber` / `Replay`.
- **Game Over Overlay:** Cause of failure (`Captured by Sentry`, `Consumed by Your Shadow`, `Time Expired`) + instant `Retry`.

### Warning Messages (Brief Banner / Vignette Flash)
- `SHADOW EMERGING...` (at 2.5s before Shadow Echo spawns)
- `SENTRY ALERTED` (amber flash on suspicion)
- `SPOTTED — BREAK LINE OF SIGHT` (crimson flash on chase)
- `FOG BANK INCOMING` (cool mist pulse on dense fog cycle)
- `30 SECONDS REMAINING` (timer warning)

---

## 14. Sound Effects, Background Music & Accessibility

### Sound Effects (SFX)
- **Footsteps:** Soft metallic tap (crouch), steady clack (walk), loud echoing clang (sprint).
- **Prism Rotate:** Heavy brass gear *clunk-click*.
- **Beam Hum:** Subtle warm electrical drone near active beams.
- **Receiver Powered:** Rising resonant glass-harmonic chime.
- **Key Pickup / Door Open:** Crisp brass jingle; heavy pneumatic bulkhead hiss & thud.
- **Sentry:** Mechanical ticking footsteps, low sonar ping (suspicious), blaring brass klaxon (chase), static whine (stunned).
- **Shadow Replay:** Faint reversed breathing/whispering that grows louder with proximity.
- **Sea-Fog:** Muffled distant foghorn and rushing wind.

### Background Music
- Adaptive minimalist dark ambient soundtrack:
  - **Calm/Puzzle State:** Low cello drones, distant rain against glass, sparse echoing piano notes.
  - **Tension/Sentry State:** Subtle sub-bass heartbeat pulse and metallic bowed strings.
  - **Level Complete / Summit:** Brief warm major-chord lighthouse swell.

### Accessibility
- **Colorblind Support:** Receivers and filter prisms use distinct **shapes** (circle = Amber, diamond = Cyan, triangle = Crimson) in addition to color.
- **Relaxed Mode Toggle:** Disables fatal chamber timers and widens sentry stun duration.
- **Subtitles / Visual Audio Cues:** Optional directional ring indicators for sentry footsteps and shadow proximity.
- **Reduced Flash / Screen Shake:** Settings toggle to soften alert flashes and camera shake.
- **Independent Volume Sliders:** Master, Music, SFX, and Ambience.
