# runM19CF-21-H3, batch 9CF start 21 of 36: h: the load and heap holds family alone (EDEN_UP_LOAD_HOLD, _LOAD_HOLD_FREE_MIB, _HEAP_HOLD_AT_LOAD, _HEAP_HOLD_REFILL_MIB, _HEAP_HOLD_SPARE_MIB) removed (2026-12-13)

- Batch 9CF, 9C's 25 memory lines split by family, each family off alone, docked (h, v, e, p, t, j) (alpha T186 01.219.028, base PS5 13.60, docked 1x, warm field route c4fada64155f, rules ea090ce78f2d in docs/GrowingBlackBeans/batch-9cf-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), two plans in one sitting (13 Dec: start 1 alone to check the docked boot, 13:07; then 2-36, 13:34-20:00), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-9cf-read-2026-12-13.md.
- Boot warm: 80,770 known, 3 records read (3 own), Total Pipeline Count 4; settings as written. Script done; the app closed cleanly.
- Field state normal (state-check: median ring words a frame 90-140 s 137k).
- Whole-cache restore before this start: copy ws2 (made 2026-11-25 06:57:21), 27 files, 2.1 GiB, 173 s, at 2026-12-13 17:02:25 (the runner's clock); read back 26 + 13 files; user-cache digest 07472daf4d3a, cache digest 48d0fe46e312 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- Graphics refusals to script_end 19; largest block at the black 1,172 MiB; 78 s under 16 MiB; worst frame after the black 13,034 ms; load 40.9 s; field walk 18.62 fps; distinct failed shapes 2.
