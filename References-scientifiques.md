# Références scientifiques

> 🇫🇷 **Français** · 🇬🇧 [English version](References-scientifiques-en)

Chaque algorithme de mirt-core cite sa source dans son doc-comment ;
 liste complète aussi dans `docs/references.md` du dépôt.
Consultées/veille du 2026-12-18 ; ajouts v0.4.0 le 2026-12-15.

## Fondements du multitree

- Furnas, G. W. & Zacks, J. (1994). *Multitrees: Enriching and Reusing Hierarchical Structure*. CHI'94, Boston. — définition, réutilisation de sous-arbres (`duplicate_subtree`, `filter`)
- Kirsh, D. (1994). *Celebrating Interdependence*. CHI'94. https://adrenaline.ucsd.edu/kirsh/Articles/In_Process/MultiTrees.pdf — dualité, unicité de chemin, no-diamond ⟺ chemin unique
- Wikipedia. *Multitree*. https://en.wikipedia.org/wiki/Multitree — définitions équivalentes (graphe atteignable induit un arbre ; réseau butterfly)

## Algorithmes

- Aho, Hopcroft & Ullman (1973), problème du LCA. https://en.wikipedia.org/wiki/Lowest_common_ancestor — `lowest_common_ancestor`
- Fraigniaud, P. arXiv:0909.2733 / arXiv:1407.5011 — schémas d'étiquetage d'ancêtres (O(1)) — `is_ancestor`
- arXiv:2208.04216 — Afshar & Goodrich, *Exact Learning of Multitrees and Almost-Trees Using Path Queries* — `paths_between`, `canonical_hash`
- arXiv:1709.05709 — *Lexico-minimum Replica Placement in Multitrees* — détection de diamants (`check_invariants`)
- arXiv:2110.08876 — Frieze & Pegden, *Multitrees in random graphs* — `random_multitree`
- Demaine et al., *Confluently Persistent Tries for Efficient Version Control* — `meld`
- Fiat & Kaplan, *Making Data Structures Confluently Persistent* ; Liljenzin, arXiv:1301.3388 — `meld` (variantes)

## Veille 2025-2026 (ajoutée 2026-12-18)

- arXiv:2511.07965 — Lindeberg et al., *Inferring DAGs and Phylogenetic Networks from Least Common Ancestors* (2025) — LCA en DAG général, dichotomie stricte/générale → `lowest_common_ancestors`, design `Constraints`
- arXiv:2605.03622 — Harviainen, Sommer, Sorge, *Exact and Approximate Algorithms for Polytree Learning* (2026)
- arXiv:2607.09497 — *Improved Lower Bound for Diamond-Free Families* (familles sans diamant, 2026)
- Dolt — Prolly trees / content-addressing : https://www.dolthub.com/docs/architecture/storage-engine/
- SEA 2026 — LIPIcs.SEA.2026.10, compression de DAG ; thèse TU Wien 2025 (Azzouz) compression succincte/hypersuccincte
- Graham & Kennedy — *A Survey of Multiple Tree Visualisation* ; *Exploring Multiple Trees through DAG Representations* — exports graph/gtui

Sources brutes : note `src-36` du vault mirt.

## Ajouts v0.4.0 (2026-12-15)

- Dijkstra (1959), *A note on two problems in connexion with graphs* ; Cormen et al., *Introduction to Algorithms*, ch. 24.2 — `dijkstra`
- Hart, Nilsson & Raphael (1968), *A Formal Basis for the Heuristic Determination of Minimum Cost Paths* — `astar`
- Cooper, Harvey & Kennedy (2001), *A Simple, Fast Dominance Algorithm* — `immediate_dominators` / `dominator_chain` / `dominates`
- petgraph 0.8 (docs.rs/petgraph), traits `visit` — feature `petgraph-compat`
