# Architecture — contraintes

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
