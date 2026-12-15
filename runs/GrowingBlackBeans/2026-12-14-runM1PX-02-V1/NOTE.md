# runM1PX-02-V1, batch PX start 2 of 16: v: the upscale network's 5 lines (EDEN_NX2_TENSOR, _TENSOR_ONLY, _TENSOR_BACKGROUND, _NET_BARRIER, _UPSCALE_SAME_SIZE) removed, on their own store mx-v (2026-12-14)

- Batch PX, the 5v upscale network's 5 lines out on its own store mx-v (v), against the store control s on l5-s (alpha T186 01.219.028, base PS5 13.60, handheld 1x, warm field route c4fada64155f, rules 8995122fa7a2 in docs/GrowingBlackBeans/batch-px-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), one sitting (14 Dec, 07:09-~10:09), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-px-read-2026-12-14.md.
- Boot from its own store mx-v: prep_54c67d3a reused, 80,824 known, 0 left, 1 record read (1 own), Total Pipeline Count 1, as its proof start; settings as written. Script done; the log was cut at the close (the scorer reads end_kind log_cut); every window closes before the cut, so the numbers are complete.
- Field state normal (state-check: median ring words a frame 90-140 s 134k).
- Whole-cache restore before this start: copy mx-v (made 2026-12-14 02:12:40), 23 files, 2.0 GiB, 160 s, at 2026-12-14 07:25:49 (the runner's clock); read back 19 + 13 files; user-cache digest 44303e4cff82, cache digest 162ae5246f52 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- Graphics refusals to script_end 8; largest block at the black 1,038 MiB; 18 s under 16 MiB; worst frame after the black 5,684 ms; load 31.1 s; field walk 18.95 fps; distinct failed shapes 2.
