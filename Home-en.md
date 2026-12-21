# mirt-core — wiki (English)

> 🇬🇧 **English** · 🇫🇷 [Version française](Home)

MIRT = **M**ultitree **I**s a **R**ecursive **T**ree — a Rust library for
constrained multitrees, extracted from [grit-rs](https://github.com/Ciriol/grit-rs).

- Repo: https://github.com/Ciriol/mirt — crates.io: `mirt-core` (0.15.0)
- Releases: [v0.15.0](https://github.com/Ciriol/mirt/releases/tag/v0.15.0) (Latest), [v0.7.1](https://github.com/Ciriol/mirt/releases/tag/v0.7.1), [v0.7.0](https://github.com/Ciriol/mirt/releases/tag/v0.7.0), [v0.5.0](https://github.com/Ciriol/mirt/releases/tag/v0.5.0), [v0.4.0](https://github.com/Ciriol/mirt/releases/tag/v0.4.0), [v0.3.0](https://github.com/Ciriol/mirt/releases/tag/v0.3.0), [v0.2.0](https://github.com/Ciriol/mirt/releases/tag/v0.2.0)
- README: [English](https://github.com/Ciriol/mirt/blob/master/README.md) · [Français](https://github.com/Ciriol/mirt/blob/master/README.fr.md)

## Contents

- [[Roadmap-en]] — delivered versions, ongoing work, ideas before v1
- [[Architecture-contraintes-en]] — `Graph<C, N, E>`, `Multitree` vs `Dag` vs `DateRooted`, `UniquePath`, LCA, generic payload, weights, petgraph-compat
- [[References-scientifiques-en]] — publications and articles cited by each algorithm
- [[Revue-qualite-en]] — expert Rust/architecture review and the 0.3.0 fixes
- [[Benchmarks-en]] — Criterion bench, results and measured hotspots
- [[Journal-docs-en]] — out-of-repo trace of documentation coherence passes (latest: post-v0.15.0, PR #24)

## In two lines

A **multitree** is a DAG whose subgraph reachable from any vertex induces a
tree: no cycles, no "diamonds", a unique directed path between comparable nodes
(Furnas & Zacks, CHI'94 ; Kirsh, CHI'94). By default `Graph` =
`Graph<Multitree, Node, ()>` (strict); `Graph<Dag>` allows diamonds
(criss-cross merges) with plural LCA. Since v0.4.0 the graph is generic over
the **node payload** (`N: NodeData`) and the **edge weight** (`E`):
`dijkstra`/`astar`, dominators (`immediate_dominators`), and the
`petgraph-compat` feature (petgraph algorithms run on any constrained multitree).
Since **v0.5.0**, the grit-rs "date nodes stay rooted" rule is **opt-in** via
the `DateRooted` combinator (`Graph<DateRooted<Multitree>>`): the default
`Multitree`/`Dag` constraints are purely structural. Since **v0.6.0**, the
node id type is generic (`Ix: IndexType`, default `i64`). Since **v0.15.0**
(integration plan from the Radiate library analysis), the library offers
**whole-graph validation** (`validate_global` + `GlobalConstraints`, structured
witness errors), **fail-closed batch construction** (`GraphBuilder`, references
before declaration) and **atomic transactions** (`Graph::transaction()`,
clone-on-write with `commit`/`commit_with`/rollback).
