# Roadmap mirt-core

> 🇫🇷 **Français** · 🇬🇧 [English version](Roadmap-en)

Miroir wiki de `docs/roadmap.fr.md` du dépôt (source de vérité).
Dernière mise à jour : **2026-12-21** (état **v0.15.0** publiée).

## Livré ✅

| Version | Date | Contenu |
|---------|------|---------|
| v0.1.0 | 2026-12-14 | Extraction depuis grit-rs, multitree strict, première publication crates.io |
| v0.2.0 | 2026-12-14 | Contraintes généralisées `Graph<C: Constraints>`, `Graph<Dag>`, LCA pluriel |
| v0.3.0 | 2026-12-15 | Correctifs revue experte : `nodes` privé, `#[non_exhaustive]`, `[lints]` |
| v0.4.0 | 2026-12-15 | Payload générique `N: NodeData`, poids d'arêtes `E`, dijkstra/astar, dominateurs, petgraph-compat |
| v0.5.0 | 2026-12-15 | `DateRooted<C>` opt-in, contraintes par défaut purement structurelles |
| v0.5.1 | 2026-12-15 | Docs bilingues à jour sur crates.io |
| v0.5.2 | 2026-12-15 | Documentation utilisateur FR complète dans `docs/` |
| v0.6.0 | 2026-12-16 | Généricité `Ix: IndexType` (u16/u32/u64/…) |
| v0.7.0 | 2026-12-20 | `remove_node` + ids stables, `dag_longest_path` O(V+E), fermeture transitive incrémentale |
| v0.7.1 | 2026-12-20 | Correctif détection diamant, hardening robustesse import |
| v0.8.0 | 2026-12-20 | Module `date` (DateRange, parse_date_flexible), module `entropy`, exemple `vault_import`, docs bilingues, AGENTS.md |
| v0.9.0 | 2026-12-20 | `topological_generations()` (couches), `to_dot()` (export Graphviz), keywords/topics enrichis |
| v0.10.0 | 2026-12-20 | `lexicographical_topological_sort()`, `edge_weight_mut()`, `to_graphml()`, `to_node_link_json()` |
| v0.11.0 | 2026-12-20 | Feature `unchecked` (build rapide sans validation), benchmarks cross-librairies documentés |
| v0.11.1 | 2026-12-20 | Correctif snapshots PNG du TUI (blanc-sur-blanc `Color::Reset`), assets régénérés |
| v0.12.0 | 2026-12-20 | Exemple `phylo.rs` (parser Newick, MRCA, détection hybridation), phylogénie dans domaines |
| v0.13.0 | 2026-12-20 | Exemple `vault_health.rs` (diagnostic vault : orphelins, liens cassés, hubs, backlinks, verdict de contrainte) + parser partagé, CI tests exemples, supply-chain |
| v0.14.0 | 2026-12-21 | Démo interactive zero-install (Binder + Codespaces + miroir GESIS), **audit de sécurité lots A+B** — 11 alertes code-scanning corrigées, première contribution externe (PR #8), outillage release (git-cliff, release-plz dry-run), workflow PR en vigueur |
| v0.14.1 | 2026-12-21 | **Audit lot C** — échappement XML `to_graphml` (alerte #4), `transitive_reduction` polynomiale (alerte #6, ~28 % plus rapide) ; **follow-ups perf** (PR #16/#19) : chaque benchmark revenu au niveau ou en dessous de la baseline v0.13.0, `dag_longest_path_weighted` 63 % plus rapide qu'avant les fixes |
| v0.15.0 | 2026-12-21 | **Validation globale, builder déclaratif, transactions atomiques** — plan d'intégration issu de l'analyse Radiate (PR #20–#23) : `validate_global()` + `GlobalConstraints` + `ValidationError` à témoins (PR #21), `GraphBuilder` fail-closed avec erreurs indexées par opération et références avant déclaration (PR #22), `Graph::transaction()` clone-on-write + migrations `duplicate_subtree`/`meld` + `try_compact_ids()` strict (PR #23) ; caractérisation phase 0 de la closure, décision closure dormante (PR #20) |

Les dates sont les dates de publication en heure locale (CET, UTC+1) —
crates.io affiche des dates UTC, ce qui décale les versions publiées autour
de minuit (ex. v0.3.0, v0.6.0).

## Prochaines étapes prévues 📋

### Court terme (v0.15.x)
- [ ] Stabiliser l'API publique en vue de la v1.0
- [ ] Audit de sécurité complet avant v1.0 — **lots A, B et C résolus**
      (v0.14.0 + PR #18) ; issue #15 (`Deserialize` validant) fermée en
      « not planned » — décision de design à re-arbitrer avant v1.0 si besoin
- [ ] Quick wins du milestone v1 (issues GitHub) : warnings cargo-deny (#3),
      migration ab_glyph → skrifa (#4, RUSTSEC-2026-0192), arbitrage
      criterion 0.8 vs MSRV 1.89 (#5)
- [ ] Ajouter des exemples d'import pour les domaines cibles (voir ci-dessous)

### Avant la prise de contact publique (emails rédigés, rien envoyé)
- [ ] Recherche de performance approfondie de toute la chaîne (build →
      validation → query → export, y compris dans l'environnement Binder)
- [ ] Sets de données connectables à la démo, bornés en taille/complexité

### Moyen terme (v0.15+ → v1.0)
- [ ] **v1.0.0** quand l'API sera jugée stable — SemVer strict à partir de
      là, après l'audit de sécurité
- [ ] Intégration continue avec grit-rs (ré-export rétrocompatible)
- [ ] Suite de benchmarks complète vs petgraph/daggy/rustworkx (cross-lib
      build/query déjà faits ère v0.10/v0.11 — étendre à plus d'opérations)
- [ ] Phase 2 KM (tags, vue graphe locale, mentions non liées) — issue #6
- [ ] Routeur d'import généralisé (detect & dispatch) — issue #7
- [ ] Bindings Python (PyO3/maturin) : coût analysé le 2026-12-20, reporté —
      à revisiter après la v1.0

### Comparatif bibliothèques — lacunes restantes (mise à jour 2026-12-22)

Section complète dans `docs/roadmap.fr.md` du dépôt. Points clés :

- **Surface `petgraph-compat` documentée et vérifiée** (2026-12-22) :
  [docs/petgraph-compat.fr.md](https://github.com/Ciriol/mirt/blob/master/docs/petgraph-compat.fr.md) —
  algorithmes compilés **et exécutés** sur `&Graph` contre petgraph 0.8.3
  (tri topologique, SCC, accessibilité, dominateurs, bridges, matching
  glouton, export DOT). Constat honnête : les algorithmes pondérés
  (dijkstra, flots, page_rank…), VF2, cliques maximales ne compilent pas
  sur `&Graph` aujourd'hui (impls de traits visiteur manquantes,
  `IntoEdges`/`NodeCount`/…) — l'ancienne affirmation « tous les
  algorithmes petgraph » était inexacte, corrigée partout.
- **jgrapht-rs** (port Rust officiel de JGraphT, crate `jgrapht` 1.0.2,
  d-michail, créé 2026-10) : couvre la plupart des lacunes algorithmiques
  (centralités, k-core, clustering, label propagation, modularité, LCA,
  readers) mais aucun différenciateur cœur de mirt (multitree strict
  anti-diamant, `Graph<C: Constraints>`, `DateRooted`, modules
  date/entropie, transactions). Licence EPL-2.0/LGPL-2.1 vs MIT, adoption
  jeune (~300 téléchargements) → complément et source d'inspiration pour
  les priorités, pas une dépendance.
- **Plan d'intégration suivi en milestones GitHub** : v0.17.0 (issues #37
docs + #38 centralités closeness/harmonic), v0.18.0 (#39 k-core +
  clustering), v0.19.0 (#40 label propagation puis Louvain), v0.20.0
  (#41 énumération/transformations), v0.21.0 (#42 readers).

### Domaines cibles d'import (veille 2026-12-20)

Par facilité d'implémentation :

1. **Vault markdown** (clin/Obsidian/Logseq) → `Dag` de liens `[[...]]` — *fait : exemples `vault_import` + `vault_health`*
2. **Newick** (arbres phylogénétiques) → `Dag` avec hybridation — *fait : exemple `phylo` (v0.12.0)*
3. **Taskwarrior JSON** → tâches avec dépendances natives — *prévu*
4. **Gramps** `.gramps` XML / `.gpkg` SQLite → `Dag` généalogique — *PoC validé, exemple prévu*
5. **schema.org JSON-LD** (curricula) → `Dag` de prérequis + `dag_longest_path` — *prévu*
6. **GEDCOM 7.0** → standard d'interop généalogique — *prévu*

Voir `docs/domaines.md` du dépôt pour la carte complète des domaines.

## Principes directeurs

- **Bibliothèque généraliste** : mirt-core ne contient pas de logique métier ;
  les règles domaine vont dans des combinateurs opt-in (`DateRooted<C>`).
- **Contraintes structurelles pures** : `Multitree` (strict) et `Dag` sont les
  seules contraintes de base. Tout le reste est composition.
- **Performance** : chaque algorithme doit être comparé à
  petgraph/daggy/rustworkx (voir [[Benchmarks]]).
- **Documentation scientifique** : les algorithmes citent leurs sources
  (voir [[References-scientifiques]]).
- **Zéro unsafe** : `unsafe_code = "forbid"` dans les lints.
