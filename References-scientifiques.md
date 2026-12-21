# Références scientifiques

> 🇫🇷 **Français** · 🇬🇧 [English version](References-scientifiques-en)

Chaque algorithme de `mirt-core` cite sa source dans son doc-comment ;
bibliographie complète et vérifiée (liens) aussi dans `docs/references.md`
du dépôt (source de vérité). Version courante : **v0.15.0** (2026-12-21).

## Fondements du multitree

- Furnas, G. W. & Zacks, J. (1994). *Multitrees: Enriching and Reusing
  Hierarchical Structure*. CHI'94, pp. 330–336. ACM.
  https://doi.org/10.1145/191666.191778 — définition des multitrees ;
  réutilisation de sous-arbres (`duplicate_subtree`, `filter`)
- Kirsh, D. (1994). *Celebrating Interdependence*. CHI'94.
  https://adrenaline.ucsd.edu/kirsh/Articles/In_Process/MultiTrees.pdf —
  dualité (descendants ET ancêtres d'un nœud induisent un arbre) ; chemin
  unique entre nœuds comparables ; no-diamond ⟺ chemin unique
- Wikipedia. *Multitree*. https://en.wikipedia.org/wiki/Multitree —
  définitions équivalentes (sous-graphe atteignable induit un arbre ;
  réseau butterfly)

## Ancêtres, chemins, LCA

- Aho, Hopcroft & Ullman (1974), *The Design and Analysis of Computer
  Algorithms*, ch. 4 (problème du LCA). https://en.wikipedia.org/wiki/Lowest_common_ancestor
  — `lowest_common_ancestor`
- Fraigniaud, P. arXiv:0909.2733 et arXiv:1407.5011 — schémas d'étiquetage
  d'ancêtres (variante O(1)) — `is_ancestor`
- Afshar, H. & Goodrich, M. T. arXiv:2208.04216. *Exact Learning of
  Multitrees and Almost-Trees Using Path Queries* — `paths_between`,
  `canonical_hash`
- Lindeberg et al. (2025). *Inferring DAGs and Phylogenetic Networks from
  Least Common Ancestors*. arXiv:2511.07965 — `lowest_common_ancestors`
  (pluriel) en DAG général ; dichotomie stricte/générale derrière le design
  `Constraints`
- Harviainen, H., Sommer, T. & Sorge, S. (2026). *Exact and Approximate
  Algorithms for Polytree Learning*. arXiv:2605.03622 — bornes d'apprentissage
  de polytrees ; lié à `paths_between`

## Invariants, hashing, génération

- arXiv:1709.05709. *Lexico-minimum Replica Placement in Multitrees* —
  détection de diamants (`check_invariants`)
- Frieze, A. & Pegden, W. arXiv:2110.08876. *Multitrees in random graphs* —
  générateur `random_multitree`

## Merge / persistance

- Demaine, E. D., Langerman, S. & Price, E. (2010). *Confluently Persistent
  Tries for Efficient Version Control*. Algorithmica 58(3), 505–520.
  https://doi.org/10.1007/s00453-008-9274-z — `meld` (union contrainte à
  rester un multitree)
- Fiat, A. & Kaplan, H. (2003). *Making Data Structures Confluently
  Persistent*. PODC'03. https://doi.org/10.1145/871966.871981
- Liljenzin, F. arXiv:1301.3388. *Confluently Persistent Sets and Maps*

## Visualisation

- Graham, M. H. & Kennedy, K. (2001). *Exploring Multiple Trees through DAG
  Representations* ; survey de visualisation multi-arbres — exports
  graph/TUI de grit-rs

## Ajouts par version

### v0.4.0 — chemins pondérés, dominateurs, interop petgraph (2026-12-15)

- Dijkstra, E. W. (1959). *A note on two problems in connexion with graphs*.
  Numerische Mathematik 1, 269–271. https://doi.org/10.1007/BF01386390 — `dijkstra`
- Cormen, T. H., Leiserson, C. E., Rivest, R. L. & Stein, C. (2009).
  *Introduction to Algorithms*, 3rd ed., ch. 24.2. MIT Press.
  https://mitpress.mit.edu/9780262033848/ — `dijkstra`
- Hart, P. E., Nilsson, N. J. & Raphael, B. (1968). *A Formal Basis for the
  Heuristic Determination of Minimum Cost Paths*. IEEE Trans. Systems Science
  and Cybernetics 4(2), 100–107. https://doi.org/10.1109/TSSC.1968.300136 — `astar`
- Cooper, K. D., Harvey, T. J. & Kennedy, K. (2001). *A Simple, Fast Dominance
  Algorithm*. Software: Practice and Experience 31(6), 567–573.
  https://doi.org/10.1002/spe.185 — `immediate_dominators` / `dominator_chain` / `dominates`
- petgraph 0.8 (J. Lishman et al.). https://docs.rs/petgraph/ ,
  https://github.com/petgraph/petgraph — traits `visit` derrière la feature
  `petgraph-compat`

### v0.5.0 — règles domaine opt-in (2026-12-15)

Pas de nouvel algorithme ; changement de design : la règle grit-rs « les
nœuds de date restent enracinés » sort du cœur vers le combinateur opt-in
`DateRooted<C>`, pour que `Multitree`/`Dag` par défaut restent purement
structurels (Furnas & Zacks, CHI'94 ; Kirsh, CHI'94, ci-dessus).

### v0.6.0 — type d'id générique (2026-12-16)

Pas de nouvel algorithme ; changement de généricité : 4e paramètre de type
`Ix: IndexType` (défaut `i64`), implémenté pour `u16, u32, u64, usize, i16,
i32, i64`. Coût CPU nul par monomorphisation (benchmarks hyperfine).

### v0.7.0 — ids stables, plus long chemin DAG, closure paresseuse (2026-12-20)

- Cormen et al. (2009), ch. 24.2 (plus courts chemins dans un DAG ; plus long
  chemin par relaxation sur l'ordre topologique, coûts négatifs admis) —
  `dag_longest_path` / `dag_longest_path_length` / `dag_longest_path_weighted`
- networkx. *dag_longest_path* (même algorithme, implémentation de référence).
  https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.dag.dag_longest_path.html
- petgraph `StableGraph`. https://docs.rs/petgraph/latest/petgraph/stable_graph/index.html
  — inspiration de design pour les **ids stables** sous `remove_node`
  (trous préservés) + renumérotation `compact_ids` à la demande

### v0.8.0 — modules entropy et date (2026-12-20)

- Shannon, C. E. (1948). *A Mathematical Theory of Communication*. Bell System
  Technical Journal 27(3), 379–423 ; 27(4), 623–656.
  https://doi.org/10.1002/j.1538-7305.1948.tb01338.x — entropie de Shannon
  H(X) = −Σ p·log2 p derrière `out_degree_entropy` / `in_degree_entropy`
  (distributions de degrés), `normalized_in_degree_entropy` (H / log2 n) ;
  `random_walk_entropy_rate` estime le taux d'entropie d'une marche aléatoire
  (bits/étape) par simulation
- module *date* : ingénierie, pas de référence scientifique — dates floues
  façon GEDCOM/Gramps (`DateRange`, `parse_date_flexible` : ABT/BEF/AFT/
  BET..AND/FROM..TO) héritées de grit-rs ; parsing strict `YYYY-MM-DD`
  (`parse_date`/`format_date`) et bornes de journée grit (le jour commence à
  4 h du matin)

### v0.9.0 — générations topologiques, export DOT (2026-12-20)

- Kahn, A. B. (1962). *Topological sorting of large networks*. Communications
  of the ACM 5(11), 558–562. https://doi.org/10.1145/368996.369025 —
  `topological_order` / `topological_generations` (algorithme de Kahn, par
  couches : génération 0 = racines)
- Graphviz — *Graph Visualization Software*. https://graphviz.org/ et
  Ellson, R., Gansner, E. R., Koutsofios, E., North, S. C. & Woodhull, G.
  (2001). *Graphviz — Open Source Graph Drawing Tools* — `to_dot` (export DOT)

### v0.10.0 — formats d'export, tri topologique lexicographique (2026-12-20)

- GraphML Working Group. *GraphML — Graph Markup Language* (standard d'échange
  XML de graphes, supporté par Gephi, yEd, Cytoscape).
  http://graphml.graphdrawing.org/ — `to_graphml`
- networkx. *JSON graph formats* (`node_link_data`, convention node-link style
  D3.js). https://networkx.org/documentation/stable/reference/readwrite/json_graph.html
  — `to_node_link_json`
- Kahn (1962), ci-dessus — `lexicographical_topological_sort(key)` : Kahn avec
  départage par clé utilisateur (équivalent networkx
  `lexicographical_topological_sort`)

### v0.12.0 — exemple phylogénétique (2026-12-20)

- *Newick format* (standard d'échange d'arbres parenthésés, 1986).
  https://en.wikipedia.org/wiki/Newick_format — parser Newick minimal dans
  `examples/phylo.rs` ; requêtes MRCA/clades réutilisent les références LCA
  ci-dessus

### v0.15.0 — validation globale, builder, transactions (2026-12-21)

Fonctionnalités d'ingénierie (pas de nouvel algorithme) ; design inspiré de
l'analyse de l'API graphe de la bibliothèque **Radiate** (2026-12-21) :

- Radiate (P. Kalivas). https://github.com/pkalivas/radiate — patterns
  `GraphTransaction` / `GraphAggregate` analysés pour le plan d'intégration :
  `GraphBuilder` (construction par lot déclarative, `build()` fail-closed),
  `Graph::transaction()` (transactions atomiques clone-on-write avec
  `commit` / `commit_with` / rollback), `validate_global()` +
  `GlobalConstraints` (validation graphe entier structurée à témoins),
  `try_compact_ids()` (variante stricte de `compact_ids`)

## Veille (2025-2026)

- arXiv:2607.09497 — *Improved Lower Bound for Diamond-Free Families*
  (familles sans diamant, 2026)
- Dolt — Prolly trees / content-addressing :
  https://www.dolthub.com/docs/architecture/storage-engine/
- SEA 2026 — LIPIcs.SEA.2026.10, compression de DAG ; thèse TU Wien 2025
  (Azzouz) compression succincte/hypersuccincte
