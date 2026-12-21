# Gwanyu Park

As personal open-source projects, I build offline evaluation tools for AI agent
harnesses. They score, replay and compare recorded agent runs without calling a
model. Each one ships its benchmark with a baseline, the sample size, the known
limits and a one-command check.

The question behind most of my original work is **feedback**: from recorded
evidence alone, did a change make an agent better or worse? My work on
**control** (delegating to subagents) and **continuity** (agent memory) is in
forks of other people's projects. They are listed below with their upstreams.

Question, approach, baseline, results and limits for each project:
[research portfolio](https://github.com/potatohoney-p/potatohoney-p/blob/main/docs/research-portfolio.md).
Every December 2026 commit on the `main` branch of my repositories linked here
was made with an AI coding agent working from my written instructions and
carries a `Co-Authored-By` trailer. That work includes the benchmark
harnesses, several experiments and fixes, and this README
([how the evidence was produced](https://github.com/potatohoney-p/potatohoney-p/blob/main/docs/research-portfolio.md#how-this-evidence-was-produced)).

## Selected work

**[weasley-agent-bench](https://github.com/potatohoney-p/weasley-agent-bench)**, original work.
It scores saved agent runs against versioned task contracts and flags tasks
that regressed between two runs. Python 3.11+, standard library only.

- Result: **94.0% [87.5, 97.2]** agreement with the reward tau2-bench recorded, on 100 recorded
  airline episodes (brackets are 95% Wilson intervals). These are real model runs recorded by
  Sierra Research in June 2025, re-scored here, not re-run. A "did the run finish?" check agreed
  in 57.0% [47.2, 66.3]. The contracts come from tau2's own gold actions, so this measures how
  closely they reproduce tau2's check, not independent accuracy.
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-agent-bench/blob/main/bench/RESULTS.md#2-scorer-agreement-on-recorded-tau2-bench-airline-trajectories)
- Reproduce (`python3` must be 3.11 or newer): `git clone https://github.com/potatohoney-p/weasley-agent-bench && cd weasley-agent-bench && python3 -m bench --check`
  recomputes every number in RESULTS.md in about a second.

**[weasley-trace-replay](https://github.com/potatohoney-p/weasley-trace-replay)**, original work.
It validates recorded multi-agent traces against a lifecycle contract and
rebuilds what completed, failed or was left unfinished. It then reports exactly
which recorded outcomes differ between two runs. Python 3.11+, standard library only.

- Result: **0/48** false alarms on valid controls (copies, cross-actor reorderings, renamed runs),
  on 612 seeded synthetic trace pairs (`diff --allow-partial`), where a byte diff of the same files
  raised 36/48. It also rejected 156/156 invalid traces (byte diff: 0/156). It detected 360/360
  injected faults, which is expected by construction: every fault changes a value the replay records.
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-trace-replay/blob/main/bench/RESULTS.md#1-differential-detection-on-seeded-fault-injections)
- Reproduce (`python3` must be 3.11 or newer): `git clone https://github.com/potatohoney-p/weasley-trace-replay && cd weasley-trace-replay && python3 -m bench --check`
  recomputes the deterministic results in a few seconds.

**[weasley-autoresearch](https://github.com/potatohoney-p/weasley-autoresearch)**, a fork of [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch) (MIT).
Upstream provides the optimization loop for the pi coding agent. I added
evidence checks on every keep decision, Git outcome verification, and
`weasley-benchmark`, a repeated-trial runner that reports no number for a
failed series. TypeScript, Node.js 22.19+. At most 43.0% of non-lockfile lines
are new or changed ([differences from upstream](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/docs/DIFFERENCES_FROM_UPSTREAM.md)).

- Result: the extension refused all **3** keep attempts backed by broken evidence (failed checks,
  a timed-out trial, a duplicate metric). An unguarded keep-if-lower loop kept all 3. This is a
  scripted check of the loop mechanism with 9 candidates. No model was involved, so it is not an
  optimization result. A benchmark-overfitting candidate was not caught.
  [bench/RESULTS.md](https://github.com/potatohoney-p/weasley-autoresearch/blob/main/bench/RESULTS.md#what-this-shows-and-what-it-does-not)
- Reproduce: `npm install && npm run bench` in a clone (macOS or Linux; 204.9 s in the recorded run).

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
  agent-bench's own nominal 95% paired-bootstrap intervals covered the true difference
  in only 79.1-84.0% of simulated datasets with 4 trial pairs.

## Background

- Advanced Computing (Honours) degree in Computer Science, University of Sydney.
- Machine learning research at Ernst & Young in Sydney; language-model development at
  ChangLaw Group in the United States; applied machine learning at a biotechnology research center.
- Built and ran my own business focused on machine learning and big data.
- Granted Korean patent in big-data search technology:
  [KR102195556B1](https://patents.google.com/patent/KR102195556B1) (2020).
- Interests: machine learning, deep learning, reinforcement learning and language-model quantization.
