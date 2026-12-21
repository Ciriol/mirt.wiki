# Revue qualité — experte Rust & architecture (2026-12-18)

> 🇫🇷 **Français** · 🇬🇧 [English version](Revue-qualite-en)

Cadre : Rust API Guidelines, édition 2024, best practices lib 2025-2026.
Détail complet : note 09 du vault mirt.

## Verdict de la revue (0.2.0)
Solide pour une 0.x interne, pas prête pour un usage partagé : encapsulation
rompue (`pub nodes`), docs placeholder, aucun `[lints]`.

## Correctifs appliqués en v0.3.0 (commit 61a152f)

- `Graph.nodes` **privé** + accesseur `nodes()` — les invariants ne peuvent plus
  être violés par mutation directe (breaking, note de migration README)
- docs publiques nettoyées (0 placeholder), `#[non_exhaustive]` sur
  `LinkError`/`Status`/`SortMode`, `#[must_use]` sur 24 requêtes pures,
  `filter(impl Fn)`, `PartialEq/Eq` pour `Graph`
- `[lints]` : `missing_docs=warn`, `unsafe_code=forbid`, clippy `unwrap_used=deny`
- CI renforcée : `--all-features`, `cargo doc --no-deps` — run 49424698705 vert

## Reporté avant la v1 (état de la revue, 2026-12-18)

Split des tests, perf (`validate_new_link`, `transitive_reduction`), `expect()`
hors tests, `cargo audit`/`deny` en CI. Voir [[Roadmap]].

## Suite — état au 2026-12-21 (v0.15.0)

Suivi des points reportés :

- **Split des tests** ✅ (2026-12-15, commit `3b02272`) ;
- **perf `validate_new_link`** ✅ (v0.7.0 : clone du graphe par lien supprimé,
  ~1 ms → ~36 µs ; voir [[Benchmarks]]) ;
- **`transitive_reduction`** ✅ (v0.14.1, lot C : exponentielle → polynomiale,
  ~28 % plus rapide) ;
- **`cargo audit` / `cargo deny` en CI** ✅ (v0.14.0) ;
- **`expect()` hors tests** : non suivi ici — à vérifier avant v1.0.

### Audit de sécurité code-scanning (2026-12-21)

- **Lots A+B** (v0.14.0, PR #10/#11) : 11 alertes corrigées — ids de conflit
  `meld`, `node_bound` avec ids stables, `has_back_edge` sur composantes
  déconnectées, terminaison des traversées Kahn sur graphes incohérents,
  `height` sûr face aux cycles, hashing/`compact_ids`/`backprop`/
  `sort_children` sans panic, filtrage des poids orphelins + reconstruction de
  chemin bornée.
- **Lot C** (v0.14.1, PR #18) : alerte #4 (injection XML dans `to_graphml`)
  et alerte #6 (`transitive_reduction` exponentielle) corrigées ; alerte #5
  (`to_dot`) dismissed en faux positif ; issue #15 (`Deserialize` validant)
  fermée en « not planned » — décision de design à re-arbitrer avant v1.0.
- **Follow-ups perf** (PR #16/#19) : surcoût des gardes récupéré sans
  affaiblir les garanties — chaque benchmark revenu au niveau ou en dessous de
  la baseline v0.13.0 (voir [[Benchmarks]]).
- **Première contribution externe** : PR #8 (@Song-d-s), remerciée dans la
  release v0.14.0 ; workflow PR en vigueur depuis (voir `CONTRIBUTING.md`).
