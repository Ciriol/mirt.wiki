# Benchmarks

> 🇫🇷 **Français** · 🇬🇧 [English version](Benchmarks-en)

> Mis à jour v0.5.0 (2026-12-15) : **pas de nouveau banc** — les chiffres ci-dessous
> restent ceux de la session du 2026-12-18 (v0.3.0/v0.4.0) ; revue de certains
> points à faire avant de re-mesurer (cf. Roadmap).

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
