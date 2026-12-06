# Pip & the Clockwork Garden

A complete, original point-and-click game for the make.fun bounty
**“Make the best point and click game”** (`best-point-and-click-game-20261206-2000`).

## The game

Pip the moth-keeper must wind three brass flowers before midnight so the
lanterns wake and the moths come home. The puzzle chain:

1. Talk to the Clockwork Gardener — he gives Pip a **brass key**.
2. Wind the **old clock** with the key — it wakes, and a moonflower blooms
   by the pond.
3. Pick the **moonpetal** — the brass flowers only wind while Pip carries it.
4. Wind all **three brass flowers** — the lanterns light, the moths arrive,
   and the garden wakes.

Mouse and keyboard (Tab / Enter / Space to use hotspots, R to restart,
Esc for a hint). Sounds are synthesized with WebAudio — no audio files.
The scene is a single self-contained `game/index.html`: inline SVG art,
CSS and JavaScript, no libraries, no network requests.

Deterministic states for screenshots: `?shot=start`, `?shot=play`,
`?shot=end`.

## Play it

Serve the `game/` folder with any static server and open `index.html`
in a desktop browser, e.g.:

```sh
cd game && python3 -m http.server 8123
# open http://localhost:8123/index.html
```

## Hand-in

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output
directory and writes `dossier.json` using `vendor/makefun-game.ts`
(copied unchanged from the competition kit):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
