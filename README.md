# Flappy · Air Mail

Play it at <https://sindri-games.github.io/flappy/>.

Fly a seaside mail route with one button. Each pair of striped beacons you pass adds one delivery to the score.

The game exists to prove a compact, readable Decay-first arcade loop rather than to reproduce the original Flappy Bird art or branding. Gameplay is authored in the scene and Decay: flap impulse, gravity-driven flight, scrolling obstacles, scoring, collision death, and restart.

## Controls

- **Tap / click / Space / W / Arrow Up** — flap
- **The same, a moment after a crash** — restart

Gaps change height every lap and the course speeds up as the score climbs.
The envelope counts deliveries. The flight ticket shows the score and the
best run of the session.

## Parallax

`assets/scripts/coast.decay` moves the distant bay a little as the courier
climbs and crosses the coast. Clouds, gulls, sailboats and two rows of waves
use `Drift` in `assets/flappy.scene`. Each layer has a fraction of the course
speed for flight and a separate idle speed. The near waves pass faster than
the towers. Each wave row spans 36 world units with six tiles spaced six
units apart and a slight overlap to keep seams closed.

## Scope

Keep this showcase deliberately small: one scene, a handful of scripts, simple engine-native visuals, and a deterministic harness test that plays through a gap and then crashes. It should be useful as a project somebody can copy when starting a one-button arcade game.

## Development

Flappy is a [Sindri](https://github.com/vardirhq/sindri-engine) project: the
game is `assets/` (one scene and its Decay scripts), and `src/` with `tests/`
is a headless harness that plays it. It builds against the engine commit in
`.sindri-engine`; `python3 tools/pin_engine.py <commit>` moves the pin.

```sh
cargo test                     # plays the game headlessly against the pinned engine
```

For the project checks, use the engine's tools at the same commit:

```sh
git clone https://github.com/vardirhq/sindri-engine ../sindri-engine
git -C ../sindri-engine checkout "$(cat .sindri-engine)"
cargo run -q --manifest-path ../sindri-engine/Cargo.toml -p decay-lsp -- --check .
cargo run -q --manifest-path ../sindri-engine/Cargo.toml -p sindri-cli -- project check .
cargo run -q --manifest-path ../sindri-engine/Cargo.toml -p sindri-cli -- play run . \
  --steps "wait:0.5 key:Space wait:1 expect:started=1"
```

CI runs all of these on every pull request and deploys `main` to Pages. A
nightly run checks the game against the engine's `main`, so a breaking engine
change shows up within a day.

The game's history before it moved here is in
[vardirhq/sindri-engine](https://github.com/vardirhq/sindri-engine) under
`games/flappy`; this repository carries those commits.
