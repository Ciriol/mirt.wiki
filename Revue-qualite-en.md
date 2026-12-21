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

## Deferred before v1 (review state, 2026-12-18)

Test split, perf (`validate_new_link`, `transitive_reduction`), `expect()`
outside tests, `cargo audit`/`deny` in CI. See [[Roadmap-en]].

## Follow-up — state at 2026-12-21 (v0.15.0)

Tracking of the deferred items:

- **Test split** ✅ (2026-12-15, commit `3b02272`);
- **`validate_new_link` perf** ✅ (v0.7.0: per-link graph clone removed,
  ~1 ms → ~36 µs; see [[Benchmarks-en]]);
- **`transitive_reduction`** ✅ (v0.14.1, lot C: exponential → polynomial,
  ~28% faster);
- **`cargo audit` / `cargo deny` in CI** ✅ (v0.14.0);
- **`expect()` outside tests**: not tracked here — to check before v1.0.

### Code-scanning security audit (2026-12-21)

- **Lots A+B** (v0.14.0, PR #10/#11): 11 alerts fixed — `meld` conflict ids,
  `node_bound` with stable ids, `has_back_edge` on disconnected components,
  Kahn traversal termination on incoherent graphs, cycle-safe `height`,
  panic-free hashing/`compact_ids`/`backprop`/`sort_children`, orphan-weight
  filtering + bounded path reconstruction.
- **Lot C** (v0.14.1, PR #18): alert #4 (XML injection in `to_graphml`) and
  alert #6 (exponential `transitive_reduction`) fixed; alert #5 (`to_dot`)
  dismissed as false positive; issue #15 (validating `Deserialize`) closed as
  not planned — design decision to re-arbitrate before v1.0.
- **Perf follow-ups** (PR #16/#19): guard overhead recovered without weakening
  guarantees — every benchmark back at or below the v0.13.0 baseline
  (see [[Benchmarks-en]]).
- **First external contribution**: PR #8 (@Song-d-s), thanked in the v0.14.0
  release; PR workflow in effect since (see `CONTRIBUTING.md`).
