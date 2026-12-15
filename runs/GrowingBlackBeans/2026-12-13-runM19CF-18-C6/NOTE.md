# runM19CF-18-C6, batch 9CF start 18 of 36: control (2026-12-13)

- Batch 9CF, 9C's 25 memory lines split by family, each family off alone, docked (h, v, e, p, t, j) (alpha T186 01.219.028, base PS5 13.60, docked 1x, warm field route c4fada64155f, rules ea090ce78f2d in docs/GrowingBlackBeans/batch-9cf-rules/). Run on the runner (Vampinity's PR 38 at 31ace18), two plans in one sitting (13 Dec: start 1 alone to check the docked boot, 13:07; then 2-36, 13:34-20:00), with the whole cache restored before every start. The read is in docs/GrowingBlackBeans/batch-9cf-read-2026-12-13.md.
- Boot warm: 80,770 known, 3 records read (3 own), Total Pipeline Count 4; settings as written. The script stopped when the WAIT at the gate timed out: EDEN_TEST wait_timeout line=92 at 172.2 s, the field minimap never gone in 60 looks, so the push over the bridge missed the gate and the load never began. The walk's steering had met all its points (lines 57, 70, 75). The game was still running (about 27 fps at the end); no crash, no hang. By the rules this control doesn't count; 11 eligible controls remain (10 needed), and it wasn't rerun.
- Field state normal (state-check: median ring words a frame 90-140 s 136k).
- Whole-cache restore before this start: copy ws2 (made 2026-11-25 06:57:21), 27 files, 2.1 GiB, 174 s, at 2026-12-13 16:33:59 (the runner's clock); read back 26 + 13 files; user-cache digest 07472daf4d3a, cache digest 48d0fe46e312 (the same in every start from this copy).
- VMA dumps left on the console: 0.
- No numbers: the route missed the gate.
