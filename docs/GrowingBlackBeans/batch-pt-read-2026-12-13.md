# Batch PT: park wait and TEX_SHARE, each added alone to the control, read (13 Dec 2026)

**Found:** park wait **moved, better**. With `EDEN_UP_L1639_PARK_WAIT=1` added, the field walk ran 22.42-22.65 fps against
the controls' 18.68-19.92 (medians 22.57 and 19.29, +17%; p 0.0002, the floor, with no overlap), and the after-black
window worst was 71.5-73 ms against 92.2-97 (p 0.0002). No number moved the wrong way, and no start crashed. TEX_SHARE is
**quiet**.

**So:** park wait's row closes "gains on base". It's alpha v2's first lead, and now a candidate, with two checks before
any change to the play settings: a look at the picture (captures of p against a control), because the logs can't see the
junk seen docked off base, and docked play. TEX_SHARE's row closes "quiet on base (handheld field)". The play settings
change only through Vampinity.

**Batch:** PT, rules `batch-pt-rules/BATCH-PT-RULES.md` (`7e79a449601f`, frozen 13 Dec 02:12 UTC, before any start). 24
starts in one sitting on the runner (Vampinity's PR 38 at 31ace18), 07:58-12:30 on 13 Dec, in the order
`C p C t C C t C C p C C | C C p C C t C C t C p C`.
**Where:** alpha T186, base PS5 13.60, handheld 1x, warm field route (`field-to-past-field.txt`, c4fada64155f). Every
start restored the whole cache from ws2 first.

## The sitting
- **24 of 24 back,** every one `script done`. None FAST, no runner notes, no crashes.
- **Base check (MEASURING §1a): 24 of 24 on the control's base.**
- **16 of 16 controls eligible** (13 needed). Four had their log cut at the close, after the window, and count
  (amendment 2, as every batch since B).
- **Proof:** each arm's own first line, and heap.log's echo of its lines, in all 4 of its starts and in no other start.
- Three earlier tries stopped at start 1 at the route's field check: the newest save wasn't the field save. They aren't
  part of the batch.

## Park wait, against the 16 controls

| number | p | controls | p-value |
|---|---|---|---|
| field walk fps | 22.42-22.65 | 18.68-19.92 | **0.0002** |
| after-black window worst, ms | 71.5-73 | 92.2-97 | **0.0002** |
| load, s | 18.5-20.7 | 18.1-28.1 | 0.12 |
| worst frame after the black, ms | 1,268-2,319 | 1,200-6,869 | 0.33 |
| seconds under 16 MiB | 18-28 | 14-52 | 0.34 |
| room at the black, MiB | 1,027-1,245 | 1,018-1,381 | 0.22 |
| graphics refusals | 2-13 | 0-26 | 0.69 |

- **After the field:** the scorer's window gives 16.35 against 14.05 fps at the median (+16%).
- **The back's busy time after the black is about the same** (36.3-37.0 against 37.0-38.1 ms a frame), so the gain isn't
  a cheaper back.
- **None of the costs seen docked off base shows up here:** the worst frame after the black isn't longer, and refusals
  don't rise. GPU allocation failures: 0 in every start.

**Park wait's own summaries** (61 lines, each over 600 frame waits):
- 0 waits ended by termination, and none at the 4 s deadline. Every wait went on to its fence, as the source (patch 0989)
  says, so no frame is shown before the GPU has finished it.
- The "50-ms timeouts" (200-256 per 600 waits) are rounds inside one wait.
- Signal to run averages 13-25 µs.
- 21 waits in all were "deregistered before their action finished", at most 2 in any 600. Reported; not read further.

## TEX_SHARE
Quiet: every p ≥ 0.088. Room at the black 1,041-1,311 against 1,018-1,381 MiB (p 0.49), refusals 2-12 against 0-26
(p 0.53). Its share lines are in every t start.

## What this can and can't see
The gate load on this route, handheld 1x, warm from ws2, through the field walk and the minutes after the black. Not the
picture (no captures yet), docked play, long play, or the door and indoor loads, where park wait was never cleared. With
two arms, about one batch in ten shows a false move; this one moved at the floor on two numbers, with no overlap on the
walk.

Each run folder is in `runs/GrowingBlackBeans/2026-12-13-runM1PT-*` with its NOTE.md.
