# Benchmarks (English)

> 🇬🇧 **English** · 🇫🇷 [Version française](Benchmarks)

> Updated v0.5.0 (2026-12-15): **no new bench** — the numbers below remain those
> of the 2026-12-18 session (v0.3.0/v0.4.0); some points to review before
> re-measuring (cf. Roadmap).

Criterion bench in place since commit `abe9ec5` (`benches/bench.rs`, `cargo bench`).
Measurements from the 2026-12-18 session, **release** profile (`cargo bench`).

## Hardware / software environment (affects the numbers)

- **CPU**: Intel Core i7-4510U @ 2.00 GHz (4 logical cores, turbo ~2.79 GHz observed,
  flags sse4_2/avx/avx2) — modest frequency, single-threaded benches
- **CPU governor**: `schedutil`
- **RAM**: 7.7 GiB (4.3 GiB used at measurement time)
- **Disk**: SATA SSD (/dev/sda3, 202 GB) — little impact, graphs fit in RAM
- **OS**: Arch Linux, kernel 7.3.8-arch1-1
- **Toolchain**: rustc/cargo 1.99.0 (2026-09-28), edition 2024, CI MSRV 1.89
- Criterion 0.5, plotters backend (no gnuplot), 100 samples by default
  (except shortened runs as noted)

> Absolute times depend on this hardware; the **ratios** between algorithms
> (e.g. fast vs WL) are more portable.

## Results (n=1000 unless noted)

| Benchmark | Mean time | Note |
|---|---|---|
| is_ancestor | 30.8 µs | BFS early-exit |
| lowest_common_ancestor | 32.0 µs | |
| lowest_common_ancestors (plural) | 33.2 µs | |
| paths_between | 35.1 µs | |
| depth | 371 µs | full Kahn |
| validate_new_link (n=600, p=0.05) | ~1.0 ms | ⚠️ clones the whole graph per link |
| check_invariants | 2.8 ms | |
| clone graph | 178 µs | |
| meld (n=100 + n=100) | 13.1 ms | clone + validate per link |
| canonical_hash (WL) | 250.7 ms | iterated to fixpoint |
| **canonical_hash_fast** | **539 µs** | 1 post-order pass, ~465x faster |
| **dfs_sequence_hash** | **1.25 ms** | pre-order sequence, ~200x faster |
| transitive_reduction | **2.9 s** | ❌ paths_between per edge, O(E·V+E) |
| random_multitree (n=1000, p=0.02) | **~11.7 s/it** | ❌ ~500k candidates × full clone |

## Hotspots (confirm the quality review)

1. `validate_new_link` clones the whole graph for each tested link → `meld` and
   random generation become O(E·V·E). Lead: incremental validation without
   cloning (reachability from `dest` + local diamond).
2. `transitive_reduction`: 2.9 s at n=1000.
3. `random_multitree`: ~11.7 s at n=1000 — keep for small test sizes only.

## Canonical hashes compared (n=1000)

See the discussion: `canonical_hash` (WL) vs `canonical_hash_fast` (1-pass AHU)
vs `dfs_sequence_hash` (DFS sequence with branch markers) — invariance tests
under id renumbering and child reordering.

Reproduce: `cargo bench` (criterion, results in `target/criterion/`).

## v0.6.0 (2026-12-15) — hyperfine measurements (Ix genericity)

Binary `examples/bench_graph` (release): full binary tree of n nodes +
100k LCA queries + `canonical_hash_fast`. `hyperfine -N -w 1 -r 5`.

Baseline by size (Ix = i64, default):

| n | mean wall |
|---|---|
| 100 | 179 ms |
| 300 | 303 ms |
| 1000 | 779 ms |

~Quadratic growth → dominated by construction (`validate_new_link` clones
the graph per link, known hotspot).

Id-type comparison at n=1000 (v0.6.0, after the Ix genericity):

| Ix | mean wall | note |
|---|---|---|
| u16 | 694 ms | fastest, 65 535-node cap |
| u32 | 709 ms | best size/speed compromise |
| u64 | 782 ms | |
| i64 | 791 ms | default; = pre-Ix baseline (780 ms) → genericity costs nothing |

Identical semantics across types (same canonical hashes). JSON:
`/tmp/ix_types_lib.json` (session), methodology in vault note 27.
