# Phase 4, batch PT: park wait and TEX_SHARE, each added alone to the control: the rules (12 Dec 2026)

FROZEN: 2026-12-13 02:12 UTC (13 Dec), on the user's OK, before any folder or start. Don't edit: the hash is in every header. The draft before is `BATCH-PT-RULES.draft.md`.
Model: 9CF's rules (`BATCH-9CF-RULES.md`, sha1 ea090ce78f2d) and I1's added lines (`BATCH-I1-RULES.md`), handheld as
L5S. Phase 4 has been all ours since 12 Dec, so this is our batch; the play settings still change only through Vampinity.

## Why
Two phase 4 rows close only on our base (the alpha T186 + the control env, `MEASURING.md` §1a). Both ran on Vampinity's
T191bsqW + v4.0d, which can't count:
- **Park wait on the control** (`EDEN_UP_L1639_PARK_WAIT`, patch 0989 + 0990): while a frame fence is waited on, the vi2
  service thread parks in the guest kernel instead of holding its guest core. It is also v2's first lead.
  - On our console, handheld: LP1 (19 Nov, T186, 4 v 4) gained +3.5 fps on the field walk and +2.2 after the field
    against L1, p 0.029 both, with no overlap. But both arms carried the load pair (`EDEN_NX2_TC_SUPERSEDED`,
    `EDEN_UP_DRAIN_TO_POOL`), which isn't in the control, so it isn't park wait on the control.
  - Vampinity's, docked, off base (`park-wait-docked-2026-12-09.md`, `park-wait-retest-2026-12-09.md`): +2.4 fps over
    25 v 26 starts (pooled medians 20.5 v 18.1), every park wait start above every control. **Costs seen:**
    - a longer worst frame (796 v 721 ms pooled);
    - refused images leaning up (11 v 3, p about 0.14);
    - junk in 4 park wait starts and none of the controls: garbage frames in 2, a 0.1 s dropout, white patches in a
      town fade-in;
    - one crash in the town load in 26 starts, and one in 10 on T191 + v4.0b (21 Nov).
  - Our 19 Nov question is answered by the source (0989): the "50-ms timeouts" in its summary line are rounds inside the
    same 4 s wait. The wait goes on to the fence, so no frame is shown before the GPU has finished it; the gain is not
    early presenting.
- **TEX_SHARE** (`EDEN_UP_TEX_SHARE`, `EDEN_UP_TEX_SHARE_MIB`, patch 1055 and the front's PoolPressure): at the pool's
  "short" level (largest free block under 1024 MiB), the texture collector leaves images alone while they hold under the
  share; a refusal in the last 120 frames, or a pool under 256 MiB, collects as before.
  - Vampinity's 5 Dec kit (3 v 3, docked, off base) saw no change on a route where the control refused no images, so
    there was nothing for it to fix.
  - Our handheld route does refuse: L5S4's 16 controls had 0-18 refusals each. This is where it could matter.
  - Its other half (uneven-mip ASTC kept as BC) acts only when `EDEN_NX2_UNEVEN_MIPS_RGBA8` is set, and it isn't in the
    control, so on this base only the share acts.

**The setting:** alpha T186 (01.219.028, Nov 14 2026 23:24:15) as installed, base PS5, 13.60, the app's menu at
**handheld, 1x** (as L5S4 left it), the warm field route (c4fada64155f). Every start first restores the whole cache from
ws2 (`--warm-copy`). The control is the control env as it is, byte-identical to L5S4's controls.

## The arms (each added alone; nothing is removed)
| arm | switch | lines added to the control |
|---|---|---|
| p | park wait | `EDEN_UP_L1639_PARK_WAIT=1` |
| t | TEX_SHARE | `EDEN_UP_TEX_SHARE=1`, `EDEN_UP_TEX_SHARE_MIB=2560` (Vampinity's value) |

- **Neither renames the shader store.** Both patches say "KEEPS THE STORE". No name is on the alpha's
  TranslationSwitches list or in the store ledger, and the kit checks that at `make`. So every start boots ws2.
- **Both are in the installed eboot:** the switch names and every proof line below are among its strings, and the kit
  checks the names at `make`.
- Neither line is in the control. Nothing in the control turns park wait off: no `EDEN_UP_FRAME_WAIT_PROGRESS`, and no
  frames-ahead probe, since every frame is waited for.

## The order
24 starts in one sitting: 16 controls and 4 of each arm. The second half is the first half backwards:

`C p C t C C t C C p C C | C C p C C t C C t C p C`

- Every unit's mean place is 12.5 of 24, checked by the kit.
- No two arm starts sit side by side. It starts and ends on a control, with two controls together at the middle (starts
  12 and 13). Each half holds 8 controls and 2 of each arm.
- One plan, 1-24. About 4 h 40 at 11.7 min a start.

## What counts
- **A start:** the ws2 boot (80,770 known, 3 own records, Total Pipeline Count 4), completed, and the env that ran
  checked against the folder's.
- **Proof each arm took,** in every start of that arm and in no other start:
  - p: its first-park line in eden_log (`EDEN_UP_L1639_PARK_WAIT=1: frame fence waits park`), and heap.log's echo
    `EDEN_ENV EDEN_UP_L1639_PARK_WAIT=1`;
  - t: its share line in eden_log (`EDEN_UP_TEX_SHARE: images keep 2560 MiB through a short pool`), and heap.log's
    echo of both its lines.

  A start that fails this ran the wrong env: it doesn't count and is rerun at the end.
- **A control** counts when it is eligible in the scorer.
- **Minimums:**
  - fewer than 13 eligible controls: rerun controls first, or the batch is called short;
  - an arm needs its 4 starts completed, or 3 after a crash (below), or it holds.
- **Reruns:** a start without the whole-cache restore, or in the FAST state, doesn't count and is rerun at the end. A
  hang stops the runner and is rerun at the end. A crash in an arm is a result for that arm and isn't rerun.
- **If the sitting stops part-way:** the rest runs in order, reruns at the end. After a console restart, wait about 2 h
  first.

## Numbers
**The seven, tested, as 9CF:** graphics refusals to script_end; the largest block at the black; seconds under 16 MiB;
the worst frame after the black; load length; field-walk fps; the after-black window worst.

**Reported per start, not tested:**
- crashes and their kind;
- distinct failed image shapes beside the refusals;
- after-black fps and back busy (eglog);
- p: its 600-wait summaries (parked, timeouts, signal-to-run time) and any "kept the host wait" lines;
- t: its 600-frame share lines (images MiB, short frames waived, critical frames);
- both: GPU bad_alloc caught.

## The calls (each arm against the 16 controls, two-sided permutation)
With 4 against 16 the smallest two-sided p is 1/4845, about 0.0002. **Moved:** p < 0.01 on any of the seven. Each moved
number has a direction (arm mean against control mean): better is higher for the room at the black and the walk, and
lower for the other five.
- **MOVED BETTER:** every moved number is better and the arm didn't crash where no control did.
- **MOVED WORSE:** every moved number is worse; or a crash in the arm when no control crashed, and nothing better.
- **MOVED WITH A COST:** at least one number better, and at least one worse or a crash the controls don't show. The read
  names each.
- **After a crash in an arm** (no control crashed), its 3 completed starts are still read. 3 against 16 reaches 1/969,
  so a walk gain can still be seen beside the crash.
- **Quiet:** not moved. "On, no change seen (handheld, field, warm)".
- **Retries moved, not memory moved:** refusals are the only number that moved, and the distinct shapes didn't.
- **Stop:** two crashes in an arm end that arm; the rest go on.

**What follows, written before start 1:**
- **Park wait:**
  - **BETTER:** the row closes "gains on base". It is a v2 candidate, but two checks come before any play change. The
    first is a look at the picture: the user's captures of p against a control in the play window, because the logs
    can't see the junk Vampinity saw. The second is docked play.
  - **WITH A COST:** the row closes "gains with a cost, on base". The cost is named, and nothing is proposed until the
    user and Vampinity weigh it. It isn't rerun to chase the cost.
  - **WORSE or quiet:** the row closes, and park wait is not a v2 lead.
- **TEX_SHARE:**
  - **quiet:** the row closes "quiet on base (handheld field)";
  - **BETTER:** a v2 candidate on the same terms;
  - **WORSE or with a cost:** the row closes, and it stays off.

## Expected, written before start 1 (inferred, not measured)
- **p moves the field walk up, about +2.5 to +3.5 fps** (LP1 handheld, Vampinity docked). The after-field fps should
  rise with it. The worst frame after the black and the after-black window worst may lengthen. Refusals may rise. So
  WITH A COST is about as likely as BETTER. A crash in 4 starts is possible but unlikely (about 1 in 26 docked, off
  base).
- **t: quiet on the walk.** Memory could go either way. Images kept at the short level could leave less room at the
  black and bring more refusals, or fewer re-made images could mean fewer refusals. No direction is predicted; with 4
  starts, quiet is more likely than not.
- **What would contradict the source read:** p's summaries showing waits that end without the fence (terminations, or
  the 4 s deadline). That goes in DELTAS.

## What this can and can't see
- **Chance:** identical controls give a false move in about 3-5% of arms (L5's figure, 4 v 8, was 4.8%). With two arms,
  about one batch in ten shows one.
- **What it speaks for:** the gate load on this route, handheld 1x, from a warm start of ws2, through the field walk and
  the minutes after the black.
- **What it doesn't speak for:**
  - the picture (no captures here);
  - docked, or long play;
  - the door and indoor loads, where park wait was never cleared (T188's all-new arm, 15 Nov);
  - a store built in play.
- **A test, not a removal:** nothing here changes the play settings.

## Kit and runner (made at the freeze)
- `batch_kit.py` (backup `batch_kit.before-pt.py`):
  - `BATCH['PT']` and `ADD['PT']` with the two arms and their lines; ORDERS; MINC 13; SEVEN;
  - the proof lines (MARK), and the heap.log echo of added lines in their own arm only (ADD_ECHO);
  - the read's switch wording (SWITCH_ON, BETTER_UP), and reading 3 completed starts after a crash.

  L5S4's and I1's reads are byte-identical before and after.
- `automation/batch-pt/`:
  - freeze.py, make-plan.py (plan 01-24) and import-run.py (9CF's, without the docked checks);
  - RUN.md;
  - after.py's `--batch PT` finds the import by name. Its base-check arm map now carries added lines as well as removed
    ones (backup `after.before-pt.py`); without that, every PT arm start would read OFF BASE.
- The 24 folders are made only after the freeze.
