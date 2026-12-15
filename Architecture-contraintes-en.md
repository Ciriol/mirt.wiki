# Architecture — constraints (English)

> 🇬🇧 **English** · 🇫🇷 [Version française](Architecture-contraintes)

## `Graph<C: Constraints = Multitree, N: NodeData = Node, E = ()>` (v0.4.0, up to date v0.5.0)

The graph is generic over three axes:

- **constraints** `C` (see below);
- **node payload** `N: NodeData` — the trait exposes `id`/`parents`/`children`
  plus the mutators `add_parent`/`add_child`/`remove_*`/`clear_links` and the
  hooks `is_date_node`/`label_hash`; `link`/`unlink` only go through these
  mutators, so constraint validation stays in control of every structural
  change. `Node` (grit-rs domain: status, dates) remains the default;
- **edge weight** `E` (default `()`): stored in `Graph.weights`, set via
  `link_weighted`, read via `edge_weight`, removed by `unlink`, preserved by
  `filter`/`induced_subtree`/`transitive_reduction`.

`Constraints::check_link` is generic (v0.5.0: graph generic over `G` and the
`origin`/`dest` endpoints):
`fn check_link<G: Constraints, N: NodeData, E>(g: &Graph<G, N, E>, origin: NodeId, dest: NodeId) -> Result<(), LinkError>`.

## Algorithms added in v0.4.0

- `shortest_path`: `dijkstra` / `astar` (cost closure `Fn(NodeId, NodeId) -> f64`,
  non-negative costs), result `ShortestPaths { dist, pred }` + `path_to`.
  On stored weights: `|a, b| g.edge_weight(a, b).copied().unwrap_or(f64::INFINITY)`.
- `dominators`: `immediate_dominators(root)`, `dominator_chain`, `dominates`
  — iterative algorithm of Cooper, Harvey & Kennedy 2001 on the reverse post-order.
- `petgraph-compat` (feature): `GraphBase`/`Data`/`GraphProp`/`Visitable`/
  `NodeIndexable` on `Graph`, `IntoNeighbors`/`IntoNodeIdentifiers`/
  `IntoEdgeReferences`… on `&Graph` — all petgraph algorithms (SCC, toposort,
  connectivity, max flow, …) run on a constrained multitree.

## `Graph<C: Constraints = Multitree>`

The graph is generic over its **constraint set** (`src/constraints.rs`):

- `Multitree` (default): no self-loops, no cycles, no diamonds — purely
  structural. Implements the `UniquePath` marker.
- `Dag`: acyclicity only, diamonds allowed (criss-cross history style).
- `DateRooted<C>` (v0.5.0, opt-in): on top of `C`, adds the grit-rs rule
  "a date node (`NodeData::is_date_node`) cannot receive a parent";
  `Graph<DateRooted<Multitree>>` = behaviour up to 0.4.0.

`validate_new_link`/`link` delegate the global checks to `C::check_link`
(receives the graph with the tentative edge, plus `origin`/`dest` since v0.5.0,
with the graph generic over `G` so combinators can delegate). Zero cost:
static monomorphization.

## `UniquePath` bounds

`lowest_common_ancestor` (singular), `meld`, `check_invariants` require
`where C: UniquePath`: path uniqueness is what makes the LCA unique and meld
well-defined (Kirsh CHI'94; Demaine et al.). `paths_between` /
`transitive_reduction` / `duplicate_subtree` remain available for any `C`
(correct on any DAG; `link()` validates according to `C`).

## LCA in general DAGs

`lowest_common_ancestors(a, b) -> Vec<NodeId>` (plural) exists for any `C`:
minimal common ancestors. In a strict multitree = the singular LCA; in a
general DAG, several incomparable LCAs are possible — the strict/general
dichotomy formalized by arXiv:2511.07965.

## Encapsulation (0.3.0)

`Graph.nodes` is **private**: invariants can no longer be violated by direct map
mutation. Read access via `nodes()`; modification via `link`/`unlink`/`add_node`
(validated).
