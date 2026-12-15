# runM19CF-32-E4, batch 9CF start 32 of 36: e: the heap family alone (EDEN_AREA_CHANGE_SCRATCH_RELEASE, EDEN_HEAP_KEEP_ARENAS) removed (2026-12-13)

- Batch 9CF, 9C's 25 memory lines split by family, each family off alone, docked (h, v, e, p, t, j) (alpha T186 01.219.028, base PS5 13.60, docked 1x, warm field route c4fada64155f, rules ea090ce78f2d in docs/GrowingBlackBeans/batch-9cf-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), two plans in one sitting (13 Dec: start 1 alone to check the docked boot, 13:07; then 2-36, 13:34-20:00), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-9cf-read-2026-12-13.md.
- Boot warm: 80,770 known, 3 records read (3 own), Total Pipeline Count 4; settings as written. Script done; the log was cut at the close (the scorer reads end_kind log_cut); every window closes before the cut, so the numbers are complete.
- Field state normal (state-check: median ring words a frame 90-140 s 137k).
- Whole-cache restore before this start: copy ws2 (made 2026-11-25 06:57:21), 27 files, 2.1 GiB, 173 s, at 2026-12-13 19:02:05 (the runner's clock); read back 26 + 13 files; user-cache digest 07472daf4d3a, cache digest 48d0fe46e312 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- Graphics refusals to script_end 110; largest block at the black 1,050 MiB; 224 s under 16 MiB; worst frame after the black 13,302 ms; load 55.3 s; field walk 18.43 fps; distinct failed shapes 13.
