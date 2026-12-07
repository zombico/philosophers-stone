# Philosopher's Stone

**Play it now: https://zombico.github.io/philosophers-stone/**

> a cute-alchemy match-3 — swap reagents to transmute

A match-3 game that runs entirely in your browser — no server, no install, no account — in two depictions of one game:

- **HD** ([`hd/`](https://zombico.github.io/philosophers-stone/hd/)): the board in full light, each reagent a cut mineral on a slab of stone.
- **Classic** ([`game.html`](https://zombico.github.io/philosophers-stone/game.html)): the 32-bit cabinet.

Exported from [mojulo](https://github.com/zombico/mojulo) as recipes, not renders: `recipe/` is the sovereign source, `hd/index.html` and `game.html` are its deterministic derived renders.

## How to play

The board is an 8×8 grid of colored **reagent** gems. Swap two adjacent reagents to line up three or more of a color — they dissolve for score, the columns drop, fresh reagents refill from the top, and cascades chain on their own. The alchemy is in the **promotions**: a match bigger than three doesn't just clear, it transmutes —

- a line of **4** distils an **Aqua Vitae** that clears a whole row or column
- an L or T of **5** fires the **Athanor** furnace, bursting a 3×3
- a straight **5** brews the **Philosopher's Stone** itself — a prismatic bomb that transmutes every reagent of one color off the board

Two modes: **Free Play** (endless score-attack) and the **Alchemist's Trial** (timed level progression). Touch and keyboard both work; the cabinet is phone-postured.

## HD: the board in full light

The same referee, drawn in 3D. Each reagent is a mineral from mojulo's crystal library, cut and lit by a live crystal shader: its refractive index and dispersion, its colour from its absorption bands, and its own natural habit, so the stones tell apart by shape as well as colour:

| reagent | mineral | its shape |
|---|---|---|
| Cinnabar | cinnabar (glowing faintly: its index near 3 traps light) | a rhomb |
| Sulfur | citrine | a pointed prism, standing up |
| Vitriol | aquamarine | a six-sided prism, face on |
| Verdigris | emerald | a six-sided prism, standing up |
| Azurite | sapphire | a cabochon |
| Amethyst | amethyst | a brilliant |
| the Philosopher's Stone | opal | a cabochon |

An Aqua Vitae and the Athanor glow brighter and carry their marks (a bar, a ring). Its title menu offers three modes:

- **The Saga**: thirty levels, each a goal (a score, or so many of one reagent dissolved) in a move budget, with up to three stars. Win one and the next opens; tap (or press Enter) to play on.
- **Free Play**: endless score attack, as in the classic.
- **The Alchemist's Trial**: the classic's timed mode. Cross each level's target before the fire dies; every level burns shorter. The fire burns as a gauge under the goal on the classic's clock: it is lit by your first move, waits while a chain plays out, and wanes through the classic's stages (hale above half, waning to a quarter, dying below). New in HD, every run you dissolve feeds it: a second for the first, more for each step down a chain, never past the level's full fire.

The menu button (or Esc) returns to the title. Tap a stone and its neighbour to swap, or drag it; the arrows, Space and Enter work on a keyboard. The stones are lit as in a jeweller's light box, a bright field behind and above them, so each shows its colour through itself and the light in front sets its glints. They lie still until they move, and only the stones that move are animated: a swap turns them half round and tumbles them across their path; a falling stone drops square and rocks on its seat as it settles. The swaps, pops and falls keep the classic's timing, every fall landing together with its little bounce, and the fire burns in real seconds. The sound is the classic cabinet's own theme and foley, synthesized in the browser, starting on your first tap; the sound button or M mutes it. Its room is a stone cell; the light past white is still to come.

`hd/index.html` (~2 MB) carries three.js, the scene, the minerals' optics and the same reducer as the classic page. It opens straight from the filesystem too.

## How it was built with mojulo

Philosopher's Stone is a game in mojulo's **pixelizer register**, riding the same reducer-game seam as [Brickster](https://github.com/zombico/brickster):

- **The core is a pure reducer.** One function, `step(state, action) → state` — no DOM, no timers. The cascade is the data model, not a special case: match → clear → gravity → top-refill → re-match, looped until the board settles; combo chains fall out of the loop rather than living in bespoke code. The dice are seeded (mulberry32, carried in the state), so seed + input sequence replay to a byte-identical board — `Math.random` never appears.
- **Fairness is a tested invariant, not a hope.** The initial board spawns with zero pre-made matches, a legal swap always exists (a seeded reshuffle restores one if a settle leaves the board dead), and both guarantees have their own unit tests in the substrate.
- **The skin resolves state to pixels.** The 32-bit gem raster is SVG emitted by the pixelizer engine, with animated cascades (slide-swap, per-gem pop, slide-down drop). The doctrine is *raster = world, overlay = communication*: score, moves, and interstitials are real DOM text layered over the raster, never pixels.
- **The shell is the cabinet**, with a [beats](https://github.com/zombico/mojulo) music kernel that synthesizes the theme loop and foley cues in the browser from a tiny seeded score — no audio files, nothing sampled.

The minted artifact in mojulo is not this HTML — it is the small manifest in [`recipe/game.json`](recipe/game.json): engine, reducer, register, title, tagline, theme colors, music on. Mojulo regenerates the playable page from that recipe on every request; `export_game` captured one such render into this single self-contained file.

## How it works

There is no game server and no external dependency — `game.html` (~140 KB) carries the engine, the reducer, the skin, the shell, and the music kernel. Any static host serves it (GitHub Pages does here); opening it straight from the filesystem also plays, though some browsers mute the music from `file://`.

## Provenance

HD:

- sketch ref: `sk_philosophers_stone_hd` (a `stage` with a `match3` board: its menu on, opening on the saga, set alchemy, kit gothic-stone)
- manifest sha256/16: `3fe54bd21ab9b245` ([`recipe/hd.json`](recipe/hd.json))
- the board's stage as mojulo's quick goal `match3` lays it (`design_game({ quick: { goal: 'match3' } })`), exported by `export_model({ format: 'html' })`; unreleased: on mojulo's [`1207-puzzle-rail`](https://github.com/zombico/mojulo/tree/1207-puzzle-rail) branch

Classic:

- game ref: `sk_philosophers_stone`
- manifest sha256/16: `2fc8d59708094409`
- engine: pixelizer (single-file 2D reducer game)

On any host running mojulo, `recipe/game.json` reproduces this artifact: the manifest names the reducer and register, and the substrate re-emits the same page deterministically. Same recipe → the same game.
