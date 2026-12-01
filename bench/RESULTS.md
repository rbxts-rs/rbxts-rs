# Results

One table over time. Every row: what ran, on what, wall time per phase, peak memory, output parity. Measured on
a Windows 11 machine (12 logical CPUs). "Load" notes what else was using the CPU, because Studio, the
Roblox player and other builds share the machine and move wall times by 2-3x.

Peak memory on Windows is the peak working set (`PeakWorkingSetSize`; Node's `process.resourceUsage().maxRSS` reports
the same counter, via `bench/maxrss.cjs`). Peak commit (private bytes) is given where known.

## Per release

Each release's binary against the stock roblox-ts pipeline, by `node bench/release-bench.mjs <config.json>` (README,
release step 6): clean builds (medians of 5 interleaved rounds; peak memory from the process handle, bench/measure.cs)
and watch rebuilds (3 edits each of a leaf, a file no other imports, and of the most-imported file, the hub; time from
the file write to the "Found 0 errors" line, debounce included). Default options (4 checkers).

### flamework-rs v0.1.4 (rbxtsc-fw 0.1.4, on rbxts-rs v0.1.6), 2026-12-01

The flamework-rs release zip's binary against stock with Flamework, the pipeline of v0.1.1 below; only the real
project was run. Output identical to rbxtsc-fw 0.1.2. Run on a quiet machine (after a restart, no Studio, right after
v0.1.6's run below); stock itself ran faster than for flamework-rs v0.1.2 (27.9 s against 33.6 s, a busier machine
then).

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, Flamework | 27.9 s (26.2-29.3) | 41.6 s | 1390 MiB | 1399 MiB | 667 |
| the real project (656 files) | rbxtsc-fw | 1.15 s (1.14-1.68) | 3.42 s | 282 MiB | 590 MiB | 667 |

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, Flamework | 30.8 s | 2.29 s (2.29-2.32) | 13.2 s (12.2-13.9) |
| the real project | rbxtsc-fw | 1.58 s | 214 ms (209-315) | 672 ms (656-672) |

### v0.1.6 (rbxtsc 0.1.6, tsrs 7.1.0-beta.tsrs6) and v0.1.5 (tsrs 7.1.0-beta.tsrs4), 2026-12-01

Both release zips' binaries, interleaved in one run against stock; the projects and stock pipelines of v0.1.1 below.
Output identical to 0.1.4 on both projects. Run on a quiet machine (after a restart, no Studio): these rows replace
v0.1.4's loaded ones as the current numbers. 0.1.5 and 0.1.6 are the same within the noise (0.1.5's clean-build range
holds one slow round; CPU 2.59 s against 2.84 s the other way).

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, no plugin | 16.1 s (15.0-17.9) | 23.7 s | 635 MiB | 626 MiB | 667 |
| the real project (656 files) | rbxtsc 0.1.5, no plugin | 1.30 s (0.97-2.49) | 2.59 s | 255 MiB | 527 MiB | 667 |
| the real project (656 files) | rbxtsc 0.1.6, no plugin | 1.05 s (0.99-1.13) | 2.84 s | 255 MiB | 531 MiB | 667 |
| rbxts-rs template (3 files) | rbxtsc 0.1.5 | 127 ms (61-187) | 93 ms | 39 MiB | 113 MiB | 3 |
| rbxts-rs template (3 files) | rbxtsc 0.1.6 | 65 ms (63-70) | 62 ms | 39 MiB | 116 MiB | 3 |

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, no plugin | 19.0 s | 2.43 s (2.34-2.48) | 9.03 s (8.11-9.42) |
| the real project | rbxtsc 0.1.5, no plugin | 1.44 s | 197 ms (186-292) | 529 ms (509-539) |
| the real project | rbxtsc 0.1.6, no plugin | 1.62 s | 194 ms (178-296) | 524 ms (520-599) |

### v0.1.4 (rbxtsc 0.1.4, tsrs 7.1.0-beta.tsrs3, Rust 1.100.0), 2026-11-20

The release zip's binary; the projects and stock pipelines of v0.1.1 below. Output identical to 0.1.3 on both
projects. **The machine was loaded** (Studio and another session's test runs, CPU about 90% busy): stock itself ran
47% slower than for v0.1.3 (23.9 s against 16.3 s), so these rows are not comparable with v0.1.3's. Measured like
for like instead (7 interleaved clean builds of the `measure` profile, the real project, Flamework off), tsrs3 with
Rust 1.100.0 took 3.17 s of CPU against 3.20 s for tsrs 0.23.0 with Rust 1.99.1, peak memory 255 MiB against
254 MiB (`docs/tsrs.md`, "What changed with tsrs 7.1.0-beta.tsrs3").

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, no plugin | 23.9 s (20.7-28.3) | 31.6 s | 621 MiB | 615 MiB | 667 |
| the real project (656 files) | rbxtsc, no plugin | 1.42 s (1.34-1.60) | 3.28 s | 254 MiB | 532 MiB | 667 |
| rbxts-rs template (3 files) | rbxtsc | 80 ms (76-92) | 109 ms | 39 MiB | 116 MiB | 3 |

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, no plugin | 22.6 s | 3.05 s (2.89-3.68) | 12.9 s (10.8-13.1) |
| the real project | rbxtsc, no plugin | 1.59 s | 221 ms (204-365) | 816 ms (746-1022) |

### flamework-rs v0.1.2 (rbxtsc-fw 0.1.2, on rbxts-rs v0.1.3), 2026-11-08

The flamework-rs release zip's binary against stock with Flamework, the pipeline of v0.1.1 below; only the real
project was run. Output identical to rbxtsc-fw 0.1.1. The machine was busier than for flamework-rs v0.1.1: stock
itself ran 19% slower (33.6 s against 28.2 s), which covers rbxtsc-fw's 1.44 s against 1.29 s.

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, Flamework | 33.6 s (31.2-35.4) | 47.9 s | 1389 MiB | 1396 MiB | 667 |
| the real project (656 files) | rbxtsc-fw | 1.44 s (1.31-2.59) | 4.05 s | 284 MiB | 576 MiB | 667 |

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, Flamework | 34.4 s | 2.58 s (2.48-2.65) | 19.5 s (13.2-20.0) |
| the real project | rbxtsc-fw | 1.73 s | 373 ms (239-817) | 708 ms (696-735) |

### v0.1.3 (rbxtsc 0.1.3, tsrs 0.23.0), 2026-11-08

The release zip's binary; the projects and stock pipelines of v0.1.1 below. Output identical to 0.1.2 on both
projects; the Flamework rows are flamework-rs v0.1.2's, above. Machine shared with another
session's builds.

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, no plugin | 16.3 s (16.1-19.7) | 24.3 s | 626 MiB | 617 MiB | 667 |
| the real project (656 files) | rbxtsc, no plugin | 1.06 s (1.02-1.19) | 2.72 s | 255 MiB | 524 MiB | 667 |
| rbxts-rs template (3 files) | rbxtsc | 70 ms (68-71) | 93 ms | 40 MiB | 116 MiB | 3 |

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, no plugin | 19.9 s | 2.71 s (2.65-2.74) | 10.1 s (9.12-10.2) |
| the real project | rbxtsc, no plugin | 1.53 s | 213 ms (193-326) | 543 ms (535-557) |

### flamework-rs v0.1.1 (rbxtsc-fw 0.1.1, on rbxts-rs v0.1.2), 2026-11-04

The flamework-rs release zip's binary against stock with Flamework, the pipeline of v0.1.1 below; only the real
project was run. Against rbxtsc-fw 0.1.0 the output differs in 64 files, all in Flamework's generated code (it is now
built as Luau directly). Load not recorded.

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, Flamework | 28.2 s (27.1-31.0) | 41.6 s | 1384 MiB | 1391 MiB | 667 |
| the real project (656 files) | rbxtsc-fw | 1.29 s (1.15-1.40) | 3.39 s | 283 MiB | 589 MiB | 667 |

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, Flamework | 31.0 s | 2.35 s (2.22-2.37) | 13.9 s (12.4-14.0) |
| the real project | rbxtsc-fw | 1.57 s | 228 ms (211-360) | 716 ms (666-723) |

### v0.1.2 (rbxtsc 0.1.2), 2026-11-03

The release zip's binary; the projects and stock pipelines of v0.1.1 below. A patch release (relative links reached
through a junction): output identical to 0.1.1 on both projects, and rbxtsc-fw is still 0.1.0, so the Flamework rows
were not run again. Machine shared with another session's builds (one 5 s lock wait).

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, no plugin | 16.2 s (15.5-18.0) | 24.1 s | 630 MiB | 620 MiB | 667 |
| the real project (656 files) | rbxtsc, no plugin | 1.05 s (0.95-1.31) | 2.72 s | 255 MiB | 533 MiB | 667 |
| rbxts-rs template (3 files) | rbxtsc | 66 ms (65-69) | 78 ms | 40 MiB | 116 MiB | 3 |

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, no plugin | 19.0 s | 2.48 s (2.34-2.55) | 9.65 s (8.34-11.8) |
| the real project | rbxtsc, no plugin | 1.43 s | 201 ms (191-305) | 537 ms (532-543) |

### v0.1.1 (rbxtsc 0.1.1, rbxtsc-fw 0.1.0), 2026-11-03

The release zips' binaries. Stock: the real project with roblox-ts master and TypeScript 5.9 (its parity reference
pipeline), Flamework `tests/place` with roblox-ts 3.0.0 (TypeScript 5.5.3); Flamework 2.0.0-beta.1 from the packed npm
tarballs; rbxtsc-fw builds the projects' TypeScript 7 tsconfig variants (`tests/place` with the rbxts-rs
compiler-types release). Machine about 25% busy.

| project | build | wall | CPU | peak WS | peak commit | out files |
| --- | --- | --- | --- | --- | --- | --- |
| the real project (656 files) | stock, Flamework | 29.5 s (28.4-30.4) | 43.0 s | 1390 MiB | 1398 MiB | 667 |
| the real project (656 files) | rbxtsc-fw | 1.28 s (1.20-1.34) | 3.45 s | 284 MiB | 587 MiB | 667 |
| the real project (656 files) | stock, no plugin | 15.5 s (15.3-17.4) | 23.7 s | 629 MiB | 619 MiB | 667 |
| the real project (656 files) | rbxtsc, no plugin | 1.03 s (0.99-1.58) | 2.64 s | 255 MiB | 534 MiB | 667 |
| Flamework `tests/place` (57 files) | stock, Flamework | 7.76 s (7.66-8.06) | 13.3 s | 550 MiB | 538 MiB | 58 |
| Flamework `tests/place` (57 files) | rbxtsc-fw | 344 ms (336-362) | 562 ms | 99 MiB | 246 MiB | 58 |
| rbxts-rs template (3 files) | rbxtsc | 67 ms (64-70) | 78 ms | 40 MiB | 116 MiB | 3 |

The template's `node compiler/rbxtsc.mjs build` (the launcher, then the binary) took 130-171 ms in an earlier run the
same day.

| project | build | initial | leaf edit, median (range) | hub edit, median (range) |
| --- | --- | --- | --- | --- |
| the real project (hub: 87 importers) | stock, Flamework | 33.3 s | 2.67 s (2.43-2.91) | 14.6 s (13.4-15.4) |
| the real project | rbxtsc-fw | 1.72 s | 238 ms (234-325) | 698 ms (671-710) |
| Flamework `tests/place` (hub: 13 importers) | stock, Flamework | 7.92 s | 1.38 s (1.35-1.41) | 3.24 s (2.95-3.37) |
| Flamework `tests/place` | rbxtsc-fw | 394 ms | 158 ms (156-159) | 217 ms (216-217) |

## Reference: the stock TypeScript 5 pipeline (the real project, 605 project files, 886 in the program)

| date | what | wall | peak WS | parity | load |
| --- | --- | --- | --- | --- | --- |
| 2026-10-21 | roblox-ts master + Flamework (TS 5.9), driver `--backend ts5` | 29.0 s (earlier, quiet machine); 86.2 s (busy) | 1474.6 MiB | reference (`exp/real-out-D-ts5`) | quiet / busy |
| 2026-10-21 | `tsc -p tsconfig.json --noEmit` (TS 5.9; also checks declaration files, 14 errors in `@rbxts` d.ts) | 20.5-20.9 s | 1028-1030 MiB | - | busy |

Earlier measurements: roblox-ts's own TS5 check of the project files ~6 s;
the tsrs API server check 1.0 s.

## Load + type-check in-process through tsrs (`rbxts-bench load`)

`rbxts-bench load [--checkers N] [--check project|all|none] [--lazy-dts]`, profile `measure` (release, no LTO), tsrs
v0.18.0 + fork branch `rbxts-fork`. Phases: config (tsconfig parse), program (`new_program`: read, parse, bind,
module resolution), check (what TypeScript's `getPreEmitDiagnostics` reports for the checked files: syntactic,
bind and semantic diagnostics with `@ts-ignore` / `@ts-expect-error` / `@ts-nocheck` applied, plus global
diagnostics). "project" = the 605 files roblox-ts compiles.

Three rounds of the five configurations, interleaved, one per row group (ms; peak working set and commit in MiB):

| date | checkers | checked | config | program | check | total | peak WS | peak commit | diagnostics | load |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-21 | 1 | project (605) | 18-22 | 124-140 | 1178-1306 | 1320-1468 | 134.5-135.0 | 266-276 | 0 | busy |
| 2026-10-21 | 4 | project (605) | 19-24 | 135-163 | 555-664 | 709-848 | 188.6-189.3 | 412-443 | 0 | busy |
| 2026-10-21 | 12 | project (605) | 16-25 | 118-154 | 404-565 | 557-744 | 245.0-246.0 | 586-639 | 0 | busy |
| 2026-10-21 | 1 | all (886) | 19-22 | 136-154 | 1924-2065 | 2094-2231 | 201.3-202.0 | 351-357 | 14 (the d.ts errors tsc and the tsrs CLI report) | busy |
| 2026-10-21 | 1, `--lazy-dts` | project (605) | 20-28 | 137-155 | 1265-1397 | 1423-1562 | 131.8-132.2 | 267-269 | 0 | busy |

Same-load comparison (separate interleaved runs earlier the same day, before `check` took on directives and global
diagnostics; the table above is after): ours 1.26-1.31 s total (1 checker) and
0.62-0.66 s (12 checkers) vs `tsc --noEmit` (TS 5.9) 20.5-20.9 s; the tsrs CLI `--noEmit --checkers 1` (all 886
files) 3.0 s wall, `--checkers 12` 1.0 s.

Diagnostics are checked against the tsrs CLI on small fixtures (`@ts-ignore`, used and unused `@ts-expect-error`,
`@ts-nocheck`, `skipLibCheck` on and off, a JSON import, `noLib` globals, unresolved references): the same
diagnostics. The one intended difference: with a syntax error the CLI stops after syntactic diagnostics, while
`check` (like TypeScript's `getPreEmitDiagnostics`) also reports semantic ones.

Findings:

- In-process tsrs matches the CLI: all files on one checker report the same 14 declaration-file errors; the 605
  project files check clean, as on TS5.
- Checking only the project files (what roblox-ts does; declaration files are only checked as far as the project
  uses them) takes ~1.2-1.3 s of checking on one checker, vs ~2.0 s for all files.
- More checkers: 12 checkers save ~0.7 s but cost ~110 MiB working set and ~330 MiB commit. One checker is the
  default for the first transform port; per-checker transform is a later optimisation, not a requirement.
- `single_threaded` must not be used for "one checker": it also makes reading, parsing and binding serial (program
  phase 773 ms instead of ~140 ms). Set only `checkers`.
- `--lazy-dts` (declaration members parsed on first use) gives no clear gain here (within noise); leave it off.
- Memory: ~135 MiB peak for load + check vs ~1.0 GiB for TS5's tsc and ~1.5 GiB for the stock pipeline.
- The tsrs CLI's own `--extendedDiagnostics` "Check time" (1.1 s for 1 checker) undercounts its 3.0 s wall time;
  use wall time.

## Luau render parity (`rbxts-bench luau-parity`)

`rbxts_luau` renders the trees roblox-ts master (TS 5.9) builds, dumped by `tools/dump-luau-ast.cjs` at
`renderAST`, and the text is compared with roblox-ts's byte for byte. Render time is `rbxts_luau::render` over every
file (temporary-identifier solving included, JSON loading excluded), best of 20, profile `measure`. roblox-ts's
`renderAST` time is summed inside the same TS5 build that made the dump.

| date | corpus | files | identical | Luau | roblox-ts `renderAST` | `rbxts_luau`, 1 thread | 12 threads | load |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-21 | the real project | 605 | 605 | 3.4 MiB | 421-472 ms | 23.5-25.1 ms | 5.6-5.7 ms | busy (CPU ~70%) |
| 2026-10-21 | roblox-ts tests (`tsconfig.bench.json`, without `src/diagnostics`) | 75 | 75 | 0.5 MiB | 103-138 ms | 5.1 ms | 1.6-1.9 ms | busy |
| 2026-10-21 | hand-written edge cases (`tools/luau-edge-cases.cjs`, committed fixture) | 12 | 12 | - | - | - | - | - |

The dump script also checks the TypeScript trees for what a parent-free renderer could get wrong: nodes whose
`parent` is missing or stale (13,133 / 6,316 of 377,527 nodes in the real project, mostly map fields and reused
identifiers), nodes shared between two places (60), and whether any parent-dependent decision (parentheses,
temporary-identifier scope edges, long-bracket spacing) would differ under the structural parent. None does, in
either corpus.

## Project setup parity (`rbxts-bench project-parity`)

`rbxts_project`'s Rojo resolver, path translator and project setup against roblox-ts's own (`@roblox-ts/rojo-resolver`
1.3.0, `@roblox-ts/path-translator` 1.1.1, `src/Project` of roblox-ts master with the tsrs-experiment
`validateCompilerOptions`), dumped by `tools/dump-project-services.cjs`. Values: project data, path translator, Rojo
partitions / file mounts / warnings of the project's and the package resolvers, package mapping, project type,
runtime library path, `compileFiles`'s diagnostics, `resolve_module` probes, and per program file the output,
declaration, transformed, input and import paths with their Rojo paths, script types, network types and isolation.
Files are those in both programs: TypeScript 7 defaults `types` to `[]`, so `@rbxts/types` and friends that TS 5.9
pulls in through `typeRoots` are only in the JavaScript program unless imported.

| date | corpus | files compared | values | differences |
| --- | --- | --- | --- | --- |
| 2026-10-21 | the real project | 886 (of 956 in TS5's program) | 39,803 | 0 |
| 2026-10-21 | roblox-ts tests (root + its 2 project references, references with their graph-given options) | 305 | 10,844 | 0 |
| 2026-10-21 | Flamework monorepo `tests/place` (bun symlinks) | 105 (of 125) | 3,173 | 0 |
| 2026-10-21 | 12 hand-written setup fixtures (`crates/rbxts_bench/tests/setup_fixtures.rs`) | - | all | 0 |

Resolver build time, min / median of 5-10 (ms), profile `measure`. "shipped" is the published `RojoResolver.js`
(`fs.realpathSync`, JS implementation, twice per entry), "native" the same with `realpathSync.native`. "whole setup"
is `Project::setup`: rbxts options, project data, option checks, path translator, the project's resolver, one synthetic
resolver per type root and the package mapping (those three in parallel), and `compileFiles`'s checks.

| date | corpus | JS `fromPath`, shipped | JS `fromPath`, native | Rust `from_path` | Rust whole setup | load |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-10-21 | the real project | 3318 / 3373 | 917 / 957 | 35 / 39 | 43-46 / 47-48 | busy (CPU ~55%) |
| 2026-10-21 | roblox-ts tests | 299 / 323 | 82 / 86 | 2.0 / 2.4 | 3.5 / 3.9 | busy |
| 2026-10-21 | Flamework `tests/place` | 654 / 672 | 122 / 136 | 6.4 / 7.8 | 16 / 17 | busy |

- The walk lists each directory once with the entries' own types (no `realpath`, no `stat` except for links) and
  spells out paths only for directories and project files.
- Partition checks (`checkRojoConfig`, lookups) compare already-resolved ASCII paths without building `path.relative`
  strings; that took the real project's setup from ~200 ms to ~80 ms before the walks were parallel.

## The first transform port, a skeleton (`rbxts-bench build`)

`rbxts-bench build --optimizedLoops --allowCommentDirectives --write-partial`, profile `measure`, one checker:
load, project setup, check of the project files, transform in program order, render, write changed outputs. That port
covered only part of the transform (docs/design.md §9b): files using a kind not ported yet are reported and not
written, so the transform time covers less than the full work. Parity counts files whose output equals the reference byte for byte.
Three rounds interleaved with stock roblox-ts master (TS 5.9, `node out/CLI/cli.js build`, same flags; peak memory
from `bench/maxrss.cjs`) on 2026-10-21, machine moderately busy (ms; MiB).

| corpus | config | program | setup | check | transform | render | write | total | peak WS | identical | roblox-ts TS5 total, peak |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| the real project without Flamework (605 files) | 9-11 | 75-86 | 50-56 | 637-787 | 203-231 | 1.5-2.0 | 1.7-2.3 | 1019-1162 | 146.5-146.7 | 17 (588 unsupported) | 20.3-21.0 s, 611-618 |
| roblox-ts tests (`tsconfig.bench.json`, 72 files) | 2.3-2.5 | 39-49 | 3.8-4.7 | 85-103 | 75-81 | 0.8-1.2 | 1.2-2.2 | 216-236 | 62.5-62.8 | 17 (55 unsupported) | 6.5-7.2 s, 450-454 |

References: the tests project against the tsrs-backed roblox-ts build (TS 7 semantics), the real
project against the same pipeline's build of it. Every file that uses only the kinds that port covered is identical in both
corpora, and so are the 10 files of a hand-written fixture of those kinds against the same tsrs-backed pipeline.

## Incremental and watch rebuilds (`rbxts-bench watch-parity`, `rbxtsc build` with `"incremental": true`)

The real project without Flamework (`tsconfig.noplugin.json`, `--optimizedLoops --allowCommentDirectives`), on a
scratch copy, profile `measure`, one checker, 2026-10-21, machine busy (other builds running, ms). A leaf is a
file nothing imports; the hub is imported by 76 files, and its closure (the reversed-import closure, docs/design.md §14)
is 205 of the 605 project files.

| build | wall | program | setup | invalidate | check | transform | render | write | working set |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| watch: initial (clean) build | 2408 | 296 | 90 | 13 | 601 | 540 | 26 | 830 | 181 MiB |
| watch: leaf edit (median of 41) | 167 | 63 | 47 | 24 | 1 | 0 | 0 | 25 | +4 MiB each |
| watch: hub edit (median of 11) | 974 | 73 | 46 | 24 | 433 | 448 | 15 | 52 | +55 MiB each |
| `rbxtsc build`, incremental, nothing changed (new process) | 264-388 | | | | | | | | |
| `rbxtsc build`, incremental, leaf edit | 255-358 | | | | | | | | |
| `rbxtsc build`, incremental, hub edit | 958-1042 | | | | | | | | |
| `rbxtsc build`, clean (no incremental state) | 1511-2142 | | | | | | | | |

- The table above is from before the load reuse and program freeing (2026-10-27, below). Then every build loaded the
  program again over the source cache (only edited files parsed) and redid the project setup, as roblox-ts does;
  "invalidate" is the file facts of all 886 program files, the closure and the listing of the output directory;
  "write" is the Luau, the asset sync and the clean of stale outputs.
- 2026-10-27, the same 52-rebuild script (`mem.script.json`: 41 leaf and 11 hub edits, no clean builds), main
  (477f537) and the watch-performance branch run back to back twice, quiet machine (ms, medians; working set over the run):

  | build | main wall | branch wall | main program / setup / invalidate | branch program / setup / invalidate |
  | --- | --- | --- | --- | --- |
  | leaf edit | 157-159 | 60-64 | 59-62 / 38 / 40 | 16 / 0 / 31-34 |
  | hub edit | 482-503 | 395-433 | 60-62 / 38 / 38-40 | 16-17 / 0 / 33-34 |
  | working set, first / peak / last (MiB) | 242 / 1527 / 1527 | 248-250 / 340-347 / 242-324 | | |

- A watch rebuild reuses the last load when every read it made reads the same now (`ReadLog::recheck`: each parent
  directory listed once, in parallel, against the recorded files, texts, listings, links and the project setup's
  own reads, about 5-10 ms here); the program is then made from the last one with tsrs `reuse_program` (the edited
  files parsed again) and the setup is kept ("program" is the recheck and the reuse). Anything read differently (a
  package installed or upgraded, a Rojo file in a package, a package.json changed) loads again, as before. 51 of the
  52 rebuilds reused the load. "invalidate" lists the output directory and walks the assets with each directory
  listed ahead in parallel, and checks the Luau outputs' stamps in parallel.
- Each rebuild frees the program it replaced (tsrs `free_program`, programs loaded with checker regions), so the
  working set stays near the first build's instead of growing by the program and checker of each rebuild (main:
  about 4 MiB per leaf edit and 55 MiB per hub edit). `rbxtsc -w` still restarts its process past
  `RBXTS_WATCH_MEMORY_LIMIT_MB` (default 2048), as a safety net that this run never comes near.
- Stock roblox-ts takes about 29 s (quiet machine) for any build of this project.

## tsrs 0.20 (TypeScript 7.1 beta) against tsrs 0.18 (2026-10-28)

First with tsrs 0.20's default checker settings (the tsrs 0.20 branch at 5c5c8c7), then with the fast preset on, as rbxts-rs
runs now (338d603; docs/tsrs.md, "Checker defaults: the fast preset is on").

main (aea93f9, tsrs 0.18) and the tsrs 0.20 branch, `measure` profile, the real project, 4 checkers unless noted, run
back to back and interleaved on a machine with other work open (Studio, browsers; 51-80% idle). Medians, with ranges.

Clean builds (`rbxtsc build`, out and include removed before each; 12 rounds per side, Flamework off with
`tsconfig.noplugin.json`, on with `rbxtsc-fw` and `tsconfig.json`):

| build | wall main | wall 0.20 | CPU main | CPU 0.20 | peak WS main | peak WS 0.20 |
| --- | --- | --- | --- | --- | --- | --- |
| Flamework off | 1198 ms (1082-1611) | 1189 ms (1113-1915), -1% | 2906 ms (2672-3609) | 3234 ms (3016-4313), +11% | 239.4 MiB | 252.0 MiB, +5% |
| Flamework on | 1821 ms (1686-2407) | 2082 ms (1767-3261), +14% | 4266 ms (4047-5219) | 4445 ms (4172-5375), +4% | 253.5 MiB | 268.6 MiB, +6% |
| Flamework off, 0.20 with `TSRS_FAST=1` (6 rounds) | 1176 ms | 1250 ms, +6% | 3078 ms | 2961 ms, -4% | 239.9 MiB | 237.1 MiB, -1% |
| Flamework on, 0.20 with `TSRS_FAST=1` (6 rounds) | 1843 ms | 1778 ms, -4% | 4188 ms | 4172 ms, 0% | 253.5 MiB | 251.7 MiB, -1% |

The Flamework-on wall times have two slow outliers on 0.20 (2.9 s and 3.3 s at normal CPU time); CPU time is the
steadier measure on this machine.

`rbxts-bench load -p tsconfig.noplugin.json` (load and type-check, project files; 5 rounds per side):

| checkers | total main | total 0.20 | check main | check 0.20 | peak WS main | peak WS 0.20 | peak commit main | peak commit 0.20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | 380 ms (358-386) | 425 ms (407-432), +12% | 283 ms | 331 ms, +17% | 193.4 MiB | 206.3 MiB, +7% | 416 MiB | 468 MiB, +12% |
| 1 | 679 ms (661-688) | 808 ms (778-822), +19% | 581 ms | 708 ms, +22% | 137.4 MiB | 145.8 MiB, +6% | 276 MiB | 279 MiB, +1% |

With `TSRS_FAST=1` (3 rounds, interleaved with the above): 4 checkers 385 ms (373-412), 1 checker 710 ms (668-769),
peak WS 192.3 / 136.9 MiB, as main.

Watch rebuilds (`rbxts-bench watch-parity`, s2w `mem.script.json`, 41 leaf and 11 hub edits, no clean builds; three
runs per side, main ts71 ts71 main main ts71):

| build | main | 0.20 |
| --- | --- | --- |
| leaf edit, median per run | 64.9 / 65.2 / 63.2 ms | 61.9 / 63.5 / 64.1 ms |
| hub edit, median per run | 418.4 / 425.9 / 421.6 ms | 379.2 / 382.9 / 386.7 ms (-9%) |
| working set, peak over the run | 351 / 337 / 365 MiB | 383 / 359 / 406 MiB (+8%) |

- The slower type check and the extra memory came from tsrs 0.19's new defaults: on 0.18, lazy members, the
  canonical history and locality scheduling were on by default; on 0.20 they are part of the fast preset.

With the fast preset on (the tsrs 0.20 branch at 338d603), the same machine and method, run back to back:

| build | wall main | wall 0.20 | CPU main | CPU 0.20 | peak WS main | peak WS 0.20 |
| --- | --- | --- | --- | --- | --- | --- |
| clean, Flamework off (12 rounds) | 1299 ms (1087-2272) | 1217 ms (1107-1779), -6% | 2992 ms (2781-4031) | 3172 ms (2906-3906), +6% | 239.8 MiB | 237.3 MiB, -1% |
| clean, Flamework on (12 rounds) | 1757 ms (1649-2394) | 1757 ms (1688-2391), 0% | 4188 ms (3938-5125) | 4203 ms (3969-5094), 0% | 253.4 MiB | 251.5 MiB, -1% |

| `rbxts-bench load` | total main | total 0.20 | check main | check 0.20 | peak WS main | peak WS 0.20 | peak commit main | peak commit 0.20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 checkers | 365 ms (358-394) | 374 ms (370-442), +2% | 270 ms | 283 ms, +5% | 193.4 MiB | 191.7 MiB, -1% | 417 MiB | 430 MiB, +3% |
| 1 checker | 659 ms (653-662) | 673 ms (663-682), +2% | 566 ms | 581 ms, +3% | 137.4 MiB | 137.3 MiB, 0% | 276 MiB | 278 MiB, +1% |

| watch (`mem.script.json`, main ts71 ts71 main main ts71) | main | 0.20 |
| --- | --- | --- |
| leaf edit, median per run | 68.2 / 65.5 / 64.2 ms | 61.5 / 70.5 / 62.1 ms |
| hub edit, median per run | 429.5 / 432.2 / 419.9 ms | 422.3 / 453.1 / 427.0 ms |
| working set, peak over the run | 342 / 337 / 364 MiB | 352 / 333 / 322 MiB |
