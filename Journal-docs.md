# Journal docs — trace hors dépôt

> 🇫🇷 **Français** · 🇬🇧 [English version](Journal-docs-en)

Trace des passes de cohérence documentaire de `mirt-core`, conservée **hors du
dépôt** (le wiki est un dépôt git séparé : `Ciriol/mirt.wiki.git`). Les docs de
référence restent dans le dépôt (`docs/`) ; cette page garde l'historique des
audits et corrections. Dernière entrée : **2026-12-21**.

## 2026-12-21 — Passe de cohérence post-v0.15.0 (PR #24)

**Contexte** : après la release **v0.15.0** (plan d'intégration Radiate,
PR #20–#23 : `validate_global`, `GraphBuilder`, transactions atomiques), audit
des docs utilisateur → 5 chantiers livrés dans **un seul PR**.

**Constats de l'audit** :

- `docs/references.md` figé à v0.5.1 (sections v0.7.0 → v0.15.0 manquantes) ;
- modules **v0.8.0** (`entropy`, `date`) absents des guides utilisateur
  (item roadmap « In Progress » toujours ouvert) ;
- APIs **v0.15.0** (`validate_global`, `GraphBuilder`, `Graph::transaction()`,
  `try_compact_ids`) non documentées dans les guides ;
- `docs/guide-demarrage.md` installait `mirt-core = "0.5"` (2 versions de
  retard) ; bannière `architecture.md` « À jour v0.5.1 » ;
- `docs/exemples.md` ne documentait pas `tasks`/`phylo`/`vault_health`/`tui`/
  `bench_graph` ; aucun exemple n'utilisait les APIs v0.15.0 ;
- notebook Binder (`binder/demo.ipynb`) figé ère v0.13 — mais **vérifié
  fonctionnel sous v0.15.0** (code rejoué via harnais cargo).

**Livré dans [PR #24](https://github.com/Ciriol/mirt/pull/24)** (branche
`docs/coherence-post-v0150`, commit `ac33296`, 9 fichiers +430/−27) :

- `guide-demarrage.md` : installation `0.5` → `0.15` + nouvelle section
  « Construction par lot et transactions (v0.15.0) » ;
- `architecture.md` : bannière v0.15.0 + nouvelle section modules
  `validation.rs` / `builder.rs` / `transaction.rs` ;
- `algorithmes.md` : entrées catalogue v0.15.0 + nouvelle section « Entropie
  structurelle » (v0.8.0) + module `date` documenté en détail + section
  performances historisée (renvoi vers `docs/benchmarks.md`) ;
- `references.md` : en-tête v0.15.0 + sections v0.6.0 → v0.15.0 avec
  **citations réelles uniquement** (Shannon 1948, Kahn 1962, Cormen ch. 24.2,
  GraphML, Newick, Graphviz, petgraph StableGraph, networkx, Radiate) ;
- `exemples.md` complété (tasks, phylo, vault_health, tui, bench_graph) +
  **nouvel exemple `examples/builder_demo.rs`** (démo v0.15.0 : build par lot
  fail-closed, rejet de diamant avec témoin, transaction atomique) ;
- `binder/demo.ipynb` : 4 cellules ajoutées (sections 6 « construction par lot
  et validation globale », 7 « transactions atomiques ») — code **vérifié par
  harnais cargo** contre la v0.15.0, insertion **via jq** (diff en insertion
  pure, cellules existantes intactes) ; effet à la prochaine build Binder
  (Dockerfile `COPY .` + build HEAD, sans pin) ;
- `roadmap.md` / `roadmap.fr.md` : item « docs entropy/date » retiré (livré).

**Vérifications** : `cargo fmt --check`, `clippy --all-targets --all-features
-- -D warnings`, `test --all-features`, `doc --no-deps`, runs réels de
`builder_demo`/`tasks`/`phylo`/`vault_health` — tout vert en local ; **CI
GitHub verte** (MSRV 1.89, fmt/clippy/test, supply-chain/semver/coverage).

**Décision notable** : `examples/vault_import.rs` **non** converti au
`GraphBuilder` — son import tolérant (liens cycliques ignorés un par un) est
structurellement incompatible avec la validation différée fail-closed du
builder (un vault contient des cycles A↔B) ; exemple dédié `builder_demo.rs`
créé à la place.

**Liens** : [PR #24](https://github.com/Ciriol/mirt/pull/24) ·
[release v0.15.0](https://github.com/Ciriol/mirt/releases/tag/v0.15.0) ·
docs in-repo : [`docs/guide-demarrage.md`](https://github.com/Ciriol/mirt/blob/master/docs/guide-demarrage.md),
[`docs/algorithmes.md`](https://github.com/Ciriol/mirt/blob/master/docs/algorithmes.md),
[`docs/references.md`](https://github.com/Ciriol/mirt/blob/master/docs/references.md).

## État du wiki (2026-12-21)

**Rafraîchissement complet effectué le 2026-12-21** (à la demande de
l'utilisateur, après la PR #24) : toutes les pages sont maintenant à jour à
l'état **v0.15.0** — `Home`/`Home-en` (version, releases, APIs v0.15.0),
`Roadmap`/`Roadmap-en` (table livrée v0.1.0 → v0.15.0 + prochaines étapes),
`Architecture-contraintes`(-en) (4 axes de généricité, `check_link` v0.7.0,
modules v0.15.0), `References-scientifiques`(-en) (sections v0.4.0 → v0.15.0),
`Benchmarks`(-en) (historique v0.6.0 → v0.15.0 : cross-lib v0.11, impact
audit v0.14.x + follow-ups PR #16/#19, baselines closure/builder/transaction
v0.15.0), `Revue-qualite`(-en) (suivi des points reportés + audit de sécurité
lots A/B/C). Les pages restent des miroirs condensés : les sources de vérité
sont `docs/` du dépôt.
