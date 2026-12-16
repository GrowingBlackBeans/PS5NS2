# Batch PP: the 5p pointer lines out on their own store, on the gate route, read (15 Dec 2026)

**Found:** 5p is **quiet** on all six numbers. With its three lines out (`EDEN_NX2_TABLE_POOL_MIB=128`,
`EDEN_NX2_PAIRED_POINTERS=1`, `EDEN_NX2_NATIVE_TABLES=1`), on its own store `mx-p`, nothing moved against the store
control s on `l5-s`. No start crashed and none stopped at the gate. The nearest is room at the black (p 0.032): p's four
sit at the top of s's range, about 130 MiB more on average with the 128 MiB pool out (1,931 against 1,798 MiB). Not a move by the rules; the number to
watch if 5p is ever split line by line.

**So:** 5p closes "quiet on the numbers in the mix (PP, gate route)". All three lines stay on: PP tests the control and
changes nothing. The picture check the rules ask for ran the same day (one start each of s and p, recorded by hand,
not counted; base check 2 of 2): **the same picture**. The minimap and its arrow, which lane 5's p lost on the field
route, are drawn the same in both after the gate; matched frames differ only at compression level, and edge sharpness is
15.32 against 15.18. The pause map opened a few times in the p recording (a stray touchpad press, after the gate was met);
those frames were left out. It doesn't show the field minimap's arrow, which this route never steers by. The videos stay
local.

**Batch:** PP, rules `batch-pp-rules/BATCH-PP-RULES.md` (`21d219c14917`, frozen 15 Dec 11:47 UTC, after the store proof and
before any start). 5p was never read in lane 5: both proof starts of its first store lost the minimap arrow on the field
route, so PP moves to a route that doesn't steer. 16 starts in one sitting on the runner (Vampinity's PR 38 at 31ace18),
07:24-10:02 on 15 Dec (UTC-5, so 12:24-15:02 UTC, after the freeze), in the order `s p s s s p s s | s s p s s s p s`.
**Where:** alpha T186, base PS5 13.60, handheld 1x, the gate route (`field-gate-5p.txt`, a7f504d527e2): from a save at
the gate, the title, the load and the field check, then a blind push into the gate, the load and 300 s after it. No
field walk, so walk fps is not a number here, and PP's numbers are never compared with field-route batches. Every start
restored its whole cache first: s from `l5-s`, p from `mx-p`.

## The sitting
- **16 of 16 back,** every one `script done` at 398 s. None FAST, no crashes, no gate stop.
- **Base check (MEASURING §1a): 16 of 16 on the control's base** (p as the control base plus its three lines).
- **Boots:** every start booted its own store warm, 80,770 known, 0 left to prepare (p: `prep_bc12360e`; s:
  `prep_5093ab9e`), as its proof start did.
- **Proof the arm took:** heap.log's echo of the three lines in every s start and in no p start.

## 5p, against the 12 s starts

| number | p (4) | s (12) | p-value |
|---|---|---|---|
| graphics refusals | 0-0 | 0-0 | 1.000 |
| room at the black, MiB | 1,853-1,983 | 1,618-1,946 | 0.032 |
| seconds under 16 MiB | 0-2 | 0-2 | 1.000 |
| worst frame after the black, ms | 918-963 | 912-1,313 | 0.202 |
| load, s | 9.9-10.6 | 9.3-11.5 | 0.397 |
| after-black window worst, ms | 91.8-95.2 | 92.5-95.2 | 0.359 |

Moved means p < 0.01 on any of the six (4 against 12: the smallest possible p is about 0.0011), or a crash in p when no
s crashed. Reported, not tested: distinct failed images 0 on both; after the black about 14.1 fps and about 37 ms of
back work a frame on both.

## What this can and can't see
The gate load and the minutes after it, handheld 1x, warm, from a title-built store, starting at the gate. Not the field
walk, docked play, long play, or a store built in play.

Each run folder is in `runs/GrowingBlackBeans/2026-12-15-runM1PP-*` with its NOTE.md.
