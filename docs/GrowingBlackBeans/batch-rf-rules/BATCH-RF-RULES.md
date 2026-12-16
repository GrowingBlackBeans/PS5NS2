# Phase 4, batch RF: waveydude's refusal fit on the alpha's tree: the rules (13 Dec 2026)

FROZEN: 2026-12-15 23:34 UTC (15 Dec), on the user's OK, after the store proof and before any folder or start. Don't edit: the hash is in every header. The draft before is `BATCH-RF-RULES.draft.md`.

**This tests a candidate; it changes nothing.** The fit is in neither the control nor the play settings. If it reads
better here, it goes to Vampinity as a v2 / play-settings candidate, with these runs.

## Why
- **The fit** is waveydude's W-40, v2 (GHB PR #44, merged 5 Dec; `patches/waveydude/w40-pack-refusal-fit.patch`). When
  the driver refuses a graphics allocation, it packs only `max(2 × refused, 8 MiB)` in whole 2 MiB slots, not 64 MiB
  or more (`EDEN_UP_PACK_REFUSAL_FIT=1`). Two 2 MiB blocks are held aside as places to pack into
  (`EDEN_UP_PACK_SPARE_BLOCKS=2`).
- **What it showed, off our base:** on waveydude's own stack, town route, 5 pairs per console:
  - walk frames over 250 ms 37 → 2 on 9.40 and 13 → 1 on 13.60;
  - walk fps +4.04 on 9.40 and −0.47 on 13.60;
  - no meltdowns with the fit.
- **Nothing has run it on the alpha or on our route.** Vampinity ported it into T213/T215 (one plain start each);
  SWITCHES.md still lists both switches as "never run" (checked 13 Dec, GHB main). The architecture register's row S4
  points here.
- **Why it matters to phase 4:** the danger point is the black, where the largest block drops from about 1.2 GB to 0
  and crashes follow refusals (EVALUATION/CURRENT, measured). The fit changes what each refusal costs.
- **waveydude is back on the project (14 Dec; he stepped back about 1 Dec).** The fit is his and keeps his credit. The
  result is posted on GHB and credited to him; phase 4 stays ours, so the call is ours and Vampinity's.

## The build, the store and the base exception
- **a186-gbb4** (`01.219.930`): the alpha's tree (`b61e7cd9…`) plus only the fit's port (`a186-gbb4/README.md`).
  With both switches unset it runs the alpha's code. It is installed in place of the alpha for RF only, then the alpha
  goes back the same way (files replaced inside `PPSA98515/`, never the folder; reboot; wait about 2 h).
- **Its own store.** It computes the store id `0f221957…`, not the alpha's, so ws2 can't load. RF's store `rf` is
  built at the title from the recipe seed `rs1`, as lane 5's were (`build-rf.json`, night A). `proof-rf.py` proves it
  twice, fit off and fit on: both must boot `rf` reused, with 0 left and the same known count. The fit's lines are not
  in the store's name.
- **The proved boot**, filled from `RF-STORE.json` before the freeze (proof of 15 Dec, `run224-rf-proof-off` and
  `run225-rf-proof-on`): store `prep_b7b2dd9e` (source id `0f221957…`), reused, known **80770**, 0 left, own records 1,
  Total Pipeline Count 1; 80,770 records, 755 MiB.
- **The base exception** (MEASURING §1a). Every RF start runs a186-gbb4, not the alpha eboot, so the base check fails it
  unless the build is named. It is allowed as a test build: the alpha's source plus one port, off unless set.
  - `automation/batch-rf/BASE-ALLOW.txt` holds one line, `build <version line>`, copied from `rf-proof-off`'s boot
    trace: **`build 01.219.930 (Dec  6 2026 12:11:21)`**.
  - `base_check.py … --allow-build "<that line>"` must read ON BASE for every start. The fit's two lines are the arm's
    own, from each start's `declared.json`.
  - RF's results are labelled "on a186-gbb4 (alpha + the fit)". They count for the RF row only. They never pool with
    the alpha's control rows and are never used as a control elsewhere.

## The batch
a186-gbb4 as installed, base PS5, 13.60, the app's menu at **handheld, 1x**,
the warm field route (c4fada64155f). Every start first restores the whole cache from `rf` (`--warm-copy`).

| arm | what it is | lines added to the control |
|---|---|---|
| C | the control env as it is, fit off | none |
| f | the fit with 2 spares, one unit (waveydude's confirmed v2) | `EDEN_UP_PACK_REFUSAL_FIT=1`, `EDEN_UP_PACK_SPARE_BLOCKS=2` |

16 starts in one sitting, 8 of each, in this order:

`C f f C f C C f | C f f C f C C f`

- Mean place 8.5 for each side; never more than two of one kind together. The second half repeats the first.
- About 3 h 10 at 11.7 min a start.
- **Why 8 against 8, not PT's 16 + 4 + 4:** one arm, and a candidate for play. With 8 a side the smallest two-sided p
  is 1/6,435, about 0.0002. Crashes at the load are one of the things it should move, and 8 starts show them better
  than 4.
- **Why the pair as one unit, not the fit alone first:** v2 is what waveydude confirmed. The spares exist only to serve
  the fit, and splitting them would take a second sitting for a question nobody has asked.

## What counts
- **A start:** the proved `rf` boot exactly, completed, the build line `01.219.930` (an alpha line means the build
  swap didn't take: stop), and the env that ran checked against the folder's.
- **Proof the arm took**, in every f start and in no control:
  - `EDEN_UP_PACK_SPARE_BLOCKS target=2 held=2` at boot;
  - heap.log's echo of both lines (`EDEN_ENV EDEN_UP_PACK_REFUSAL_FIT=1`, `EDEN_ENV EDEN_UP_PACK_SPARE_BLOCKS=2`);
  - the fit's own line (`EDEN_UP_PACK_REFUSAL_FIT source=…`) whenever a refusal came. An f start with refusals and
    no fit line didn't run the fit. It doesn't count and is rerun at the end.

  A start that fails this ran the wrong env: it doesn't count and is rerun at the end.
- **A control** counts when it is eligible in the scorer, with the `rf` boot in place of ws2's.
- **Minimums:** fewer than 6 eligible controls or 6 completed f starts: rerun first, or the batch is called short.
- **Reruns:** a start without the whole-cache restore, or in the FAST state, doesn't count and is rerun at the end. A
  hang stops the runner and is rerun at the end. A crash is a result and isn't rerun.
- **Route stops:** one in a control, or in every start, doesn't count and is rerun. One in f only, while the controls
  around it complete, is a result.
- **If the sitting stops part-way:** the rest runs in order, reruns at the end. After the install and after any
  console restart, wait about 2 h before start 1 (the restart gate).

## Numbers
**The seven, tested, as PT:** graphics refusals to script_end; the largest block at the black; seconds under 16 MiB;
the worst frame after the black; load length; field-walk fps; the after-black window worst.

**Reported per start, not tested:**
- crashes and their kind;
- distinct failed image shapes beside the refusals;
- frames over 250 ms in the after-black windows (waveydude's own measure);
- the fit's pack lines: count, freed, time taken (`took_us`), and its summary lines;
- the time packing takes at the black;
- after-black fps and back busy (eglog); GPU bad_alloc caught.

**The build-alone check** (reported, never gated): the 8 controls on a186-gbb4 against the alpha's corpus spread on
this route (1,338 warm alpha field-route runs: walk quartiles 18.85–19.29 fps, load median 21.0 s). A different build
and store, so never pooled.

## The calls (f against the 8 controls, two-sided permutation)
**Moved:** p < 0.01 on any of the seven. Each moved number has a direction (f mean against control mean): better is
higher for the room at the black and the walk, and lower for the other five.
- **MOVED BETTER:** every moved number is better, and f didn't crash where no control did.
- **MOVED WORSE:** every moved number is worse; or a crash in f when no control crashed, and nothing better.
- **MOVED WITH A COST:** at least one number better, and at least one worse or a crash the controls don't show. The
  read names each.
- **Retries moved, not memory moved:** refusals are the only number that moved, and the distinct shapes didn't.
- **Quiet:** not moved. "No change seen (handheld field, warm, on a186-gbb4)."
- **Stop:** two crashes in f end the arm; the controls go on.

**What follows, written before start 1:**
- **BETTER:** the RF row closes "gains, on a186-gbb4". It goes to Vampinity as a v2 candidate with the runs and the
  read. Before any play change: docked play, and a port check that his T213/T215 carry the same v2.
- **WITH A COST:** the row closes "gains with a cost". The cost is named; nothing is proposed until the user and
  Vampinity weigh it. It isn't rerun to chase the cost.
- **WORSE:** the row closes; not a candidate as it stands.
- **Quiet:** the row closes "no change seen on this route"; the fit stays a lead only where it was measured (the town).

## Expected, written before start 1 (inferred, not measured)
- **Long stalls after the black: fewer or shorter with f**, more likely than not. That is what the fit was made for,
  and the alpha's after-black stalls come with refusals.
- **Refusals:** no direction predicted. The fit changes what each refusal packs, not whether the driver refuses.
- **The walk:** quiet (waveydude: −0.47 fps on 13.60, within his spread).
- **Crashes:** none on either side (none in L5's 32, RT's 12 or L5S4's 40).
- **The build alone:** inside the alpha's spread.

## What this can and can't see
- **Chance:** identical sides give a false move in about 5% of arms (L5's 4 v 8 figure was 4.8%; 8 v 8 is not
  measured).
- **What it speaks for:** the gate load on this route, handheld 1x, warm from a title-built store, on a186-gbb4,
  through the field walk and the minutes after the black.
- **What it doesn't speak for:**
  - the town route where the fit was measured;
  - docked or long play, another firmware;
  - the picture (it shouldn't change it);
  - the alpha eboot itself: a result here is the alpha's code plus the fit.

## Kit and runner (made at the freeze)
- `batch_kit.py`: `BATCH['RF']`, `ADD['RF']` (f's two lines), ORDERS, MINC 6, SEVEN, MARK and ADD_ECHO, the `rf` boot as
  the store control boot, and `--allow-build` passed to the base check. PT's and L5S4's reads must be byte-identical
  before and after.
- `automation/batch-rf/`: freeze.py, make-plan.py (plan `rf-01-16.json`, `fast_check` true on every start),
  import-run.py, RUN.md's night B, and after.py's `--batch RF` with the allow line.
- The 16 folders are made only after the freeze.
