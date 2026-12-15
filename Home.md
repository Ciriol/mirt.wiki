# mirt-core — wiki

MIRT = **M**ultitree **I**s a **R**ecursive **T**ree — bibliothèque Rust pour
multitrees à contraintes, extraite de [grit-rs](https://github.com/Ciriol/grit-rs).

- Dépôt : https://github.com/Ciriol/mirt — crates.io : `mirt-core` (0.3.0)
- Releases : [v0.3.0](https://github.com/Ciriol/mirt/releases/tag/v0.3.0) (Latest), [v0.2.0](https://github.com/Ciriol/mirt/releases/tag/v0.2.0)

## Sommaire

- [[Roadmap]] — versions livrées, chantiers en cours, pistes avant la v1
- [[Architecture-contraintes]] — `Graph<C: Constraints>`, `Multitree` vs `Dag`, `UniquePath`, LCA
- [[References-scientifiques]] — publications et articles cités par chaque algorithme
- [[Revue-qualite]] — revue experte Rust/architecture et correctifs 0.3.0
- [[Benchmarks]] — banc Criterion, résultats et points chauds mesurés

## En deux lignes

Un **multitree** est un DAG dont le sous-graphe atteignable depuis tout sommet
induit un arbre : pas de cycles, pas de « diamants », chemin dirigé unique entre
deux nœuds comparables (Furnas & Zacks, CHI'94 ; Kirsh, CHI'94). Par défaut
`Graph` = `Graph<Multitree>` (strict) ; `Graph<Dag>` autorise les diamants
(fusions criss-cross) avec LCA pluriel.
