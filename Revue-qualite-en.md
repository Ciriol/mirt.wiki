# Quality review — expert Rust & architecture (2026-12-18) (English)

> 🇬🇧 **English** · 🇫🇷 [Version française](Revue-qualite)

Framework: Rust API Guidelines, 2024 edition, library best practices 2025-2026.
Full detail: note 09 of the mirt vault.

## Review verdict (0.2.0)
Solid for an internal 0.x, not ready for shared use: broken encapsulation
(`pub nodes`), placeholder docs, no `[lints]`.

## Fixes applied in v0.3.0 (commit 61a152f)

- `Graph.nodes` **private** + `nodes()` accessor — invariants can no longer be
  violated by direct mutation (breaking, migration note in README)
- public docs cleaned (0 placeholders), `#[non_exhaustive]` on
  `LinkError`/`Status`/`SortMode`, `#[must_use]` on 24 pure queries,
  `filter(impl Fn)`, `PartialEq/Eq` for `Graph`
- `[lints]`: `missing_docs=warn`, `unsafe_code=forbid`, clippy `unwrap_used=deny`
- stronger CI: `--all-features`, `cargo doc --no-deps` — run 49424698705 green

## Deferred before v1

Test split, perf (`validate_new_link`, `transitive_reduction`), `expect()`
outside tests, `cargo audit`/`deny` in CI. See [[Roadmap-en]].
