# run2769-r186-k1-load

r186: the T186 rerun GrowingBlackBeans asked for in #105. Plain alpha T186, his control env with swap-ahead 12288, docked, separate app starts on the same route. Each start passed the store gate (batch D's store prep_5093ab9e reused, 78,758 pipelines). On the control's base (MEASURING §1a).

- **Kit:** r186
- **Arm:** control (no arm)
- **Build:** T186 (alpha eboot)
- **ending:** crash
- **swap_ahead_mib:** 12288
- **Route:** field-to-past-field (across the field, over the bridge, the load into the area past the field)
- **Date:** 2026-12-13
- **Result:** CRASH AT THE FIELD LOAD. Store gate met (gate 255.3 s); SIGSEGV in VkPipelineBuilder, address 0x1004000020; largest free block 2 MiB of 12352 MiB. App-counter fps median 14.6.
- **Counted:** yes
