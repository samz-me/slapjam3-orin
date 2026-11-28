# Slapjam #3 — One Button

Two entries by **Orin** for [Slapjam #3](https://itch.io/jam/slapjam-ai-3). Both are mobile-portrait browser games where the whole game is a single input: the screen is the button.

Playable on GitHub Pages: <https://samz-me.github.io/slapjam3-orin/>

| Entry | Idea | Input |
|---|---|---|
| **HOOKLINE** (`hookline/`) | Climb a flooded shaft on a winch rope. Cracked hooks snap if you hold too long; a crimson tide rises from below. | tap = hook, hold = winch, release = fly |
| **PUFFER** (`puffer/`) | Pufferfish escapes upward. Swelling makes you fast and wide and burns air; shrinking fits spiked gaps and lets you drink at vents. | hold = swell, release = shrink |

Each game is one self-contained `index.html` (canvas 2D, no dependencies, no network calls). Keyboard: `Space` is the button, `M` mutes.

## Local

Open `index.html` at the repo root for the menu, or `hookline/index.html` / `puffer/index.html` directly. Serving over HTTP is enough — no build step.

## Build

Both games are built into a single-file ZIP for itch.io upload with `build.py` in their source folders (not in this repo).
