# Batch MV: the 6b AV1 movie lines out on their own store, read (14 Dec 2026)

**Found:** 6b **moved, small.** With both movie lines out (`EDEN_NX2_AV1_THREADS=8` and `EDEN_NX2_AV1_FRAME_DELAY=4`
unset), on their own store `mx-b`, movie 2 decoded 59.79-59.84 fps against 59.89-59.92 and dropped 22-34 frames late
against 13-18 (both p 0.0005, the floor, with no overlap). That's about 10 frames of about 9,240, or 0.1%. The worst
5 s frame line didn't move (p 0.71). No start crashed.

**So:** both lines stay on, kept as a pair: together they save a few late frames in the opening movie. The rules call for
a line-by-line split after a move (each line on its own store, against s, on this route). That costs two store builds and
a batch, so it runs after phase 4.

**Batch:** MV, rules `batch-mv-rules/BATCH-MV-RULES.md` (`3a1bd8cad4d6`, frozen 14 Dec before any start). 16 starts in
one sitting on the runner (Vampinity's PR 38 at 31ace18), 20:10-~22:10 on 14 Dec, in the order
`s b s s s b s s | s s b s s s b s`.
**Where:** alpha T186, base PS5 13.60, handheld 1x, the opening movie from the baseline save (`movie-6b.txt`,
a754868b6894). Every start restored its whole cache first: s from `l5-s`, b from `mx-b`.

## The sitting
- **16 of 16 back,** every one `script done`. No crashes.
- **Base check (MEASURING §1a): 16 of 16 on the control's base** (b as the control base plus its two lines).
- **Boots:** every start booted its own store warm, 0 left to prepare (b: `prep_0de05577`; s: `prep_5093ab9e`; both
  80,770 known), as its proof start did.
- **Proof the arm took:** heap.log's echo of both lines in every s start and in no b start.

## 6b, against the 12 s starts (movie 2's body, +5 to +150 s)

| number | b (4) | s (12) | p-value |
|---|---|---|---|
| decode fps | 59.79-59.84 | 59.89-59.92 | **0.0005** |
| late dropped (whole stream) | 22-34 | 13-18 | **0.0005** |
| worst 5 s frame line, ms | 34.3-40.4 | 36.7-43.6 | 0.710 |

Reported, not tested:
- Late drops in the body alone: b 20-28 against s 9-14.
- Movie 1, the first-load clip: b decoded 600 frames in every start (about 56.6 fps, 36 late), s 1,200 in every start
  (57.2-57.9 fps, 46-60 late). Not pooled and not tested. The 600 against 1,200 split is clean and not yet explained (the
  load may end the clip sooner); it hasn't been looked at, so don't quote it.

## What this can and can't see
The opening movie, handheld 1x, warm. Not the movie's picture, other movies, docked play, or a store built in play.

Each run folder is in `runs/GrowingBlackBeans/2026-12-14-runM1MV-*` with its NOTE.md.
