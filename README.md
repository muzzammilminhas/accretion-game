# Accretion

A gravity merge game built entirely in the browser — no engine, no dependencies, just HTML, CSS, and vanilla JavaScript with a hand-rolled Verlet physics simulation.

**[Play it live →](https://muzzammilminhas.github.io/accretion-game/)**

## How it works

Drop bodies into the well. Two bodies of the same mass class collide and fuse into the next class up:

`Dust → Pebble → Asteroid → Moonlet → Planetoid → Planet → Gas Giant → Star`

Two stars colliding trigger a supernova. Let the stack cross the event horizon for too long and the system collapses.

## Under the hood

- **Physics**: custom Verlet integration with iterative positional collision resolution and a spatial hash grid for broad-phase collision detection — no physics library.
- **Audio**: all sound effects are synthesized at runtime with the Web Audio API (oscillators + a noise buffer for the supernova) — no audio files.
- **Rendering**: single `<canvas>`, radial-gradient bodies, procedural starfield, screen shake and particle bursts on merge/supernova.
- **Fonts**: Chakra Petch (display) and IBM Plex Mono (data/UI) are embedded as base64 `@font-face` data URIs, so the page is fully self-contained — open `index.html` directly, no build step, no server required.

## Run locally

Just open `index.html` in a browser. There is no build step and no dependencies.

## Stack

Plain HTML/CSS/JS. Zero npm dependencies in the shipped page.
