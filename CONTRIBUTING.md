# Contributing to BeichenMC

Thank you for contributing to BeichenMC and its official MIT WebAssembly plugin ecosystem!

## Licensing & Compliance Requirements

1. **MIT License:** All contributions to public repositories under `github.com/beichenmc` are licensed under the MIT License.
2. **Minecraft EULA (Zero Mojang Assets):**
   - Never commit Mojang-copyrighted assets, JSON/NBT data tables, `.jar`/`.class` files, localization files (`en_us.json`), or decompiler citations/snippets.
   - Core builds must compile from source with zero Java and zero Mojang assets; run `cargo run -p beichen-vanilla-extract -- check-eula` in `beichenmc` before submitting a PR.
3. **Independent Plugin Implementations:**
   - Never copy or translate code, language catalogs, or documentation examples from GPLv3, AGPL, or proprietary plugins.
   - Implement interoperability independently from public command/permission schemas, configuration formats, or open wire protocols, and preserve each plugin's `## Interoperability Notice`.

## Building & Testing WASM Plugins

```bash
rustup target add wasm32-wasip2

# Run unit tests on your host target
cargo test --target <host-triple>

# Build the release WASM component
cargo build --release --target wasm32-wasip2
```

## Pull Request Checklist

- Code is formatted with `cargo fmt` and compiles cleanly without new warnings.
- Unit tests pass on host target and (for plugins) `cargo build --release --target wasm32-wasip2` succeeds.
- Performance-sensitive paths avoid unnecessary per-tick O(players²) work, unconditional packet broadcasts, and hot-loop allocations.
