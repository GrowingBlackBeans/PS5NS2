# runM1MV-11-B3, batch MV start 11 of 16: b: the two AV1 movie lines (EDEN_NX2_AV1_THREADS=8, EDEN_NX2_AV1_FRAME_DELAY=4) removed, on their own store mx-b (2026-12-14)

- Batch MV, the 6b AV1 movie lines out on their own store mx-b (b), against the store control s on l5-s, on the opening movie (alpha T186 01.219.028, base PS5 13.60, handheld 1x, the opening movie from the baseline save (movie-6b.txt, a754868b6894), rules 3a1bd8cad4d6 in docs/GrowingBlackBeans/batch-mv-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), one sitting (14 Dec, 20:10-~22:10), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-mv-read-2026-12-14.md.
- Boot from its own store mx-b: prep_0de05577 reused, 80,770 known, 0 left, 1 record read (1 own), Total Pipeline Count 1, as its proof start; settings as written. Script done; the app closed cleanly.
- The opening movie, not the field: no field state check.
- Whole-cache restore before this start: copy mx-b (made 2026-12-14 18:48:49), 23 files, 2.0 GiB, 161 s, at 2026-12-14 21:29:28 (the runner's clock); read back 19 + 13 files; user-cache digest ab0b5bcf1fd2, cache digest 46e78f3e2dd7 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- Movie 2: decode 59.82 fps, 26 late dropped (whole stream; 23 in the body), worst 5 s frame line 39.4 ms. Movie 1 (the first-load clip, reported only): 600 frames, 56.61 fps, 36 late.
