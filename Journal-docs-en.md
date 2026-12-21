# Docs journal — out-of-repo trace

> 🇬🇧 **English** · 🇫🇷 [Version française](Journal-docs)

Trace of `mirt-core` documentation coherence passes, kept **outside the
repository** (the wiki is a separate git repo: `Ciriol/mirt.wiki.git`).
Reference docs live in the repo (`docs/`); this page keeps the audit and fix
history. Latest entry: **2026-12-21**.

## 2026-12-21 — Post-v0.15.0 coherence pass (PR #24)

**Context**: after the **v0.15.0** release (Radiate integration plan,
PR #20–#23: `validate_global`, `GraphBuilder`, atomic transactions), a user
docs audit → 5 work items delivered in **a single PR**.

**Audit findings**:

- `docs/references.md` frozen at v0.5.1 (v0.7.0 → v0.15.0 sections missing);
- **v0.8.0** modules (`entropy`, `date`) absent from user guides (roadmap
  "In Progress" item still open);
- **v0.15.0** APIs (`validate_global`, `GraphBuilder`, `Graph::transaction()`,
  `try_compact_ids`) undocumented in the guides;
- `docs/guide-demarrage.md` installed `mirt-core = "0.5"` (2 versions behind);
  `architecture.md` banner "Updated v0.5.1";
- `docs/exemples.md` did not document `tasks`/`phylo`/`vault_health`/`tui`/
  `bench_graph`; no example used the v0.15.0 APIs;
- Binder notebook (`binder/demo.ipynb`) frozen at the v0.13 era — but
  **verified working under v0.15.0** (code replayed via a cargo harness).

**Delivered in [PR #24](https://github.com/Ciriol/mirt/pull/24)** (branch
`docs/coherence-post-v0150`, commit `ac33296`, 9 files +430/−27):

- `guide-demarrage.md`: install `0.5` → `0.15` + new "Batch construction and
  transactions (v0.15.0)" section;
- `architecture.md`: v0.15.0 banner + new section on `validation.rs` /
  `builder.rs` / `transaction.rs` modules;
- `algorithmes.md`: v0.15.0 catalog entries + new "Structural entropy"
  section (v0.8.0) + detailed `date` module doc + performance section marked
  historical (pointer to `docs/benchmarks.md`);
- `references.md`: v0.15.0 header + v0.6.0 → v0.15.0 sections with **real
  citations only** (Shannon 1948, Kahn 1962, Cormen ch. 24.2, GraphML,
  Newick, Graphviz, petgraph StableGraph, networkx, Radiate);
- `exemples.md` completed (tasks, phylo, vault_health, tui, bench_graph) +
  **new `examples/builder_demo.rs` example** (v0.15.0 demo: fail-closed batch
  build, diamond rejection with witness, atomic transaction);
- `binder/demo.ipynb`: 4 cells added (sections 6 "batch construction and
  whole-graph validation", 7 "atomic transactions") — code **verified via a
  cargo harness** against v0.15.0, inserted **via jq** (pure-insertion diff,
  existing cells untouched); takes effect at the next Binder build
  (Dockerfile `COPY .` + HEAD build, no pin);
- `roadmap.md` / `roadmap.fr.md`: "entropy/date docs" item removed
  (delivered).

**Verification**: `cargo fmt --check`, `clippy --all-targets --all-features
-- -D warnings`, `test --all-features`, `doc --no-deps`, real runs of
`builder_demo`/`tasks`/`phylo`/`vault_health` — all green locally; **GitHub
CI green** (MSRV 1.89, fmt/clippy/test, supply-chain/semver/coverage).

**Notable decision**: `examples/vault_import.rs` **not** converted to
`GraphBuilder` — its tolerant import (cyclic links skipped one by one) is
structurally incompatible with the builder's deferred fail-closed validation
(a vault contains A↔B cycles); a dedicated `builder_demo.rs` example was
created instead.

**Links**: [PR #24](https://github.com/Ciriol/mirt/pull/24) ·
[v0.15.0 release](https://github.com/Ciriol/mirt/releases/tag/v0.15.0) ·
in-repo docs: [`docs/guide-demarrage.md`](https://github.com/Ciriol/mirt/blob/master/docs/guide-demarrage.md),
[`docs/algorithmes.md`](https://github.com/Ciriol/mirt/blob/master/docs/algorithmes.md),
[`docs/references.md`](https://github.com/Ciriol/mirt/blob/master/docs/references.md).

## Wiki status (2026-12-21)

**Full refresh done on 2026-12-21** (at the user's request, after PR #24):
every page is now up to date with the **v0.15.0** state — `Home`/`Home-en`
(version, releases, v0.15.0 APIs), `Roadmap`/`Roadmap-en` (delivered table
v0.1.0 → v0.15.0 + next steps), `Architecture-contraintes`(-en) (4 genericity
axes, v0.7.0 `check_link`, v0.15.0 modules), `References-scientifiques`(-en)
(v0.4.0 → v0.15.0 sections), `Benchmarks`(-en) (v0.6.0 → v0.15.0 history:
v0.11 cross-lib, v0.14.x audit impact + PR #16/#19 follow-ups, v0.15.0
closure/builder/transaction baselines), `Revue-qualite`(-en) (deferred items
tracking + security audit lots A/B/C). Pages remain condensed mirrors: the
sources of truth are the repo's `docs/`.
