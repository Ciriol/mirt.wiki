# Roadmap mirt-core

> 🇫🇷 **Français** · 🇬🇧 [English version](Roadmap-en)

Historique et discussions issus des sessions de travail (vault projet, notes 03/05/10/11).

## Livré

- [x] **v0.5.0** (2026-12-15) — règle « nœud de date » rendue opt-in : combinateur `DateRooted<C>` (`Graph<DateRooted<Multitree>>` = ancien comportement), `validate_new_link` ne check plus `is_date_node` en dur, `Constraints::check_link` reçoit `(g, origin, dest)` avec graphe générique sur `G`. Publié crates.io + release GitHub v0.5.0 + CI vert (run 49613996327). Commit `4803ec6`. Surface GitHub bilingue FR/EN (README.fr.md, templates, wiki).
- [x] **v0.1.0** (2026-12-18) — extraction multitree strict depuis grit-rs : modèle + 16 algorithmes + générateur aléatoire + helpers date ; publié sur crates.io ; consommé par grit-rs 4.3.0 via ré-export.
- [x] **v0.2.0** — contraintes généralisées : `Graph<C: Constraints = Multitree>`, variante `Dag`, `lowest_common_ancestors` (pluriel), `random_dag` ; publié crates.io + release GitHub + CI réparé (`--locked` retiré du job MSRV, Cargo.lock gitignoré).
- [x] **v0.4.0** (2026-12-15) — bibliothèque généraliste : `Graph<C = Multitree, N = Node, E = ()>` (payload via trait `NodeData`, poids d'arêtes `link_weighted`/`edge_weight`), `dijkstra`/`astar` (`shortest_path`), dominateurs (`dominators`, Cooper-Harvey-Kennedy 2001), feature `petgraph-compat` (traits `visit` de petgraph sur `&Graph`). Breaking : `Constraints::check_link` générique en `N`/`E`. Tests : 34 lib + intégration `tests/generic_payload.rs` + doctests, clippy 0 warning. **Benchmarks non relancés** (revue à faire avant). Commit `4d62a37`.
- [x] **v0.3.0** — correctifs de la revue experte : `Graph.nodes` privé + `nodes()`, docs publiques nettoyées, `[lints]`, `#[non_exhaustive]`, `#[must_use]`, `filter(impl Fn)`, `PartialEq/Eq` ; publié crates.io + release GitHub v0.3.0 ; CI vert (run 49424698705).

## En cours / à faire avant la v1 (discuté, pas encore acté en code)

- [ ] **Adapter grit-rs à la 0.4.0** (breaking : `g.nodes` → `g.nodes()`, wildcard arm sur les enums `#[non_exhaustive]`, `Constraints::check_link` générique)
- [ ] **Variante « meld DAG »** pour `Graph<Dag>` (v0.3.0 garde `meld` réservé à `UniquePath`, cf. Demaine et al.) — issue à ouvrir
- [x] **Split des tests** (2026-12-15) — 25 tests sortis de src/model.rs vers tests/model.rs (1876 → 1412 lignes), commit 3b02272
- [ ] **Perf** : `validate_new_link` clone le graphe par lien (O(V+E) ; `meld` en O(E·V+E)) ; `transitive_reduction` appelle `paths_between` par arête
- [ ] **`expect()` hors tests** → `debug_assert!` + `unreachable!()` ou `Err`
- [ ] **CI** : `cargo audit` / `cargo deny`
- [ ] v1.0 quand l'API sera jugée stable

## Idées de veille (2026-12-18)

- LCA dans les DAG généraux : dichotomie stricte/générale de arXiv:2511.07965
- Apprentissage de polytrees : arXiv:2605.03622 ; multitrees par requêtes de chemins : arXiv:2208.04216
- Stockage : Prolly trees (Dolt), Merkle DAGs, compression succincte de DAG (SEA 2026)
Voir [[References-scientifiques]].
