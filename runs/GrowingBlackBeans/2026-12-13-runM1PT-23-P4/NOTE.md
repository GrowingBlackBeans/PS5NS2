# runM1PT-23-P4, batch PT start 23 of 24: p: park wait on, EDEN_UP_L1639_PARK_WAIT=1 added (2026-12-13)

- Batch PT, park wait and TEX_SHARE, each added alone to the control (p, t) (alpha T186 01.219.028, base PS5 13.60, handheld 1x, warm field route c4fada64155f, rules 7e79a449601f in docs/GrowingBlackBeans/batch-pt-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), one sitting (13 Dec, 07:58-12:30), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-pt-read-2026-12-13.md.
- Boot warm: 80,770 known, 3 records read (3 own), Total Pipeline Count 4; settings as written. Script done; the app closed cleanly.
- Field state normal (state-check: median ring words a frame 90-140 s 134k).
- Whole-cache restore before this start: copy ws2 (made 2026-11-25 06:57:21), 27 files, 2.1 GiB, 172 s, at 2026-12-13 12:02:08 (the runner's clock); read back 26 + 13 files; user-cache digest 07472daf4d3a, cache digest 48d0fe46e312 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- Graphics refusals to script_end 13; largest block at the black 1,245 MiB; 28 s under 16 MiB; worst frame after the black 2,201 ms; load 20.7 s; field walk 22.57 fps; distinct failed shapes 5.
