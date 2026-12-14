# runM1PT-20-C14, batch PT start 20 of 24: control (2026-12-13)

- Batch PT, park wait and TEX_SHARE, each added alone to the control (p, t) (alpha T186 01.219.028, base PS5 13.60, handheld 1x, warm field route c4fada64155f, rules 7e79a449601f in docs/GrowingBlackBeans/batch-pt-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), one sitting (13 Dec, 07:58-12:30), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-pt-read-2026-12-13.md.
- Boot warm: 80,770 known, 3 records read (3 own), Total Pipeline Count 4; settings as written. Script done; the log was cut during the close, after every window (counts: amendment 2).
- Field state normal (state-check: median ring words a frame 90-140 s 136k).
- Whole-cache restore before this start: copy ws2 (made 2026-11-25 06:57:21), 27 files, 2.1 GiB, 171 s, at 2026-12-13 11:29:43 (the runner's clock); read back 26 + 13 files; user-cache digest 07472daf4d3a, cache digest 48d0fe46e312 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- Graphics refusals to script_end 4; largest block at the black 1,281 MiB; 34 s under 16 MiB; worst frame after the black 1,508 ms; load 18.1 s; field walk 19.35 fps; distinct failed shapes 0.
