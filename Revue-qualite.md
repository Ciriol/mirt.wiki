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

## Reporté avant la v1

Split des tests, perf (`validate_new_link`, `transitive_reduction`), `expect()`
hors tests, `cargo audit`/`deny` en CI. Voir [[Roadmap]].
