# Batch PX: the 5v upscale network out on its own store, read (14 Dec 2026)

**Found:** 5v is **quiet** on all seven numbers. With its five lines out (`EDEN_NX2_TENSOR`, `_TENSOR_ONLY`,
`_TENSOR_BACKGROUND`, `_NET_BARRIER`, `_UPSCALE_SAME_SIZE`), on its own store `mx-v`, nothing moved against the store
control s on `l5-s`. No start crashed. The expected "fps could rise with it out" didn't happen on this route.

**So:** 5v closes "quiet in the mix (PX)". All five lines stay on. The picture check the rules ask for ran on 15 Dec (one
start each of s and v, recorded by hand, not counted): no visible difference on this route. The videos stay local.

**Batch:** PX, rules `batch-px-rules/BATCH-PX-RULES.md` (`8995122fa7a2`, frozen 14 Dec before any start). Amended before
the freeze: 6a has no arm, because both proof starts of its store `mx-a` lost the GPU (one docked, one handheld, 83-84 s,
`VK_ERROR_DEVICE_LOST` on GPUBack). 16 starts in one sitting on the runner (Vampinity's PR 38 at 31ace18), 07:09-~10:09
on 14 Dec, in the order `s v s s s v s s | s s v s s s v s`.
**Where:** alpha T186, base PS5 13.60, handheld 1x, warm field route (`field-to-past-field.txt`, c4fada64155f). Every
start restored its whole cache first: s from `l5-s`, v from `mx-v`.

## The sitting
- **16 of 16 back,** every one `script done`. None FAST, no crashes.
- **Base check (MEASURING §1a): 16 of 16 on the control's base** (v as the control base plus its five lines).
- **Boots:** every start booted its own store warm, 0 left to prepare (v: `prep_54c67d3a`, 80,824 known; s:
  `prep_5093ab9e`, 80,770 known), as its proof start did.
- **Proof the arm took:** heap.log's echo of the five lines in every s start and in no v start.

## 5v, against the 12 s starts

| number | v (4) | s (12) | p-value |
|---|---|---|---|
| graphics refusals | 0-8 | 0-35 | 0.239 |
| room at the black, MiB | 1,038-1,274 | 913-1,349 | 0.753 |
| seconds under 16 MiB | 14-32 | 14-54 | 0.495 |
| worst frame after the black, ms | 1,222-5,684 | 1,213-7,766 | 0.361 |
| load, s | 18.5-31.1 | 10.8-29.4 | 0.484 |
| field walk fps | 18.95-19.30 | 18.75-19.38 | 0.518 |
| after-black window worst, ms | 93.4-95.3 | 93.0-95.5 | 0.889 |

Reported, not tested: distinct failed images 0-2 against 0-11 (p 0.31); after the black about 14.0 fps and about 37 ms of
back work a frame on both.

## What this can and can't see
The gate load on this route, handheld 1x, warm, through the field walk and the minutes after the black. Not docked play,
long play, other areas, or a store built in play.

Each run folder is in `runs/GrowingBlackBeans/2026-12-14-runM1PX-*` with its NOTE.md.
