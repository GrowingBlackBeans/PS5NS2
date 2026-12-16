# Phase 4, batch PP: the pointer lines (5p) taken out on their own store, on the gate route: the rules (13 Dec 2026)

FROZEN: 2026-12-15 11:47 UTC (15 Dec), on the user's OK, after the store proof and before any folder or start. Don't edit: the hash is in every header. The draft before is `BATCH-PP-RULES.draft.md`.

**This tests the control; it changes nothing.** Every line stays on whatever PP finds.

## Why
The three pointer lines rename the shader store, so they need a store of their own. Lane 5 built one on 6 Dec
(`prep_bc12360e`, complete), but both proof starts lost the minimap arrow just after point 3 of the field route's line
57 while the game ran on at 18-19 fps (L5 amendment 1). So 5p was never read: "not quiet, only not read". The copy
`l5-p` was deleted later; `mx-p` is built again from `rs1` the same way (`build-p.json`, 3c3f09afe32b).
- `PAIRED_POINTERS` came from a flash fix (patch 0247). Losing the arrow suggests the lines change what's drawn: the
  minimap, at least.

## The route: the gate route, from a save at the gate
`automation/batch-pp/field-gate-5p.txt` (a7f504d527e2): the field route's title, load and field check, then its blind
push into the gate, the load and 300 s after it. No steering, so the arrow doesn't matter. It starts from the
`field-gate` save (the user, Mon 14, 05:00-07:00: `automation/batch-pp/save-make-gate/env.txt`), imported before the
sitting.
- **What it loses:** the field walk. **Six numbers are tested;** walk fps is "not on this route".
- **What it keeps:** the gate load, the black and the minutes after it, which is where the memory numbers live.
- Every PP start, s and p, runs this route, so the comparison is like for like. PP's numbers are never compared with
  field-route batches.

## The arms
- **p, the pointers (3), store `mx-p`:** `EDEN_NX2_TABLE_POOL_MIB=128`, `EDEN_NX2_PAIRED_POINTERS=1`,
  `EDEN_NX2_NATIVE_TABLES=1`, each unset.
- **s, the store control, copy `l5-s`:** the control env on lane 5's title-built store (`prep_5093ab9e`, 80,770 known,
  1 own record, Total Pipeline Count 1).

**The proved boot of p** (from `MX-STORES.json`): `prep_bc12360e` (as expected, as lane 5's), reused,
80,770 known, 0 left, 1 own record, Total Pipeline Count 1 (run202-mx-p-proof, 15 Dec; store 80,770 records, 756 MiB).
**The route proof passed (15 Dec, `auto-20261215-061600-proof-p-gate`):** run202 (p) and run203 (s) both met the GONE
(line 49, 86.2 v 86.8 s), were past the field at the 140 s label, and ended "script done" at 398 s; no crash. base_check
2 of 2 (p as control base + its 3 lines); the three lines echoed in s's heap.log, absent from p's. **The route proof:** both proof starts reach the load
(`wait_met` on the GONE after the push) and complete the stand after it. If p's proof start fails the route while s's
passes, p "changes what's on screen" on this route too: the rules are amended before the freeze.

## The batch: against s only (as PX, the user, 13 Dec)
Alpha T186 as installed, base PS5, 13.60, handheld 1x, the gate route. Every start restores its whole cache first:
s from `l5-s`, p from `mx-p`. 16 starts, 12 of s and 4 of p:

`s p s s s p s s | s s p s s s p s`

- Mean place 8.5 for both; it starts and ends on s; no two p together. The second half is the first backwards.
- About 2 h 40 at ~10 min a start (no walk; ~11.7 for a field start).
- `fast_check` is **off** in the plan: the FAST check reads the field walk's windows (90-140 s), and this route has no
  walk.

## What counts
- **A start:** its own boot exactly, completed, and the env that ran checked against the folder's.
- **Proof the arm took:** heap.log's `EDEN_ENV` echo of the three lines in every s start and in no p start.
- **Minimums:** fewer than 9 s starts count: rerun s first, or the batch is called short. p needs 4 completed, or 3
  after a crash, or it holds.
- **Reruns:** a start without the whole-cache restore doesn't count and is rerun at the end. A hang stops the runner
  and is rerun at the end. A crash in p is a result and isn't rerun.
- **A route stop:**
  - at the field check (line 46) in any start: a wrong save; it doesn't count and is rerun;
  - at the gate (the GONE after the push) in p while the s starts around it pass: a result, "changes what's on
    screen";
  - the same stop in s, or in every start: doesn't count, rerun.
- **If the sitting stops part-way:** the rest runs in order, reruns at the end. After a console restart, wait about 2 h.

## Numbers
**Six, tested:** graphics refusals to script_end; the largest block at the black; seconds under 16 MiB; the worst frame
after the black; load length; the after-black window worst. **Reported:** crashes and their kind; distinct failed image
shapes; after-black fps and back busy; the push's time to the black.

## The calls (p against s, two-sided permutation)
4 against 12: the smallest p is 1/910, about 0.0011. **Moved:** p < 0.01 on any of the six, or a crash in p when no s
start crashed.
- **MOVED:** split line by line (each line on its own store against s, on this route), frozen before its first start.
- **Retries moved, not memory moved:** refusals alone moved, and the distinct shapes didn't.
- **Quiet:** "quiet on the numbers in the mix (PP, gate route)". The picture check below decides the rest.
- **Changes what's on screen:** a gate stop in p. Not read on the numbers.
- **Stop:** two crashes in p end the arm.

**The picture check:** the user's capture of a p start's load and arrival against an s start's, in the play window
after the sitting. It looks at the minimap first, where lane 5 lost the arrow. Same terms as PX: a different picture
means the group does picture work, and it stays on.

## Expected, written before start 1 (inferred, not measured)
- **The route proofs pass for both:** nothing in the gate route reads the arrow. The field check reads a fixed part of
  the minimap, which lane 5's p starts did match at the start.
- **On the numbers: quiet, more likely than not.** The pool and tables are small (`TABLE_POOL_MIB=128`).
- **The picture differs,** more likely than not (the lost arrow).

## What this can and can't see
- **Chance:** 4 v 12 isn't measured; L5's 4 v 8 was 4.8%. One arm.
- **Speaks for:** the gate load and the minutes after it, handheld 1x, from a title-built store, starting at the gate.
- **Doesn't speak for:** the field walk, docked, long play, a store built in play.

## Kit and runner (made at the freeze)
- `batch_kit.py`: `BATCH['PP']` with p (lines removed) and s; `STORE_ARM`, `STORE_CONTROL`; ORDERS; MINC 9; the six
  (no walk) for PP; the proved boot. PT's, L5S4's and L5's reads must be byte-identical before and after.
- `automation/batch-pp/`: freeze.py, make-plan.py (plan `pp-01-16.json`, `fast_check` false, script
  `field-gate-5p.txt`), import-run.py, RUN.md, after.py's `--batch PP`.
