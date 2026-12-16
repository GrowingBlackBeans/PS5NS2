# PS5NS2

**A Switch 2 emulator for the base PS5, measured one change at a time.**

PS5NS2 carries on the work of [Green Hat Boy](https://github.com/Vampinity/GreenHatBoy) (GHB) and keeps its full
history. It adds GrowingBlackBeans' measuring tools, docs and builds. The emulator was **EglantinePS5**, a PS5 port
of the Eden Switch emulator, run as homebrew; now, it's **PS5NS2**.

**The move from GHB is complete (16 December 2026).** GHB's phase 4 closed on 15 December, and every GHB pull request
through #119 is carried into this repository, cleaned the same way as its history. From here, phases 5 and 6 and
everything after them happen in PS5NS2. GHB goes on separately, with Vampinity, for Ocarina of Time.

> [!IMPORTANT]
> **Unofficial and experimental. No game is included here, and none is linked.** This repository holds emulator work,
> tools and test logs: no game files, no keys, no firmware, no shader caches, no saves, and nothing cut from any game's
> picture. You need your own legally obtained copies of the games you play. Not affiliated with or endorsed by
> Nintendo, Sony, the Eglantine team or the Eden team. It is free, and it is not for sale.

## The project

PS5NS2 is about Switch 2 games on a base PS5 (firmware 13.60, handheld, 1x). The aim for each game is **a played
session that is smooth, survives, and looks right**:
- a steady 30 fps (33.3 ms a frame) **without frame-generation**;
- no long hitches;
- no out-of-memory crashes at area loads;
- no flashes.

The work goes by **anatomy, not bug-hunting**. For each problem we ask what a game asks for, what each stage of the
emulator spends supplying it, and what the budget allows. Each decision rule is written down before the measuring. Every
change is judged on four numbers at once: fps, hitch time a minute, the largest free memory block, and flashes a minute.
A fix often moves a problem from one of them to another.

The measuring regime isn't tied to one game: one control, scripted routes, one scorer, one regression gate
([`docs/MEASURING.md`](docs/MEASURING.md)). A new game gets its own routes, its own control starts and its own noise
floors. The emulator changes are judged on all of them.

## The games

| Round | Game | State |
|---|---|---|
| 1 | **Ocarina of Time** (the Switch 2 release) | **in progress**: the first alpha shipped; phase 4 closed; phases 5 and 6 under way |
| 2 | **Pokopia** | after Ocarina of Time holds a steady 30 fps |
| 2 | **Orbitals** | after Ocarina of Time holds a steady 30 fps |
| 2 | **Donkey Kong Bananza** | after Ocarina of Time holds a steady 30 fps |

Round 2 starts by measuring, not fixing. For each game:
- scripted routes over its opening;
- control starts on the current base, and its floors;
- a first anatomy read: where its frame goes, and where its memory runs out.

Only then does any change for it go through the gate, and a change for one game is also checked against the others.

## Where it stands (16 December 2026): Ocarina of Time

**The first alpha shipped on 15 November**: GHB's build T186 with play settings v4.0
([alpha-t186 in GHB's Releases](https://github.com/Vampinity/GreenHatBoy/releases/tag/alpha-t186)). It runs from a new
game through the opening area and out into the field. The area after the field runs, but slowly, and it can crash at
the loading pause into it.

What the alpha does, measured over about 480 scripted starts on 13.60, handheld, with a warm shader store:

| Place | Speed | Smooth | Stable |
|---|---|---|---|
| Standing in the opening area | 18-30 fps | even: no 100 ms frames | hundreds of MiB free |
| Walking the field | 18.4 fps (54 ms) | about 30% of 5 s windows have a spike, at fixed spots | safe |
| The load at the end of the field | about 21 s | worst frame about 1.8 s | **the danger point**: the largest free block falls from about 1.2 GB to 0 |
| After that load | 14 fps (71 ms) | a rough first minute, then even | at the memory wall for the rest of the run |

The frame is a relay: the game's CPU, then the emulator's graphics thread, then the PS5's GPU, mostly taking turns.
No single stage is saturated. After the load, the GPU alone is over the 30 fps budget.

<p align="center"><img src="docs/img/ps5ns2/frame-relay.svg" width="100%" alt="The frame relay: the game's CPU, the graphics thread's front and back, and the PS5's GPU, with milliseconds a frame on the field walk and after the load, against the 33.3 ms budget"></p>

**Since the alpha, no new patches go in until we can measure what a change does.** With three people, three builds,
three envs and two firmwares, we couldn't tell whether a change made things worse. So the work since has been the
measuring itself. A result counts only if it ran on the alpha's own build and the control env (MEASURING.md §1a,
checked by `tools/stk/base_check.py`), or on a named test build that the batch's frozen rules allow.

## Players' privacy, built in

PS5NS2 is getting **player logs**: after a session or a crash, the emulator will send its logs so problems on other
consoles can be read the way we read our own. Before any of that ships, the emulator itself makes sure **nothing that
identifies a player is ever written to a log**: user numbers, PSN and profile names, chosen folders and files, volume
labels, servers, accounts, secrets, typed text and device ids. Code that reads such a value registers it, and every
log line is checked against the register before it is written.
- **Built and tested (16 December):** the privacy layer on the alpha's own source, in a test build. Two canary starts
  on our console, with a made-up network share, wrote **0 hits in 98 log files**; the logs show the share's address,
  the PS5 user number and the user name replaced, not just missing. A made-up game folder is next. Its cost against
  the alpha is being measured.
- **Next:** the log upload itself, the setting to turn it off, and a first-launch notice that says it is on. Designed;
  built after phase 6.

## The roadmap

<p align="center"><img src="docs/img/ps5ns2/roadmap.svg" width="100%" alt="The roadmap: phases 0 to 6, each with its goal and what it means, and its main pieces of work coloured done, in progress or not started"></p>

Seven phases, built on round 1's game. Each one ends on a condition, not a date. Round 2's games reuse the regime
and start at phase 3 (make the control real) for each game.

| Phase | Goal | State |
|---|---|---|
| 0. Secure what exists | Nothing can be lost to one command | **met** |
| 1. Read what we already have | Every run scored, the report published | **met** |
| 2. Write the rules down | Rules and the score row in the repo | **met** |
| 3. Make the control real | The control is stable | **met** |
| 4. Explain the control | No control switch unexplained | **met** (15 Dec): 27 of 27 verdicts |
| 5. Build the gate | The gate is live; the freeze ends | **nearly**: 6 of 7 items done; the picture stage waits for capture |
| 6. Finish the regime | Every box has a number | **in progress**: the instruments batch and the bank skip run 16 Dec |

### Phase 4: explain the control (met, 15 December)
The alpha's settings file has 172 lines. Phase 4 asked which of them do anything on Ocarina of Time, a batch at a time,
each line tested on and off against the control on a scripted route. The lines were grouped into **lanes**, by how they
had to be tested: a desk read, a batch on the control's own shader store, a store of their own, or a route other than
the field. 29 batches, about 725 starts.

<p align="center"><img src="docs/img/ps5ns2/phase4-lanes.svg" width="100%" alt="Phase 4's lanes 0 to 9, all closed: what each lane tested and found, and every settings line in it, with the lines whose test moved a number marked"></p>

- **Lines that carry something, so they stay on:**
  - speed: thread placement (about 1.3 fps on the field walk) and the JIT's direct page table, with page reuse (about 1 fps);
  - memory at the big load: the code-memory reserve, stale targets and the drain at an area change (about 180-200 MiB
    of room each); JIT dispatch bits; lazy present and the pipeline workers (without them the load is slower and the
    memory tighter);
  - smoothness: the memory report thread (without it, a 215 ms frame in every window after the load);
  - the two movie lines (a small move, kept as a pair) and the ten picture lines (without them the GPU is lost).
- **Quiet:** most of the rest, each alone or as a group, and all of the quiet ones out at once, handheld and docked.
- **Two candidates, measured, not adopted:**
  - **park wait**, added to the control: **+3.3 fps** on the field walk (22.6 against 19.3), nothing worse, no crash;
  - **waveydude's refusal fit**, on a test build: **graphics refusals 0** against 5-21, no failed images, no crash.

  Each needs a picture check and docked play before it goes near the play settings.

### Phase 5: build the gate
The gate is how a change to the shared base is judged: noise floors from identical controls, a permutation test, and
four stages (stable, picture, fast, smooth). Floors exist for all five routes, cold and warm, and the scorer, the store
checks and the memory readers are in. **Left:**
- the picture stage: a 60 fps capture card on the runner, so every start has a video beside it (the card is on order);
- an agreed definition of "live";
- the first real change through the gate.

### Phase 6: finish the regime
The **coverage map** has one box per thing that decides whether a game is good to play: frame time, hitches,
memory at each load, flashes, crashes, audio, input lag. Phase 6 ends when every box has a number from a tool that
repeats, not a guess.

<p align="center"><img src="docs/img/ps5ns2/phase6-coverage.svg" width="100%" alt="Phase 6's coverage map: every box with what it measures and whether it has a number, in progress or not started"></p>

**In:**
- all five scripted routes;
- unattended starts on a runner;
- the evaluation pipeline and its living report;
- an architecture review: 14 rows, 7 candidate changes, each with what proves it and what kills it;
- the measure-only instruments build (a186-gbb5): **batch IN runs it on 16 December**, each instrument added alone
  (memory maps on a clock, upload bytes, the GPU threads' own CPU time, a sampler, the flash counter);
- **the bank skip on the control** (rules frozen 16 December, 18 starts the same day).

**Left:**
- capture in every start, and a flash counter everyone uses;
- audio dropouts and input lag;
- a hitch trace on the control;
- frame-ahead with a narrow guard.

## The timeline

**The next release for Ocarina of Time is the first one built under the regime**: candidate changes from the
architecture review and phase 4 (park wait, the refusal fit), each one through the gate and judged on all four numbers.
Its order:
1. ~~Phase 4 met~~ **done, 15 December** (five days ahead of the 10 December estimate).
2. **Phase 5: the gate live, and the freeze ends.** The picture stage waits for the capture card.
3. **Phase 6 far enough to judge a change**: the instruments batch, the hitch trace and a flash count on the control.
4. **The candidates, one at a time**, then a release.

**Estimate (16 December): the release at about the end of January 2027,** unchanged from 10 December. The range runs
from about 20 January to mid-February.

```mermaid
%%{init: {'theme': 'dark'}}%%
gantt
    title The road to the next release (estimated, 16 December 2026)
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Phases
    Phase 4 met                          :done, p4, 2026-12-10, 2026-12-15
    Batch IN + bank skip                 :active, in, 2026-12-16, 2026-12-17
    Phase 5 (gate live, picture stage)   :g5, 2026-12-21, 2026-12-23
    Phase 6 minimum                      :g6, 2026-12-23, 2026-12-30
    section Candidates
    Stable candidates S1′, S3, S2        :s, 2027-01-04, 2027-01-15
    Fast candidates, park wait, the fit  :f, 2027-01-12, 2027-01-24
    section Release
    Release check (routes, long play)    :r, 2027-01-24, 2027-01-31
    Release (estimate)                   :milestone, 2027-01-31, 0d
```

| Step | When (estimated) | What it takes |
|---|---|---|
| Phase 4 met | **done, 15 Dec** | 27 of 27 verdicts |
| Batch IN and the bank skip | 16 Dec | what each instrument costs, including the flash counter; the bank skip against the control |
| Phase 5: the gate live | about 22 Dec | the capture card in, the picture stage, "live" defined, a first change through the gate |
| Phase 6's minimum | about 29 Dec | a hitch trace and a flash count on the control |
| Stable candidates (S1′, S3, S2) | about 4-15 Jan | per candidate: a build, its own shader store (about 4.5 h), one sitting (about 6 h) |
| Fast candidates (F1's spike, park wait, the fit) | about 12-24 Jan | each after its picture check and docked play |
| Release check | about 24-31 Jan | every route cold and warm against the floors, and long play sessions |

**What it assumes:**
- the capture card arrives before 21 December; if not, phase 5 moves with it;
- the console runs most days through the holidays;
- about half of the candidates pass the gate.

**What moves it:**
- a candidate that fails, or that fixes one number by worsening another;
- holidays;
- a second console, which would pull it in by about a week.

Phases 5 and 6 still end on conditions, not dates, so this estimate gets revised as each step is read.

**After that release:** Ocarina of Time on to a steady 30 fps, then round 2 (Pokopia, Orbitals, Donkey Kong Bananza).

## What's here
- `docs/MEASURING.md`, `docs/RUN-CONTRACT.md`: the measuring rules and what a run records.
- `docs/GrowingBlackBeans/package/`: the overview, the technical guide, builds, stops and the route plan.
- `docs/GrowingBlackBeans/`, `docs/Vampinity/`, `docs/waveydude/`: each person's findings and reads.
- `runs/` and `index.csv`: every packed test run, about 3,700 of them.
- `tools/stk/`: the shared scorer and the base check.
- `tools/GrowingBlackBeans/local/`: the log toolkit, the steering tools, the batch kit and the runner tooling.
- [Releases](https://github.com/GrowingBlackBeans/PS5NS2/releases): our builds a186-gbb3/4/5 and t134-gbb10, with
  symbols.
- [PS5NS2-source](https://github.com/GrowingBlackBeans/PS5NS2-source): the T-build source line and our build branches.
- [`PS5NS2.md`](PS5NS2.md): what this copy holds, and what was taken out and why.

## Credit
**PS5NS2 is built on Green Hat Boy**, Vampinity's project, made together with GrowingBlackBeans and waveydude. Its
history, runs, findings and builds are all here with their authors (`CREDITS.md`). The alpha, the T-builds, the runner,
the capture tools and much of the memory work are Vampinity's. The scorer, the two-frame guard, the refusal fit and the
long-play work are waveydude's. It builds on [viejunerd's EglantinePS5 NUP build](https://github.com/viejunerd/Eglantine-PS5-),
[heydemoura's EglantinePS5](https://github.com/heydemoura/EglantinePS5), the
[Eglantine](https://github.com/Djihads80/Eglantine) emulator core, and Eden.

GPL-3.0 (`LICENSE`).
