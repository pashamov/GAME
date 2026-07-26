# PIXEL RUNNER

A retro 8-bit browser game in the spirit of *Lode Runner*: dig through the bricks, dodge the guards,
grab every coin, then climb out through the exit ladder.

### ▶ [Play it here](https://pashamov.github.io/GAME/)

The **entire game is one file** — [`index.html`](index.html). No build step, no dependencies, no
network. HTML5 Canvas + vanilla JS, and every sprite is drawn in code as a pixel matrix. Download
the file and it runs offline by double-clicking it.

## Controls

| Action | Keys |
| --- | --- |
| Move | `←` `→` (or `A` `D`) |
| Climb ladders / drop from ropes | `↑` `↓` (or `W` `S`) |
| Dig left / right | `Z` / `X` |
| Pause | `P` |
| Restart level | `R` |
| Mute | `M` |

Press **Enter** to start. On phones and tablets on-screen buttons appear automatically and the
canvas scales to fit the screen.

## How to play

Collect all the gold on a level and the exit ladder appears at the top — along with an optional
bonus heart worth an extra life. Guards chase you and will pick up any coin they walk over, so you
have to get it back from them.

Dig a hole next to a guard and it falls in. **One guard per hole:** the next one runs across its
head, so two holes side by side catch two guards. A hole grows its brick back after a while and
buries whoever is still inside — including you, so don't linger in your own pit.

Five levels, and the guards get faster on each one.

## Development

[`CLAUDE.md`](CLAUDE.md) documents the architecture — the tile grid and its three layers, the shared
movement code, hole timing, guard AI, and the rendering pipeline.
