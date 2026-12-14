# L5S sitting 3: lane 5's m6 and r1 alone, each on its own store, read (11 Dec 2026)

**Found:** m6 and r1 are both **quiet**. r1 came close on two numbers, both for the worse, and neither clears the bar:
- with `EDEN_NX2_RESNAPSHOT` taken out (r1), the field walk ran 18.42-18.89 fps against the store control's
  18.76-19.53 (p 0.0101);
- the largest free block at the black was 944-1,127 against 1,109-1,262 MiB (p 0.0121).

The rules call a move at p < 0.01 on any of the seven, so r1 is quiet. It's written down so the end-of-L5S read can see
it. `EDEN_VMA_BLOCK_MIB` out (m6) moves nothing: every p is 0.26 or more. s is quiet against the 16 ws2 controls.

**So:** with m6 quiet, L5's memory-mix move (m) is m5's (`EDEN_PS5_LAZY_PRESENT`, sitting 2). Nothing changes in the
play settings; every line stays on in the control.

## The sitting
- Alpha T186 (`01.219.028 (Nov 14 2026 23:24:15)`), base PS5 13.60, handheld 1x, warm field route (c4fada64155f), the
  runner, one sitting on the night of 10-11 Dec (375 minutes). Rules `batch-l5s-rules/` (a27ba0d045be) with amendment 1.
- Order `CsCaCbCsCbCsCsCasCbCaCsCaCsCsCbC`: 16 controls on ws2, 8 of s on `l5-s`, 4 of m6 (a) on `l5s-m6`
  (prep_365578ed), 4 of r1 (b) on `l5s-r1` (prep_b3f394e1). Every store proved before the sitting: 80,770 known, 0 left.
- 32 of 32 completed, each with its whole cache restored from its own copy and checked. No crash, none in the FAST
  state. One start (17, s) had its log cut at the close, after the window: it counts.
- **Base check: 32 of 32 on the control's base** (MEASURING.md §1a; each arm's one line from the frozen rules).
- 16 of 16 controls eligible (13 needed), 8 of s (6 needed). Each single's line is echoed in every control and in no
  start of that single.

## The numbers (4 starts against s's 8, two-sided permutation)

| | m6 (`EDEN_VMA_BLOCK_MIB` out) | r1 (`EDEN_NX2_RESNAPSHOT` out) | s (store control) |
|---|---|---|---|
| graphics refusals | 0-14 (p 0.86) | 0-17 (p 0.80) | 1-40 |
| largest block at the black, MiB | 1,084-1,314 (p 0.83) | **944-1,127 (p 0.0121)** | 1,109-1,262 |
| seconds under 16 MiB | 12-84 (p 1.00) | 16-40 (p 0.74) | 18-70 |
| worst frame after the black, ms | 1,270-2,642 (p 0.66) | 1,067-9,278 (p 0.41) | 1,206-10,387 |
| load, s | 10.8-24.7 (p 0.48) | 19.3-33.1 (p 0.23) | 18.9-31.8 |
| field walk, fps | 18.81-19.48 (p 0.26) | **18.42-18.89 (p 0.0101)** | 18.76-19.53 |
| after-black window worst | 93.8-95.5 (p 0.35) | 94.1-96.8 (p 0.55) | 94.2-96.3 |

Against the 16 controls (reported, not tested), r1's walk is p 0.018 and its room p 0.053.

## Where L5S stands
m1-m4 quiet, m5 moved, m6 quiet; r1 quiet (near miss above). r2 and r3 run on 11 Dec, r4 and r5 on 12 Dec.
