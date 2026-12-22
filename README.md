# Gwanyu Park

I build offline evaluation tools for AI agent harnesses as personal open-source
projects. The question behind them is **feedback**: from recorded runs alone,
without calling a model, did a change make an agent better or worse? My work on
**control** (delegating to subagents) and **continuity** (agent memory) is in
forks of other people's projects, listed below with their upstreams.

| Project | Question | Result against a simpler baseline | Data, n | Check it |
| --- | --- | --- | --- | --- |
| [weasley-agent-bench](https://github.com/potatohoney-p/weasley-agent-bench) (original) | Do contracts over saved runs reproduce a benchmark's own verdicts? | Every episode ended normally, so a "did it finish?" check agreed with tau2-bench's reward on only 57/100. Contracts built from tau2's gold actions agreed on 94/100, and on 284/300 held-out episodes scored after the contract builder was fixed; high agreement is expected by construction ([results](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#5-held-out-check-scorer-agreement-on-trials-1-3-tau2-bench-airline)). A one-trial-per-task regression gate flagged 2-10 regressions between two trials of the same agent (2-9 under tau2's own reward) ([results](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#6-repeated-trials-two-recorded-agents-over-4-trials-per-task-tau2-bench-airline)). | 400 recorded tau2-bench airline episodes: 2 models, 50 tasks, 4 trials (real model runs, recorded by a third party) | `python3 -m bench --check` |
| [weasley-trace-replay](https://github.com/potatohoney-p/weasley-trace-replay) (original) | Can two recorded multi-agent runs be compared without false alarms and without accepting impossible histories? | A byte diff raised 36/48 false alarms on valid controls. An unordered event comparison called 48/156 invalid traces equivalent. trace-replay: 0/48 false alarms, 156/156 invalid traces rejected ([results](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/bench/RESULTS.md#1-differential-detection-on-seeded-fault-injections)). | 612 seeded trace pairs (synthetic) | `python3 -m bench --check` |
| [weasley-autoresearch](https://github.com/potatohoney-p/weasley-autoresearch) (fork of [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch)) | Does an optimization loop refuse to keep changes backed by broken evidence? | An unguarded keep-if-lower loop kept all 3 changes backed by broken evidence. Upstream pi-autoresearch, run on the same candidates with the same scripted agent and benchmark, refused 1 of the 3. The fork refused all 3 ([results](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/bench/RESULTS.md#decisions-side-by-side-run-1)). | 9 scripted candidates (no model) | `npm install && npm run bench` |

Run each command in a clone of its repository. The Python tools need `python3`
3.11 or newer; autoresearch needs Node.js 22.19 or newer on macOS or Linux. No
API keys are needed. Question, approach, baselines, results and limits for each
project are in the [research portfolio](https://github.com/potatohoney-p/potatohoney-p/blob/main/docs/research-portfolio.md).

Every December 2026 commit on the `main` branch of my repositories linked here
was made with an AI coding agent working from my written instructions and
carries a `Co-Authored-By` trailer. That work includes the benchmark
harnesses, several experiments and fixes, and this README. Earlier code in both original projects was also built with AI coding agents: the October 2026 pull requests that started them (PR #1 in each) came from `codex/` branches
([how the evidence was produced](https://github.com/potatohoney-p/potatohoney-p/blob/main/docs/research-portfolio.md#how-this-evidence-was-produced)).

## Selected work

**[weasley-agent-bench](https://github.com/potatohoney-p/weasley-agent-bench)**, original work.
It scores saved agent runs against versioned task contracts and flags tasks
that regressed between two runs. Python 3.11+, standard library only.

- Finding: all 100 recorded tau2-bench airline episodes ended normally, but tau2-bench recorded a
  pass for only 57. A "did the run finish?" check therefore agreed with tau2's reward in only
  57.0% [47.2, 66.3], and checking the gold write tools by name, in order, agreed in 82.0% [73.3, 88.3]
  (brackets are 95% Wilson intervals). These are real model runs (gpt-4.1 and o4-mini) recorded by
  Sierra Research in June 2025, re-scored here, not re-run.
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#2-scorer-agreement-on-recorded-tau2-bench-airline-trajectories)
- Fidelity check, not accuracy: contracts built from tau2's own gold write actions agreed in
  94.0% [87.5, 97.2] on these episodes (trial 0) and in 94.7% [91.5, 96.7] on the 300 episodes
  of trials 1-3, which were scored only after the contract builder was fixed. High agreement is
  expected by construction, so this measures how closely the contracts reproduce tau2's check.
  Agreement did not drop on the held-out trials (same tasks, new trajectories), so there is no
  sign that the rules were fitted to trial 0.
  Each of the 6 and 16 disagreements is listed with its cause.
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#5-held-out-check-scorer-agreement-on-trials-1-3-tau2-bench-airline)
- Totals hide per-task change: the two recorded agents passed 29 (gpt-4.1) and 28 (o4-mini) of
  the 50 tasks, but task by task, scored by the contracts, o4-mini improved on 6 and regressed on 7 (5 and 6 under tau2's reward). The per-task gate
  reports both (exact McNemar p = 1.000, so no evidence of a difference between the agents).
  One trial per task cannot confirm such changes: between two recorded trials of the same agent
  the gate flagged 2-10 regressions (2-9 under tau2's reward; in 24 of 24 trial pairs). Over all 4 trials both agents
  passed 114 of 200 under the contracts (112 and 118 under tau2's reward), and an exact per-task sign-flip test finds no difference (p = 1.000; 0.631 under tau2's reward).
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#6-repeated-trials-two-recorded-agents-over-4-trials-per-task-tau2-bench-airline)
- Measured limit of its own statistics: the nominal 95% paired-bootstrap intervals of
  `compare-repeated` covered the true difference in only 79.1-84.0% of simulated datasets with
  4 trial pairs. Its documentation says to plan for at least 32 pairs.
  [docs/repeated-runs.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/repeated-runs.md#measured-coverage-at-small-n)
- Reproduce (`python3` must be 3.11 or newer): `git clone https://github.com/potatohoney-p/weasley-agent-bench && cd weasley-agent-bench && python3 -m bench --check`
  recomputes every number in RESULTS.md in about a second.

**[weasley-trace-replay](https://github.com/potatohoney-p/weasley-trace-replay)**, original work.
It validates recorded multi-agent traces against a lifecycle contract and
rebuilds what completed, failed or was left unfinished. It then reports exactly
which recorded outcomes differ between two runs. Python 3.11+, standard library only.

- Finding: on 612 seeded synthetic trace pairs, a byte diff of the trace files raised 36/48 false
  alarms on valid controls (copies, cross-actor reorderings, renamed runs) and could not tell an
  invalid trace from a real change. An unordered comparison of the events called 48/156 invalid
  traces equivalent. trace-replay (`diff --allow-partial`) raised 0/48 false alarms and rejected
  156/156 invalid traces.
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/bench/RESULTS.md#1-differential-detection-on-seeded-fault-injections)
- It detected 360/360 injected faults, which is expected by construction: every fault changes a
  value the replay records. The remaining 48 of the 612 pairs are valid changes that the default
  diff ignores by design (actor-local result order, tokens moved between steps); `--actor-traces`
  flags all 48.
- Recorded third-party data: 400 tau2-bench airline episodes of two models, each reduced to its
  ordered tool calls. Replay and verified resume matched a literal oracle at all 6,728 event
  boundaries. Full traces differed in 241 of 300 pairs of two gpt-4.1 trials of the same task;
  the final run status differed in none.
  [experiments/tau2-airline.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/experiments/tau2-airline.md)
- Reproduce (`python3` must be 3.11 or newer): `git clone https://github.com/potatohoney-p/weasley-trace-replay && cd weasley-trace-replay && python3 -m bench --check`
  recomputes the deterministic results in a few seconds.

**[weasley-autoresearch](https://github.com/potatohoney-p/weasley-autoresearch)**, a fork of [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch) (MIT).
Upstream provides the optimization loop for the pi coding agent. I added
evidence checks on every keep decision, Git outcome verification, and
`weasley-benchmark`, a repeated-trial runner that reports no number for a
failed series. TypeScript, Node.js 22.19+. At most 43.0% of non-lockfile lines
are new or changed ([differences from upstream](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)).

- Result: the extension refused all 3 keep attempts backed by broken evidence (failed checks,
  a timed-out trial, a duplicate metric). Upstream pi-autoresearch at the import commit, run on
  the same candidates with the same scripted agent and benchmark command, refused only the
  failed-checks keep; the other 2 refusals come from the failed-benchmark gate I added. An
  unguarded keep-if-lower loop kept all 3. This is a scripted check of the loop mechanism with 9
  candidates. No model was involved, so it is not an optimization result. A
  benchmark-overfitting candidate was not caught.
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/bench/RESULTS.md#decisions-side-by-side-run-1)
- Reproduce: `npm install && npm run bench` in a clone (macOS or Linux; 350.1 s in the recorded
  run; fetches the pinned upstream commit from GitHub).

## Maintained forks and applications

In six of these seven repositories most of the code is upstream work. In potaty
about two-thirds of the current lines are new, built on MonoSketch's editor and
drawing engine. Each one credits its upstream at the top of its README and in
NOTICE, and has a
`docs/DIFFERENCES_FROM_UPSTREAM.md` that lists what changed and how the share
was measured.

| Repository | Fork of / based on (license) | What I changed | Not in upstream (measured) |
| --- | --- | --- | --- |
| [weasley-subagents](https://github.com/potatohoney-p/weasley-subagents): subagent orchestration for pi | Fork of [nicobailon/pi-subagents](https://github.com/nicobailon/pi-subagents) (MIT) | Fixes for async-run reconciliation, acceptance-verification cleanup and foreground cancellation; waits scoped to selected async runs; a version-pinned installer | 2.53% of text tokens ([details](https://github.com/potatohoney-p/weasley-subagents/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)) |
| [weasley-deepmind](https://github.com/potatohoney-p/weasley-deepmind): MCP memory server (unrelated to Google DeepMind) | Fork of [JinHo-von-Choi/anchormind](https://github.com/JinHo-von-Choi/anchormind), formerly memento-mcp (Apache-2.0 at import) | stdio transport, fail-closed HTTP authentication, recall and token-budget fixes with regression tests, an offline recall evaluation | about 5.5% to 7% of lines ([details](https://github.com/potatohoney-p/weasley-deepmind/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)) |
| [weasley-assistant](https://github.com/potatohoney-p/weasley-assistant): local-first Python assistant | Fork of [ShenSeanChen/waku-agent](https://github.com/ShenSeanChen/waku-agent) (MIT) | MCP client rewritten with schema-validated configuration; reliability fixes with deterministic regression tests | about 15-17% of text lines ([details](https://github.com/potatohoney-p/weasley-assistant/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)) |
| [weasley-podex](https://github.com/potatohoney-p/weasley-podex): multi-agent workspace with a dashboard | Fork of [lidge-ai/cli-jaw](https://github.com/lidge-ai/cli-jaw) (MIT) | Rename with legacy-name migration; 13 fix commits with regression tests | about 2.5% to 2.8% of text lines ([details](https://github.com/potatohoney-p/weasley-podex/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)) |
| [weasley-frame](https://github.com/potatohoney-p/weasley-frame): research questions into sourced datasets | Fork of [tinyfish-io/bigset-oss](https://github.com/tinyfish-io/bigset-oss) (AGPL-3.0) | Cell-level captured evidence, an offline dataset-quality gate, run-lifecycle fixes with offline regression tests, an npm launcher | 28.88% of text lines ([details](https://github.com/potatohoney-p/weasley-frame/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)) |
| [potato_wiki_box](https://github.com/potatohoney-p/potato_wiki_box): sources into a Markdown knowledge base | Based on [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki) v0.4.24 (GPL-3.0), upstream history kept | Token-authenticated browser-clip queue, local API without the unauthenticated mode, ZIP backup and restore with a SHA-256 manifest, durability fixes | 8.6% to 9.8% of code ([details](https://github.com/potatohoney-p/potato_wiki_box/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)) |
| [potaty](https://github.com/potatohoney-p/potaty): source-grounded ASCII diagrams | Based on [tuanchauict/MonoSketch](https://github.com/tuanchauict/MonoSketch) (Apache-2.0) | Added the backend and the Diagram IR, layout and renderer modules, partly with AI coding agents; the ASCII renderer draws with MonoSketch's bitmap and board engine, and the manual editor is mostly MonoSketch code | about 67-69% of non-blank lines ([details](https://github.com/potatohoney-p/potaty/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)) |

Each repository measured its share with its own method, so the figures are not
directly comparable. Each linked page explains its method and its error.

## Notes

- [Scoring recorded tau2-bench trajectories with declarative contracts](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/benchmarks.md):
  the method, and why agreement with tau2's reward is expected by construction.
- [Replay cost before and after selective staging](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/experiments/perf-refresh-2026-12/README.md):
  every append used to copy the accumulated history. After the fix, median replay
  of a 2,050-event synthetic history fell from 898 ms to 10.0 ms (n = 10 on one shared host).
- [Bootstrap intervals at small n](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/docs/repeated-runs.md#measured-coverage-at-small-n):
  how agent-bench measured the coverage of its own intervals on simulated data, and
  how many trial pairs it takes before a nominal 95% interval behaves roughly like one.

## Background

- Advanced Computing (Honours) degree in Computer Science, University of Sydney.
- Machine learning research at Ernst & Young in Sydney; language-model development at
  ChangLaw Group in the United States; applied machine learning at a biotechnology research center.
- Built and ran my own business focused on machine learning and big data.
- Granted Korean patent in big-data search technology:
  [KR102195556B1](https://patents.google.com/patent/KR102195556B1) (2020).
- Interests: machine learning, deep learning, reinforcement learning and language-model quantization.
