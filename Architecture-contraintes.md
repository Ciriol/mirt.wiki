# Architecture — contraintes

## `Graph<C: Constraints = Multitree, N: NodeData = Node, E = ()>` (v0.4.0)

Le graphe est générique sur trois axes :

- **contraintes** `C` (voir ci-dessous) ;
- **payload de nœud** `N: NodeData` — le trait expose `id`/`parents`/`children`
  plus les mutateurs `add_parent`/`add_child`/`remove_*`/`clear_links` et les
  hooks `is_date_node`/`label_hash` ; `link`/`unlink` ne passent que par ces
  mutateurs, donc la validation contrainte reste maître de tout changement
  structurel. `Node` (domaine grit-rs : statut, dates) reste le défaut ;
- **poids d'arête** `E` (défaut `()`) : stockés dans `Graph.weights`, posés
  via `link_weighted`, lus via `edge_weight`, supprimés par `unlink`,
  préservés par `filter`/`induced_subtree`/`transitive_reduction`.

`Constraints::check_link` est générique : `fn check_link<N: NodeData, E>(g: &Graph<Self, N, E>)`.

## Algorithmes ajoutés en v0.4.0

- `shortest_path` : `dijkstra` / `astar` (closure de coût `Fn(NodeId, NodeId) -> f64`,
  coûts non négatifs), résultat `ShortestPaths { dist, pred }` + `path_to`.
  Sur poids stockés : `|a, b| g.edge_weight(a, b).copied().unwrap_or(f64::INFINITY)`.
- `dominators` : `immediate_dominators(root)`, `dominator_chain`, `dominates`
  — algorithme itératif de Cooper, Harvey & Kennedy 2001 sur le reverse post-ordre.
- `petgraph-compat` (feature) : `GraphBase`/`Data`/`GraphProp`/`Visitable`/
  `NodeIndexable` sur `Graph`, `IntoNeighbors`/`IntoNodeIdentifiers`/
  `IntoEdgeReferences`… sur `&Graph` — tous les algos petgraph (SCC, toposort,
  connectivité, max flow, …) tournent sur un multitree contraint.

## `Graph<C: Constraints = Multitree>`

Le graphe est générique sur son **jeu de contraintes** (`src/constraints.rs`) :

- `Multitree` (défaut) : pas de self-loop, pas de cycle, pas de diamant, nœuds date
  enracinés — l'invariant strict 0.1.0. Implémente le marqueur `UniquePath`.
- `Dag` : acyclicité seule, diamants autorisés (historique façon criss-cross).

`validate_new_link`/`link` délèguent les vérifications globales à `C::check_link`
(reçoit le graphe avec l'arête tentative). Coût nul : monomorphisation statique.

## Bornes `UniquePath`

`lowest_common_ancestor` (singulier), `meld`, `check_invariants` exigent
`where C: UniquePath` : l'unicité de chemin est ce qui rend le LCA unique et le
meld bien défini (Kirsh CHI'94 ; Demaine et al.). `paths_between` /
`transitive_reduction` / `duplicate_subtree` restent disponibles pour tout `C`
(corrects sur tout DAG ; `link()` valide selon `C`).

## LCA en DAG général

`lowest_common_ancestors(a, b) -> Vec<NodeId>` (pluriel) existe pour tout `C` :
ancêtres communs minimaux. En multitree strict = le LCA singulier ; en DAG
général, plusieurs LCA incomparables possibles — la dichotomie
stricte/générale formalisée par arXiv:2511.07965.

## Encapsulation (0.3.0)

`Graph.nodes` est **privé** : les invariants ne peuvent plus être violés par
mutation directe de la map. Accès lecture via `nodes()` ; modification via
`link`/`unlink`/`add_node` (validés).
