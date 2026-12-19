## Rust crate

Run `python scripts/sync.py` from the repository root, then `cd rust && cargo test`.

Use `openhalal::check("pork", &[], &[], &[])`. The crate embeds the shared rules and uses fancy-regex for lookarounds. Its `\b` is Unicode-aware, like Python and unlike JavaScript. Patterns run against normalized lowercase text, following the current JS reference. No crates.io publication is included.

Reference: [fancy-regex](https://docs.rs/fancy-regex), [JS engine](../js/engine.js).
