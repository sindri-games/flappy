# Flappy

A Sindri genre showcase: one-button flight through scrolling gaps. Read
README.md for the controls and how to run it.

- The game is scene data and Decay in `assets/`. Keep gameplay there; the Rust
  crate is only the headless test harness and holds no game code.
- Keep it deliberately small: one scene, a handful of scripts, engine-native
  visuals.
- Build against the engine commit in `.sindri-engine`. Move it only with
  `python3 tools/pin_engine.py <commit>`, which updates Cargo.toml too.
- Before pushing, run `cargo test`, and with the engine's tools at the pinned
  commit, `decay-lsp --check .` and `sindri project check .` (see README.md).
- For engine behaviour, Decay and the scene format, read the engine's
  `AGENTS.md`, `docs/scripting.md` and `decay/LANGUAGE.md` at the pinned commit.
- A missing engine capability is fixed in vardirhq/sindri-engine, generally,
  never worked around here. Then move the pin.
