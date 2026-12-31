<!-- SPDX-License-Identifier: MIT -->
# Status

Written 2026-12-22 against `main` at `de64021` (2026-12-13). This repository is the speed fork
of z80-rust. It began at z80-rust `e01c9cd` and last merged z80-rust at `b386a4a` (2026-12-31),
which follows z80-python `ba08ba6`.

Every identity count below is fidelity to z80-python, by the rungs z80-rust uses; none is
evidence about the chip. This fork has no check that runs it side by side with z80-rust
itself: both are compared with the same reference. The record of every merge, pin and timing
is in [fast.md](fast.md).

## Identity

| Rung | Command | Count | Commit, date |
| --- | --- | --- | --- |
| Tests | `cargo test --release` | 25 passed, 0 failed (6 unit, 1 `cmos_out_c_zero`, 3 `fetched_bytes`, 12 `m1_cycles`, 3 `rung1`) | `de64021`, 2026-12-22 |
| The core without `std` | `cargo build --release --no-default-features` | builds | `de64021`, 2026-12-22 |
| 1. The reference's three example manifests, both cores side by side | `scripts/rung1.sh` | 3 of 3 `traces are identical` | `de64021`, 2026-12-22 |
| 2. SingleStepTests z80, revision `ebe1875`, 1,604 files | `scripts/rung2.sh` | `TOTAL: 1604000 passed, 0 failed, 0 not implemented / 1604000 cases` (56.8 s) | `de64021`, 2026-12-22 |
| 3. ZEXALL and ZEXDOC side by side with the reference, 116 segments of 50,000,000 records each | `JOBS=30 scripts/rung3.sh zexall <pypy3>`, then `zexdoc` | every segment identical, 5,764,169,474 records each | `6c53d14` (the merge of z80-rust at z80-python `b59c80b`, recorded as `b62891b`), 2026-10-13 |
| 4. z80test 1.2a in Rust alone | `scripts/rung4.sh <directory of .tap files>` | `z80full`, `z80ccf`, `z80memptr`: `Result: all tests passed.` | `de64021`, 2026-12-22 |
| 5. Thirteen interrupt, reset and `EI` manifests, both cores side by side | `scripts/rung5.sh` | 13 of 13 `traces are identical` | `de64021`, 2026-12-22 |
| 6. FUSE 1.6.0, 1,356 cases | `scripts/rung6.sh <folder of FUSE's two files>`, or `FUSE_TESTS` | `1350 agree, 6 expected divergences, 0 unexpected` | `de64021`, 2026-12-22 |
| 7. `instruction_timing` against the reference's | `scripts/rung7.sh` | `instruction_timing: 6180 forms, every answer identical` | `de64021`, 2026-12-22 |
| Continuous integration: format, lints, tests, the `no_std` build, rungs 1, 2, 5, 6, 7 (6 no longer, since 2026-12-30) | `.github/workflows/ci.yml` | succeeded | `de64021`, 2026-12-13 |

On 2026-12-30, on the merges of z80-rust `19be3db` (the rungs one by one, and their refusals) and
`da6dd83` (the rest, and rungs 5 and 6 again) (rustc 1.99.1; the reference at `4eb77a6`
under CPython 3.14.4):

| Check | Command | Count |
| --- | --- | --- |
| Tests | `cargo test --release` | 40 passed (6 unit, 1 `cmos_out_c_zero`, 12 `digests`, 3 `fetched_bytes`, 12 `m1_cycles`, 3 `manifest_text`, 3 `rung1`) |
| Digests are what the reference gives | `scripts/make_digests.py --check` (in the reference's environment) | 1,814 digests, current |
| The access-timing table is the reference's | `scripts/gen_access_timing.py --check` (the same) | 1,604 entries, current |
| The scripts refuse missing, cut and crashed inputs, and an old build | `scripts/test_scripts.py` | 17 passed |
| Rungs 1, 2, 4, 5, 6 and 7, one by one | `scripts/rung1.sh` to `rung7.sh` | the counts above; rung 5 also ran the reference's own ten manifests, 23 of 23 |
| The same rungs refuse | no inputs; one corpus file of 1,604; a cut `z80full.tap`; a cut `tests.in`; one register of `tests.expected` changed; a reference at another commit (rungs 1, 5 and 7) | each NOT RUN or failed |
| The same rungs on a copy with three faults (no `EI` delay, Q never cleared, one access time changed) | rungs 1, 2, 4, 5 and 7 | each failed; rung 6 passed, FUSE's cases do not see these three |

On 2026-12-31, at `db0f020` (the merge of z80-rust `1f2c69b`: P/V after an interrupt that follows
`LD A,I` or `LD A,R`) with the reference at `ba08ba6` (rustc 1.93.1, CPython 3.14.4):
`scripts/ladder.sh --faults` was green.

| Check | Count |
| --- | --- |
| Tests | 52 passed; the build without `std` passes |
| Rungs 1 and 5 | 4 of 4; 18 of 18, and the reference's own copies of the 18 |
| Rung 2 | `TOTAL: 1604000 passed, 0 failed, 0 not implemented / 1604000 cases` |
| Rungs 4, 6 and 7 | the three programs pass; `1350 agree, 6 expected divergences, 0 unexpected`; 6,180 forms identical |
| Rung 8, new: 60 random programs of 2,000 steps, seed 20270101 | every trace identical; 3,457 times an interrupt cleared P/V |
| Named faults, by `cargo test` alone | 22 of 22 caught, seven of them against the new rule |

Rung 3 was not run. In its place ZEXALL and ZEXDOC were run whole by z80-rust before the change
(`da6dd83`) and by this core after it, 5,764,169,474 instructions each: state and memory at the
start and every 50,000,000 instructions, 116 checkpoints a program, are the same files, and both
programs report no error. That is not a run against the reference, and compares only at the
checkpoints.

The runs of 2026-12-22 were made by hand in a fresh checkout on a shared Linux machine (rustc
1.93.1; the reference at `4eb77a6` under CPython 3.14.4), one at a time.

## Speed

Recorded in fast.md, "Speed"; not measured again on 2026-12-22 (the machine was busy, and a
loaded machine moves this benchmark by 10 to 30%).

| What | Figure | Commit, date, machine |
| --- | --- | --- |
| ZEXALL, 5,764,169,474 instructions, `cargo build --release`, one core | 16.8 s (343.8 M instructions/s); 69.3 s as forked | `ad119b8`, 2026-09-08, i9-13900K, rustc 1.93.1 |
| The same, best of three code layouts | 16.8 s; 60.1 s as forked | the same |
| The core's changes alone (baseline given the same host inlining) | 40.1 s to 19.7 s | `929e689`, 2026-09-08, the same machine |
| Optional profile-guided build (`scripts/pgo.sh`) | 15.1 s | 2026-09-08, the same machine |
| A second machine | 16.28 s (rustc 1.93.1), 15.66 s (rustc 1.98.1); the three layouts within 1.7% of each other | `9c39b4d`, 2026-09-08, Ryzen 7 9800X3D |
| Across the `read_m1` merge, before and after | 17.73 and 17.99 s (default), 17.90 and 18.01 s (no alignment), 17.60 and 17.43 s (32-byte alignment), on a loaded machine | `a22d147` and `de64021`, 2026-12-13, i9-13900K |

Across the merge of 2026-12-31 (`d522f51` and `db0f020`, i9-13900K under load, rustc 1.93.1), time
of the new core over the old, in CPU time of both running at once on one core, median of six
pairs; below 1 is faster:

| Layout | ZEXALL, 400 M instructions | `ix-loop`, 300 M | `ed-loop`, 300 M (`LD A,I` and `LD A,R` in it) |
| --- | --- | --- | --- |
| default (64-byte alignment; `nf6` gives the same file) | 0.979 | 0.972 | 0.979 |
| `nf5` (32-byte) | 0.997 | 1.006 | 0.984 |
| no alignment | 0.953 | 1.022 | 0.967 |
| default, the old core against itself | 1.001 | 0.999 | 1.001 |

The merge puts nothing on the path of other instructions: `step()` tests the byte it tested
before. So these are differences of code placement, not a gain.

What these do not show: the gain inside a whole machine (no board measurement is recorded in
this repository), or the gain for a program that depends on this crate without setting
`lto = "fat"`, `codegen-units = 1` and the block alignment itself. Cargo takes those from the
program being built, not from a dependency.

## What has not been rerun, and what that leaves open

- **Rung 3 was not rerun after the `read_m1` merge** (`de64021`). fast.md records that release
  builds before and after the merge were disassembled and compared: the benchmark and the
  z80test runner identical, the trace producer and the SingleStepTests runner identical except
  for the placement of two library functions. That is the evidence that an unhooked host runs
  the code rung 3 last passed on. It is a comparison of two builds on one compiler, not a run.
- **Faults put into this crate on purpose**: three, for the rungs (above), none of which rung 6
  sees and none tried on rung 3. `scripts/seeded_faults.py` tries `cargo test`; its one
  recorded run is that of 2026-12-31 (above).
- **The speed figures predate both merges from z80-rust** (2026-10-12 and 2026-12-13). The
  sweep of 2026-12-13 was on a loaded machine and shows only that the last merge changed
  nothing measurable.

## Upstream and downstream

Upstream: z80-rust is merged here up to `b386a4a`.

Downstream, read from each dependent's manifest on 2026-12-22:

| Dependent | Revision of this crate | Note |
| --- | --- | --- |
| megadrive-rust-fast | `6c53d14` | the merge at z80-python `b59c80b`; the commit rung 3 last passed on |
| neogeo-rust-fast | `42f0e9d` | the SPDX header commit, before the hook |
| emu-galaga, galaga-remix, z80-wasm | `213fe9c` | the provenance audit commit, before the headers and the hook |

Tag `v0.1.0` is `9c39b4d` (2026-09-08).

## Commit names

This repository's history was rewritten on 2026-11-19 for the author name only
([provenance.md](provenance.md)); every commit before that date got a new name and no tree
changed. fast.md and the build records use the old names. The ones this page relies on,
paired on 2026-12-22 by subject and by an empty `git diff` between the two trees:

| Name in the records | Present name | What |
| --- | --- | --- |
| z80-rust `43c5122` | z80-rust `e01c9cd` | the commit this fork began from |
| `52192d1` | `ab592c0` | the benchmark added; the baseline "as forked" |
| `2a5eac5` | `929e689` | the last source-level optimisation; rung 3 passed here first |
| `c5f04b5` | `ad119b8` | block alignment as the default build; the 16.8 s figure |
| `85fb856` | `9c39b4d` | the record of rung 3 at `2a5eac5`; tag `v0.1.0`; the second machine's commit |

## Branches not on `main`

| Branch | Ahead of `main` | Holds |
| --- | --- | --- |
| `provenance-owed` | 3 | the merge of z80-rust's branch of the same name: SPDX headers, the SingleStepTests notice on the generated table, the FUSE runner rewritten from a description of the file format |

## Owed

- Rung 3 at `de64021` or later.
- A speed sweep on a quiet machine at the current `main`, and one measurement inside a
  dependent machine, with and without this fork.
- Merge `provenance-owed` after z80-rust's.
- This repository has no recorded run of `scripts/seeded_faults.py` and no
  `docs/not-kept.md`; the two optimisations tried and not kept are items 7 and 13 of fast.md,
  "Optimizations". The family's newer speed forks have both.
- At a merge from z80-rust, keep this file as this fork's status and take that repository's
  `docs/transcription.md` as it is.
