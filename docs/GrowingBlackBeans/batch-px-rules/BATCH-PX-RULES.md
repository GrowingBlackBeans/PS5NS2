# Phase 4, batch PX: the picture mixes 5v and 6a, each taken out on its own store: the rules (13 Dec 2026)

FROZEN: 2026-12-14 12:03 UTC (14 Dec), on the user's OK, after the store proof and before any folder or start. Don't edit: the hash is in every header. The draft before is `BATCH-PX-RULES.draft.md`.

**This tests the control; it changes nothing.** Every line stays on in the control and in the play settings whatever
PX finds.

## Why
Two groups of the control's lines change what is drawn, and both rename the shader store (checked 13 Dec against the
alpha's TranslationSwitches list), so each needs a store of its own. Both were Vampinity's (lane 5's upscale network,
lane 6a) and moved to us on 12 Dec. Mixes first, singles only for a mix that moves, as lanes 4 and 5 did.

## The arms (each the control minus its lines, on its own title-built store)
- **v, the upscale network (5), store `mx-v`:** `EDEN_NX2_TENSOR=compact`, `EDEN_NX2_TENSOR_ONLY=c00`,
  `EDEN_NX2_TENSOR_BACKGROUND=1`, `EDEN_NX2_NET_BARRIER=1`, `EDEN_NX2_UPSCALE_SAME_SIZE=1`.
- **a, the picture lines (10), store `mx-a`:**
  - `EDEN_NX2_OOT_MAX_RESOLUTION=1` and `EDEN_NX2_RADV_MESH_COMPUTE_LONE=1` keep the store;
  - `EDEN_NX2_OOT_VISUAL_WORKAROUND=0`, `EDEN_NX2_RADV_MESH_COMPUTE=1`, `EDEN_NX2_ZPASS_PAUSE=1`, `EDEN_GBB_NAN_GUARD=1`,
    `EDEN_GBB_POSITION_INVARIANT=1`, `EDEN_NX2_MASK_UNWRITTEN=1`, `EDEN_NX2_QUERY_KEEP_PENDING=0`,
    `EDEN_NX2_UPSCALE_SQUARE=1` rename it.

  The lists are PHASE4-LINES.md (19 Nov) plus the seven lane 7 moved to 6a (LANE7-DECISIONS.md, 25 Nov).
- **s, the store control (0 lines), copy `l5-s`:** the control env on lane 5's title-built store (`prep_5093ab9e`,
  80,770 known, 1 own record, Total Pipeline Count 1), as L5 and L5S used it.

## The stores
Built Sun 13 night by `build-va.json` (d467154164e8) as lane 5's were: set start 1 from `rs1`, set start 2, then a
proof start. Proved by `proof.py`. **The proved boots**, from `MX-STORES.json` before the freeze:
- **v:** `prep_54c67d3a`, reused, 80,824 known, 0 left, 1 own record, Total Pipeline Count 1 (run157-mx-v-proof).
- **a:** NOT PROVED: both proof starts lost the GPU (below). No arm.

A store that isn't PROVED has no arm in PX; the rules are amended before the freeze.

**How the stores were built (14 Dec, filled before the freeze).** build-va ran Sun 13 22:00 to Mon 06:30
(`auto-20261213-215822-build-va`), with the menu left on docked from 9CF: every start reads `Console mode: Docked`. The
store set doesn't depend on the mode (9CF docked and PT handheld both booted `prep_5093ab9e`, 80,770 known, 0 left, and
built ~1,300-1,370 pipelines in play), and every PX start, handheld, must boot its arm's store exactly or it doesn't count ("A
start" below); the first v and a starts are checked by hand as they land. a's first proof start (run160-mx-a-proof) lost the GPU at 84 s (`VK_ERROR_DEVICE_LOST`, GPUBack, 2.8 GB
largest free block, no refusals) after booting `prep_1b97a3c9` with 0 left; it was rerun once, handheld, by
`proof-a2.json` (d8a8f3ce6c59). Rule set before the rerun: completed → a is proved; a second crash → a has no arm
(PX's two-crash stop) and PX is amended to v against s.

**Amendment before the freeze (14 Dec, the rule above applied).** The rerun (run161-mx-a-proof2,
`auto-20261214-065456-proof-a2`), handheld, booted `prep_1b97a3c9` with 0 left and lost the GPU at 83 s: the same
`VK_ERROR_DEVICE_LOST`, the same place (eboot+0xb9e55, GPUBack), 2.8 GB largest free block, no refusals. So:
- **a has no arm in PX.** With the ten picture lines out, the field route loses the GPU about 83 s in, 2 of 2 (docked and
  handheld). Reported for phase 4 as "6a: keep on (out, the GPU is lost)", from two proof starts, not a frozen read; which
  line carries it isn't known.
- **PX is v against s:** 16 starts, 12 of s and 4 of v, in PP's mirrored order (below). Everything else stands.

## The batch: against s only (the user, 13 Dec)
Alpha T186 (01.219.028) as installed, base PS5, 13.60, handheld 1x, the warm field route (c4fada64155f). Every start
restores its whole cache first: s from `l5-s`, v from `mx-v`. **16 starts in one sitting, 12 of s and 4 of v** (amended
14 Dec; the draft had 20 with 4 of a):

`s v s s s v s s | s s v s s s v s`

- Both units' mean place is 8.5. It starts and ends on s, never two v starts together. The second half mirrors the
  first.
- About 3 h 10 at 11.7 min a start.
- **Why no plain controls:** in L5, L5S2, L5S3 and L5S4, s against the plain controls was quiet on all seven every time
  (lowest p 0.0149, reported). What PX asks is the lines, which L5 already read against s. Dropping the 16 controls
  saves about 2 h 25 of console, and 12 s starts give a lower floor than L5's 8.

## What counts
- **A start:** its own boot exactly (s: `l5-s`'s; v and a: the proved boots above), completed, and the env that ran
  checked against the folder's.
- **Proof the arm took:** heap.log's `EDEN_ENV` echo of the arm's lines in every s start and in no start of that arm.
  s's proof is its boot and the runner's note that it restored `l5-s`.
- **Minimums:** fewer than 9 s starts count: rerun s starts first, or the batch is called short. An arm needs 4 starts
  completed, or 3 after a crash, or it holds.
- **Reruns:** a start without the whole-cache restore, or in the FAST state, doesn't count and is rerun at the end. A
  hang stops the runner and is rerun at the end. A crash in an arm is a result and isn't rerun.
- **A route stop** (`steer_timeout`, `wait_timeout`) in an arm start while the s starts around it complete is a result:
  the arm changes what's on screen, as L5's p did. In s, or in every start, it doesn't count and is rerun.
- **If the sitting stops part-way:** the rest runs in order, reruns at the end. After a console restart, wait about 2 h.

## Numbers
**The seven, tested, as PT:** graphics refusals to script_end; the largest block at the black; seconds under 16 MiB;
the worst frame after the black; load length; field-walk fps; the after-black window worst.

**Reported per start, not tested:** crashes and their kind; distinct failed image shapes; after-black fps and back busy;
GPU time per frame where the log has it (both groups act on the GPU side).

## The calls (each arm against s, two-sided permutation)
With 4 against 12 the smallest two-sided p is 1/910, about 0.0011. **Moved:** p < 0.01 on any of the seven, or a crash
in the arm when no s start crashed. Each moved number has a direction: better is higher for the room at the black and
the walk, and lower for the other five.
- **MOVED** (either direction): the lines carry something on this route. The mix is split line by line (a single per
  line that renames the store, each on its own store, read against s), frozen before its first start.
- **Retries moved, not memory moved:** refusals are the only number that moved, and the distinct shapes didn't.
- **Quiet:** not moved. "Quiet on the numbers in the mix (PX)": the picture check below decides the rest.
- **Changes what's on screen:** a route stop in the arm. Not read on the numbers; the picture check decides.
- **Stop:** two crashes in an arm end that arm.

## The picture check (the user's captures, Tue 15, 05:00-07:00)
The logs can't see the picture, so the numbers alone close neither group.
- **What:** the opening field stretch of the route, played by hand once on s and once on each arm, each from its own
  copy, recorded with the console's capture. The user compares them side by side: is anything missing, wrong or
  flashing in one that isn't in s?
- **What follows:**
  - **Quiet and the same picture:** each line is "quiet in the mix (PX), picture unchanged on the field route". It
    stays on, as everything in PX does.
  - **The picture differs:** the group does picture work on this route. It stays on. Which line does it is a single's
    question, asked only if the user wants to know.
  - **Moved on the numbers:** split, as above, whatever the picture.

## Expected, written before start 1 (inferred, not measured)
- **v:** quiet on the memory numbers. The upscale network runs on the GPU, so the walk and after-black fps could rise
  with it out, at the cost of the picture. No direction is predicted on the walk.
- **a:** likelier to move than v. `OOT_MAX_RESOLUTION` out takes the 3D resolution back up: waveydude saw render targets
  3,125 → 1,902 MiB with it on (9.40, town, 3 pairs), so with it out the room at the black should shrink and refusals
  rise. `ZPASS_PAUSE` may cost about 4 fps (lane 7's note). Expected: **moved, worse on memory**.
- **A route stop in a** is possible: ten picture lines out at once is the biggest change to the screen of any arm so far.

## What this can and can't see
- **Chance:** 4 v 12 isn't measured; L5's 4 v 8 gave 4.8% per arm on identical controls. With two arms, about one batch
  in ten shows a false move. A false move costs a split, never a change to the play settings.
- **Speaks for:** the gate load on this route, handheld 1x, from a title-built store, through the field walk and the
  minutes after the black; the picture on the field stretch only.
- **Doesn't speak for:** docked, long play, other areas' picture, a store built in play.

## Kit and runner (made at the freeze)
- `batch_kit.py`: `BATCH['PX']` with v, a (lines removed) and s; `STORE_ARM` and `STORE_CONTROL`; ORDERS; MINC 9 (s);
  SEVEN; the proved boots. PT's, L5S4's and L5's reads must be byte-identical before and after.
- `automation/batch-px/`: freeze.py, make-plan.py (plan `px-01-20.json`, `fast_check` true), import-run.py, RUN.md,
  after.py's `--batch PX`.

## Decided before the freeze
- **Against s only, 20 starts** (the user, 13 Dec), not L5S4's shape with 16 plain controls added (36 starts, ~7 h).
