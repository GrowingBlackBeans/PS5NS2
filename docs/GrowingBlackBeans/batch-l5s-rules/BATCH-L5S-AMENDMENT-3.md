# Batch L5S, amendment 3: r2, r3, r4, r5 in one sitting (written 2026-12-11, before sitting 4)

FROZEN: 2026-12-12 09:40 UTC (12 Dec), on the user's OK, before L5S4's folders or first start. Don't edit. The draft before is `BATCH-L5S-AMENDMENT-3.draft.md`.

On top of amendment 1 (frozen 10 Dec, sha1 in `L5S3-frozen.json`). Amendment 2 was never frozen and stays a draft; this one replaces it. Sittings 1-3 ran as amendment 1 grouped them.

The user asked on 11 Dec to finish lane 5's split sooner. The four stores left (r2-r5) are built in one plan on Fri 11 (`build-r2-r3-r4-r5.json`, ~17 h 50, back about 01:00 Sat), every copy on a 1TB drive on the Pi, since the Pi alone can't hold eight new copies. Then one sitting takes all four on Sat 12 instead of two (r2 + r3, r4 + r5).

What changes:
1. **The grouping.** Sitting 4: **r2, r3, r4, r5** (arms a, b, d, e; c would read as a control). There is no sitting 5.
2. **Sitting 4's order:** 40 starts: 16 controls, 8 of s, 4 each of a, b, d, e. The first half mirrored:

   `C s a C b d C e s C a C b s C d e C s C | C s C e d C b s C a C s e C d b C a s C`

   Every unit sits at mean place 20.5 (checked by the kit). Each half holds 8 controls, 4 s and 2 of each single; the order starts and ends on a control, with two controls together at the middle. No more than two non-control starts sit side by side (ten such pairs: 24 non-control starts among 16 controls in runs of two at most leave at least that many). About 7 h 50 at sittings 1-3's pace (11.7 min a start).
3. **Where the copies are.** The runner takes `--warm-copy <drive>/warm-copies/ws2`; `l5-s` and the four `l5s-r*` copies sit beside it on the drive. The runner checks every copy against its checksum list before anything moves, as before.

Unchanged:
- every single (the control minus one line, on its own title-built store, proved as "The stores" says);
- s on `l5-s`, the controls on ws2, the console and the route;
- what counts, MINC 13 and MINS 6;
- the seven numbers;
- each single called against its own sitting's s at p < 0.01 on any of the seven, against the controls reported;
- the Moved, Quiet, Hold and Stop calls, and what follows all the sittings.

The chance section holds: each single is still one 4-v-8 test against s, so the false-move figure per single, and over all eleven, is the same. Four singles share one sitting's s, as three did in sitting 2; the calls are not pooled.

If sitting 4 stops part-way, its rest runs in order and reruns at the end, as the rules say. If a store isn't proved by the freeze, the sitting holds the singles that are (the order for two or three singles as amendment 1 has it), and the rest go in a sitting 5 of their own.
