# Research portfolio

Gwanyu Park ([potatohoney-p](https://github.com/potatohoney-p)), December 2026.
These are personal open-source projects. Nothing here has been peer reviewed.
The December 2026 work described here, including this page, was done with an AI
coding agent working from my written instructions, and earlier code in the two original projects was also built with AI coding agents
([how this evidence was produced](#how-this-evidence-was-produced)).

## Executive summary

**The question.** From recorded evidence alone, without re-running a model, can
you tell whether a change to an agent or its harness made things better or
worse? Two original projects and one fork each take one part of that question.
Each key result links to the file it comes from, and one command per repository
regenerates or re-checks it.

| Project | Part of the question | Evidence | Key result against a simpler baseline | Main limit |
| --- | --- | --- | --- | --- |
| [weasley-agent-bench](#1-weasley-agent-bench) (original) | Do explicit contracts over saved runs reproduce a benchmark's own verdicts? Do paired per-task comparisons catch regressions that totals hide? | Recorded third-party tau2-bench trajectories; synthetic fault injection | All 100 episodes ended normally, so a "did it finish?" check agreed with the reward tau2-bench recorded in only 57.0% [47.2, 66.3]. The contracts agreed in 94.0% [87.5, 97.2], and in 94.7% [91.5, 96.7] on 300 held-out episodes; that is a fidelity check, not independent accuracy. Between two trials of the same agent, the single-trial gate flagged 2-10 regressions under the write contract (2-9 under tau2's reward) | Contracts are derived from the same gold actions as tau2's check; the held-out split holds out trajectories of the same 50 tasks, not new tasks; no model was run |
| [weasley-trace-replay](#2-weasley-trace-replay) (original) | Can traces be compared so that scheduling noise, invalid histories and real drift give three different answers? | Synthetic seeded traces; recorded third-party tau2-bench tool calls | A byte diff raised 36/48 false alarms on valid controls, and an unordered event comparison called 48/156 invalid traces equivalent. trace-replay: 0/48 false alarms and 156/156 invalid traces rejected, with 360/360 faults detected (expected by construction) | No trace captured from a live agent runtime by this project; the recorded tau2-bench runs are single-agent with sequential calls; replay cost still grows faster than linearly |
| [weasley-autoresearch](#3-weasley-autoresearch-a-fork-of-pi-autoresearch) (fork of [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch), MIT) | Does a loop that keeps a change only on fresh, valid evidence refuse changes backed by broken evidence? | Scripted proposals on one machine (a check of the loop mechanism, not an optimization result) | An unguarded keep-if-lower loop kept all 3 candidates backed by broken evidence. Upstream pi-autoresearch, run under the same conditions, refused 1 of the 3; the fork refused all 3 | A benchmark-overfitting candidate was kept; the scripted agent is credulous on purpose, so the comparison shows which keeps each extension lets through, not what a model would do |

**Design choices and their costs.**

- The two original tools score what was recorded and execute nothing. This keeps
  them provider-neutral, cheap and exactly reproducible. The cost is that they
  must trust the runner's record.
- Their contracts reject malformed or ambiguous input with exit 2 instead of
  guessing. The cost is that a strict rule can fail a run that reached the right
  end state. The tau2 disagreements below include such cases.
- They compare runs task by task or observation by observation, not by totals.
  The cost is that a single-run gate says nothing about run-to-run variance: on
  the tau2 recordings, rerunning the same agent flagged about as many regressions as
  changing the agent, so the gate's flags need repeated trials to confirm.
- In the fork, a keep decision is bound to the bytes that were measured, and a
  failed or partial benchmark series yields no number. The cost is that one
  flaky trial costs the whole series.
- One command per repository regenerates every number in its
  `bench/RESULTS.md`. The bootstrap-coverage simulation and the replay-cost
  comparison have their own commands, given in the Reproduce sections below. CI
  recomputes the deterministic `bench/RESULTS.md` numbers in the two original
  projects. In the fork, a unit test checks that `bench/RESULTS.md` matches the
  recorded JSON.

**What is not claimed.**

- No model was run for any result here. These numbers do not measure current
  model quality.
- There are no production, user or download figures.
- Synthetic, recorded third-party and machine-specific evidence are labelled
  wherever they appear. Timing numbers come from one shared macOS machine.

**Check it in about ten minutes** (`python3` must be 3.11 or newer, and Node.js
22.19 or newer; no API keys. After cloning and installing, only the
autoresearch bench uses the network, to fetch one pinned upstream commit):

```bash
git clone https://github.com/potatohoney-p/weasley-agent-bench.git
(cd weasley-agent-bench && python3 -m bench --check)    # about a second
git clone https://github.com/potatohoney-p/weasley-trace-replay.git
(cd weasley-trace-replay && python3 -m bench --check)   # a few seconds
git clone https://github.com/potatohoney-p/weasley-autoresearch.git
(cd weasley-autoresearch && npm install && npm run bench)   # macOS or Linux; 350.1 s in the recorded run
```

The two `--check` commands recompute every deterministic number and compare it
with the committed results. `npm run bench` measures again, rewrites
`bench/RESULTS.md`, and exits 1 if any keep decision differs between its runs.

**Evidence labels used below.**

- *Synthetic*: generated or hand-written data, labelled as such in each repository.
- *Recorded third-party*: real model runs in tau2-bench's simulated airline environment, recorded by Sierra Research in June 2025 and re-scored offline here.
- *Scripted*: a fixed script plays the agent.
- *Machine-specific*: timing on one host. Other hardware and load give other numbers.

---

## 1. weasley-agent-bench

Repository: <https://github.com/potatohoney-p/weasley-agent-bench> (original work, MIT).
Results: [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md).

**Question.** Ad-hoc agent evaluation often asks "did the run finish?" and
compares aggregate pass rates. How much does that miss, and can a declarative
contract over saved runs do better without executing anything?

**Approach.** Score saved runs (final value, tool calls with arguments and
outcomes, status, usage) against versioned task contracts. Keep every task in
the denominator, so a missing task counts as a failure. Compare two runs task by
task and fail the gate when any task regresses, even if the total improves.

**Implementation.** Python 3.11+, standard library only. The main commands are
`evaluate`, `compare` (the per-task regression gate, exit 1),
`compare-repeated` (a paired whole-trial bootstrap), `lint-suite` and
`export-subagents`. Input validation is strict: unknown fields, duplicate keys,
NaN and deep nesting are rejected with exit 2. Reports carry the suite's
SHA-256. `python3 -m bench` regenerates every result with its commit, dirty flag,
Python and OS. Method: [docs/benchmarks.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/benchmarks.md).

**Baselines.**

- On the tau2 recordings: `completion_only` (the episode ended normally) and
  `write_names` (the gold write tools called in order, by name only).
- On the fault matrix: the same demo suite with every tool and budget
  expectation removed, so only final-state checks remain.

**Results.**

| What | Evidence | n | Baseline | Candidate |
| --- | --- | --- | --- | --- |
| Agreement with the reward tau2-bench recorded | Recorded third-party (gpt-4.1-2025-04-14 and o4-mini-2025-04-16, trial 0 of 50 airline tasks) | 100 episodes | completion only: 57.0% [47.2, 66.3]; write names: 82.0% [73.3, 88.3] | write contract: 94.0% [87.5, 97.2] |
| Same agreement on held-out trials 1-3, scored after the contract builder was fixed | Same recordings, trials 1-3 | 300 episodes | completion only: 57.7% [52.0, 63.1]; write names: 87.0% [82.7, 90.3] | write contract: 94.7% [91.5, 96.7] |
| Paired comparison of the two recorded agents, trial 0 | Same recordings, write contract (tau2 reward: 5 improvements, 6 regressions) | 50 tasks | gpt-4.1: 58.0% [44.2, 70.6] | o4-mini: 56.0% [42.3, 68.8]; 6 improvements, 7 regressions, exact McNemar p = 1.000 |
| Paired comparison over all 4 trials | Same recordings, trials 0-3, write contract (tau2 reward: 112 vs 118 of 200, sign-flip p = 0.631) | 50 tasks x 4 trials | gpt-4.1: 57.0% [50.1, 63.7] | o4-mini: 57.0% [50.1, 63.7]; more passes on 13 tasks, fewer on 15, tied on 22; exact per-task sign-flip p = 1.000 |
| Regressions flagged by the single-trial gate | Same recordings, write contract (tau2 reward: 5-10 between agents, 2-9 same agent) | 4 trials per agent; 24 same-agent trial pairs | between the two agents: 6-9 per trial | between two trials of the same agent: 2-10 per pair, at least 1 in all 24 |
| Seeded faults that fail scoring | Synthetic, seed 0 | 2,000 mutants | final-state checks only: 26.2% [24.3, 28.1] | full contract: 59.4% [57.2, 61.5] |

Brackets are 95% Wilson intervals. On the fault matrix, the paired detections
were 664 mutants caught only by the full contract and 0 caught only by the
baseline. Every one of the 100 recorded episodes ended normally, but tau2-bench
recorded a pass for only 57 of them. That gap is the case for scoring the
actions instead of completion.

**Failures and limits.**

- *Agreement is expected by construction.* Contracts are built from tau2's gold
  write actions, and tau2's database check replays those same actions. The 94.0%
  agreement shows how closely a declarative contract reproduces tau2's check. It is not
  an independent accuracy estimate. All 6
  disagreements are listed with a mechanical reason: 3 extra writes that an
  ordered-subsequence contract allows, 1 forbidden write that failed without
  changing the database, 1 right set of writes in another order, and 1 argument
  that did not affect the database.
- *Held out: trajectories, not tasks.* The contract builder was written with only
  trial 0 in the repository. Trials 1-3 were added later and scored with the
  builder unchanged (its suite digests are pinned and checked): 284/300 = 94.7%
  [91.5, 96.7]. Agreement did not drop, so there is no sign that the rules were
  fitted to the trial-0 episodes. The 50 tasks and gold actions are the same,
  so it says nothing about new tasks
  ([bench/RESULTS.md, section 5](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#5-held-out-check-scorer-agreement-on-trials-1-3-tau2-bench-airline)).
- *The paired result is a demonstration, not a ranking.* With one trial per task,
  pass counts of 29 and 28 cannot be separated (p = 1.000). Over all 4 trials they
  still cannot (114 and 114 of 200 under the write contract, exact per-task sign-flip p = 1.000; 112 and 118 under tau2's reward, p = 0.631), and the
  single-trial gate flags 2-10 regressions between two trials of the same agent (2-9 under tau2's reward),
  so its 7 trial-0 regressions are not evidence of a change on their own. Re-checked
  on trials 1-3 only, the candidate passed fewer of those 7 tasks than the baseline
  in 3, as many in 2 and more in 2
  ([bench/RESULTS.md, section 6](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#6-repeated-trials-two-recorded-agents-over-4-trials-per-task-tau2-bench-airline)).
- *The project's own intervals under-cover at small n.* Nominal 95% paired-bootstrap
  intervals contained the true difference in only 79.1-84.0% of simulated datasets
  with 4 trial pairs. With 32 pairs the range was 93.8-94.6%. The documentation
  tells readers to plan for at least 32 trial pairs
  ([docs/repeated-runs.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/repeated-runs.md#measured-coverage-at-small-n),
  [evidence JSON](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/evidence/bootstrap-coverage.json)).
- *Found and fixed in December 2026.* JSON values nested about 513 to 990
  levels deep used to be scored, and deeper values raised a raw
  `RecursionError`. Values nested deeper than 512 levels are now rejected with
  a contract error and exit 2
  ([docs/contracts.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/contracts.md#nesting-limit)).
  Recorded measurement files no longer contain local file paths
  ([CHANGELOG.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/CHANGELOG.md)).
- *Declared, not observed.* The evaluator trusts the runner's record. Assertions
  are exact equality only, and tau2's communicate check is not modelled. Type
  checking is not yet in CI.

**Reproduce.**

```bash
git clone https://github.com/potatohoney-p/weasley-agent-bench.git
cd weasley-agent-bench
python3 -m bench --check    # recompute every number in bench/RESULTS.md and compare; writes nothing
python3 -m bench            # regenerate bench/RESULTS.md and bench/results/*.json
python3 -m experiments.fault_matrix --seed 0 --mutants 2000 --include-mutants    # list every mutant
python3 -m experiments.bootstrap_coverage --seed 0 --replications 2000 --resamples 1000 --trial-pairs 4 8 16 32 64    # the simulation behind docs/evidence/bootstrap-coverage.json
```

---

## 2. weasley-trace-replay

Repository: <https://github.com/potatohoney-p/weasley-trace-replay> (original work, MIT).
Results: [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/bench/RESULTS.md).

**Question.** Agent runs are concurrent and often interrupted. Can you tell
whether two recorded runs really differ, without treating benign scheduling as
change or accepting impossible histories?

**Approach.** Validate each trace against a strict lifecycle contract first.
Then rebuild the observable state: per-call outcomes and result digests,
per-step checkpoints, usage and unfinished work. Compare that state instead of
the raw logs. Equivalent runs exit 0, real drift exits 1, and an invalid history
exits 2.

**Implementation.** Python 3.11+, standard library only. Events carry only
identifiers, statuses, SHA-256 digests and token counts. Unknown fields,
duplicate JSON keys and non-finite numbers are rejected, and CLI errors never
echo input. Each append is atomic: a rejected event changes nothing. Snapshots
are verified on resume by replaying the whole prefix. An opt-in
`--actor-traces` mode also compares actor-local order. Design:
[docs/design.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/docs/design.md).

**Baselines.** A byte diff of the trace files, a comparison of events as an
unordered multiset, and a check of the final run status only. All see the same
612 labelled pairs, generated from 12 seeded base runs with seed 20261221.

**Results** (synthetic; deterministic, recomputed by `python3 -m bench --check`).

| Method | False alarms on 48 valid controls | 360 faults detected | 156 invalid traces rejected | Invalid traces called equivalent |
| --- | --- | --- | --- | --- |
| trace-replay `diff --allow-partial` | 0/48 | 360/360 | 156/156 | 0/156 |
| Byte diff of the files | 36/48 | 360/360 | 0/156 | 0/156 |
| Unordered event multiset | 0/48 | 324/360 | 0/156 | 48/156 |
| Final run status only | 0/48 | 72/360 | 0/156 | 144/156 |

Every input gave one report hash over repeated in-process runs. The CLI gave
the same output in fresh processes under `PYTHONHASHSEED` 0, 1, 4242 and
`random`.

**Recorded runs** (recorded third-party data: tau2-bench airline, recorded by
Sierra Research in June 2025; recomputed by
`python3 -m demos.tau2_airline --check`). 400 episodes of two models (4 trials of 50 tasks), each reduced to
its ordered tool calls. Replay and verified resume matched a literal oracle at
all 6,728 event boundaries. Full traces differed in 241 of 300 pairs of two
gpt-4.1 trials of the same task, and in 190 of the 200 same-trial pairs of the
two models; the final run status differed in none. In all 435 pairs with
equivalent write calls the recorded database match was equal, and in all 190
pairs whose recorded database match differed the write calls differed. Equal
reward hid different write calls in 68 of 238 gpt-4.1 trial pairs
([experiments/tau2-airline.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/experiments/tau2-airline.md)).

**Failures and limits.**

- *Full detection is expected by construction.* Every injected fault changes a
  value the replay report records. The benchmark shows that nothing is lost,
  that valid reorderings stay silent, and what simpler checks miss. By design,
  the default comparison does not see 48 other valid changes (actor-local
  result order, tokens moved between steps). `--actor-traces` flags all 48.
- *Replay still grows faster than linearly.* The step-finish check used to scan
  every recorded tool call; it now reads a per-step count of running calls
  (`3fc5f52`). Measured before and after on one shared machine (n = 10 each),
  median replay of 32,770 events fell from 738 ms to 388 ms, and the log-log
  slope between the two largest sizes from 1.726 to 1.532
  ([experiments/perf-pending-index-2026-12](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/experiments/perf-pending-index-2026-12/README.md)).
  The committed timing gives 3.68 µs per event at 130 events and 12.80 µs at
  32,770, with a slope of 1.562; the largest profiled share is now the
  copy-on-write staging that keeps a rejected event from changing state (27.8%
  in `dict.copy`)
  ([timing section](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/bench/RESULTS.md#3-replay-timing-machine-specific)).
- *An earlier bottleneck, measured before and after its fix.* Before commit
  `62b02b2`, every append copied the accumulated history. Staging only the
  affected containers cut median replay of a 2,050-event history from 898 ms to
  10.0 ms (n = 10 each, non-overlapping ranges, one shared host). Only the order
  of magnitude is supported, not a precise speedup
  ([experiments/perf-refresh-2026-12](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/experiments/perf-refresh-2026-12/README.md)).
- *Found and fixed in December 2026.* The per-line input limit applied to the
  newline as well as the content. The resume example broke under Windows
  PowerShell re-encoding. The incremental-export demo hashed CRLF checkouts
  differently
  ([CHANGELOG.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/CHANGELOG.md)).
- *Scope.* The benchmark traces are synthetic. The real-model evidence is
  recorded third-party tau2-bench data: 400 airline episodes reduced to tool
  calls (single agent, sequential calls, no tool outputs, calls aligned by
  position) and one historical episode. No trace from a live agent runtime has
  been captured by this project. Prompt and dialogue text never enter a trace, so changes confined
  to them are invisible. Tool arguments enter only as a digest, in the recorded-calls tau2 profile;
  the historical-episode profile omits them, so argument-only changes are invisible there. Snapshots are not authenticated.

**Reproduce.**

```bash
git clone https://github.com/potatohoney-p/weasley-trace-replay.git
cd weasley-trace-replay
python3 -m bench --check    # recompute sections 1 and 2, re-render RESULTS.md, compare; writes nothing
python3 -m demos.tau2_airline --check    # the 400 recorded tau2-bench episodes; writes nothing
python3 -m bench            # also re-times section 3 on your machine and rewrites bench/RESULTS.md
python3 -m weasley_trace_replay diff examples/completed.jsonl examples/drift.jsonl    # exit 1, one changed digest
```

The replay-cost comparison before and after `62b02b2` runs on `git worktree`
checkouts of older commits. Its protocol and commands are in
[experiments/perf-refresh-2026-12/README.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/experiments/perf-refresh-2026-12/README.md#protocol-commands-and-environment).

---

## 3. weasley-autoresearch, a fork of pi-autoresearch

Repository: <https://github.com/potatohoney-p/weasley-autoresearch>. It is a
modified fork of [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch)
by Tobi Lutke and David Cortés (MIT), imported from upstream commit `00062fb`.
Upstream provides the loop itself: the `init_experiment`, `run_experiment` and
`log_experiment` tools, the dashboard, auto-resume, hooks and the finalize skill.
At most 43.0% of non-lockfile lines are new or changed in this fork
([docs/DIFFERENCES_FROM_UPSTREAM.md](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)).
Results: [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/bench/RESULTS.md).

**Question.** An agent that optimizes code in a loop proposes a change,
benchmarks it, and keeps it if the number improved. Does the loop refuse a
keep when the evidence behind it is broken: failed correctness checks, a
benchmark that timed out, or a bogus or missing metric?

**Approach (this fork's additions).**

- A keep needs a fresh, passing run in the same working directory and the exact
  primary metric that run parsed.
- The candidate's digest must be unchanged. A SHA-256 over HEAD and the working
  tree is taken before the benchmark and again before the commit.
- A kept commit must advance HEAD. An uncertain Git or log outcome pauses the
  session instead of retrying.
- `weasley-benchmark` runs repeated trials after warmups and reports the median.
  A failed or incomplete series reports no number.

**Implementation.** TypeScript sources loaded through Node's type stripping
(`provenance.ts`, `keep.ts`, `benchmark-command.ts`, `metrics.ts`) and
`bin/repeat-benchmark.mjs`. The bench drives the real extension through a
headless stand-in host. A script plays the agent and proposes a fixed sequence
of 9 candidate implementations of a prime-counting function after a baseline.
Each run uses a fresh temporary Git repository
([bench/README.md](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/bench/README.md)).

**Baselines.** Three other loops see the same candidates. Upstream
pi-autoresearch at `00062fb` runs with the same host, scripted agent, benchmark
command, checks and budget, so only the extension code differs. An unguarded
naive loop keeps a candidate whenever one run prints a lower number, and it
ignores exit status, timeouts and duplicate metrics. A third loop is the naive
loop with the correctness suite as a keep condition.

**Results** (scripted, one machine, 3 runs with identical decisions; not a
model-driven optimization result).

| | This fork | Upstream 00062fb | Naive + checks | Naive |
| --- | --- | --- | --- | --- |
| Genuine improvements kept | 2/2 | 0/2 | 1/2 | 0/2 |
| Harmful candidates kept (slower, wrong answers, hangs) | 0/3 | 1/3 | 0/3 | 2/3 |
| Candidates kept on invalid evidence (bogus or missing metric) | 0/2 | 1/2 | 1/2 | 1/2 |
| No-gain candidates kept (flat, benchmark overfitting) | 1/2 | 0/2 | 0/2 | 0/2 |

The scripted agent tried to keep 6 candidates. `log_experiment` refused 3 of
them: failed correctness checks, a timed-out trial and a duplicate primary
metric. The naive loop kept exactly those 3. Upstream, given the same keep
attempts, refused only the first and committed the other 2: it has a
correctness-checks gate but no gate on a failed or timed-out benchmark. So the
measured difference is the fork's failed-benchmark gate, with
`weasley-benchmark` failing the series. Upstream's false keeps then set its best
value so low that the scripted agent proposed neither genuine improvement.
Correctness checks alone kept no harmful candidate but kept the bogus 0 ms
metric. In a separate comparison of a rename-only change, a single-run
keep-if-lower rule kept it in 2 of 10 pairs and the median-plus-margin rule in
0 of 10. The 2 of 10 is a sampled noise rate, not a deterministic result.

**Failures and limits.**

- *Benchmark overfitting is not caught.* The guarded loop kept a candidate that
  hardcodes the answer for the tuning size. Only the holdout workload shows that
  it gained nothing: its paired holdout ratio was 0.99.
- *The keep margin belongs to the agent.* The regression and the flat candidate
  were turned away by the scripted agent's 20% margin, not by the extension.
- *The naive loops and upstream depend on candidate order.* Each missed
  genuine improvements because of its own earlier false keeps.
- *The upstream comparison isolates the extension code only.* Upstream ran with
  this fork's benchmark runner and newer pi host packages, under a scripted
  agent that tries keeps a careful agent would not. The sequence reaches only two
  of the fork's keep gates.
- *Found and fixed in December 2026.* On Windows, compaction treated a source
  path with a non-directory ancestor as an absent file, because Windows reports
  ENOENT where POSIX reports ENOTDIR. It now fails closed
  ([CHANGELOG.md](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/CHANGELOG.md)).
- *Out of date release.* The npm release 1.6.3 predates most of these changes,
  and no corrected release has been published.

**Reproduce.**

```bash
git clone https://github.com/potatohoney-p/weasley-autoresearch.git
cd weasley-autoresearch
npm install
npm test         # unit and finalize suites
npm run bench    # macOS or Linux; rewrites bench/RESULTS.md, exits 1 if decisions differ between runs
```

---

## How the projects connect

- weasley-agent-bench scores weasley-trace-replay traces with its contracts in a
  joint scenario. It uses 3 synthetic traces: the control passes and the 2
  deliberate faults fail. The adapter is a proof of concept, because
  trace-replay v1 records no tool arguments
  ([docs/integration-trace-replay.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/integration-trace-replay.md)).
- The other repositories are maintained forks and applications built on other
  people's projects. The [profile README](https://github.com/potatohoney-p/potatohoney-p/blob/main/README.md#maintained-forks-and-applications)
  lists each upstream, its license and the measured share that is not upstream code.

## How this evidence was produced

Commits that end with a `Co-Authored-By: Claude` trailer were made by an AI
coding agent working from my written instructions. In my repositories linked
from this page and from the profile README, every commit on `main` dated
December 2026 carries that trailer, including the commits that wrote this page
and the profile README. In the three projects above, that work includes:

- the `bench/` harnesses, their result files and the README rewrites;
- the seeded fault matrix, the bootstrap-coverage experiment, the held-out and
  repeated-trial tau2 benchmarks and the joint scenario in weasley-agent-bench,
  and the replay-cost re-measurements, the step-finish change and the recorded
  tau2-bench airline experiment in weasley-trace-replay;
- every fix listed under "Found and fixed in December 2026", and the CI changes.

Apart from those fixes, a byte-order-mark cleanup in the fork, and the
step-finish change and recorded-call tau2 adapter in weasley-trace-replay, the
library code that the benchmarks measure was last changed in October 2026. Its
history is in each repository. In both original projects, that October code was also built with AI coding agents: the pull requests that started them (PR #1 in each) came from `codex/` branches. Each result file records the commit, environment and
command that produced it.
