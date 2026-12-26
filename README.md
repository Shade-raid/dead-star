# DEAD STAR PROTOCOL: INTERCEPT

**Arcade Edition** · デッドスター・プロトコール：迎撃

A top-down arcade space shooter in a single HTML file, presented as a program running on a mid-90s desktop. Pilot the last interceptor, recover the signal nodes and relight twelve constellations above a dead star.

## How to run

Open `dead-star-protocol-95.html` in a modern desktop browser. There is nothing to install or build, and no server or internet connection is needed. A keyboard is required; a mouse is recommended.

## Controls

| Input | Action |
|---|---|
| WASD / Arrow keys | Move |
| Space (hold) | Fire. Locks your heading, so you can back away while shooting |
| Left mouse (hold) | Aim at the cursor and fire |
| Shift | Dash: brief invulnerability, destroys enemies on contact |
| P / Esc | Pause |
| F2 | New game |
| M / N | Toggle sound / music |

On the title screen: **Enter**, **Space** or click to launch, **←/→** or **1–3** to choose difficulty, **H** for the manual, **S** for high scores.

## How to play

Each sector has **four signal nodes**. Touch all four to rebuild the constellation and move on. Every node you take calls in more hostiles. Your hull carries over between sectors, with a partial repair after each one.

When your hull reaches zero, your next ship launches. When the last ship is gone, you have a nine-second **CONTINUE?** countdown. Accepting gives you one more ship in the same sector.

### Difficulty

| | Easy | Normal | Hard |
|---|---|---|---|
| Ships | 4 | 3 | 2 |
| Hull repair per sector | 60 | 35 | 20 |
| Score multiplier | ×0.75 | ×1.0 | ×1.5 |

Hard also has faster, more numerous enemies that hit harder; Easy is the reverse.

### Hostiles

| Enemy | Behaviour | Hits |
|---|---|---|
| Fragment | Steady pursuer | 1 |
| Hunter | Fast, leads your path | 1 |
| Stinger | Keeps its distance and shoots (from sector 2) | 1 |
| Heavy | Slow and armoured | 5 |

### Weapon pickups

Destroyed enemies sometimes drop a timed weapon. A new pickup replaces the current one.

| Pickup | Effect | Duration |
|---|---|---|
| Spread | Three-bolt fan | 10 s |
| Rapid | Double fire rate | 10 s |
| Pierce | Heavier bolts that pass through enemies | 8 s |

### Sectors

1. The Watcher
2. Broken Ladder
3. The Open Gate
4. The Drowned Lens
5. Twin Serpents
6. The Hollow Crown
7. Dead Star
8. Silent Counter
9. Crossed Wires
10. The Long Tunnel
11. Moth-Eaten Star
12. The Last Signal

## Features

- Twelve sectors, each with its own constellation
- Synthesised sound effects and chiptune loop (Web Audio API)
- Top-five high score table per difficulty, with initials, saved in your browser
- A desktop to poke around: draggable windows, menus, Start menu, Run box and a few secrets
- No external libraries, images, fonts or audio files

## Tech

HTML, CSS and vanilla JavaScript, rendered on Canvas with a fixed-timestep game loop.
