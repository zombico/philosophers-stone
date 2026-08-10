# Philosopher's Stone

A standalone playable game exported from [mojulo](https://github.com/zombico/mojulo) — recipes, not renders: `recipe/` is the sovereign source, everything else is its deterministic derived render.

> a cute-alchemy match-3 — swap reagents to transmute; promote matches into Aqua Vitae, the Athanor furnace, and the Stone itself (Free Play or the timed Alchemist’s Trial)

## Provenance

- game ref: `sk_philosophers_stone`
- manifest sha256/16: `2fc8d59708094409`
- engine: pixelizer (single-file 2D reducer game)

## How to play

Serve this folder with any static server and open `game.html`:

```bash
npx serve .        # or: python3 -m http.server
```

GitHub Pages works as-is (the folder has zero external dependencies — no CDN, no
network fetches at play time). Opening `game.html` straight from the filesystem
(`file://`) also plays, though some browsers block the music track there — a
static server restores it.

## How to re-mint

On any host running mojulo, the recipes under `recipe/` reproduce this artifact:
each `recipe/<ref>.json` is a world manifest (`compose_world` + its `game:`
channel mints the level), and `recipe/game.json` is the game manifest
(`create_game` promotes the levels back into this shell). Same recipes → the
same game, byte-for-byte where it matters.

## Files

- `game.html` — 138 KB
- `recipe/` — 0 KB
