# runM19CF-23-V3, batch 9CF start 23 of 36: v: the reserves family alone (EDEN_GUEST_RESERVE_FLOOR, EDEN_UP_RESERVE_TABLES, EDEN_UP_DMA_SCRATCH_MIB) removed (2026-12-13)

- Batch 9CF, 9C's 25 memory lines split by family, each family off alone, docked (h, v, e, p, t, j) (alpha T186 01.219.028, base PS5 13.60, docked 1x, warm field route c4fada64155f, rules ea090ce78f2d in docs/GrowingBlackBeans/batch-9cf-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), two plans in one sitting (13 Dec: start 1 alone to check the docked boot, 13:07; then 2-36, 13:34-20:00), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-9cf-read-2026-12-13.md.
- Boot warm: 80,770 known, 3 records read (3 own), Total Pipeline Count 4; settings as written. Script done; the app closed cleanly.
- Field state normal (state-check: median ring words a frame 90-140 s 135k).
- Whole-cache restore before this start: copy ws2 (made 2026-11-25 06:57:21), 27 files, 2.1 GiB, 174 s, at 2026-12-13 17:24:24 (the runner's clock); read back 26 + 13 files; user-cache digest 07472daf4d3a, cache digest 48d0fe46e312 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- Graphics refusals to script_end 52; largest block at the black 1,235 MiB; 258 s under 16 MiB; worst frame after the black 5,727 ms; load 36.2 s; field walk 18.59 fps; distinct failed shapes 9.
