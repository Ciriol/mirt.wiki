# mirt-core roadmap (English)

> 🇬🇧 **English** · 🇫🇷 [Version française](Roadmap)

History and discussions from working sessions (project vault, notes 03/05/10/11).

## Delivered

- [x] **v0.5.0** (2026-12-15) — "date node" rule made opt-in: `DateRooted<C>`
  combinator (`Graph<DateRooted<Multitree>>` = previous behaviour),
  `validate_new_link` no longer hard-codes `is_date_node`,
  `Constraints::check_link` receives `(g, origin, dest)` with the graph generic
  over `G`. Published on crates.io + GitHub release v0.5.0 + green CI
  (run 49613996327). Commit `4803ec6`. Bilingual FR/EN GitHub surface
  (README.fr.md, issue/PR templates, wiki).
- [x] **v0.1.0** (2026-12-18) — strict multitree extraction from grit-rs: model + 16 algorithms + random generator + date helpers; published on crates.io; consumed by grit-rs 4.3.0 via re-export.
- [x] **v0.2.0** — generalized constraints: `Graph<C: Constraints = Multitree>`, `Dag` variant, plural `lowest_common_ancestors`, `random_dag`; published crates.io + GitHub release + CI fixed (`--locked` removed from MSRV job, Cargo.lock gitignored).
- [x] **v0.4.0** (2026-12-15) — general-purpose library: `Graph<C = Multitree, N = Node, E = ()>` (payload via `NodeData` trait, edge weights `link_weighted`/`edge_weight`), `dijkstra`/`astar` (`shortest_path`), dominators (`dominators`, Cooper-Harvey-Kennedy 2001), `petgraph-compat` feature (`visit` traits of petgraph on `&Graph`). Breaking: `Constraints::check_link` generic over `N`/`E`. Tests: 34 lib + `tests/generic_payload.rs` integration + doctests, clippy 0 warning. Commit `4d62a37`.
- [x] **v0.3.0** — expert review fixes: `Graph.nodes` private + `nodes()`, public docs cleaned, `[lints]`, `#[non_exhaustive]`, `#[must_use]`, `filter(impl Fn)`, `PartialEq/Eq`; published crates.io + GitHub release v0.3.0; green CI (run 49424698705).

## In progress / to do before v1 (discussed, not yet coded)

- [ ] **Adapt grit-rs to 0.5.x** (breaking: `g.nodes` → `g.nodes()`, wildcard arm on `#[non_exhaustive]` enums, generic `Constraints::check_link`, date-node rule now opt-in via `DateRooted`)
- [ ] **"DAG meld" variant** for `Graph<Dag>` (v0.3.0 keeps `meld` reserved to `UniquePath`, cf. Demaine et al.) — issue to open
- [x] **Split tests** (2026-12-15) — 25 tests moved from src/model.rs to tests/model.rs (1876 → 1412 lines), commit 3b02272
- [ ] **Perf**: `validate_new_link` clones the whole graph per link (O(V+E); `meld` O(E·V+E)); `transitive_reduction` calls `paths_between` per edge
- [ ] **`expect()` outside tests** → `debug_assert!` + `unreachable!()` or `Err`
- [ ] **CI**: `cargo audit` / `cargo deny`
- [ ] v1.0 when the API is judged stable

## Watchlist (2026-12-18)

- LCA in general DAGs: strict/general dichotomy of arXiv:2511.07965
- Polytree learning: arXiv:2605.03622; multitrees via path queries: arXiv:2208.04216
- Storage: Prolly trees (Dolt), Merkle DAGs, succinct DAG compression (SEA 2026)
See [[References-scientifiques-en]].
