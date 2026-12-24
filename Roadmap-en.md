# mirt-core Roadmap

> 🇬🇧 **English** · 🇫🇷 [Version française](Roadmap)

Wiki mirror of the repo's `docs/roadmap.md` (source of truth).
Last updated: **2026-12-21** (state: **v0.15.0** published).

## Delivered ✅

| Version | Date | Content |
|---------|------|---------|
| v0.1.0 | 2026-12-14 | Extracted from grit-rs, strict multitree, first crates.io publication |
| v0.2.0 | 2026-12-14 | Generalized constraints `Graph<C: Constraints>`, `Graph<Dag>`, plural LCA |
| v0.3.0 | 2026-12-15 | Expert review fixes: private `nodes`, `#[non_exhaustive]`, `[lints]` |
| v0.4.0 | 2026-12-15 | Generic payload `N: NodeData`, edge weights `E`, dijkstra/astar, dominators, petgraph-compat |
| v0.5.0 | 2026-12-15 | `DateRooted<C>` opt-in, default constraints purely structural |
| v0.5.1 | 2026-12-15 | Bilingual docs updated on crates.io |
| v0.5.2 | 2026-12-15 | Complete French user documentation in `docs/` |
| v0.6.0 | 2026-12-16 | Genericity `Ix: IndexType` (u16/u32/u64/…) |
| v0.7.0 | 2026-12-20 | `remove_node` + stable ids, `dag_longest_path` O(V+E), incremental transitive closure |
| v0.7.1 | 2026-12-20 | Diamond detection fix, import robustness hardening |
| v0.8.0 | 2026-12-20 | `date` module (DateRange, parse_date_flexible), `entropy` module, `vault_import` example, bilingual docs, AGENTS.md |
| v0.9.0 | 2026-12-20 | `topological_generations()` (layers), `to_dot()` (Graphviz export), enriched keywords/topics |
| v0.10.0 | 2026-12-20 | `lexicographical_topological_sort()`, `edge_weight_mut()`, `to_graphml()`, `to_node_link_json()` |
| v0.11.0 | 2026-12-20 | `unchecked` feature (fast build without validation), cross-library benchmarks documented |
| v0.11.1 | 2026-12-20 | TUI snapshot PNG fix (white-on-white `Color::Reset`), regenerated assets |
| v0.12.0 | 2026-12-20 | `phylo.rs` example (Newick parser, MRCA, hybridization detection), phylogenetics in domains |
| v0.13.0 | 2026-12-20 | `vault_health.rs` example (vault diagnostic: orphans, broken links, hubs, backlinks, constraint verdict) + shared parser, CI example tests, supply-chain |
| v0.14.0 | 2026-12-21 | Zero-install interactive demo (Binder + Codespaces + GESIS mirror), **security audit lots A+B** — 11 code-scanning alerts fixed, first external contribution (PR #8), release tooling (git-cliff, release-plz dry-run), PR workflow in effect |
| v0.14.1 | 2026-12-21 | **Security audit lot C** — XML escaping in `to_graphml` (alert #4), polynomial `transitive_reduction` (alert #6, also ~28% faster); **perf follow-ups** (PR #16/#19): every benchmark back at or below the v0.13.0 baseline, `dag_longest_path_weighted` 63% faster than pre-fixes |
| v0.15.0 | 2026-12-21 | **Whole-graph validation, declarative builder, atomic transactions** — integration plan from the Radiate analysis (PR #20–#23): `validate_global()` + `GlobalConstraints` + witnessed `ValidationError` (PR #21), `GraphBuilder` fail-closed with op-indexed errors and references before declaration (PR #22), `Graph::transaction()` clone-on-write + `duplicate_subtree`/`meld` migrations + strict `try_compact_ids()` (PR #23); phase-0 closure characterization, dormant-closure decision (PR #20) |

Dates above are local publication dates (CET, UTC+1) — crates.io displays UTC
dates, which shift versions published around midnight (e.g. v0.3.0, v0.6.0).

## Planned Next Steps 📋

### Short term (v0.15.x)
- [ ] Stabilize public API in preparation for v1.0
- [ ] Full security audit before v1.0 — **lots A, B and C resolved**
      (v0.14.0 + PR #18); issue #15 (validating `Deserialize`) closed as
      not planned — design decision to re-arbitrate before v1.0 if needed
- [ ] Milestone v1 quick wins (GitHub issues): cargo-deny warnings (#3),
      ab_glyph → skrifa migration (#4, RUSTSEC-2026-0192), criterion 0.8 vs
      MSRV 1.89 arbitration (#5)
- [ ] Add import examples for target domains (see below)

### Before public outreach (emails drafted, nothing sent yet)
- [ ] Deep performance research of the whole chain (build → validation →
      query → export, including in the Binder environment)
- [ ] Connectable demo datasets, bounded in size/complexity

### Medium term (v0.15+ → v1.0)
- [ ] **v1.0.0** when the API is deemed stable — strict SemVer from there,
      after the security audit
- [ ] Continuous integration with grit-rs (backward-compatible re-export)
- [ ] Complete benchmark suite vs petgraph/daggy/rustworkx (cross-library
      build/query benchmarks done in the v0.10/v0.11 era — extend to more
      operations)
- [ ] KM Phase 2 (tags, local graph view, unlinked mentions) — issue #6
- [ ] Generalized import router (detect & dispatch) — issue #7
- [ ] Python bindings (PyO3/maturin): cost analyzed 2026-12-20, deferred —
      revisit after v1.0

### Library comparison — remaining gaps (updated 2026-12-22)

Full section in the repo's `docs/roadmap.md`. Key points:

- **`petgraph-compat` surface documented and verified** (2026-12-22):
  [docs/petgraph-compat.md](https://github.com/Ciriol/mirt/blob/master/docs/petgraph-compat.md) —
  algorithms compiled **and run** on `&Graph` against petgraph 0.8.3
  (toposort, SCC, reachability, dominators, bridges, greedy matching, DOT
  export). Honest finding: weighted algorithms (dijkstra, flows,
  page_rank…), VF2, maximal cliques do not compile on `&Graph` today
  (missing visit-trait impls, `IntoEdges`/`NodeCount`/…) — the previous
  « every petgraph algorithm » claim was inaccurate, corrected everywhere.
- **jgrapht-rs** (official Rust port of JGraphT, crate `jgrapht` 1.0.2,
  d-michail, created 2026-10): covers most algorithmic gaps (centralities,
  k-core, clustering, label propagation, modularity, LCA, readers) but
  none of mirt's core differentiators (strict anti-diamond multitree,
  `Graph<C: Constraints>`, `DateRooted`, date/entropy modules,
  transactions). EPL-2.0/LGPL-2.1 license vs MIT, young adoption
  (~300 downloads) → complement and inspiration for priorities, not a
  dependency.
- **Integration plan tracked as GitHub milestones**: v0.17.0 (issues #37
  docs + #38 closeness/harmonic centralities), v0.18.0 (#39 k-core +
  clustering), v0.19.0 (#40 label propagation then Louvain), v0.20.0
  (#41 enumeration/transformations), v0.21.0 (#42 readers).

### Target import domains (research 2026-12-20)

By implementation ease:

1. **Markdown vault** (clin/Obsidian/Logseq) → `Dag` of `[[...]]` links — *done: `vault_import` + `vault_health` examples*
2. **Newick** (phylogenetic trees) → `Dag` with hybridization — *done: `phylo` example (v0.12.0)*
3. **Taskwarrior JSON** → tasks with native dependencies — *planned*
4. **Gramps** `.gramps` XML / `.gpkg` SQLite → genealogical `Dag` — *PoC validated, example planned*
5. **schema.org JSON-LD** (curricula) → prerequisite `Dag` + `dag_longest_path` — *planned*
6. **GEDCOM 7.0** → genealogical interop standard — *planned*

See the repo's `docs/domaines.md` for the complete domain map.

## Guiding principles

- **General-purpose library**: mirt-core contains no business logic; domain
  rules go in opt-in combinators (`DateRooted<C>`).
- **Purely structural constraints**: `Multitree` (strict) and `Dag` are the
  only base constraint sets. Everything else is composition.
- **Performance**: every algorithm must be compared against
  petgraph/daggy/rustworkx (see [[Benchmarks-en]]).
- **Scientific documentation**: algorithms cite their sources
  (see [[References-scientifiques-en]]).
- **Zero unsafe**: `unsafe_code = "forbid"` in the lints.
