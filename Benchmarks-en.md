# Benchmarks (English)

> 🇬🇧 **English** · 🇫🇷 [Version française](Benchmarks)

> Updated **v0.15.0** (2026-12-21): full version history (v0.6.0 → v0.15.0).
> Detailed tables for the recent eras live in the repo's `docs/benchmarks.md`
> (+fr) — this page keeps the condensed history.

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

---

## Version history — v0.7.0 → v0.7.1 (2026-12-20)

> ⚠️ **Read as evolution, not a leaderboard**: the measurements below are not
> all comparable (n=500/600/1000, Criterion vs hyperfine workloads, weighted vs
> unit DAGs). The goal is to **track evolution across versions** on a given
> bench, not to rank libraries. Cross-lib comparisons (same input, same
> machine) are marked "same workload".

### v0.7.0 (2026-12-20) — session optimizations (commits 9587b3b, 678df24, b32e0b1, 549040e)

| bench | v0.6.0 | v0.7.0 | context |
|---|---|---|---|
| `validate_new_link` (Criterion, n=600) | ~1.0 ms | 26 µs → **164 ns** (incremental closure) | same Criterion bench |
| build + 30 op reps, hyperfine wall (DAG n=1000, **same workload** as petgraph/daggy) | 665 ms | 33.9–56.6 ms | petgraph 10.1 ms, daggy 10.3 ms |
| `remove_node` ×100 (DAG n=1000, same workload) | 540 µs | ~208–222 µs | petgraph 10 µs, daggy 11 µs |
| `dag_longest_path` (weighted DAG n=1000) | — (new in 0.7.0) | 530 µs (closure) / 587–679 µs (weighted) | petgraph hand-written 212 µs ; rustworkx 0.82 ms/rep, networkx 8.8 ms/rep (build included) |
| `dijkstra` from 0 (DAG n=1000) | — | 54 µs | petgraph 124 µs |
| Criterion n=500: dag_longest_path / global / length / remove_node ×50 | — | 205 µs / 630 µs / 213 µs / 263 µs | new bench |

### v0.7.1 (2026-12-20) — fix + hardening (commit b0151a9)

| bench | v0.7.0 | v0.7.1 | note |
|---|---|---|---|
| `validate_new_link` (Criterion, n=600) | 164 ns | **35.8 µs** | the 164 ns was a **bug** (incomplete diamond detection, caught by a 2000-op property test); fixed → real cost, still ~28× better than v0.6.0 |
| build + ops wall (DAG n=1000, same workload) | 56.6 ms | 55.6 ms | stable |
| `remove_node` ×50 (Criterion n=500) | 263 µs | 265 µs | stable |
| `dag_longest_path` closure (n=1000) | 530 µs | 531 µs | stable |
| `dijkstra` (n=1000) | 54 µs | 53.8 µs | stable |

Robustness: no more panics on incoherent imported graphs (dangling links);
53 tests incl. property test + aberrant inputs + malformed imports.

Sources: vault notes 34 (cross-lib benchmarks, `/tmp/dagbench/hyperfine*.json`)
and 36 (hardening + post-fix re-measurements).

---

## Version history — v0.11 → v0.15 era (2026-12-20/21)

> Same readability warning as above: evolution tracking on one bench, not a
> ranking. Noisy machine (±15% drift between identical runs): only large,
> reproducible deltas are reported. Full tables: the repo's `docs/benchmarks.md`.

### v0.11.0 (2026-12-20) — cross-library benchmarks + `unchecked` feature

- **Build**: mirt ~100x slower than petgraph (constraint validation cost);
  **query**: ~4x slower (HashMap vs Vec storage); **memory**: identical
  (3.4 MiB).
- Profiling shows the remaining gap comes from HashMap storage, not validation
  — structural refactor (dense index) identified as the next step.
- **`unchecked` feature** (build without constraint validation, trusted
  pre-validated data): ~0.55 µs/link vs ~0.7 µs/link with validation; closure
  marked stale and rebuilt lazily (`rebuild_closure()`).

### v0.14.0 / v0.14.1 (2026-12-21) — security-audit fix impact + perf follow-ups

Context: code-scanning audit (lots A+B in v0.14.0, lot C in v0.14.1) — the
added guards cost measurable constant factors on the hot paths they touch
(the expected price of robustness on incoherent deserialized-without-validation
inputs).

- **Measured regressions (v0.13.0 → lot B)**: `dag_longest_path_weighted`
  **+115%** (594 → 1279 µs, orphan-weight filtering, fix #9);
  `dag_longest_path`/`length` +25–31%; `depth` +26%; `canonical_hash_fast`
  +24%; `check_invariants` **−35%** (iterative `has_back_edge` rewrite,
  lot A); `meld` −32…−56%.
- **PR #16 follow-up**: recovers most of the overhead **without weakening any
  guarantee** (all 15 lot B regression tests still pass) —
  `dag_longest_path_weighted` −80% vs lot B, **−57% vs v0.13.0** (faster than
  before the fixes!).
- **PR #19 follow-up** (Kahn done-set removed; phantom-endpoint filter at end
  selection): **every benchmark back at or below the v0.13.0 baseline**
  (within the ±5% noise band), except `dag_longest_path_weighted` at
  **−63% vs pre-fixes**.
- **Lot C**: exponential `transitive_reduction` → **polynomial** (alert #6)
  and ~28% faster; XML escaping in `to_graphml` (alert #4).

### v0.15.0 (2026-12-21) — closure / GraphBuilder / transaction baselines (Radiate plan, PR #20–#23)

**Phase 0 — incremental closure characterization** (DAG n=1000):

| bench | default (checked) | `--features unchecked` |
|---|---|---|
| link-by-link build, forward order | 888 µs | 806 µs |
| link-by-link build, **reverse order** | **82 ms** | 854 µs |
| `rebuild_closure()` (DAG p=0.03) | 176 ms | 179 ms |
| `validate_new_link`, dormant closure | 22.8 µs | 23.1 µs |
| `validate_new_link`, fresh closure | **119 ns** | 117 ns |

Findings: the closure has only **one** consumer (link validation); a fresh
closure makes `validate_new_link` **~190x faster**; the checked build cost is
**extremely order-dependent** (~0.9 ms forward vs 82 ms reverse, ~92x); phase-0
decision: `Graph::default()` keeps the closure **dormant**
(`closure_valid = false`), rebuild opt-in via `rebuild_closure()`.

**Phase 2 — `GraphBuilder`** (same data, DAG n=1000 p=0.03, ~15k edges):

| bench | default | `--features unchecked` |
|---|---|---|
| link-by-link forward / **reverse** | 5.6 ms / **856 ms** | 4.1 ms / 4.1 ms |
| `GraphBuilder::build` (deferred closure) | 14.9 ms | 14.3 ms |
| `GraphBuilder::build_with_closure` | 194 ms | 200 ms |

Findings: the builder is **order-independent** (~15 ms) where checked
link-by-link swings from 5.6 ms to 856 ms (~153x); on validation-heavy orders
the builder wins by **~57x**, on forward orders link-by-link stays ~2.7x
faster (cost assumed and documented); `build_with_closure` ≈ builder + one
`rebuild_closure()` (~176 ms).

**Phase 3 — transactions** (chain n=1000, 100 validated links):

| bench | time |
|---|---|
| 100 direct links (pre-existing graph) | 9.4 ms |
| transaction: 100 links + commit | 9.6 ms (**+~2%**) |
| transaction: commit only (pure clone cost) | 257 µs |

Findings: the clone-on-write MVP overhead is assumed and documented (~2% over
100 links); the optimized in-place journal stays **deferred** until
measurements justify its complexity; `meld` and `duplicate_subtree` migrated
to the transaction (behavior preserved, mid-write failure now atomic).

Reproduce: `cargo bench --bench bench -- <prefix>` (prefixes `closure:`,
`builder:`, `transaction:` in `benches/bench.rs`); full methodology and
detailed tables in the repo's `docs/benchmarks.md`.

---

## Cross-library comparison v0.15.0 (2026-12-21, post-PR #24)

Full round requested to close the v0.14→v0.15 passage (security audit +
perf follow-ups + builder/transactions). Session harness rebuilt
(since integrated into the repo, see below): **same graph everywhere** — xorshift64 seed=42, n=1000, forward
edges (i<j), integer weights [1,100]; edge list pre-generated into a file
shared by all bins (generation cost outside the measurements). Hyperfine
`-N -w 2 -r 10`, 30 reps per process, whole-process wall time + peak RSS
(measured by hyperfine v2). **Functional checksums verified identical across
libs** (longest path len=11, dijkstra reachable=22 distsum=4060, remove
nodes=900) — timings compare equivalent computations.

⚠️ Caveats: (1) Python numbers (rustworkx/networkx) include ~30-40 ms of
interpreter startup per process — their real per-op costs are closer to mirt
than the wall suggests; (2) noisy machine (i7-4510U, ±15% drift) — same
caveats as previous rounds; (3) this round's petgraph baseline (rebuilt
harness: vec `Graph` + `StableGraph` with explicit `add_node` loop) differs
from the v0.10.0 round's — compare **absolute mirt costs** across rounds,
not just ratios.

### Sparse graph (n=1000, p=0.003 → 1483 edges)

**build30** — 30 from-scratch builds:

| library | wall (30 builds) | vs petgraph-vec | peak RSS |
|---|---|---|---|
| petgraph 0.8 `Graph` (vec) | **1.4 ms** | 1x | 3.4 MiB |
| petgraph 0.8 `StableGraph` | 1.7 ms | 1.2x | 3.4 MiB |
| **mirt link-by-link (validated)** | **30.2 ms** | **22x** | **3.4 MiB** |
| mirt `GraphBuilder` (v0.15.0) | 64.8 ms | 47x | 3.4 MiB |
| mirt `unchecked` feature | 26.4 ms | 19x | 3.4 MiB |
| rustworkx 0.18.1 | 37.7 ms | 27x* | 16.7 MiB |
| networkx 3.7 | 296.7 ms | 217x* | 38.1 MiB |

\* includes Python startup. Absolute mirt cost: **~0.68 µs/validated link**
(1 ms/build) — nearly identical to the 0.72 µs/link of the v0.10.0 round:
the 11 fixed security alerts + hardening did **not** weigh down the build
(PR #16/#19 recovered the guard overhead, as promised).

**fair30** — build + toposort + export ×30 (v0.10.0 round workload):

| library | wall | vs petgraph | peak RSS |
|---|---|---|---|
| petgraph vec / StableGraph | 10 ms | 1x | 3.3-3.4 MiB |
| **mirt link-by-link** | **73 ms** | **7.3x** | 3.4 MiB |
| mirt `GraphBuilder` | 111 ms | 11x | 3.6 MiB |
| mirt `unchecked` | 70 ms | 7x | 3.4 MiB |
| rustworkx | 59 ms | 5.9x* | 17.2 MiB |
| networkx | 381 ms | 38x* | 38.2 MiB |

mirt fair30 = 73 ms vs **72.5 ms at the v0.10.0 round** — cost stable across
the whole v0.10→v0.15 period. Export formats differ per lib (only timings
are comparable, not export checksums).

**Queries** (build once + 30 reps of the operation):

| operation | petgraph | mirt | rustworkx | networkx |
|---|---|---|---|---|
| global longest path (unit costs) | 7 ms | 18 ms (~2.5x) | 42 ms* | 312 ms* |
| dijkstra from 0 (stored weights) | 1 ms | 2 ms (~2x, per-op parity) | 32 ms* | 221 ms* |
| remove_node ×100 (clone included) | 1 ms (StableGraph) | 10 ms (~9x) | 32 ms* | 340 ms* |

Per operation (build subtracted): longest path mirt ~570 µs vs petgraph
~230 µs (v0.7 round: 683 vs 212 µs); dijkstra **parity** (~33 µs both
sides); remove×100+clone mirt ~300 µs vs petgraph ~32 µs (v0.7 round:
208 vs 10 µs — ~2x improvement, different graphs/harnesses, caution).

**Memory**: mirt = petgraph = **3.4 MiB** parity maintained (rustworkx 5x,
networkx 11x more).

**mirt-only info**: `validate_global()` ×30 on n=1000 = 34.9 ms
(~1.2 ms/call) — whole-graph guarantee, no cross-lib equivalent.

### Dense graph (n=1000, p=0.03 → 14978 edges) — the builder story

Hyperfine `-N -w 1 -r 5` (longer processes):

| construction (30 builds) | wall | note |
|---|---|---|
| petgraph StableGraph | 7 ms | order-indifferent (no validation) |
| mirt link-by-link, **forward** order | 192 ms | shallow validation |
| mirt link-by-link, **reverse** order | **24,837 ms** | **~130x vs forward** (deep validation) |
| mirt `GraphBuilder`, forward | 449 ms | ~15 ms/build (phase-2 baseline: 14.9 ms ✓) |
| mirt `GraphBuilder`, **reverse** | **448 ms** | **order-independent** ✓ |
| mirt `unchecked`, reverse | 150 ms | no validation |

On unfavorable (reverse) order, the v0.15.0 builder is **~55x faster** than
validated link-by-link (448 ms vs 24.8 s) while staying **fail-closed**
(petgraph validates nothing at all). On forward order, link-by-link stays
~2.3x faster than the builder — assumed and documented cost (phase-2
baselines).

### Takeaways (v0.15.0 vs previous rounds)

1. **Validated build stable**: ~0.68 µs/link (0.72 µs at the v0.10.0 round)
   despite the full security audit — guard overhead was recovered.
2. **Memory parity with petgraph maintained** (3.4 MiB).
3. **Queries**: dijkstra at parity with petgraph; longest path ~2.5x;
   remove_node ~9x (vs ~20x at the v0.7 round).
4. **v0.15.0 builder**: order-independent (448 ms forward = reverse on dense
   graph) where validated link-by-link explodes (~130x) — 55x faster on
   unfavorable orders, fail-closed in all cases.
5. **vs Python**: mirt stays ahead of rustworkx and networkx on comparable
   workloads, with 5-11x less memory (Python startup caveat).

Raw sources: vault note 76 + `src-42` (hyperfine JSON/MD exports).
**Harness now in the repo**: [`examples/crosslib/`](https://github.com/Ciriol/mirt/tree/master/examples/crosslib)
(PR #25, commit `48e4dee`, merged 2026-12-21) — Rust binary + Python mirror
+ bilingual README documenting the full method and caveats; byte-identical
generators and checksums/timings verified equivalent to the session harness
that produced this round.
