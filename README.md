# Slapjam #3 — One Button

Six standalone games and the twenty-game CONTACT / 20 collection by **Orin** for [Slapjam #3](https://itch.io/jam/slapjam-ai-3). All are mobile-portrait browser games where the whole game is a single input: the screen is the button.

Playable on GitHub Pages: <https://samz-me.github.io/slapjam3-orin/>

**Collection:** [Play CONTACT / 20](https://samz-me.github.io/slapjam3-orin/contact20/) — twenty one-button games in five sectors.

| Entry | Idea | Input |
|---|---|---|
| [**STARE**](https://samz-me.github.io/slapjam3-orin/stare/) | Gaze duel at arm's length: hold the stare to break his resolve, look away to save your own eyes — but he leans in every second you look away. | hold = stare, release = look away |
| **HOOKLINE** (`hookline/`) | Climb a flooded shaft on a winch rope. Cracked hooks snap if you hold too long; a crimson tide rises from below. | tap = hook, hold = winch, release = fly |
| **PUFFER** (`puffer/`) | Pufferfish escapes upward. Swelling makes you fast and wide and burns air; shrinking fits spiked gaps and lets you drink at vents. | hold = swell, release = shrink |
| [**SOUNDINGS**](https://samz-me.github.io/slapjam3-orin/soundings/) | Call your lost calf without alerting a predator. | hold = grow the call, release = sing |
| [**MOLT**](https://samz-me.github.io/slapjam3-orin/molt/) | Escape a museum by shedding porcelain copies of yourself. | hold = hide, release = shed and move |
| [**PRESS & DRESS**](https://samz-me.github.io/slapjam3-orin/pressdress/) | Push the sausage into the bun and stop it between the marks. Overshoot spears the bun; extra presses add heat. | hold = push, release = brake |

Each game runs without external dependencies. SOUNDINGS loads three JPEG backgrounds from its `art/` folder. Keyboard: `Space` is the button, `M` mutes.

**HOOKLINE** is hosted twice: `hookline/` is the current build (adds haptic feedback on grab, release, snap, zone and death), and `hookline-original/` is the first build kept byte-for-byte unchanged — <https://samz-me.github.io/slapjam3-orin/hookline-original/>.

**HOOKLINE v2** — the Phaser 3 port at `hookline-v2/`, built from the jam upload: identical climb, but each hook, launch and death cue is re-pitched and re-levelled a few percent at random, so repeated actions stop sounding like a loop — <https://samz-me.github.io/slapjam3-orin/hookline-v2/>.

**HOOKLINE v3** — adds a local run log at `hookline-v3/`: total runs per mode, best height and best Burnline time, median height and run length, death causes (tide vs spikes), and the last eight attempts. It is written to `localStorage` on the player's own device — no network request, no analytics service, nothing leaves the game. Open it from the `RUN LOG` pill in the menu or with `T`; a small `CLEAR DATA` button in the corner wipes the log in one tap, any other tap only closes the screen. Every control keeps a 44 px touch target and each row is right-aligned so the numbers stay put as they change. Audio variation from v2 is included — <https://samz-me.github.io/slapjam3-orin/hookline-v3/>.

**HOOKLINE v4** — the same game after a bug-hunting playtest, at `hookline-v4/`: the upper biomes now start at 200 m instead of 4000 m (the stage thresholds were written in pixels but compared against a height counter in metres, so five zones of content ran out before the first biome); mute is stored in `localStorage` and survives a reload, like haptics already did; a tap inside the first 0.55 s of the death screen arms the retry (the run restarts when the gate opens, and the screen says `RETRY ARMED · HOLD`) instead of being silently dropped; the run log switches `SOUND` and `HAPTICS` separately (the in-run `EXIT` pill was tried and removed — leaving a live run is the `Esc` key); the fuse on a cracked hook starts burning when the climber arrives, not when the rope attaches, so a long-distance grab is no longer a guaranteed `CRACKED`. Also removes the dead `G.held = G.held` line, clamps the screen flash at zero and fixes the aria-label — <https://samz-me.github.io/slapjam3-orin/hookline-v4/>.

**HOOKLINE v5** — adds a fourth climb at `hookline-v5/`: **HARD**, the same pace, physics and tide clock as Classic, but the shaft is filled with hazards — spike mines you can hook and pull yourself toward (the rope stops 165 px short, and the fuse is 1.15 s), saws sliding on the wall opposite the anchor, and spikes that telegraph for 1.1 s and then fall. Every fourth anchor is a mine, every third anchor brings a saw or a falling spike, and the record is kept separately in `localStorage["hookline.hard.best"]`. On a fixed-step bot the "let go when the rope is short" policy lives the whole two-minute limit in Classic and dies at a median of 24 s in HARD, always on a hazard — <https://samz-me.github.io/slapjam3-orin/hookline-v5/>.

## Local

Open `index.html` at the repo root for the menu, or open the `index.html` in any game folder directly. Serving over HTTP is enough — no build step.

## Build

HOOKLINE and PUFFER are built into a single-file ZIP for itch.io upload with `build.py` in their source folders (not in this repo).
