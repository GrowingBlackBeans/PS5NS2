# Batch 9CF: 9C's 25 memory lines split by family, each off alone, docked, read (13 Dec 2026)

**Found:** all six families **quiet** alone. No number moved at p < 0.01, and no start crashed. By the frozen rule
("none moves"), 9C's move is spread across the families: the 25 lines off together cost the docked field walk about
0.43 fps (9C, #95), and no single family carries a share 4 starts against 11 can call. 9C's verdict stands for the 25
together; nothing is rerun.

**The lead:** JIT and kernel (j). With it off, the walk's median fell 0.28 fps (p 0.073, not called), and guest CPU per
frame on the walk rose 2.4 ms (85.46 against 83.07, p 0.0007; reported, not tested). That's the same rise 9C showed with
all 25 off (+2.0 ms, p 0.002). So the desk read before this batch was right about where the game's extra work comes from,
but the walk loss isn't callable for j alone.

**So:** the 25 lines stay on, docked as handheld. Each family is quiet alone docked on this route. No singles follow (they
were for a family that moved).

**Batch:** 9CF, rules `batch-9cf-rules/BATCH-9CF-RULES.md` (`ea090ce78f2d`, frozen 9 Dec 01:14 UTC, before any start). 36
starts on the runner (Vampinity's PR 38 at 31ace18), 13 Dec: start 1 alone to check the docked boot (13:07), then 2-36
(13:34-20:00), in the order `j h C v e C p t C t p C e v C h j C | C j h C v e C p t C t p C e v C h j`.
**Where:** alpha T186, base PS5 13.60, the app's menu docked 1x, warm field route (`field-to-past-field.txt`,
c4fada64155f). Every start restored the whole cache from ws2 first.

## The sitting
- **36 of 36 back.** 35 `script done`. One control, **C6 (start 18), missed the gate**: the walk's steering met all its
  points, then the push over the bridge missed and the load never began (`wait_timeout line=92`, 172 s). No crash, no
  hang. It isn't an eligible control and wasn't rerun: **11 eligible controls, 10 needed**, and no call sits close enough to
  the line for one more control to change it.
- Every start booted docked (`Console mode: Docked`), warm (80,770 known, 3 own records, TPC 4). None FAST.
- **Base check: 36 of 36 on the control's base.**
- **Proof:** heap.log's echo of every family's lines in every start but its own arm's, none in its own; the memory gate's
  line absent only in p, the JIT page-reuse counter and cache-size line absent only in j.

## The calls (each family, 4 starts, against 11 controls; two-sided permutation, p < 0.01 on any of the seven)

| arm | family | call | walk fps median (controls 18.63) | nearest p |
|---|---|---|---|---|
| h | load and heap holds (5 lines) | quiet | 18.56 | refusals 0.017 (fewer with them off) |
| v | reserves (3) | quiet | 18.59 | worst after the black 0.034 |
| e | heap (2) | quiet | 18.61 | after-black window 0.22 |
| p | pipelines (9) | quiet | 18.68 | after-black window 0.32 |
| t | texture cache (3) | quiet | 18.81 | refusals 0.18 |
| j | JIT and kernel (3) | quiet | 18.35 | walk 0.073 |

## Guest CPU per frame on the walk (reported, not tested)
| arm | guest ms a frame (controls 83.07) | p |
|---|---|---|
| j | 85.46 | 0.0007 |
| t | 83.71 | 0.42 |
| v | 83.52 | 0.57 |
| h | 82.83 | 0.85 |
| e | 82.75 | 0.38 |
| p | 82.69 | 0.99 |

j's main thread rose too (9.40 against 9.11 ms, p 0.0015); worker pool B leaned up (p 0.077).

## Against what was written before start 1
- j moves the walk down 0.3-0.45 fps and raises guest CPU: **guest CPU yes (p 0.0007); the walk −0.28, not called.**
- e a little on the walk, likely unseen: flat.
- h, v, p, t quiet on the walk: yes. No family moves memory: yes.
- Nothing contradicts the desk read: no family moved the walk without guest CPU, and neither p nor t moved it.

## What this can and can't see
Docked 1x, the field route, warm, through the field walk; 4 against 11 sees roughly 0.3 fps and up. It doesn't speak for
handheld, long play, other firmware or the picture. A test, not a removal: the play settings change only through
Vampinity.

Runs: `runs/GrowingBlackBeans/2026-12-13-runM19CF-*` (36, each with its NOTE.md).
