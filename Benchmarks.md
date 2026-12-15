# Benchmarks

Banc Criterion en place depuis le commit `abe9ec5` (`benches/bench.rs`, `cargo bench`).
Mesures session du 2026-12-18, machine de dev, release.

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
