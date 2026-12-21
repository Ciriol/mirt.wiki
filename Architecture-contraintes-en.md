# Architecture — constraints

> 🇬🇧 **English** · 🇫🇷 [Version française](Architecture-contraintes)

Wiki mirror of the repo's `docs/architecture.md` (source of truth).
Up to date: **v0.15.0** (2026-12-21).

## `Graph<C: Constraints = Multitree, N = Node, E = (), Ix: IndexType = i64>` (v0.6.0)

Four genericity axes:

- **node id type** `Ix: IndexType` (v0.6.0, default `i64`) — implemented for
  `u16, u32, u64, usize, i16, i32, i64` (`src/index.rs`). Smaller unsigned
  types are ~12% faster on hashed workloads (cache):
  `Graph<Multitree, Node<u32>, (), u32>`. Zero CPU cost by monomorphization
  (verified by hyperfine benchmark, see [[Benchmarks-en]]).
- **constraints** `C` (`src/constraints.rs`) — see below;
- **node payload** `N: NodeData` — the trait exposes `id`/`parents`/`children`
  plus the `add_parent`/`add_child`/`remove_*`/`clear_links` mutators and the
  `is_date_node`/`label_hash` hooks; `link`/`unlink` only go through these
  mutators, so constraint validation stays in charge of every structural
  change;
- **edge weight** `E` (default `()`): stored in `Graph.weights`, set via
  `link_weighted`, read via `edge_weight`, removed by `unlink`, preserved by
  `filter`/`induced_subtree`/`transitive_reduction`.

## Constraint sets

- **`Multitree`** (default): no self-loop, no cycle, no diamond — purely
  structural. Implements the `UniquePath` marker.
- **`Dag`**: acyclicity only, diamonds allowed (criss-cross-style histories).
- **`DateRooted<C>`** (v0.5.0, opt-in): adds on top of `C` the grit-rs rule
  "a date node (`NodeData::is_date_node` → `true`) cannot receive a parent" —
  for the default `Node`, a strict `YYYY-MM-DD` name.
  `Graph<DateRooted<Multitree>>` = pre-0.5.0 behavior.

`validate_new_link`/`link` delegate checks to `C::check_link`. Since **v0.7.0**,
`check_link` receives the graph **without** the tentative edge and answers
"would adding it violate the constraint?" (local reachability checks, **no more
graph clone per link** — this is what took `validate_new_link` from ~1 ms to
~36 µs, see [[Benchmarks-en]]) :

```rust
fn check_link<G: Constraints, N: NodeData, E>(
    g: &Graph<G, N, E>,
    origin: NodeId,
    dest: NodeId,
) -> Result<(), LinkError>;
```

The graph is generic over `G` so combinators (e.g. `DateRooted`) can delegate
to the wrapped set. Zero cost: static monomorphization.

## `UniquePath` bounds

`lowest_common_ancestor` (singular), `meld` and `check_invariants` require
`where C: UniquePath`: path uniqueness is what makes the LCA unique and meld
well-defined (Kirsh, CHI'94; Demaine et al.). `paths_between`,
`transitive_reduction`, `duplicate_subtree` remain available for any `C`.

## LCA in a general DAG

`lowest_common_ancestors(a, b) -> Vec<NodeId>` (plural) exists for any `C`:
minimal common ancestors. In a strict multitree it is the singular LCA; in a
general DAG, several incomparable LCAs are possible — the strict/general
dichotomy is formalized by arXiv:2511.07965.

## Key algorithms added in v0.4.0

- `shortest_path`: `dijkstra` / `astar` (cost closure
  `Fn(NodeId, NodeId) -> f64`), result `ShortestPaths { dist, pred }` +
  `path_to`. On stored weights:
  `|a, b| g.edge_weight(a, b).copied().unwrap_or(f64::INFINITY)`.
- `dominators`: `immediate_dominators(root)`, `dominator_chain`, `dominates`
  — Cooper, Harvey & Kennedy 2001 iterative algorithm on the reverse
  post-order.
- `petgraph-compat` (feature): petgraph `visit` traits on `&Graph` — every
  petgraph algorithm (SCC, toposort, connectivity, max flow, DOT export, …)
  runs on a constrained multitree.
- v0.7.0: `dag_longest_path` / `dag_longest_path_length` /
  `dag_longest_path_weighted` — DAG longest path in O(V+E) by topological-order
  relaxation, negative costs allowed.

## Encapsulation (since 0.3.0)

`Graph.nodes` is **private**: invariants can no longer be violated by direct
map mutation. Read via `nodes()`; write only via `link`/`unlink`/`add_node`
(validated).

## Deferred construction, whole-graph validation and transactions (v0.15.0)

Three modules from the "Radiate" integration plan (PR #20–#23):

- **`src/validation.rs` — `validate_global` + `GlobalConstraints`**:
  `Graph::validate_global()` checks the complete structure (key/payload
  coherence, symmetric adjacency, orphan weights, acyclicity) then delegates
  to `C::check_global` — `Multitree` detects diamonds there (`find_diamond`),
  `Dag` only checks acyclicity. `ValidationError`s carry **structured
  witnesses** (deterministic order).
- **`src/builder.rs` — `GraphBuilder<C, N, E, Ix>`**: declarative construction
  through a journal of typed operations (`BuildOp`). Links may reference nodes
  declared later (nodes applied first, then links, in journal order). `build()`
  materializes the graph without per-link incremental validation during
  accumulation, then guarantees validity via `validate_global` before
  returning anything: **fail-closed**. `BuildError` carries the offending
  operation index and the associated `ValidationError`. `build_with_closure`
  additionally rebuilds the incremental closure (opt-in, O(V·(V+E))).
- **`src/transaction.rs` — `Graph::transaction()`**: atomic transaction by
  **clone-on-write**. Operations (`add_node`, `link`, `link_weighted`,
  `unlink`, `remove_node`) are validated one by one on the working copy;
  `commit()` is infallible, `commit_with(validator)` only applies the copy if
  the validator accepts it (e.g. `validate_global`), otherwise the original
  stays strictly unchanged. Drop without commit = rollback. `try_compact_ids()`
  (strict `compact_ids` variant) refuses incoherent graphs instead of silently
  renumbering.

Performance baselines for these three mechanisms: see [[Benchmarks-en]]
(v0.15.0 sections) and the repo's `docs/benchmarks.md`.
