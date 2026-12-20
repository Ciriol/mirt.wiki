# Benchmarks

> 🇫🇷 **Français** · 🇬🇧 [English version](Benchmarks-en)

> Mis à jour v0.7.1 (2026-12-20) : historique par version ajouté en bas de page
> (v0.7.0 → v0.7.1, évolution suivie plus que comparatif — workloads parfois non comparables).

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
