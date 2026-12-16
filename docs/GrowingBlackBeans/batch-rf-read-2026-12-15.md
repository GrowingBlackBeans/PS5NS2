# Batch RF: waveydude's refusal fit on a186-gbb4, read (15 Dec 2026)

**Found:** the fit **moved better** on graphics refusals: 0 in all 8 fit starts against 5-21 in the 8 controls
(p 0.0002). The other six numbers were quiet. No start crashed. Distinct failed images went from 0-7 to 0 as well, so
this is memory moved, not only retries.

**So:** by the frozen rules the RF row closes "gains, on a186-gbb4". It goes to Vampinity as a v2 candidate with these
runs and this read. Before any change to play: docked play, and a check that T213/T215 carry the same v2.

**Batch:** RF, rules `batch-rf-rules/BATCH-RF-RULES.md` (`c113136e4712`, frozen 15 Dec 23:34 UTC, before any start). 16 starts in
one sitting on the runner (Vampinity's PR 38 at 31ace18), 18:45-~21:40 on 15 Dec (UTC-5, so 23:45-~02:40 UTC, after the freeze), in the order
`C f f C f C C f | C f f C f C C f`. f adds `EDEN_UP_PACK_REFUSAL_FIT=1` and `EDEN_UP_PACK_SPARE_BLOCKS=2` (one unit).
**Where:** a186-gbb4 (01.219.930: the alpha T186's source plus waveydude's port of W-40, PR #44, off unless set), base PS5
13.60, handheld 1x, warm field route (`field-to-past-field.txt`, c4fada64155f). Both sides restored the same title-built
store `rf` before every start.

## The store and the sitting
- **The store `rf`:** built at the title the same day in two starts (39,247 then 41,523 pipelines, "0 left ... all
  done"; 80,770 records, 755 MiB). Two proof starts on the field route, fit off and fit on, both booted it reused
  (`prep_b7b2dd9e`, 80,770 known, 0 left) and completed. These four starts are not packed: they build and prove the
  store, they aren't counted.
- **16 of 16 back,** every one `script done`. None FAST, no crashes.
- **8 of 8 controls eligible.** C2's log was cut at the close, after the window, so the scorer marks it not eligible;
  it counts (amendment 2, as in RT and PT).
- **Base check (MEASURING §1a): 16 of 16 on the control's base,** with a186-gbb4 named as an allowed test build (the
  only allowance; f as the control base plus its two lines).
- **Proof the arm took:** heap.log's echo of the fit's line in every f start and in no control;
  `EDEN_UP_PACK_SPARE_BLOCKS target=2 held=2` in every f start, held 0 in every control.

## The fit, against the 8 controls

| number | f (8) | C (8) | p-value |
|---|---|---|---|
| graphics refusals | 0-0 | 5-21 | **0.0002** |
| room at the black, MiB | 1,048-1,261 | 1,070-1,283 | 0.539 |
| seconds under 16 MiB | 18-60 | 14-54 | 0.860 |
| worst frame after the black, ms | 1,071-4,504 | 1,273-4,390 | 0.122 |
| load, s | 10.5-22.7 | 17.8-26.4 | 0.017 |
| field walk fps | 18.63-19.31 | 18.70-19.37 | 0.911 |
| after-black window worst, ms | 93.1-96.2 | 93.9-95.0 | 0.455 |

Reported, not tested: distinct failed images 0-0 against 0-7 (p 0.0014); after the black about 14.1 fps and about
37 ms of back work a frame on both; GPU bad_alloc 0 everywhere. Load was lower with the fit but not under 0.01, so it
isn't called.

## What the zero means
The driver still refuses first requests in the fit starts: 14-40 `EDEN_UP_PACK_REFUSAL_FIT source=radv` lines a start,
214 in all. Every one ended `stop=target_reached`: the fit packed what was asked (typically 8 MiB asked, 8-9 MiB freed;
a median of about 36 ms, the middle half 21-57 ms, up to 278 ms) and the image got its memory. In 6 of the 214 the driver
still said no memory after the fit's pack and a second 64 MiB pack followed before the image got it. In the controls the old pack-on-refusal asks for 64 MiB, sometimes frees
nothing, and the image is refused (`EDEN_GRAPHICS_MEMORY ... found no memory`). So "0 refusals" counts images that got
memory, not log lines that went missing. That is what the rules expected: the fit changes what each refusal packs, not
whether the driver refuses.

## Against what was written before start 1
- **Long stalls after the black, expected fewer or shorter: not seen.** Quiet (p 0.12); the batch's worst start (4,504 ms)
  was a fit start.
- Refusals, no direction predicted: down to zero (above). The walk: quiet, as expected. Crashes: none, as expected.
- The build alone (reported, never gated): the controls' walk (18.70-19.37 fps) and load (median about 21.6 s) are inside
  the alpha's field-route spread (quartiles 18.85-19.29 fps, median 21.0 s).

## What this can and can't see
The gate load on this route, handheld 1x, warm from a title-built store, on a186-gbb4, through the field walk and the
minutes after the black. Not the town route where the fit was first measured, docked or long play, another firmware,
the picture, or the alpha eboot alone: a result here is the alpha's code plus the fit. The false-move rate of 8 against 8
isn't measured (4 against 8 was 4.8%); p 0.0002 is far below either.

Each run folder is in `runs/GrowingBlackBeans/2026-12-15-runM1RF-*` with its NOTE.md.
