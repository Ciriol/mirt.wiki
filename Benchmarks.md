# Benchmarks

> 🇫🇷 **Français** · 🇬🇧 [English version](Benchmarks-en)

> Mis à jour **v0.15.0** (2026-12-21) : historique par version complet
> (v0.6.0 → v0.15.0). Les tableaux détaillés des ères récentes sont dans
> `docs/benchmarks.md` (+fr) du dépôt — cette page garde l'historique condensé.

Banc Criterion en place depuis le commit `abe9ec5` (`benches/bench.rs`, `cargo bench`).
Mesures session du 2026-12-18, profil **release** (`cargo bench`).

## Environnement matériel / logiciel (influence sur les chiffres)

- **CPU** : Intel Core i7-4510U @ 2,00 GHz (4 cœurs logiques, turbo ~2,79 GHz constaté,
  flags sse4_2/avx/avx2) — fréquence modeste, benchs mono-thread
- **Gouvernor CPU** : `schedutil`
- **RAM** : 7,7 GiB (4,3 GiB utilisés au moment des mesures)
- **Disque** : SSD SATA (/dev/sda3, 202 Go) — peu d'impact, graphes tiennent en RAM
- **OS** : Arch Linux, noyau 7.3.8-arch1-1
- **Toolchain** : rustc/cargo 1.99.0 (2026-09-28), édition 2024, MSRV CI 1.89
- Criterion 0.5, backend plotters (pas de gnuplot), 100 échantillons par défaut
  (sauf runs raccourcis signalés)

> Les temps absolus dépendent de ce matériel ; les **ratios** entre algorithmes
> (ex. fast vs WL) sont plus portables.

## Résultats (n=1000 sauf mention)

| Benchmark | Temps moyen | Note |
|---|---|---|
| is_ancestor | 30,8 µs | BFS early-exit |
| lowest_common_ancestor | 32,0 µs | |
| lowest_common_ancestors (pluriel) | 33,2 µs | |
| paths_between | 35,1 µs | |
| depth | 371 µs | Kahn complet |
| validate_new_link (n=600, p=0.05) | ~1,0 ms | ⚠️ clone du graphe entier par lien |
| check_invariants | 2,8 ms | |
| clone graph | 178 µs | |
| meld (n=100 + n=100) | 13,1 ms | clone + validate par lien |
| canonical_hash (WL) | 250,7 ms | itéré jusqu'au point fixe |
| **canonical_hash_fast** | **539 µs** | 1 passe post-ordre, ~465x plus rapide |
| **dfs_sequence_hash** | **1,25 ms** | séquence pré-ordre, ~200x plus rapide |
| transitive_reduction | **2,9 s** | ❌ paths_between par arête, O(E·V+E) |
| random_multitree (n=1000, p=0.02) | **~11,7 s/it** | ❌ ~500k candidats × clone complet |

## Points chauds (confirment la revue qualité)

1. `validate_new_link` clone tout le graphe par lien testé → `meld` et la
   génération aléatoire deviennent O(E·V·E). Piste : validation incrémentale sans
   clone (reachabilité depuis `dest` + diamant local).
2. `transitive_reduction` : 2,9 s à n=1000.
3. `random_multitree` : ~11,7 s à n=1000 — à réserver aux tests de petite taille.

## Hash canoniques comparés (n=1000)

Voir la discussion : `canonical_hash` (WL) vs `canonical_hash_fast` (1 passe AHU)
vs `dfs_sequence_hash` (séquence DFS avec marqueurs de bifurcation) — tests
d'invariance sous renumérotation des ids et réordonnancement des enfants.

Reproduire : `cargo bench` (criterion, résultats dans `target/criterion/`).

## v0.6.0 (2026-12-15) — mesures hyperfine (généricité Ix)

Binaire `examples/bench_graph` (release) : arbre binaire complet de n nœuds +
100k requêtes LCA + `canonical_hash_fast`. `hyperfine -N -w 1 -r 5`.

Baseline par taille (Ix = i64, défaut) :

| n | mean wall |
|---|---|
| 100 | 179 ms |
| 300 | 303 ms |
| 1000 | 779 ms |

Croissance ~quadratique → dominée par la construction (`validate_new_link`
clone le graphe par lien, point chaud connu).

Comparatif type d'id à n=1000 (v0.6.0, après généricité Ix) :

| Ix | mean wall | note |
|---|---|---|
| u16 | 694 ms | le plus rapide, plafond 65 535 nœuds |
| u32 | 709 ms | meilleur compromis taille/vitesse |
| u64 | 782 ms | |
| i64 | 791 ms | défaut ; = baseline pré-Ix (780 ms) → la généricité ne coûte rien |

Sémantique identique entre les types (mêmes hash canoniques). JSON :
`/tmp/ix_types_lib.json` (session), méthodologie dans la note 27 du vault.

---

## Historique par version — v0.7.0 → v0.7.1 (2026-12-20)

> ⚠️ **Lisibilité avant compétition** : les mesures ci-dessous ne sont pas
> toutes comparables entre elles (tailles n=500/600/1000, workloads Criterion
> vs hyperfine, DAG pondéré vs unitaire). L'objectif est de **suivre l'évolution
> d'une version à l'autre** sur un même banc, pas de classer les bibliothèques.
> Les comparatifs cross-lib (mêmes entrées, même machine) sont marqués
> « même workload ».

### v0.7.0 (2026-12-20) — optimisations de la session (commits 9587b3b, 678df24, b32e0b1, 549040e)

| banc | v0.6.0 | v0.7.0 | contexte |
|---|---|---|---|
| `validate_new_link` (Criterion, n=600) | ~1,0 ms | 26 µs → **164 ns** (fermeture incrémentale) | même banc Criterion |
| build + 30 reps ops, wall hyperfine (DAG n=1000, **même workload** que petgraph/daggy) | 665 ms | 33,9–56,6 ms | petgraph 10,1 ms, daggy 10,3 ms |
| `remove_node` ×100 (DAG n=1000, même workload) | 540 µs | ~208–222 µs | petgraph 10 µs, daggy 11 µs |
| `dag_longest_path` (DAG pondéré n=1000) | — (nouveau en 0.7.0) | 530 µs (closure) / 587–679 µs (weighted) | petgraph manuel 212 µs ; rustworkx 0,82 ms/rep, networkx 8,8 ms/rep (build inclus) |
| `dijkstra` depuis 0 (DAG n=1000) | — | 54 µs | petgraph 124 µs |
| Criterion n=500 : dag_longest_path / global / length / remove_node ×50 | — | 205 µs / 630 µs / 213 µs / 263 µs | nouveau banc |

Nouvelles API mesurées : `remove_node`/`compact_ids`, `dag_longest_path*`.

### v0.7.1 (2026-12-20) — correctif + hardening (commit b0151a9)

| banc | v0.7.0 | v0.7.1 | note |
|---|---|---|---|
| `validate_new_link` (Criterion, n=600) | 164 ns | **35,8 µs** | le 164 ns était un **bug** (détection diamant incomplète, trouvée par property test 2000 ops) ; corrigé → coût réel, toujours ~28× mieux que v0.6.0 |
| build + ops wall (DAG n=1000, même workload) | 56,6 ms | 55,6 ms | stable |
| `remove_node` ×50 (Criterion n=500) | 263 µs | 265 µs | stable |
| `dag_longest_path` closure (n=1000) | 530 µs | 531 µs | stable |
| `dijkstra` (n=1000) | 54 µs | 53,8 µs | stable |

Robustesse : plus de panic sur graphe incohérent importé (liens dangling) ;
53 tests dont property test + entrées aberrantes + imports malformés.

Sources : notes vault 34 (benchmarks cross-lib, exports `/tmp/dagbench/hyperfine*.json`)
et 36 (hardening + re-mesures post-correction).

---

## Historique par version — ère v0.11 → v0.15 (2026-12-20/21)

> Même avertissement de lisibilité que plus haut : suivi d'évolution sur un
> même banc, pas classement. Machine bruitée (dérive ±15 % entre runs
> identiques) : seuls les deltas larges et reproductibles sont rapportés.
> Tableaux complets : `docs/benchmarks.md` du dépôt.

### v0.11.0 (2026-12-20) — benchmarks cross-librairies + feature `unchecked`

- **Build** : mirt ~100× plus lent que petgraph (coût de la validation des
  contraintes) ; **query** : ~4× plus lent (stockage HashMap vs Vec) ;
  **mémoire** : identique (3,4 MiB).
- Le profiling montre que l'écart restant vient du stockage HashMap, pas de la
  validation — refactor structurel (index dense) identifié comme piste.
- Feature **`unchecked`** (build sans validation de contraintes, données de
  confiance pré-validées) : ~0,55 µs/lien vs ~0,7 µs/lien avec validation ;
  closure marquée périmée et reconstruite paresseusement
  (`rebuild_closure()`).

### v0.14.0 / v0.14.1 (2026-12-21) — impact des correctifs de l'audit de sécurité + follow-ups perf

Contexte : audit code-scanning (lots A+B en v0.14.0, lot C en v0.14.1) — les
gardes ajoutées coûtent des facteurs constants mesurables sur les chemins
chauds qu'elles touchent (prix attendu de la robustesse sur entrées
incohérentes désérialisées sans validation).

- **Régressions mesurées (v0.13.0 → lot B)** : `dag_longest_path_weighted`
  **+115 %** (594 → 1279 µs, filtrage des poids orphelins, fix #9) ;
  `dag_longest_path`/`length` +25–31 % ; `depth` +26 % ; `canonical_hash_fast`
  +24 % ; `check_invariants` **−35 %** (réécriture itérative de
  `has_back_edge`, lot A) ; `meld` −32…−56 %.
- **Follow-up PR #16** : récupère l'essentiel du surcoût **sans affaiblir
  aucune garantie** (15 tests de régression lot B toujours verts) —
  `dag_longest_path_weighted` −80 % vs lot B, **−57 % vs v0.13.0** (plus rapide
  qu'avant les fixes !).
- **Follow-up PR #19** (Kahn done-set supprimé ; filtre des extrémités
  fantômes en fin de sélection) : **chaque benchmark revenu au niveau ou en
  dessous de la baseline v0.13.0** (dans la bande de bruit ±5 %), sauf
  `dag_longest_path_weighted` **−63 % vs pré-fixes**.
- **Lot C** : `transitive_reduction` exponentielle → **polynomiale** (alerte #6)
  et ~28 % plus rapide ; échappement XML dans `to_graphml` (alerte #4).

### v0.15.0 (2026-12-21) — baselines closure / GraphBuilder / transactions (plan Radiate, PR #20–#23)

**Phase 0 — caractérisation de la closure incrémentale** (DAG n=1000) :

| banc | défaut (checked) | `--features unchecked` |
|---|---|---|
| build lien-par-lien, ordre forward | 888 µs | 806 µs |
| build lien-par-lien, ordre **reverse** | **82 ms** | 854 µs |
| `rebuild_closure()` (DAG p=0.03) | 176 ms | 179 ms |
| `validate_new_link`, closure dormante | 22,8 µs | 23,1 µs |
| `validate_new_link`, closure fraîche | **119 ns** | 117 ns |

Constats : la closure n'a qu'**un** consommateur (la validation de lien) ;
closure fraîche = `validate_new_link` **~190× plus rapide** ; le coût du build
checked est **extrêmement dépendant de l'ordre** (~0,9 ms forward vs 82 ms
reverse, ~92×) ; décision phase 0 : `Graph::default()` garde la closure
**dormante** (`closure_valid = false`), reconstruction opt-in via
`rebuild_closure()`.

**Phase 2 — `GraphBuilder`** (mêmes données, DAG n=1000 p=0.03, ~15k arêtes) :

| banc | défaut | `--features unchecked` |
|---|---|---|
| lien-par-lien forward / **reverse** | 5,6 ms / **856 ms** | 4,1 ms / 4,1 ms |
| `GraphBuilder::build` (closure différée) | 14,9 ms | 14,3 ms |
| `GraphBuilder::build_with_closure` | 194 ms | 200 ms |

Constats : le builder est **indépendant de l'ordre** (~15 ms) là où le
lien-par-lien checked varie de 5,6 ms à 856 ms (~153×) ; sur les ordres à
validation profonde le builder gagne **~57×**, sur les ordres forward le
lien-par-lien reste ~2,7× plus rapide (coût assumé et documenté) ;
`build_with_closure` ≈ builder + un `rebuild_closure()` (~176 ms).

**Phase 3 — transactions** (chaîne n=1000, 100 liens validés) :

| banc | temps |
|---|---|
| 100 liens directs (graphe préexistant) | 9,4 ms |
| transaction : 100 liens + commit | 9,6 ms (**+~2 %**) |
| transaction : commit seul (coût du clone) | 257 µs |

Constats : surcoût MVP clone-on-write assumé et documenté (~2 % sur 100
liens) ; le journal in-place optimisé reste **reporté** jusqu'à ce que les
mesures justifient sa complexité ; `meld` et `duplicate_subtree` migrés sur la
transaction (comportement préservé, régression mid-write désormais atomique).

Reproduire : `cargo bench --bench bench -- <prefix>` (prefixes `closure:`,
`builder:`, `transaction:` dans `benches/bench.rs`) ; méthodologie complète et
tableaux détaillés dans `docs/benchmarks.md` du dépôt.

---

## Comparaison cross-librairies v0.15.0 (2026-12-21, post-PR #24)

Round complet demandé pour conclure le passage v0.14→v0.15 (audit sécurité +
follow-ups perf + builder/transactions). Harnais de session reconstruit
(depuis intégré au dépôt, voir plus bas) : **même graphe partout** — xorshift64 seed=42, n=1000, arêtes
forward (i<j), poids entiers [1,100] ; liste d'arêtes pré-générée dans un
fichier partagée par tous les bins (coût de génération hors mesures).
Hyperfine `-N -w 2 -r 10`, 30 reps par process, wall time process entier +
RSS pic (mesuré par hyperfine v2). **Checksums fonctionnels vérifiés
identiques entre libs** (plus long chemin len=11, dijkstra reachable=22
distsum=4060, remove nodes=900) — les temps comparent des calculs équivalents.

⚠️ Caveats : (1) les chiffres Python (rustworkx/networkx) incluent ~30-40 ms
de démarrage d'interpréteur par process — leurs coûts par opération réels sont
plus proches de mirt que le wall ne le suggère ; (2) machine bruitée
(i7-4510U, dérive ±15 %) — mêmes caveats que les rounds précédents ;
(3) la baseline petgraph de ce round (harnais reconstruit : `Graph` vec +
`StableGraph` avec boucle `add_node` explicite) diffère de celle du round
v0.10.0 — comparer les **coûts absolus mirt** entre rounds, pas seulement
les ratios.

### Graphe sparse (n=1000, p=0.003 → 1483 arêtes)

**build30** — 30 constructions from scratch :

| bibliothèque | wall (30 builds) | vs petgraph-vec | RSS pic |
|---|---|---|---|
| petgraph 0.8 `Graph` (vec) | **1,4 ms** | 1x | 3,4 MiB |
| petgraph 0.8 `StableGraph` | 1,7 ms | 1,2x | 3,4 MiB |
| **mirt lien-par-lien (validé)** | **30,2 ms** | **22x** | **3,4 MiB** |
| mirt `GraphBuilder` (v0.15.0) | 64,8 ms | 47x | 3,4 MiB |
| mirt feature `unchecked` | 26,4 ms | 19x | 3,4 MiB |
| rustworkx 0.18.1 | 37,7 ms | 27x* | 16,7 MiB |
| networkx 3.7 | 296,7 ms | 217x* | 38,1 MiB |

\* inclut le démarrage Python. Coût absolu mirt : **~0,68 µs/lien validé**
(1 ms/build) — quasi identique au 0,72 µs/lien du round v0.10.0 : les 11
alertes de sécurité corrigées + le hardening n'ont **pas** alourdi le build
(PR #16/#19 ont récupéré le surcoût des gardes, comme promis).

**fair30** — build + toposort + export ×30 (workload du round v0.10.0) :

| bibliothèque | wall | vs petgraph | RSS pic |
|---|---|---|---|
| petgraph vec / StableGraph | 10 ms | 1x | 3,3-3,4 MiB |
| **mirt lien-par-lien** | **73 ms** | **7,3x** | 3,4 MiB |
| mirt `GraphBuilder` | 111 ms | 11x | 3,6 MiB |
| mirt `unchecked` | 70 ms | 7x | 3,4 MiB |
| rustworkx | 59 ms | 5,9x* | 17,2 MiB |
| networkx | 381 ms | 38x* | 38,2 MiB |

mirt fair30 = 73 ms contre **72,5 ms au round v0.10.0** — coût stable sur
toute la période v0.10→v0.15. Formats d'export différents par lib (seuls les
temps sont comparables, pas les checksums d'export).

**Requêtes** (build une fois + 30 reps de l'opération) :

| opération | petgraph | mirt | rustworkx | networkx |
|---|---|---|---|---|
| plus long chemin global (coûts unitaires) | 7 ms | 18 ms (~2,5x) | 42 ms* | 312 ms* |
| dijkstra depuis 0 (poids stockés) | 1 ms | 2 ms (~2x, parité par op) | 32 ms* | 221 ms* |
| remove_node ×100 (clone inclus) | 1 ms (StableGraph) | 10 ms (~9x) | 32 ms* | 340 ms* |

Par opération (build soustrait) : plus long chemin mirt ~570 µs vs petgraph
~230 µs (round v0.7 : 683 vs 212 µs) ; dijkstra **parité** (~33 µs des deux
côtés) ; remove×100+clone mirt ~300 µs vs petgraph ~32 µs (round v0.7 :
208 vs 10 µs — amélioration ~2x, graphes/harnais différents, prudence).

**Mémoire** : parité mirt = petgraph = **3,4 MiB** maintenue (rustworkx 5x,
networkx 11x plus).

**Info mirt-only** : `validate_global()` ×30 sur n=1000 = 34,9 ms
(~1,2 ms/appel) — garantie graphe entier, pas d'équivalent cross-lib.

### Graphe dense (n=1000, p=0.03 → 14978 arêtes) — l'histoire du builder

Hyperfine `-N -w 1 -r 5` (process plus longs) :

| construction (30 builds) | wall | note |
|---|---|---|
| petgraph StableGraph | 7 ms | indifférent à l'ordre (pas de validation) |
| mirt lien-par-lien, ordre **forward** | 192 ms | validation peu profonde |
| mirt lien-par-lien, ordre **reverse** | **24 837 ms** | **~130x vs forward** (validation profonde) |
| mirt `GraphBuilder`, forward | 449 ms | ~15 ms/build (baseline phase 2 : 14,9 ms ✓) |
| mirt `GraphBuilder`, **reverse** | **448 ms** | **indépendant de l'ordre** ✓ |
| mirt `unchecked`, reverse | 150 ms | sans validation |

Sur ordre défavorable (reverse), le builder v0.15.0 est **~55x plus rapide**
que le lien-par-lien validé (448 ms vs 24,8 s) tout en restant **fail-closed**
(petgraph ne valide rien du tout). Sur ordre forward, le lien-par-lien reste
~2,3x plus rapide que le builder — coût assumé et documenté (baselines
phase 2).

### Enseignements (v0.15.0 vs rounds précédents)

1. **Build validé stable** : ~0,68 µs/lien (0,72 µs au round v0.10.0) malgré
   l'audit sécurité complet — le surcoût des gardes a été récupéré.
2. **Parité mémoire avec petgraph maintenue** (3,4 MiB).
3. **Requêtes** : dijkstra à parité avec petgraph ; plus long chemin ~2,5x ;
   remove_node ~9x (contre ~20x au round v0.7).
4. **Builder v0.15.0** : indépendant de l'ordre (448 ms forward = reverse sur
   graphe dense) là où le lien-par-lien validé explose (~130x) — 55x plus
   rapide sur ordres défavorables, fail-closed dans tous les cas.
5. **vs Python** : mirt reste devant rustworkx et networkx sur les workloads
   comparables, avec 5-11x moins de mémoire (caveat démarrage Python).

Sources brutes : note vault 76 + `src-42` (exports JSON/MD hyperfine).
**Harnais désormais dans le dépôt** : [`examples/crosslib/`](https://github.com/Ciriol/mirt/tree/master/examples/crosslib)
(PR #25, commit `48e4dee`, mergée le 2026-12-21) — binaire Rust + miroir
Python + README bilingue décrivant la méthode complète et les caveats ;
générateurs byte-identiques et checksums/timings vérifiés équivalents au
harnais de session ayant produit ce round.
