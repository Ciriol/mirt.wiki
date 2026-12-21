# mirt-core — wiki

> 🇫🇷 **Français** · 🇬🇧 [English version](Home-en)

MIRT = **M**ultitree **I**s a **R**ecursive **T**ree — bibliothèque Rust pour
multitrees à contraintes, extraite de [grit-rs](https://github.com/Ciriol/grit-rs).

- Dépôt : https://github.com/Ciriol/mirt — crates.io : `mirt-core` (0.15.0)
- Releases : [v0.15.0](https://github.com/Ciriol/mirt/releases/tag/v0.15.0) (Latest), [v0.7.1](https://github.com/Ciriol/mirt/releases/tag/v0.7.1), [v0.7.0](https://github.com/Ciriol/mirt/releases/tag/v0.7.0), [v0.5.0](https://github.com/Ciriol/mirt/releases/tag/v0.5.0), [v0.4.0](https://github.com/Ciriol/mirt/releases/tag/v0.4.0), [v0.3.0](https://github.com/Ciriol/mirt/releases/tag/v0.3.0), [v0.2.0](https://github.com/Ciriol/mirt/releases/tag/v0.2.0)

## Sommaire

- [[Roadmap]] — versions livrées, chantiers en cours, pistes avant la v1
- [[Architecture-contraintes]] — `Graph<C, N, E>`, `Multitree` vs `Dag`, `UniquePath`, LCA, payload générique, poids, petgraph-compat
- [[References-scientifiques]] — publications et articles cités par chaque algorithme
- [[Revue-qualite]] — revue experte Rust/architecture et correctifs 0.3.0
- [[Benchmarks]] — banc Criterion, résultats et points chauds mesurés
- [[Journal-docs]] — trace hors dépôt des passes de cohérence documentaire (dernière : post-v0.15.0, PR #24)

## En deux lignes

Un **multitree** est un DAG dont le sous-graphe atteignable depuis tout sommet
induit un arbre : pas de cycles, pas de « diamants », chemin dirigé unique entre
deux nœuds comparables (Furnas & Zacks, CHI'94 ; Kirsh, CHI'94). Par défaut
`Graph` = `Graph<Multitree, Node, ()>` (strict) ; `Graph<Dag>` autorise les
diamants (fusions criss-cross) avec LCA pluriel. Depuis la v0.4.0 le graphe est
générique sur le **payload de nœud** (`N: NodeData`) et le **poids d'arête**
(`E`) : `dijkstra`/`astar`, dominateurs (`immediate_dominators`), et feature
`petgraph-compat` (les algos petgraph tournent sur tout multitree contraint).
Depuis la **v0.5.0**, la règle grit-rs « les nœuds de date restent enracinés »
est **opt-in** via le combinateur `DateRooted` (`Graph<DateRooted<Multitree>>`) :
les contraintes par défaut `Multitree`/`Dag` sont purement structurelles.
Depuis la **v0.6.0**, le type d'id de nœud est générique (`Ix: IndexType`,
défaut `i64`). Depuis la **v0.15.0** (plan d'intégration issu de l'analyse de
la bibliothèque Radiate), la bibliothèque offre la **validation globale**
(`validate_global` + `GlobalConstraints`, erreurs à témoins structurés), la
**construction par lot fail-closed** (`GraphBuilder`, références avant
déclaration) et les **transactions atomiques** (`Graph::transaction()`,
clone-on-write avec `commit`/`commit_with`/rollback).
