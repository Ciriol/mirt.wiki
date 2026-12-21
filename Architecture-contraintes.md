# Architecture — contraintes

> 🇫🇷 **Français** · 🇬🇧 [English version](Architecture-contraintes-en)

Miroir wiki de `docs/architecture.md` du dépôt (source de vérité).
À jour **v0.15.0** (2026-12-21).

## `Graph<C: Constraints = Multitree, N = Node, E = (), Ix: IndexType = i64>` (v0.6.0)

Quatre axes de généricité :

- **type d'id de nœud** `Ix: IndexType` (v0.6.0, défaut `i64`) — implémenté pour
  `u16, u32, u64, usize, i16, i32, i64` (`src/index.rs`). Les petits types
  unsigned sont ~12 % plus rapides sur les workloads hashés (cache) :
  `Graph<Multitree, Node<u32>, (), u32>`. Coût CPU nul par monomorphisation
  (vérifié par benchmark hyperfine, voir [[Benchmarks]]).
- **contraintes** `C` (`src/constraints.rs`) — voir ci-dessous ;
- **payload de nœud** `N: NodeData` — le trait expose `id`/`parents`/`children`
  plus les mutateurs `add_parent`/`add_child`/`remove_*`/`clear_links` et les
  hooks `is_date_node`/`label_hash` ; `link`/`unlink` ne passent que par ces
  mutateurs, donc la validation contrainte reste maître de tout changement
  structurel ;
- **poids d'arête** `E` (défaut `()`) : stockés dans `Graph.weights`, posés
  via `link_weighted`, lus via `edge_weight`, supprimés par `unlink`,
  préservés par `filter`/`induced_subtree`/`transitive_reduction`.

## Jeux de contraintes

- **`Multitree`** (défaut) : pas de self-loop, pas de cycle, pas de diamant —
  purement structurel. Implémente le marqueur `UniquePath`.
- **`Dag`** : acyclicité seule, diamants autorisés (historique façon criss-cross).
- **`DateRooted<C>`** (v0.5.0, opt-in) : ajoute par-dessus `C` la règle grit-rs
  « un nœud de date (`NodeData::is_date_node` → `true`) ne peut pas recevoir de
  parent » — pour le `Node` par défaut, un nom en `YYYY-MM-DD` strict.
  `Graph<DateRooted<Multitree>>` = comportement ≤ 0.4.0.

`validate_new_link`/`link` délèguent les vérifications à `C::check_link`.
Depuis la **v0.7.0**, `check_link` reçoit le graphe **sans** l'arête tentative
et répond « son ajout violerait-il la contrainte ? » (vérifications de
atteignabilité locales, **plus de clone du graphe par lien** — c'est ce qui a
fait passer `validate_new_link` de ~1 ms à ~36 µs, voir [[Benchmarks]]) :

```rust
fn check_link<G: Constraints, N: NodeData, E>(
    g: &Graph<G, N, E>,
    origin: NodeId,
    dest: NodeId,
) -> Result<(), LinkError>;
```

Le graphe est générique sur `G` pour que les combinateurs (ex. `DateRooted`)
puissent déléguer au jeu enveloppé. Coût nul : monomorphisation statique.

## Bornes `UniquePath`

`lowest_common_ancestor` (singulier), `meld` et `check_invariants` exigent
`where C: UniquePath` : l'unicité de chemin est ce qui rend le LCA unique et le
meld bien défini (Kirsh, CHI'94 ; Demaine et al.). `paths_between`,
`transitive_reduction`, `duplicate_subtree` restent disponibles pour tout `C`.

## LCA en DAG général

`lowest_common_ancestors(a, b) -> Vec<NodeId>` (pluriel) existe pour tout `C` :
ancêtres communs minimaux. En multitree strict, c'est le LCA singulier ; en
DAG général, plusieurs LCA incomparables sont possibles — la dichotomie
stricte/générale est formalisée par arXiv:2511.07965.

## Algorithmes clés ajoutés en v0.4.0

- `shortest_path` : `dijkstra` / `astar` (closure de coût
  `Fn(NodeId, NodeId) -> f64`), résultat `ShortestPaths { dist, pred }` +
  `path_to`. Sur poids stockés :
  `|a, b| g.edge_weight(a, b).copied().unwrap_or(f64::INFINITY)`.
- `dominators` : `immediate_dominators(root)`, `dominator_chain`, `dominates`
  — algorithme itératif de Cooper, Harvey & Kennedy 2001 sur le reverse
  post-ordre.
- `petgraph-compat` (feature) : traits `visit` de petgraph sur `&Graph` —
  tous les algos petgraph (SCC, toposort, connectivité, max flow, export
  DOT, …) tournent sur un multitree contraint.
- v0.7.0 : `dag_longest_path` / `dag_longest_path_length` /
  `dag_longest_path_weighted` — plus long chemin du DAG en O(V+E) par
  relaxation sur l'ordre topologique, coûts négatifs admis.

## Encapsulation (depuis la 0.3.0)

`Graph.nodes` est **privé** : les invariants ne peuvent plus être violés par
mutation directe de la map. Lecture via `nodes()` ; écriture uniquement via
`link`/`unlink`/`add_node` (validés).

## Construction différée, validation globale et transactions (v0.15.0)

Trois modules issus du plan d'intégration « Radiate » (PR #20–#23) :

- **`src/validation.rs` — `validate_global` + `GlobalConstraints`** :
  `Graph::validate_global()` vérifie la structure complète (cohérence
  clé/charge utile, adjacency symétrique, poids orphelins, acyclicité) puis
  délègue à `C::check_global` — `Multitree` y détecte les diamants
  (`find_diamond`), `Dag` se contente de l'acyclicité. Les erreurs
  `ValidationError` portent des **témoins structurés** (ordre déterministe).
- **`src/builder.rs` — `GraphBuilder<C, N, E, Ix>`** : construction
  déclarative par journal d'opérations typées (`BuildOp`). Les liens peuvent
  référencer des nœuds déclarés plus tard (nœuds appliqués d'abord, puis
  liens, dans l'ordre du journal). `build()` matérialise le graphe sans
  validation incrémentale par lien pendant l'accumulation, puis garantit la
  validité par `validate_global` avant de renvoyer quoi que ce soit :
  **fail-closed**. `BuildError` porte l'index de l'opération fautive et le
  `ValidationError` associé. `build_with_closure` reconstruit en outre la
  closure incrémentale (opt-in, O(V·(V+E))).
- **`src/transaction.rs` — `Graph::transaction()`** : transaction atomique par
  **clone-on-write**. Les opérations (`add_node`, `link`, `link_weighted`,
  `unlink`, `remove_node`) sont validées une par une sur la copie de travail ;
  `commit()` est infaillible, `commit_with(validateur)` n'applique la copie
  que si le validateur l'accepte (ex. `validate_global`), sinon l'original
  reste strictement inchangé. Drop sans commit = rollback. `try_compact_ids()`
  (variante stricte de `compact_ids`) refuse les graphes incohérents au lieu
  de renuméroter silencieusement.

Baselines de performance de ces trois mécanismes : voir [[Benchmarks]]
(sections v0.15.0) et `docs/benchmarks.md` du dépôt.
