# Releasing fframes-python

1. In `Blockether/fframes`, fetch `upstream` and merge `upstream/main` into `main`. Keep the fork fixes. Run `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test -p fframes`, `cargo test -p fframes --features compile-time-svgtree`, and `cargo test -p e2e-tests --test render_smoke`. Push `main` and record its full SHA.
2. In `fframes-python`, set that SHA in all five `rev` entries in `Cargo.toml`. Bump the version in `Cargo.toml` and `pyproject.toml` and update `Cargo.lock`. Build a wheel with `maturin build --release --locked` and run `pytest tests` and `python tools/smoke.py` with the installed wheel. Generate the release lockfile without a local `.cargo/config.toml` patch.
3. Commit and push `main`, tag that commit with the matching `vX.Y.Z`, and push the tag. Run `gh run list --workflow Wheels --branch vX.Y.Z` and `gh run watch RUN_ID --exit-status`. Confirm `gh release view vX.Y.Z --json assets` lists four wheels: macOS arm64, Linux x86_64, Linux aarch64 and Windows x86_64.
4. In `Blockether/vis-reel`, replace all four wheel URLs with the new release assets and bump its version. Test GIF export and flicker detection before pushing its matching release tag.

## CPU renderer regression

svgr can discard a freshly rendered static layer when its 64 MiB permanent cache is full. Keep the CPU renderer on its bounded LRU-only cache until svgr draws rejected layers. `static_groups_draw_after_the_raster_cache_would_fill` checks that the seventeenth 4 MiB layer is visible across two frames. `static_use_inside_an_animated_group_moves_by_fractional_pixels` checks that fractional translation does not reuse an integer-aligned layer. Run both with `compile-time-svgtree` enabled.
