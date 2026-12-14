# L5S sitting 4: lane 5's r2, r3, r4 and r5 alone, each on its own store, read (12 Dec 2026)

**Found:** r5 **moved**, and out is worse. With `EDEN_NX2_PIPELINE_WORKERS` taken out, graphics refusals were 10-41
against the store control's 1-15 (p 0.0081), the worst frame after the black 2.1-10.2 s against 1.2-3.5 s (p 0.0040),
and the load 21-32 against 18.2-23.2 s (p 0.0061). The walk didn't move. r2, r3 and r4 are **quiet**. s is quiet
against the 16 ws2 controls.

**So:** r5 keeps its place (it's on in the control and the play settings; nothing changes). Lane 5's split is done:
of eleven singles, two moved (m5 lazy present, r5 pipeline workers), r1 came near the bar, eight are quiet.

Rules: `batch-l5s-rules/BATCH-L5S-RULES.md` (a27ba0d045be) with amendment 1 and amendment 3 (`c60eb878441d`, r2-r5 in
one sitting of 40; okayed by both before the freeze). Runs: `runs/GrowingBlackBeans/2026-12-12-runM1L5S4-*` (40).
alpha T186 01.219.028, base PS5 13.60, handheld 1x, warm field route c4fada64155f, on the runner (PR 38 at 31ace18).

## The sitting
- **40 of 40 back,** every one `script done`. Each was restored from its own copy and checked. None FAST, no runner
  notes, no crash, and env.txt went back as it was.
- **Base check: 40 of 40 on the control's base:** alpha T186 by compile time, and the control env plus each arm's
  one line from the frozen rules (`tools/stk/base_check.py --arm-map`).
- **Boots were as the rules say.** Controls and s booted `prep_5093ab9e` (24 starts). Each single booted its own proved
  store with 80,770 records:
  - r2 `prep_8ba6debe`
  - r3 `prep_26438266`
  - r4 `prep_6bfa68d9`
  - r5 `prep_fa651a85`
- **16 of 16 controls eligible** (13 needed), 8 of s (6 needed).
- **Proof:** each single's line is echoed in every control and in no start of that single.

## The calls (each single: 4 starts against s, 8 starts, two-sided permutation, p < 0.01)
| single | line out | call | |
|---|---|---|---|
| r2 | `EDEN_NX2_DOWNLOAD_GUARDS` | **quiet** | nearest: seconds under 16 MiB 20-50 against 8-30 (p 0.057) |
| r3 | `EDEN_UP_FRITCHII_GRHAND` | **quiet** | every p ≥ 0.13 |
| r4 | `EDEN_NX2_TRANSCODE_THREADS` | **quiet** | nearest: after-black window worst 95-96 against 94.2-95.3 ms (p 0.032) |
| r5 | `EDEN_NX2_PIPELINE_WORKERS` | **MOVED: out is worse** | see below |

**r5, out, against s:**

| measure | r5 out | s | p |
|---|---|---|---|
| graphics refusals | 10-41 | 1-15 | 0.0081 |
| worst frame after the black | 2,124-10,171 ms | 1,182-3,475 ms | 0.0040 |
| load | 21-32 s | 18.2-23.2 s | 0.0061 |

Below the bar but in the same direction:
- seconds under 16 MiB, 16-54 against 8-30 (p 0.020);
- distinct failed images, 4-13 against 0-4 (p 0.0061, reported beside the tries).

Against the controls, the same three, and room at the black too: 958-1,223 against 1,013-1,366 MiB (p 0.042; reported,
not tested).

The walk didn't move (18.44-19.19 against 18.67-19.61, p 0.53). Verdict: **moved, keep on.** It is on in the control
and in the play settings, so nothing changes.

The store control against the controls: quiet (every p ≥ 0.37). The store build costs nothing seen.

## Lane 5 ends: all eleven singles
| sitting | single | line out | call |
|---|---|---|---|
| S1 | m1 | `EDEN_STREAM_RING_MIB` | quiet |
| S1 | m2 | `EDEN_TC_SCRATCH_KEEP_MIB` | quiet |
| S2 | m3 | `EDEN_NX2_TRANSCODE_KEEP_MIB` | quiet |
| S2 | m4 | `EDEN_GMMU_SPARSE` | quiet |
| S2 | m5 | `EDEN_PS5_LAZY_PRESENT` | **moved, keep on** (memory and load) |
| S3 | m6 | `EDEN_VMA_BLOCK_MIB` | quiet |
| S3 | r1 | `EDEN_NX2_RESNAPSHOT` | quiet, near the bar (walk p 0.0101, room p 0.0121, both worse) |
| S4 | r2 | `EDEN_NX2_DOWNLOAD_GUARDS` | quiet |
| S4 | r3 | `EDEN_UP_FRITCHII_GRHAND` | quiet |
| S4 | r4 | `EDEN_NX2_TRANSCODE_THREADS` | quiet |
| S4 | r5 | `EDEN_NX2_PIPELINE_WORKERS` | **moved, keep on** (refusals, worst after the black, load) |

By the rules' decision rule:
- **The m mix's move is m5's.** In L5 the m mix moved memory hard.
- **The r mix's mover is r5, for memory and load.**
- **r5 doesn't explain r's walk loss.** In L5, the r mix out cost the walk 0.3 fps (p 0.0061), but r5 left the walk
  alone. The only single near the bar on the walk is r1 (p 0.0101). So the walk loss is reported as r1's near miss,
  or the lines together; no single owns it.
- **No pairs batch without new rules,** as the rules say.
