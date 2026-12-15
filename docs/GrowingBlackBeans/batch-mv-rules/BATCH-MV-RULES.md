# Phase 4, batch MV: lane 6b, the two AV1 movie lines taken out on their own store: the rules (13 Dec 2026)

FROZEN: 2026-12-15 00:22 UTC (15 Dec), on the user's OK, after the store proof and before any folder or start. Don't edit: the hash is in every header. The draft before is `BATCH-MV-RULES.draft.md`.

**This tests the control; it changes nothing.** Both lines stay on whatever MV finds.

## Why
`EDEN_NX2_AV1_THREADS=8` and `EDEN_NX2_AV1_FRAME_DELAY=4` set up the decoder for the game's two movies. Both rename the
shader store (the alpha's TranslationSwitches list, 13 Dec), so they need a store of their own. They act only while a
movie plays, so the field route can't see them.
- **Vampinity's 6b read** (`docs/Vampinity/findings/6b-av1-movie-lines-2026-12-10.md`; runs 2723-2745, 9-10 Dec)
  **is off base**: T191bsqW + v4.0d, docked. In those starts, removing either line made no change to movie 2 that
  counts: decode 59.9 fps in every start, 13-22 late drops in ~9,240 frames, worst 5 s line 38-76 ms. FRAME_DELAY out
  dropped 4-7 more frames (p 0.029, 3 v 4, not pre-registered). It informs; it can't close the row.

## The route: the opening, cut after the movie
`automation/batch-mv/movie-6b.txt` (a754868b6894). It is the baseline route's opening (`zelda-first-start-watch-wait-30s`
v9, the same as the control's v6 down to the dialog), unchanged down to the overwrite dialog, then no input, ending at
C+175 s.
- **Both movies play:** movie 1 during the first load, then movie 2, the opening movie (~154 s, 9,232 frames).
- **It ends before the first outdoor load.** About 4 min a start.
- **Save:** the baseline's six-slot save (`save-exports/baseline/`), imported before the sitting so the overwrite
  dialog shows. Import the field save again after.
- `fast_check` is **off**: there is no field walk.

## The arms
- **b, the movie lines (2), store `mx-b`:** `EDEN_NX2_AV1_THREADS=8` and `EDEN_NX2_AV1_FRAME_DELAY=4`, both unset (each
  takes its default).
- **s, the store control, copy `l5-s`:** the control env on lane 5's title-built store, as PX and PP.

**The proved boot of b** (from `MX-STORES.json`): `prep_0de05577`, reused, 80,770 known, 0 left, 1 own record, Total Pipeline
Count 1 (proof run182-mx-b-proof; store 80,770 records, 755 MiB).

## The batch: against s only
Alpha T186 as installed, base PS5, 13.60, handheld 1x. Every start restores its whole cache first: s from `l5-s`, b
from `mx-b`. 16 starts, 12 of s and 4 of b:

`s b s s s b s s | s s b s s s b s`

- Mean place 8.5 for both; it starts and ends on s; no two b together. The second half is the first backwards.
- About 2 h at ~7.5 min a start (the restore and ~4 min of game).

## What counts
- **A start:** its own boot exactly, both movies decoded, movie 2 to its end of stream, completed, and the env that ran
  checked against the folder's.
- **Proof the arm took:** heap.log's `EDEN_ENV` echo of both lines in every s start and in no b start.
- **Minimums:** fewer than 9 s starts count: rerun s first, or the batch is called short. b needs 4 completed, or 3
  after a crash, or it holds.
- **Reruns:** a start without the whole-cache restore doesn't count and is rerun at the end. So doesn't a stop before
  movie 2: the title, New Game or the dialog missed (`wait_timeout` at any line), which usually means the wrong save. A
  hang stops the runner and is rerun at the end. A crash in b is a result and isn't rerun.
- **If the sitting stops part-way:** the rest runs in order, reruns at the end. After a console restart, wait about 2 h.

## Numbers (`automation/batch-mv/movie_read.py`)
Movie 2 is the long stream. Its body runs from its decoder's open + 5 s to + 150 s: Vampinity's C+5..C+150, timed from
the movie itself.

**Three, tested:**
- movie 2's decode fps in the body;
- movie 2's late-dropped frames: the decoder's own count at its end of stream (Vampinity's table's measure);
- the worst 5 s frame line in the body (eglog's windows).

**Reported:**
- late drops in the body alone;
- movie 1, the second figure, never pooled: frames, decode fps, late dropped;
- crashes.

The reader was checked against three of Vampinity's runs (2730, 2731, 2740). It gives their published numbers: worst 5 s
60.2, 64.1 and 44.1 ms; late dropped 15, 14 and 13; movie 1 48.99 fps and 189 drops for 2730. On our alpha baseline
control runCC1 (16 Nov): 59.88 fps, 22 late dropped, worst 35.0 ms.

## The calls (b against s, two-sided permutation)
4 against 12: the smallest p is 1/910, about 0.0011. **Moved:** p < 0.01 on any of the three, or a crash in b when no
s start crashed. Better is higher decode fps, fewer late drops, and a lower worst line.
- **MOVED:** split line by line: THREADS and FRAME_DELAY each on its own store, against s, on this route. The size is
  named beside the p: a few frames in 9,240 is small, whatever its p.
- **Quiet:** "quiet in the mix (MV, the opening movie)".
- **Stop:** two crashes in b end the arm.

## Expected, written before start 1 (inferred, not measured)
- **Decode fps: quiet.** It sits at the movie's own 59.9 in every start anyone has logged.
- **Late drops: a few more with b**, more likely than not (FRAME_DELAY's 4-7 off base). With 4 v 12 it may pass the bar,
  which would be a split for a few frames.
- **The worst line: quiet.** Its spread (38-76 ms) is wider than anything the lines moved.

## What this can and can't see
- **Speaks for:** the opening movie and the first-load clip, handheld 1x, from a title-built store.
- **Doesn't speak for:**
  - the picture of the movie (no captures);
  - other movies later in the game;
  - docked;
  - a store built in play.
- **Chance:** 4 v 12 isn't measured; L5's 4 v 8 gave 4.8% per arm on the seven numbers.

## Kit and runner (made at the freeze)
- `batch_kit.py`: `BATCH['MV']` with b (lines removed) and s; `STORE_ARM`, `STORE_CONTROL`; ORDERS; MINC 9; the three
  movie numbers from `movie_read.py` in place of the seven for MV; the proved boot. PT's, L5S4's and L5's reads must be
  byte-identical before and after.
- `automation/batch-mv/`: freeze.py, make-plan.py (plan `mv-01-16.json`, `fast_check` false, script `movie-6b.txt`),
  import-run.py, RUN.md, after.py's `--batch MV`.
