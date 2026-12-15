# Scientific references (English)

> 🇬🇧 **English** · 🇫🇷 [Version française](References-scientifiques)

Every mirt-core algorithm cites its source in its doc-comment; the full list is
also in `docs/references.md` in the repo.
Reviewed/watch as of 2026-12-18; v0.4.0 additions on 2026-12-15.

## Multitree foundations

- Furnas, G. W. & Zacks, J. (1994). *Multitrees: Enriching and Reusing Hierarchical Structure*. CHI'94, Boston. — definition, subtree reuse (`duplicate_subtree`, `filter`)
- Kirsh, D. (1994). *Celebrating Interdependence*. CHI'94. https://adrenaline.ucsd.edu/kirsh/Articles/In_Process/MultiTrees.pdf — duality, path uniqueness, no-diamond ⟺ unique path
- Wikipedia. *Multitree*. https://en.wikipedia.org/wiki/Multitree — equivalent definitions (reachable graph induces a tree; butterfly network)

## Algorithms

- Aho, Hopcroft & Ullman (1973), LCA problem. https://en.wikipedia.org/wiki/Lowest_common_ancestor — `lowest_common_ancestor`
- Fraigniaud, P. arXiv:0909.2733 / arXiv:1407.5011 — ancestor labelling schemes (O(1)) — `is_ancestor`
- arXiv:2208.04216 — Afshar & Goodrich, *Exact Learning of Multitrees and Almost-Trees Using Path Queries* — `paths_between`, `canonical_hash`
- arXiv:1709.05709 — *Lexico-minimum Replica Placement in Multitrees* — diamond detection (`check_invariants`)
- arXiv:2110.08876 — Frieze & Pegden, *Multitrees in random graphs* — `random_multitree`
- Demaine et al., *Confluently Persistent Tries for Efficient Version Control* — `meld`
- Fiat & Kaplan, *Making Data Structures Confluently Persistent*; Liljenzin, arXiv:1301.3388 — `meld` (variants)

## 2025–2026 watchlist (added 2026-12-18)

- arXiv:2511.07965 — Lindeberg et al., *Inferring DAGs and Phylogenetic Networks from Least Common Ancestors* (2025) — LCA in general DAGs, strict/general dichotomy → `lowest_common_ancestors`, `Constraints` design
- arXiv:2605.03622 — Harviainen, Sommer, Sorge, *Exact and Approximate Algorithms for Polytree Learning* (2026)
- arXiv:2607.09497 — *Improved Lower Bound for Diamond-Free Families* (2026)
- Dolt — Prolly trees / content-addressing: https://www.dolthub.com/docs/architecture/storage-engine/
- SEA 2026 — LIPIcs.SEA.2026.10, DAG compression; TU Wien 2025 thesis (Azzouz) succinct/hypersuccinct compression
- Graham & Kennedy — *A Survey of Multiple Tree Visualisation*; *Exploring Multiple Trees through DAG Representations* — graph/gtui exports

Raw sources: note `src-36` of the mirt vault.

## v0.4.0 additions (2026-12-15)

- Dijkstra (1959), *A note on two problems in connexion with graphs*; Cormen et al., *Introduction to Algorithms*, ch. 24.2 — `dijkstra`
- Hart, Nilsson & Raphael (1968), *A Formal Basis for the Heuristic Determination of Minimum Cost Paths* — `astar`
- Cooper, Harvey & Kennedy (2001), *A Simple, Fast Dominance Algorithm* — `immediate_dominators` / `dominator_chain` / `dominates`
- petgraph 0.8 (docs.rs/petgraph), `visit` traits — `petgraph-compat` feature
