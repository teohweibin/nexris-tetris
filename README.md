# NEXRIS — Resonance of the Blocks

> A cozy, hand-drawn watercolor & ink block-puzzle arena inspired by coastal indie aesthetics and modern competitive Tetris, built with pure HTML, CSS, Canvas, and the Web Audio API.

🎮 **Play it live:** [https://teohweibin.github.io/nexris-tetris/](https://teohweibin.github.io/nexris-tetris/)

---

## Features

### 🕹️ Game Modes
- **MARATHON** — Endless climb through 15 accelerating gravity levels. Chain T-Spins and Back-to-Backs for massive scores.
- **40L SPRINT** — Clear 40 lines as fast as possible with millisecond timing, live PPS telemetry, and rank grading (`S+` to `C`).
- **2M BLITZ** — Two-minute score attack with escalating level multipliers.
- **ZEN** — Zero-pressure infinite practice mode with automatic board clearing if you stack to the top.

### ⚡ Modern Tetris Engine (SRS & Tuning)
- **Full SRS Rotation & Wall Kicks** — Clockwise, counter-clockwise, and 180° rotations with official `I` and `JLSTZ` kick tables and 2 hidden buffer rows.
- **T-Spin & All Clear Detection** — 3-corner T-Spin (Mini & Full) and Perfect Clear detection with dedicated callouts and bonuses.
- **Back-to-Back (B2B) & Combo (REN) Chains** — 1.5× multiplier on consecutive difficult clears and escalating combo bonuses.
- **500ms Lock Delay** — Standard lock delay (up to 15 move/rotate resets) with a live lock progress indicator under the board.
- **5-Piece Next Queue & Hold** — Full 5-piece preview queue and swap-hold slot with lock state feedback.
- **Custom Handling (DAS / ARR / SDF)** — Competitive tuning presets (*Standard*, *Competitive*, *Hyper 0 ARR*) and custom sliders persisted in `localStorage`.

### 🏆 Gamification & Progression
- **Player XP, Levels & Rank Tiers** — Earn XP every run and climb ranks from `D` through `S+`, `SS`, `U`, and `X`.
- **Post-Run Breakdown** — Match summary with Performance Grade, New Personal Best badges, PPS, Max Combo, Max B2B, Tetrises, and T-Spins.
- **12 Unlockable Badges** — Achievements such as *Spin Doctor*, *Overdrive*, *Chain Reaction*, *Clean Slate*, and *Cyber Runner* with live unlock toasts.

### ✨ Visual Juice & Audio
- **Hand-Drawn Watercolor Aesthetic** — Seafoam ocean backdrop with drifting ink waves, coastal lighthouse & sandy cove illustration, cream parchment panels, pill buttons, pastel inked blocks, hard-drop trails, and floating seafoam bubble particles.
- **5 Watercolor Palettes** — Switch anytime in the top-right bar (*Seafoam Cove*, *Sunset Lighthouse*, *Matcha Meadow*, *Starry Tide*, *Sakura Harbor*).
- **Cozy Web Audio Synth** — Soft marimba/chime sound effects with combo-pitched clear harmonies, countdown chimes, mute toggle, and volume slider.
- **Touch Controls** — Responsive on-screen touch pad on mobile and coarse-pointer devices.

---

## Controls

| Key | Action |
|---|---|
| `←` / `→` | Move left / right (with custom DAS/ARR) |
| `↓` | Soft drop (custom SDF) |
| `Space` | Hard drop (instant lock) |
| `↑` / `X` | Rotate clockwise |
| `Z` / `Ctrl` | Rotate counter-clockwise |
| `A` | Rotate 180° |
| `Shift` / `C` | Hold / swap piece |
| `R` | Quick restart |
| `Esc` / `P` | Pause / Resume |

---

## Tech Stack

- **HTML5 Canvas** — Board rendering, 5-piece queue, ghost outline, hard-drop trails, and particles
- **CSS Variables & Animations** — Theme switching, board impact nudges, and HUD telemetry
- **Web Audio API** — Procedural sound synthesis
- **`localStorage`** — Career XP, rank rating, mode PBs, achievements, handling tuning, and theme persistence

---

## How to Play

NEXRIS is a **zero-dependency, single-file web app**. Open `index.html` in any modern browser—no build step or server required.
