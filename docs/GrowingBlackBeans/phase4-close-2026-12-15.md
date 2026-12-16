# Phase 4 close-out: the verdicts (15 Dec 2026)

GrowingBlackBeans, for review. Every batch here has its rules, runs and read in `docs/GrowingBlackBeans/` and
`runs/GrowingBlackBeans/`; PR numbers are this repo's. Times are local (UTC-5) unless marked UTC.

**A few words used below.** *The control*: the alpha T186 eboot with the control env. *A line*: one switch in that
env. *Out*: the line taken out of the control for a test. *The black*: the fade to black at the gate load on the field
route, where memory is tightest. *Moved*: a frozen rule's call that the line does something on that route. *Quiet*: no
change seen; it is not a reason to switch a line off. Route names (field, gate, movie) are just labels for the scripts.

## 1. What phase 4 asked, and how it was answered

Phase 4's goal was "no control switch unexplained". Each test took control lines out (or added one) and compared
against control starts in the same sitting. Every batch had rules frozen before its first start. The rule was the same
throughout: **moved at p < 0.01 (two-sided permutation) on any of six numbers**, seven from RT on (5 Dec), or a crash in
the arm when no control crashed. Each arm had at least 4 starts. The numbers are refusals, the largest free block at the
black, seconds under 16 MiB, the worst frame after the black, load length, field-walk fps and, from RT on, the worst
frame of the 5 s windows after the black. Everything ran on alpha T186 (01.219.028), PS5 firmware 13.60, warm, on the
field route, handheld unless marked docked (PP ran the gate route and MV the opening movie; RF ran a186-gbb4, the alpha
plus one port, as its one named exception). Since 10 Dec a result counts only if the STK's `base_check.py` passes it (alpha T186
by compile time, plus the control env, plus the test's own lines). Every batch read since L5S1 passed it on every start.

**Count.** 29 batches were read under frozen rules between 22 Nov and 15 Dec. Together they hold **about 725 counted
starts**: A 24, AS 12, B 24, C 28, CR 12, L7 28, L4 40, L4B 44, L4S 44, L7W 36, L4P 36, L6 12, DG 19, I1 18, 9B 16, RT 12,
L5 32, L5S1 32, L5S2 36, L5S3 32, L5S4 40, D0 8, 9C 16, PT 24, 9CF 36, PX 16, MV 16, PP 16, RF 16. *How counted:* the starts each batch read says it
counted. Voided or FAST sittings, store builds and proof starts, C's extra waits probe (start 29), and Vampinity's
off-base runs are left out. All 27 of the roadmap's phase 4 items are done: lane 6 closed 14 Dec; 5v/5p and RF 15 Dec; this
write-up is the 27th.

## 2. The verdicts, batch by batch

| batch (date) | lines tested | verdict | size | evidence | base |
|---|---|---|---|---|---|
| A (22-23 Nov) | load hold (2), heap hold at load (3), drain (3), each out | drain **moved**; the other two quiet | room at the black lower, p 0.0016 | A, #43 | T186 + control env, handheld (before base_check) |
| AS (24 Nov) | drain at area, out alone | **moved** | 983-1,094 v 1,140-1,360 MiB at the black, p 0.0020 | AS, #47 | same |
| B (25 Nov) | reserve floor, reserved tables, DMA scratch | all quiet | lowest p 0.021 | B, #48 | same |
| C (25 Nov) | table reserve, scratch release, keep arenas, report thread | table reserve **moved once**; others quiet (report thread later corrected) | 1,244-1,331 v 1,056-1,270 MiB, p 0.0011 | C, #49 | same |
| CR (27 Nov) | table reserve again | **not repeated** (p 0.0545): a hold, kept on | none | CR, #51 | same |
| L7 (25-29 Nov) | JIT set (6), preload all pipelines, reserve 256, IR free | JIT set and reserve 256 **moved**; two quiet | walk 18.09 v 19.17 fps (-1.1), p 0.0005; room at the black median 1,005 v 1,204 MiB (about -200), p 0.0038 | L7, #52 | same |
| L4 + L4B (29-30 Nov) | lane 4's two mixes, 84 starts | placement **moved** in both; unpacked-file cache cap **moved**; DYNAMIC_FPS a hold; 5 units quiet twice; 5 mix moves left open | walk -1.3 and -1.4 fps (p 0.0005); cap: 1,008 v 1,216 MiB with it out (p 0.0005) | L4/L4B, #54 | same |
| L4S (30 Nov-1 Dec) | 8 lane 4 singles | placement, DISPATCH_BITS, STALE_TARGETS **moved**; 5 quiet | walk 17.7 v 19.0 fps; under 16 MiB 50 v 22 s; 1,014 v 1,192 MiB | L4S, #55 | same |
| L7W (1-2 Dec) | the JIT set's six lines, each out | JIT_TABLE **moved**; FREE_MOVES retries only; 4 quiet | walk 18.10 v 19.09 fps (about 1.0 of the set's 1.1), p 0.0007 | L7W, #57 | same |
| L4P (2 Dec) | 6 lane 4 partner units (9 lines) | all quiet (2 lines never exercised) | lowest p 0.040 | L4P, #58 | same |
| L6 (3 Dec) | kernel resource cap | quiet; never exercised on the route | lowest p 0.27 | L6, #59 | same |
| DG (3-4 Dec) | D's guest-write wait (G), from the clean seed | **not repeated here**; the waits it shortens were rarely made | load p 0.61 | DG, #63 | same |
| I1 (4 Dec) | three log-only instruments, added | pair probe no cost seen; list-wait stats and GPU pass timing cost fps | about -0.6 and -0.7 fps | I1, #64 | same |
| 9B (4 Dec) | 38 quiet same-store lines out together; TRUST_COPY alone | both quiet on the six, **but** the report thread's stall found after the black | about 215 ms frame per window | 9B, #80 | same |
| RT (5 Dec) | memory report thread, out alone | **moved (confirmed)** | window worst 214.8-223.7 v 93.0-96.1 ms, p 0.0020 | RT, #88 | same |
| L5 (7 Dec) | lane 5's m mix (6) and r mix (5), against a store control s | m **moved** on 5 of 7; r **moved** a little; s quiet | m: every one at p 0.0020; r: walk about -0.3 fps (p 0.0061) | L5, #90 | T186 + control env, own stores (before base_check) |
| L5S1-4 (9-12 Dec) | lane 5's 11 lines, each out, on its own store | m5 lazy present and r5 pipeline workers **moved**; 9 quiet (r1 near) | see section 3 | L5S1-4, #102, #104, #107, #108; SWITCHES.md #110 | control's base (base_check 32/32, 36/36, 32/32, 40/40) |
| D0 (8 Dec) | 8 docked controls, no arm | docked base set: completes 8 of 8 | refusals median 55.5 docked v 4.5 handheld; load 52.7 v 20.3 s | D0, #94 | T186 + control env, docked |
| 9C (8 Dec) | 25 quiet memory lines out together, docked | **moved** the walk only; memory quiet | walk 18.33 v 18.76 fps (-0.43), p 0.0002 | 9C, #95 | same, docked |
| 9CF (13 Dec) | 9C's 25 split into six families, docked | all six quiet alone; the move is spread | JIT and kernel: +2.4 ms guest CPU a frame (p 0.0007, reported), walk -0.28 (p 0.073) | 9CF, #113 | control's base (base_check 36 of 36), docked |
| PT (13 Dec) | park wait added; TEX_SHARE added | park wait **moved better**; TEX_SHARE quiet | walk 22.57 v 19.29 fps (+17%), p 0.0002; window worst 71.5-73 v 92.2-97 ms | PT, #111 | control's base (base_check 24 of 24) |
| MX proofs (13-14 Dec) | 6a: ten picture lines out, store `mx-a` | **no arm**: the GPU is lost, 2 of 2 proof starts | VK_ERROR_DEVICE_LOST at eboot+0xb9e55 (GPUBack), 83-84 s in | run160-mx-a-proof (docked), run161-mx-a-proof2 (handheld); `BATCH-PX-RULES.md` amendment; not a frozen read | T186 + control env on `mx-a` |
| PX (14-15 Dec) | 5v, the upscale network (5 lines) out, store `mx-v` | quiet; picture the same (by hand) | lowest p 0.239 (refusals) | PX, #116 (approved) | control's base (base_check 16 of 16; capture 2 of 2) |
| MV (14 Dec) | 6b, the two AV1 movie lines out, store `mx-b`, opening movie | **moved, small**; kept as a pair | movie 2 decodes 59.79-59.84 v 59.89-59.92 fps, 22-34 v 13-18 late (both p 0.0005): about 10 frames of 9,240 | MV, #116 (approved) | control's base (base_check 16 of 16) |
| PP (15 Dec) | 5p, the pointer lines (3) out, store `mx-p`, gate route | quiet; picture the same (by hand) | lowest p 0.032 (room at the black, about +130 MiB out on average) | PP, #117 | control's base (base_check 16 of 16; capture 2 of 2) |
| RF (15 Dec) | waveydude's refusal fit + 2 spares (W-40 v2), added, on a186-gbb4 and its store `rf` | **moved better** on refusals; six quiet | refusals 0-0 v 5-21, p 0.0002; failed images 0 v 0-7 | RF, #118 | control's base with a186-gbb4 allowed (base_check 16 of 16) |

## 3. Lines that carry something (keep on)

Most of these moved when taken out (or added), and most stay on in the control: park wait and the fit are not in it, 6a had no arm, and the holds did not settle. The play settings change only through
Vampinity.

- **Speed**
  - **Thread placement** (`PS5_PIN`, `PS5_PLACE`): about **1.3-1.4 fps** on the field walk. L4 -1.3, L4B -1.4, L4S
    17.7 v 19.0 (#54, #55).
  - **The JIT set**: about **1.1 fps** (L7, #52). Of that, **the direct page table (with page reuse, which taking it out also stops) carries about 1.0 fps**
    (`JIT_TABLE`; L7W 18.10 v 19.09, #57; the read can't pin down the table's own share).
  - **Docked, the 25 quiet memory lines together**: **-0.43 fps** with them out (9C, #95). No family carries it alone
    (9CF). JIT and kernel carries the CPU side: **+2.4 ms guest CPU a frame** (p 0.0007, reported, not tested).
- **Memory at the black**
  - **Reserve 256** (`NX2_CRAM_RESERVE_MIB`): about **200 MiB** of room (median 1,005 v 1,204, L7, #52).
  - **The unpacked-file cache cap** (`NUP_CACHE_MIB=32`): about **200 MiB** (1,008 v 1,216 with it out, L4 v, #54).
    It was one unit inside a mix sitting and was never repeated alone. The after-field close (13 Dec) carries it as a
    lead, "not settled". Its direction in SWITCHES.md was corrected in #114: the cap holds the room, it doesn't cost it.
  - **Drain at area** (with the pressure drain family): 983-1,094 v 1,140-1,360 MiB (AS, #47).
  - **Stale targets** (`UP_STALE_TARGETS`): about **180 MiB** (1,014 v 1,192, L4S, #55).
  - **JIT dispatch bits**: time under 16 MiB about doubles with it out (50 v 22 s, L4S, #55).
  - **Lane 5's m5, lazy present** (`PS5_LAZY_PRESENT`): out, 48-116 v 14-32 s under 16 MiB and loads of 28.6-33.3 v
    18.4-27.2 s (both p 0.0020). Its move is the whole of the m mix's (L5S2, #104).
  - **Lane 5's r5, pipeline workers** (`NX2_PIPELINE_WORKERS`): out, refusals 10-41 v 1-15 (p 0.0081), worst frame
    after the black 2.1-10.2 v 1.2-3.5 s (p 0.0040), load 21-32 v 18.2-23.2 s (p 0.0061). The walk didn't move (L5S4,
    #108).
- **Smoothness after the black**
  - **The memory report thread**: out, a frame of about **215 ms** in every 5 s window after the black (173 of 173
    windows over 150 ms, against 5 of 350). Play there runs about 0.5 fps slower (RT, #88; found in 9B, #80).
- **Added, not in the control**
  - **Park wait** (`UP_L1639_PARK_WAIT`): **walk +3.3 fps (+17%)**, 22.57 v 19.29 (p 0.0002). The after-black window
    worst falls to 71.5-73 from 92.2-97 ms. Nothing was worse and nothing crashed (PT, #111). It is a candidate, not
    adopted. Two checks come before any play change: the picture, and docked play.
  - **waveydude's refusal fit + 2 spares** (`UP_PACK_REFUSAL_FIT`, `UP_PACK_SPARE_BLOCKS=2`), on a186-gbb4 only:
    **graphics refusals 0-0 v 5-21** (p 0.0002), failed images 0 v 0-7. The other six quiet; nothing crashed (RF, #118). A v2
    candidate, not adopted. Before any play change: docked play, and a port check that T213/T215 carry the same v2.
- **Movies**
  - **6b, the two AV1 movie lines** (`NX2_AV1_THREADS=8`, `NX2_AV1_FRAME_DELAY=4`): out, movie 2 decodes 59.79-59.84 v
    59.89-59.92 fps and drops 22-34 v 13-18 frames late (both p 0.0005). Small: about 10 frames of 9,240. Kept on as a
    pair; the line-by-line split runs after phase 4 (MV, #116).
- **Picture lines**
  - **6a, the ten picture lines: keep on (out, the GPU is lost).** This rests on two proof starts, not a frozen read.
    Which line carries it is not known.
- **Holds** (kept on; moved once or blocked the route; not settled)
  - **Table reserve**: moved in C, not repeated in CR.
  - **DYNAMIC_FPS**: with it out the route stalls at the walk's first point, 4 of 4 (L4B h).
  - **FREE_MOVES**: refusals moved, memory didn't, so "retries moved" (L7W).
  - **RESNAPSHOT (r1)**: quiet, but just above the bar: walk p 0.0101, room p 0.0121, both worse with it out (L5S3,
    #107).

## 4. Quiet lines

Before #118, SWITCHES.md had **68 rows** that start with "Phase 4:" (57 added by #85, 11 by #110). Counted from those rows:
**51 quiet** (no change seen, no harm seen, not exercised, or explained without a start), **16 moved or held** (section 3),
and **1 not repeated** (the guest-write wait, DG). The quiet ones by batch:

- A: 5 (load hold 2, heap hold at load 3)
- B: 3
- C: 2 (scratch release, keep arenas)
- L7: 2 (preload all pipelines, IR free)
- L7W: 4
- L4/L4B: 6 (5 units quiet in both mixes, plus TRANSCODE_WAIT)
- L4S: 5
- L4P: 9 lines in 6 units (the two keep-boot-pipelines lines were never exercised)
- L6: 1 (the cap was never exercised)
- 9B: 5 (TRUST_COPY, plus 4 explained without a start)
- Lane 5: 9 (r1 near the bar)

Also quiet, but not counted in those 68: **5v, the upscale network's 5 lines** together, picture the same (PX, #116).
**5p, the 3 pointer lines** together, on the gate route, picture the same; room at the black was the nearest (p 0.032,
about 130 MiB more on average with the 128 MiB pool out) (PP, #117). Both stay on as mixes; #118 adds their rows (and 6b's, 6a's and the refusal fit's: 22 in all). **TEX_SHARE**, added (PT), stays off. **The 25 memory lines docked**, each family
alone (9CF). Together those 25 do carry the 0.43 fps above.

**9B's check of the quiet set:** 37 of the 38 same-store quiet lines are quiet even with all of them out at once. The
38th, the report thread, is not.

## 5. Moved elsewhere

- **The wall's fragmentation** goes to **phase 6, S1**. The room still drops to near 0 at the load with every line on;
  what's left is broken up, not used up. That is a measurement question for a186-gbb5's clocked maps (after-field close,
  13 Dec).
- **Shader stalls** go to **phase 6** (register F3). A store built complete at the title still builds about 96% of the
  shaders (317 starts). **The firmware question** goes to a 12.40 console, which is Vampinity's (our shader read, 13
  Dec).
- **Batch IN** (the a186-gbb5 instruments) moves to **phase 6** (13 Dec).
- **Batch D, the waits**, was waveydude's run on the 9.40 (#53). Our DG (#63) on the control did not repeat G.
- **Lane 7:** 17 lines accepted on their old verdicts. 7 picture lines went to 6a and 1 line (`WAIT_RECLAIM`) to the
  waits probe (lane 7's decisions, 25 Nov).
- **Long play** questions go to lane 6c and phase 6: the kernel resource cap, the no-upload store, and wear (about
  190-490 MiB a session).
- **Park wait's picture and docked checks** happen before any play change, through Vampinity. waveydude's #112 (park wait
  docked, firmware 9.40, 8 v 8) is approved on GitHub, not merged. It passes our base check 17
  of 17. We have not read it.
- **Captures** (no capture card): PX's and PP's picture checks were done by hand on 15 Dec (both the same picture; videos
  local). Park wait's 4 capture starts stay parked for a free morning window. The Remote Play capture route is pinned for phase 6 (14 Dec).
- **Vampinity's phase 4 runs since 3 Dec** (8d park wait, lane 6, 6b) ran off base (T191bsqW + v4.0d). They are not
  counted. PT redid park wait; MV redoes 6b.

## 6. The last four batches (14-15 Dec)

The rule is the same for all four: two-sided permutation, moved at p < 0.01. PX, PP and MV are 4 arm starts against 12 of
the store control s (smallest p about 0.0005, 1 in 1,820). RF is 8 against 8.

**PX: 5v, the upscale network (5 lines) out on store `mx-v`, against s. 16 starts, Mon 14.** 6a has no arm.
- Rule (`BATCH-PX-RULES.md`, frozen 14 Dec 12:03 UTC): "**Moved:** p < 0.01 on any of the seven, or a crash in the arm
  when no s start crashed."
- If moved: "The mix is split line by line". If quiet: "the picture check below decides the rest".
- Result: **quiet on the numbers** (base_check 16 of 16, all 12 s starts count).
  No number near p < 0.01 (smallest 0.239, refusals); no crash.
- **The picture check by hand, Tue 05:00-07:00** (v against s, the opening field stretch): **same** (`cap-px`, base_check
  2 of 2; matched frames the same, edge sharpness 11.12 v 11.15).
  - Same picture: "quiet in the mix (PX), picture unchanged on the field route".
  - Different picture: the group "does picture work on this route. It stays on."

**PP: 5p, the pointer lines (3) out on store `mx-p`, on the gate route from the gate save. 16 starts.** Six numbers; no
walk on this route.
- Rule (`BATCH-PP-RULES.md`; frozen 15 Dec 11:47 UTC, 21d219c14917): "**Moved:** p < 0.01 on any of the six, or a crash in p when no s
  start crashed."
- "A gate stop in p" means it "changes what's on screen".
- Result: **quiet on the numbers** (base_check 16 of 16, all 12 s starts count;
  all 16 script done, no crash, no gate stop). No refusals on either side. The nearest is room at the black: p 1,853-1,983
  MiB v s 1,618-1,946 (p 0.032), about 130 MiB more on average (1,931 against 1,798) with the 128 MiB pool out. Not a move by the rule; the one to
  watch if 5p is ever split. Load 9.9-10.6 v 9.3-11.5 s (p 0.40); worst after the black 918-963 v 912-1,313 ms (p 0.20).
- Picture check (the minimap first, `cap-pp`, Tue 12:42-13:04): **same** (base_check 2 of 2; the town minimap's arrow
  drawn in p; matched frames compression-level; sharpness 15.32 v 15.18). "Quiet in the mix (PP), picture unchanged on
  the gate route". All three lines stay on. Doesn't show the field minimap's arrow, which this route never steers by.

**MV: 6b, the two AV1 movie lines out on store `mx-b`, on the movie route. 16 starts.**
- Rule (`BATCH-MV-RULES.md`; frozen on 14 Dec, 3a1bd8cad4d6): "**Moved:** p < 0.01 on any of the three, or a crash in b when no s
  start crashed."
- The three numbers are movie 2's decode fps, its late-dropped frames, and the worst 5 s frame line. "The size is named
  beside the p: a few frames in 9,240 is small, whatever its p."
- Result: **moved, small** (16 of 16 on base, no crash). With the lines out, movie 2 decodes 59.79-59.84 v 59.89-59.92
  fps and drops 22-34 v 13-18 frames late (both p 0.0005); the worst line is quiet (p 0.71). About 10 frames of ~9,240.
  Both lines stay on, kept as a pair; the line-by-line split the rule calls for runs after phase 4 (our call, 14 Dec).

**RF: waveydude's refusal fit (W-40 v2, #44) added, on a186-gbb4. 8 v 8, Tue 15.**
- Rule (`BATCH-RF-RULES.md`; frozen 15 Dec 23:34 UTC, c113136e4712): "**Moved:** p < 0.01 on any of the seven."
  - BETTER: "the RF row closes 'gains, on a186-gbb4'".
  - WITH A COST: the row closes "gains with a cost".
  - WORSE: "not a candidate as it stands".
  - Quiet: "no change seen on this route".
- This is the one named base exception: base_check allows a186-gbb4's version line, and nothing else. Its results never
  pool with the control's.
- The store `rf`, built and proved the same day: 80,770 records, two proof starts (fit off, fit on) both booted it
  reused with 0 left (proved before the freeze).
- Result: **moved better** (base_check 16 of 16 with the a186-gbb4 allow line;
  all 16 script done, no crash, all 8 controls eligible). Graphics refusals 0-0 with the fit v 5-21 (p 0.0002); distinct
  failed images 0 v 0-7 (p 0.0014, reported), so memory moved, not only retries. The other six quiet; load lower with
  the fit (10.5-22.7 v 17.8-26.4 s) but p 0.017, not a move.
  - What the zero is: the driver still refuses first requests (214 fit packs in the 8 starts), and every pack freed what
    was asked (`stop=target_reached`), so the image got its memory. The controls' 64 MiB pack sometimes freed nothing
    and the image was refused. Images that got memory, not log lines that went missing.
  - Expected but **not seen**: fewer or shorter stalls after the black (p 0.12; the batch's worst, 4,504 ms, was a fit
    start).
  - By the rule: "the RF row closes 'gains, on a186-gbb4'"; it goes to Vampinity as a v2 candidate with the runs and the
    read. Before any play change: docked play, and a port check that T213/T215 carry the same v2.

**Roadmap:** item 18 (lane 6) closed 14 Dec on MV and the 6a proofs; item 26 (5v/5p) closed 15 Dec on PX and PP;
item 11 (RF) closed 15 Dec. Item 3 closes with this write-up. **Phase 4: 27 of 27.**

## 7. What phase 4 does not speak for

- **One route, one moment.** Nearly every number comes from the gate load on the field route and a few minutes after
  it. Other areas, indoor and door loads, and later areas are not covered. PP's gate route and MV's movie route add one
  window each.
- **Handheld, mostly.** Only D0, 9C and 9CF ran docked. Placement, the JIT set, lane 5 and park wait have no docked read
  of ours. Docked starts have far more refusals and longer loads than handheld (D0).
- **One firmware.** Everything is on 13.60. 12.40 and 9.40 are not ours to speak for. 12.40 is where the shader stall
  goes away.
- **Long play.** Each start is about 7-8 minutes. Memory wears down over a session, and lines like the kernel cap never
  acted.
- **The picture.** No capture card. No line's picture effect has been read, except PX's and PP's checks by hand (one s
  and one arm start each, the same picture; PP's covers the town minimap, not the field's). 6a's "keep on" says the game loses the GPU, not what the lines draw.
- **Small effects.** 4 starts against 8-16 can't see a line alone under about 0.3 fps. "Quiet" means "not seen at this
  size". With two arms, about one batch in ten shows a false move.
- **Five lane 4 mix moves** (L4 q, L4 s, L4B d, e, g) are still unowned. 9B showed they aren't pairs of quiet lines. They
  are false moves, or need a moved unit, and phase 4 can't tell which.
- **The base check reaches back only to L5S1.** Batches A to L5 (22 Nov-7 Dec) ran on alpha T186 with the control env,
  as their reads say, before base_check existed. No record shows base_check run over them.
- **RF speaks for a186-gbb4, not the alpha eboot,** on this route, handheld. The town route where the fit was first
  measured, docked play and long play are not covered.
- **Nothing here changes the play settings.** "Keep on" and "quiet" explain the control. Changes go through Vampinity.

---
*Sources:* the batch reads `docs/GrowingBlackBeans/batch-*-read-*.md` and their frozen rules in
`docs/GrowingBlackBeans/batch-*-rules/` (RF's in #118); `docs/Vampinity/SWITCHES.md` (at #114; #118 adds 22 rows);
the run folders in `runs/GrowingBlackBeans/`.

**Correction to the MV read (#116), from Vampinity's review:** movie 1's "600 against 1,200" are the last frames the
decoder logged (it logs frame 1, then every 600), not frame counts. Nothing here uses movie 1.
