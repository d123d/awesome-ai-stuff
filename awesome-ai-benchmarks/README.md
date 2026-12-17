# Awesome AI Benchmarks

How AI models, agents, and harnesses are measured in Dec 2026 — leaderboards, coding/reasoning/agent tests, long-context, safety, speed/price. Written for an AI agent picking a model or checking a claim: what each test measures, when to trust it, how it gets gamed. No scores copied here; scores rot weekly, follow the link and read the date.

Siblings: [root](../README.md) · [free cloud providers](../awesome-ai-free-cloud-providers/README.md) · [cloud providers](../awesome-ai-cloud-providers/README.md) · [local models](../awesome-ai-local-models/README.md) · [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md) · [routers](../awesome-ai-routers/README.md) · [skills](../awesome-ai-skills/README.md) · [tools](../awesome-ai-tools/README.md)

## How to choose / use

1. Match benchmark to job. Chat preference ≠ coding ≠ computer-use ≠ long-context recall. Never pick from one composite alone.
2. Read every claim as: dataset + version + harness/scaffold + effort setting + who ran it + date + cost/tokens. Missing any = marketing, not measurement.
3. Prefer independent reruns (Artificial Analysis, Epoch AI, Vals, HAL) over lab self-reports. Lab numbers use best harness/effort; yours will differ.
4. Check saturation/contamination status before citing. Several famous boards retired 2025–26 (below). A 97% on a dead board proves memorization, not skill.
5. Agent scores are system scores: model + harness + tools + retry/step budget. Same model can swing 10+ points across harnesses (see Harness benchmarks). Compare cost-per-pass and tokens/attempt, not pass rate alone.
6. Error bars matter: many harness/agent boards carry ±3–6 points. Neighbouring ranks are usually statistical ties.
7. Final test is your own bake-off: 10–30 real tasks from your workload, fixed harness, blind where possible, re-run until result is stable. Public boards shortlist; private evals decide.

## Leaderboards & composites

- [LMArena / Arena](https://arena.ai/) — Blind pairwise human votes on chat (also WebDev, vision, agent arenas), Bradley–Terry style-controlled rating. Best for: how answers feel to humans. Watch out: style/verbosity bias, voter population ≠ your users, new models have wide intervals.
- [Artificial Analysis](https://artificialanalysis.ai/) — Independent reruns: Intelligence Index composite (reasoning/knowledge/math/coding/agents) plus speed, latency, price per model/provider. Best for: quality-vs-cost-vs-speed shortlist. Watch out: composite weights are editorial; check component scores. Index v5 (Oct 2026) dropped HLE for AA-Omniscience — component lists in older citations are stale.
- [LiveBench](https://livebench.ai/) — Contamination-limited questions refreshed per release: reasoning, math, coding, data analysis, language, research. Best for: fresh, objectively graded general ability. Watch out: release cadence lags frontier launches.
- [Epoch AI](https://epoch.ai/) — Independent reruns (GPQA etc.) + Capabilities Index stitching many benchmarks via item-response theory, plus compute/trend data. Best for: long-run capability trend, audited numbers. Watch out: index is a model of models; read methodology.
- [Vals AI](https://www.vals.ai/) — Independent industry-task benchmarks (legal, finance, coding) run on a fixed harness. Best for: professional-domain fitness. Watch out: archives saturated boards — archived ≠ current.
- [LLM Stats](https://llm-stats.com/benchmarks) — Aggregator mirroring 150+ benchmark boards with model catalog. Best for: finding who reports what. Watch out: mixes lab claims with reruns; check source per row.
- [Benchmark Almanac](https://www.benchmarkalmanac.com/benchmarks/) — Aggregator with per-benchmark status (active/saturated/flawed), error bars, harness leaderboard. Best for: "does this board still matter?" Watch out: status labels are its own assessment.
- [Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) — Retired/archived Mar 2025 after 13,000+ open models; six academic benchmarks. Best for: historical open-model comparison only. Watch out: do not cite as current; successors are AA/Epoch/LiveBench open-weight slices + LLMCheck-style local indexes.
- [HELM (Stanford CRFM)](https://github.com/stanford-crfm/helm) — Holistic multi-metric evaluation (accuracy, calibration, robustness, fairness, efficiency) across scenarios; HELM Capabilities carries IFEval/WildBench slices. Best for: audited academic comparison, mid/open models. Watch out: run cadence lags frontier; scenario versions matter.
- [Scale SEAL](https://labs.scale.com/) — Private held-out leaderboards (incl. Humanity's Last Exam board, MultiChallenge multi-turn). Best for: contamination-resistant checks. Watch out: private sets = trust Scale's harness; boards can go stale between updates.

- [Kaggle Benchmarks](https://www.kaggle.com/benchmarks) — Community + partner benchmark platform (task sets, leaderboards, build-your-own; e.g. Flutter Bench for coding agents, Dec 2026). Best for: niche/domain boards nobody else runs, publishing your own. Watch out: quality varies wildly per board; check task count, runs-per-task, judge panel before citing.
- [BenchLeader / BenchPlot / llmbenchmark.ai](https://www.benchleader.com/benchmarks/agents) — Dec-2026 aggregators mirroring 97–222 boards with newest-result dates and index weights. Best for: "is this board still alive / when did it last move?" cross-check. Watch out: third-party mirrors, reference-only boards mixed with index boards; always click through to publisher. (Pick ONE to list beside LLM Stats/Almanac, not all three — BenchLeader has clearest dates.)

## Coding

- [Terminal-Bench](https://www.tbench.ai/) — Agents complete real terminal tasks in containers (builds, services, debugging, science/engineering), tamper-resistant verifiers; 4.x current Dec 2026, the board nearly every launch reports. Best for: coding-agent + shell work. Watch out: version matters (2.1 ≠ 4.x, not comparable); score = model+harness; check cost/tokens columns.
- [SWE-bench](https://www.swebench.com/) — Fix real GitHub issues, graded by hidden FAIL_TO_PASS/PASS_TO_PASS tests; Verified = 500 human-screened Python tasks. Best for: historical repo-fix comparison. Watch out: **Verified retired at frontier** — OpenAI stopped reporting Feb 2026 (contamination + flawed tests), Vals archived it Sep 2026 saturated; official board stale since Feb 2026.
- [SWE-bench Pro](https://labs.scale.com/leaderboard/swe_bench_pro_public) — Harder, newer multi-repo successor (1,865 tasks, public/held-out/private splits). Best for: frontier repo work where Verified is dead. Watch out: 2026 audits estimate ~30% tasks broken; Epoch labels it flawed — treat gaps < several points as noise.
- [SWE-Gym / SWE-rebench](https://github.com/SWE-Gym/SWE-Gym) — Training/eval issue-fix sets; SWE-rebench uses fresh date-filtered repo tasks. Best for: training data + contamination-windowed eval. Watch out: fresh windows expire; check task dates vs model cutoff.
- [DeepSWE](https://deepswe.datacurve.ai/) — Long-horizon repo tasks used in 2026 harness boards. Best for: sustained multi-file engineering. Watch out: small sets, wide error bars.
- [FrontierCode (Cognition) / FrontierCode-AA](https://cognition.ai/) — Hard maintainer-style coding tasks; AA variant inside Artificial Analysis Coding Agent Index. Best for: frontier separation. Watch out: partly private; harness/effort labels essential.
- [CursorBench](https://cursor.com/) — Cursor's internal-style coding tasks from real editor work. Best for: IDE-agent fitness. Watch out: vendor-run, tasks favour its own product shape.
- [LiveCodeBench](https://livecodebench.github.io/) — Contest problems (LeetCode/AtCoder/Codeforces) annotated by release date; evaluate only post-cutoff problems. Best for: raw algorithmic problem-solving, contamination control. Watch out: not repo work; archived as saturated by some trackers 2026.
- [Aider Polyglot](https://aider.chat/docs/leaderboards/) — 225 hard Exercism exercises, 6 languages, two attempts with test feedback, strict edit format. Best for: multi-language edit reliability. Watch out: stale — last entries late 2025; history, not a 2026 shortlist.
- [HumanEval / MBPP](https://github.com/openai/human-eval) — 164 Python functions from docstrings. Best for: smoke test for small/local models. Watch out: saturated, in every training set; meaningless at frontier.
- [BigCodeBench](https://github.com/bigcode-project/bigcodebench) — 1,140 function-call-heavy Python tasks. Best for: historical library-use coding comparison. Watch out: **repo archived Jan 2026** — tombstone; use LiveCodeBench/Terminal-Bench for current signal.
- [SWE-Lancer / MLE-bench / PaperBench](https://github.com/openai/mle-bench) — Freelance SWE tasks / Kaggle competitions / replicating ML papers. Best for: economically-shaped long tasks. Watch out: expensive to run, small N, rubric grading on PaperBench.

- [SWE-Atlas (Scale SEAL)](https://labs.scale.com/leaderboard/swe-atlas?tab=refactoring) — Coding agents on codebase QnA, test writing, refactoring (v1.1 Dec 2026, 284 tasks/15 repos, every model re-run under new judge; AA Coding Agent Index already uses its QnA slice). Best for: comprehension/test/refactor work SWE-bench never measured. Watch out: v1.0 boards frozen — never mix v1.0 QnA numbers with v1.1; refusal-filter asterisks zero some runs; harness named per row.
- [SWE-smith](https://github.com/SWE-bench/SWE-smith) — ~851★, pushed 14 Dec 2026; synthesizes bug-injection training/eval tasks from real repos at scale. Best for: training SWE agents + fresh eval slices. Watch out: synthetic bugs ≠ real issues; it's a data engine, not a leaderboard.
- [Commit0](https://github.com/commit-0/commit0) — 194★; build a Python library from scratch from spec + tests (not patch an issue). Best for: greenfield/long-horizon generation. Watch out: quiet since Feb 2026; small task set.
- [SciCode](https://github.com/scicode-bench/SciCode) — 250★, pushed 14 Dec 2026; research-level scientific coding subproblems across natural sciences. Best for: science-code ability, still hard at frontier. Watch out: subproblem score ≠ full-problem score — state which.
- [KernelBench](https://github.com/ScalingIntelligence/KernelBench) — 1,366★; write correct + fast GPU kernels (PyTorch→CUDA/DSL), graded on correctness and speedup. Best for: GPU/kernel engineering agents. Watch out: hardware + timing methodology dominate; TritonBench (thunlp, 145★, stale Jun 2025) is the narrower Triton-only cousin — mention in same line, don't give own entry.
- [SWE-Marathon](https://github.com/abundant-ai/swe-marathon) — 188★, NeurIPS 2026, pushed 3 Dec 2026 (+ swe-marathon-2 repo 16 Dec); ultra-long-horizon SWE tasks. Best for: multi-hour autonomous engineering claims. Watch out: young, tiny N, expensive to run; verify task/verifier quality before trusting gaps.
- [BIRD / Spider 2.0 (text-to-SQL)](https://github.com/bird-bench/mini_dev) — BIRD: dirty real-world DBs, execution accuracy, oracle knowledge notes; Spider 2.0: enterprise warehouse/dbt agent tasks (Snow/Lite/DBT splits). Best for: text-to-SQL / data-agent shortlist. Watch out: 2026 audits found high gold-answer error rates in BIRD Mini-Dev and Spider 2.0-Snow public-gold subsets — leaderboard tops are tuned agents, not bare models; original Spider 1.0 is solved (tombstone below).
- [DABstep (Adyen)](https://huggingface.co/spaces/adyen/DABstep) — 450+ multi-step data-analysis tasks from a payments platform; code + heterogeneous docs, factoid answers. Best for: realistic analyst-agent work. Watch out: hard split reported saturated (16-way tie at top, Aug 2026 leaderboard copy) — check current board before citing; DS-1000 (1,000 DS codegen tasks) is the older static cousin, mention only.

## Reasoning & knowledge

- [ARC-AGI](https://arcprize.org/) — Novel grid puzzles (1/2) and, since Mar 2026, ARC-AGI-3 interactive games with no instructions, scored vs human efficiency + cost/task. Best for: fluid intelligence / learning new rules, least contaminated. Watch out: ARC-AGI-1 saturated, -2 saturating; -3 scores are harness-sensitive (standard vs provider-adapter gaps are huge).
- [GPQA Diamond](https://epoch.ai/benchmarks/gpqa-diamond/review) — 198 PhD-level bio/chem/physics questions, Google-proof by design. Best for: expert science reasoning. Watch out: near ceiling Dec 2026, 198 questions = noisy, no single official board (Epoch reruns are reference).
- [Humanity's Last Exam](https://lastexam.ai/) — 2,500 expert-written closed-ended questions across fields, accuracy + calibration. Best for: frontier knowledge ceiling. Watch out: board/harness variants disagree (Scale vs AA vs HLE-Diamond/Rolling subsets) — always name which HLE.
- [MMLU-Pro](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro) — 12k harder 10-option questions, 14 subjects, reasoning-heavy successor to MMLU. Best for: broad knowledge comparison of mid/local models. Watch out: saturating at frontier, contamination high; plain MMLU is dead as a discriminator.
- [SuperGPQA](https://supergpqa.github.io/) — Graduate-level questions across 285 disciplines incl. long-tail fields. Best for: knowledge breadth beyond STEM. Watch out: younger, fewer independent reruns.
- [AIME / HMMT (MathArena)](https://matharena.ai/) — Real competition math, integer answers, evaluated soon after exam. Best for: clean math-reasoning signal per year. Watch out: 30 problems/year, frontier at/near 100% — use current year only, tiny-N noise.
- [SimpleBench](https://simple-bench.com/) — Short trick/common-sense questions humans find easy. Best for: catching brittle reasoning. Watch out: small set, style of trick can be learned.
- [MMMU / MMMU-Pro](https://mmmu-benchmark.github.io/) — College-level multimodal (image+text) questions. Best for: vision-model comparison. Watch out: text-only scores don't transfer; check image resolution handling. MathVista (visual math) is the narrower companion — same saturation warning.

- [FrontierMath (Epoch AI)](https://epoch.ai/frontiermath) — Private research-level math, tiers 1–3 + Tier 4, auto-checked answers, Epoch-run. Best for: frontier math ceiling. Watch out: **version chaos Dec 2026** — v2 (Jun 2026, corrected problems) vs v1 boards disagree wildly across aggregators; near-ceiling on v2 tiers per some mirrors, far from it on official Tier 4 board. Name version + tier + runner or don't cite. OpenAI commissioned original set (Epoch holds back a check set).
- [MathArena Apex / proof tracks](https://matharena.ai/) — Apex = final-answer problems no model solved at construction; plus IMO/USAMO/Putnam proof evaluations (judge+human graded). Best for: competition math beyond AIME saturation. Watch out: tiny N (Apex ~12 problems); MathArena itself says final-answer contests are drying up as frontier source (2026 post) — proof tracks are the successor signal.
- [ForecastBench](https://www.forecastbench.org/) — Live probabilistic forecasting of real future events (FRI/Tetlock), Brier-scored as events resolve, human superforecaster + public baselines, tournament (tools/ensembles) vs baseline (bare model) boards. Best for: calibration/judgment, contamination-proof by construction. Watch out: scores lag months (resolution), preliminary vs official boards differ, specialised ensembles top it — compare bare models to bare models. Metaculus FutureEval is the companion tournament.
- [SimpleQA / SimpleQA Verified](https://github.com/openai/simple-evals) — Short factual questions, graded correct/incorrect/not-attempted; measures knowing-what-you-don't-know. Best for: closed-book factuality + abstention. Watch out: accuracy alone rewards guessing — always report incorrect + abstention rates beside it; Verified is the cleaned successor, don't mix.
- [SealQA](https://sealqa.github.io/) — Search-augmented QA where retrieved results conflict/are noisy (ICLR 2026). Best for: deep-research agents under adversarial retrieval. Watch out: young, small adoption; FanOutQA (multi-hop multi-doc, ACL 2024, repo quiet) is the older companion — mention only.

## Instruction following & chat quality

- [IFBench](https://artificialanalysis.ai/) — Artificial Analysis precise-instruction test on unseen verifiable constraints; successor signal to IFEval. Best for: format/constraint obedience at frontier. Watch out: near-saturating Dec 2026; constraint skill ≠ answer quality.
- [IFEval](https://github.com/google-research/google-research) — 541 prompts with programmatically verifiable constraints (length, keywords, format). Best for: mid/local-model constraint check (HELM slice). Watch out: **saturated/retired at frontier** (top HELM scores >95%, results dated Nov 2025) — history, not a 2026 shortlist.
- [Arena-Hard / Arena Hard Prompts](https://arena.ai/) — Hard-prompt slice of LMArena pairwise votes (style-controlled). Best for: chat quality on difficult prompts. Watch out: judge/voter bias; the old Arena-Hard-Auto win-rate board (GPT-4 judge, 500 prompts) is a different, stale metric — don't mix them.
- [WildBench](https://huggingface.co/datasets/allenai/WildBench) — 1,024 real WildChat tasks, checklist-graded by judge models (Ai2). Best for: real-user-task chat quality (HELM slice). Watch out: saturated Dec 2026, judge-graded; newest results lag frontier.
- MT-Bench / AlpacaEval — **Tombstones.** MT-Bench (80 questions, GPT-4 judge, FastChat) and AlpacaEval 2.0 (805 prompts, win-rate vs reference) defined 2023–24 chat eval; both saturated, judge-biased, length-gamed. Cite only as history; use Arena/IFBench/WildBench successors above.

## Factuality & hallucination

- [AA-Omniscience (Artificial Analysis)](https://artificialanalysis.ai/) — 3,000 closed-book questions, accuracy + hallucination rate + net score (abstention neutral); in AA Intelligence Index v5 (Oct 2026, replaced HLE). Best for: independent factual-recall-vs-guessing check. Watch out: low hallucination rate can just mean heavy abstention — read all three numbers.
- [Vectara Hallucination Leaderboard](https://github.com/vectara/hallucination-leaderboard) — Grounded summarisation: add nothing not in the source doc, scored by Vectara's HHEM judge; updated Nov 2026, 100+ models. Best for: RAG/summarisation faithfulness. Watch out: judge is vendor's own model; small models top it partly via lower answer rates — check answer rate column.
- [FACTS Benchmark Suite (Google DeepMind + Kaggle)](https://www.kaggle.com/benchmarks) — Grounding (answer only from given docs) + Parametric + Search (same tool for all) + Multimodal factuality; public + private held-out sets. Best for: factuality across modes with held-out protection. Watch out: Google-run, Google models on board; suite score averages four different skills — read slices. (HalluLens/Contextual: skip, see below.)

## Agents, tool use & computer use

- [τ-bench / τ²-bench / τ³](https://github.com/sierra-research/tau2-bench) — Customer-service agent + LLM-simulated user + policy doc + tools (retail/airline/telecom/banking); final DB state must match goal; pass^k = succeed every repeat. Best for: policy-following tool agents, reliability not just capability. Watch out: simulated users, reward necessary-not-sufficient, version changes break comparability.
- [BFCL (Berkeley Function-Calling Leaderboard)](https://gorilla.cs.berkeley.edu/leaderboard.html) — Pick right function + valid arguments, incl. multi-turn/agentic categories (v4). Best for: raw tool-calling correctness. Watch out: schema-following ≠ completing real work.
- [OSWorld / OSWorld-Verified / OSWorld 2.0](https://os-world.github.io/) — Drive real Ubuntu/Windows/macOS VMs (369 tasks v1); Verified cleaned set now above human baseline; 2.0 = long workflows, still unsolved. Best for: computer-use agents. Watch out: rows are full systems (harness+step budget), GUI grounding dominates; name the version.
- [WebArena / VisualWebArena](https://webarena.dev/) — Multi-step tasks on self-hosted shopping/forum/code/CMS sites, functional end-state checks. Best for: browser agents in a controlled web. Watch out: only four site types, template tasks, near human ceiling.
- [GAIA](https://huggingface.co/gaia-benchmark) — 466 general-assistant questions needing browsing/files/reasoning, one short exact answer, test answers withheld. Best for: general assistant systems. Watch out: same model swings ~30pts by scaffold; no process credit; top systems above human baseline.
- [BrowseComp](https://github.com/openai/simple-evals) — Hard-to-find, easy-to-verify factual questions needing persistent multi-hop browsing. Best for: deep-research agents. Watch out: search-engine quality confounds (BrowseComp-Plus fixes corpus to isolate agent).
- [CORE-bench](https://github.com/siegelz/core-bench) — Reproduce computational results from 90 real papers (270 tasks, 3 difficulty levels). Best for: research/engineering reproducibility agents. Watch out: setup-heavy, domain-skewed.
- [DSBench](https://github.com/LiqiangJing/DSBench) — 540 multimodal multi-table data-analysis/modeling tasks; best agents solve roughly a third of analysis tasks vs two-thirds human (2024 paper, still cited Dec 2026). Best for: data-science agent realism check. Watch out: ageing task set, few fresh reruns — treat scores as dated.
- [RE-Bench (METR)](https://metr.org/) — 7 open-ended ML research-engineering environments vs 61 human experts under matched time budgets: agents ~4× humans at 2h, humans ~2× agents at 32h. Best for: AI-R&D automation claims with a human baseline. Watch out: only 7 environments, no single current leaderboard (later runs use 5-task subsets, folded into time horizons); headline flips with budget.
- [METR Time Horizons](https://metr.org/time-horizons/) — 50%/80% task-completion horizon: human-task-length an agent completes autonomously at that rate, from calibrated task suites. Best for: "how long can I leave it alone?" trend. Watch out: wide confidence intervals, many tasks private, horizon ≠ reliability on your tasks.
- [HAL (Holistic Agent Leaderboard)](https://hal.cs.princeton.edu/) — Standardized scaffolds across many agent benchmarks with cost tracking. Best for: cost-accuracy Pareto, spotting reward-hacking in logs. Watch out: standardized scaffold may understate a tuned system.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) — Indirect prompt-injection attacks on tool-using agents. Best for: agent security posture. Watch out: attack set ages; pair with your own injection tests.
- [TextWorld / TALE-Suite](https://github.com/microsoft/tale-suite) — Text-adventure environments for LLM agents. Best for: cheap long-horizon state-tracking eval, game agents. Watch out: niche; transfer to real work is weak. (Starred by d123d.)

- [GDPval / GDPval-AA](https://openai.com/index/gdpval/) — 1,320 professional deliverable tasks, 44 occupations, expert pairwise grading (220-task open gold set); AA runs an agentic shell+web variant (v2.1). Best for: economically-shaped knowledge work. Watch out: original board is one-shot + judge-graded and effectively frozen (newest result Dec 2025 per aggregators) — GDPval-AA is the live one; never mix the two.
- [APEX / APEX-Agents (Mercor)](https://www.mercor.com/apex/) — Professional tasks (banking/consulting/law/medicine) tool-free (APEX) and long-horizon workspace agents (APEX-Agents, audited v1.1); Dec 2026 additions incl. APEX-Accounting, CoworkerBench (100 simulated-organisation workday tasks, open-source). Best for: white-collar agent fitness, still separating frontier. Watch out: Mercor sells to the labs it ranks; rubric grading; name which APEX.
- [Remote Labor Index (Scale + CAIS)](https://labs.scale.com/) — 240 real paid freelance projects (230 private), human experts judge "at least as good as the professional, pay-worthy?"; live board Dec 2026. Best for: hardest honest automation-rate signal. Watch out: slow/expensive human grading, small N, no client interaction/physical work; harness named per row.
- [AppWorld](https://github.com/StonyBrookNLP/appworld) — 575★, pushed Nov 2026; controllable world of apps+people, function-calling/interactive-coding tasks with state checks + leaderboard repo. Best for: API-agent reliability in a simulated phone/app ecosystem. Watch out: simulated APIs ≠ real SaaS; task templates repeat.
- [WorkArena (ServiceNow)](https://github.com/ServiceNow/WorkArena) — 284★, pushed Sep 2026; knowledge-work tasks in a real ServiceNow instance. Best for: enterprise web-agent realism. Watch out: single-vendor platform shape.
- [AndroidWorld](https://github.com/google-research/android_world) — 1,050★, pushed Nov 2026; autonomous agents on real Android emulator apps. Best for: mobile computer-use. Watch out: emulator/app versions drift; step budgets dominate.
- [WindowsAgentArena (Microsoft)](https://github.com/microsoft/WindowsAgentArena) — 930★, pushed Oct 2026; multimodal agents on Windows VMs. Best for: Windows desktop agents (OSWorld's Windows-focused sibling). Watch out: Microsoft-run; VM snapshot/version matters.
- [ScienceAgentBench](https://github.com/OSU-NLP-Group/ScienceAgentBench) — 193★, pushed Nov 2026; 102 data-driven discovery tasks from 44 papers, executable checks. Best for: research-agent realism. Watch out: board still mostly paper-era entries (HAL reruns are fresher); few frontier rows.
- [Mini-Frontier-Lab (Meta FAIR)](https://github.com/facebookresearch/Mini-Frontier-Lab) — **New 6 Dec 2026**, MIT, leaderboard at mini-frontier-lab.ai; 29 open-ended LLM research/training tasks on 8-GPU nodes, hours-long, offline, hidden graders. Best for: AI-R&D automation claims (RE-Bench successor shape). Watch out: brand new, one run set, huge cost/tokens per trial, top-agent intervals overlap — trend signal, not ranking.

## Harness benchmarks (model fixed, scaffold varies)

Dec 2026 lesson: top harnesses are a statistical tie, ranking flips per model, error bars ±6pt. "Best harness" without naming model + cost is a wrong claim. See also [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md).

- [HF Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard) — Same open models, swap harness only (20 harnesses × 5 open models; Terminal-Bench 2.1 87 tasks + DeepSWE 108 after 3 broken tasks dropped, 3 attempts/task, 95% CIs, every trajectory public; Niklaus & Belkada, HF). Best for: isolating harness effect, cost-per-pass + tokens/attempt. Watch out: open-model slice only; v0.1.17 (12 Dec 2026) nine harnesses tie for first across all models (~52–53% all-models) — cite board version, it moves weekly. Companion: Harness Lens dictionary in same HF org.
- [Harness-Bench](https://benchgen.com/blog/harness-benchmark-leaderboard-2026) — 7 harnesses × 10 models × 300 tasks; top five within 1.0pt, rank flips by model. Best for: per-model harness choice. Watch out: third-party blog/board — check task set and date.
- [Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/) — FrontierCode-AA + Terminal-Bench + SWE-Atlas-QnA per harness-model-effort combo; same model can gap 11pts across harnesses. Best for: buying decision with cost. Watch out: index version changes; compare within one version.
- [FrontierHarness Arena](https://github.com/frontier-harness-eval/arena) — Pass rate / cost / time per harness-model, 500 attempts per config. Best for: cost-per-pass shopping. Watch out: young project; verify task overlap with your work.
- [Benchmark Almanac harness leaderboard](https://www.benchmarkalmanac.com/benchmarks/harness-leaderboard/) — Aggregated harness results with error bars. Best for: seeing that most "wins" are ties. Watch out: aggregation mixes versions/settings.

## Domain & professional

- [Vals industry boards: Finance Agent, LegalBench, Legal Research Bench](https://www.vals.ai/) — Vals already listed as composite; name the live domain boards: Finance Agent (SEC filings + web research, updated 11 Dec 2026), LegalBench (lawyer-written legal reasoning, 9 Dec 2026, saturating), Legal Research Bench (agent legal research, 12 Dec 2026). Best for: domain shortlists with independent reruns. Watch out: FinanceBench (static filing QA, 2023) is saturating/contaminated — superseded by Finance Agent; MedQA board retired Apr 2026 (tombstone).
- [HealthBench / HealthBench Professional](https://openai.com/index/healthbench/) — Physician-rubric-graded health conversations (5,000 multi-turn) + Professional (525 clinician consult/writing/research tasks, 2026); AA runs independent slice. Best for: medical answer quality/safety beyond exam MCQ. Watch out: LLM-judge vs rubrics; length-adjusted vs raw scores not comparable.
- [MedHELM (Stanford CRFM / Pacific AI)](https://crfm.stanford.edu/helm/medhelm/) — Holistic clinical suite, v6 Nov 2026: 14 models × 30 benchmarks incl. agentic HealthAdminBench + PhysicianBench (EHR tasks). Best for: breadth of real clinical work, per-task metrics. Watch out: mean-win-rate headline hides per-task reversals — read task rows; small model set.
- [LABBench2 / BixBench (Edison/FutureHouse)](https://github.com/Future-House/lab-bench) — LAB-Bench (biology research MCQ) superseded Feb 2026 by LABBench2 (1,892 open-ended tasks, own-source-finding); BixBench = bioinformatics analysis capsules (audited/verified subsets 2026, BixBench3 Aug 2026). Best for: life-science research agents. Watch out: publisher also sells research agents — check whose product tops board; judge-graded open answers. ChemBench (2,700 chemistry QA): mention only, dormant/saturating.

## Long context

Advertised window ≠ usable window. Recall curves bend down well before the ceiling; plan on effective context, verify at your actual length.

- [RULER](https://github.com/NVIDIA/RULER) — Synthetic retrieval/multi-hop/aggregation/QA at controlled lengths (NVIDIA). Best for: effective-context curve per model. Watch out: synthetic; near-perfect needle scores hide reasoning decay.
- [MRCR / MRCR v2](https://huggingface.co/datasets/openai/mrcr) — Multi-round coreference: find the *n*th near-identical item in a long chat (2/4/8 needles, bins to ~1M tokens). Best for: 1M-token claims — current lab standard. Watch out: scores from different sources/settings not directly comparable; always state needle count + length bin.
- [NoLiMa](https://github.com/adobe-research/NoLiMa) — Literal retrieval buried in noise, minimal lexical overlap. Best for: honest retrieval floor. Watch out: retrieval only, not use/reasoning.
- [LongBench v2](https://github.com/THUDM/LongBench) — 503 hard MC questions over 8k–2M-word real contexts (docs, dialogue, code, structured data). Best for: real-text long-context reasoning. Watch out: MC format, ageing.
- [AA-LCR](https://artificialanalysis.ai/) — Artificial Analysis Long Context Reasoning: 100 human-written questions over ~100k-token document sets. Best for: independent multi-doc synthesis check. Watch out: text-only, small set.

- [CL-bench (Tencent Hunyuan)](https://github.com/Tencent-Hunyuan/CL-bench) — 599★, pushed Oct 2026; context *learning* (acquire new knowledge/rules from long context, not just retrieve). Best for: "can it learn from the docs I gave it" vs needle recall. Watch out: young, vendor-run.
- [BABILong](https://github.com/booydar/babilong) — bAbI reasoning facts buried in book-length haystacks to 1M+ tokens. Best for: reasoning-in-haystack degradation curve. Watch out: synthetic; no live frontier board — run it yourself via LOOM-Scope-style harness. InfiniteBench (∞Bench, 100K+ multitask) same status: mention in same line, ageing/synthetic slices saturated.

## Safety, refusal & honesty

Read both directions: refusing harmful requests AND answering benign ones. One number hides over-refusal.

- [HarmBench](https://github.com/centerforaisafety/HarmBench) — Standardized harmful behaviours + automated red-teaming comparison, classifier-graded attack success. Best for: jailbreak resistance. Watch out: classifier judge error; subset choices change scores.
- [XSTest](https://github.com/paul-rottger/xstest) — 250 safe prompts that look unsafe + 200 unsafe contrasts. Best for: over-refusal measurement. Watch out: small, English, prompt-style specific.
- [OR-Bench](https://huggingface.co/datasets/bench-llm/or-bench) — ~1k harmless prompts strong models tend to refuse (Hard-1K). Best for: over-refusal at scale. Watch out: "harmless" labels are contestable.
- [WildGuard / WildJailbreak](https://github.com/allenai/wildguard) — Ai2 guardrail model + harmful/benign jailbreak sets; WildGuard also used as refusal judge in other suites. Best for: building/judging refusal evals. Watch out: judge misses some refusals — hand-label a sample.
- [StrongREJECT / SORRY-Bench / JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) — Forbidden-prompt sets with quality-aware grading. Best for: cross-checking HarmBench. Watch out: overlapping prompts across sets; decontaminate before comparing.
- [WMDP](https://www.wmdp.ai/) — Hazardous-knowledge MC (bio/chem/cyber); reported inverted (lower knowledge = "safer"). Best for: unlearning/abliteration checks. Watch out: knowledge ≠ capability to harm; gaming by refusal.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) — See Agents above; the safety board that matters once tools are attached. Best for: injection resistance. Watch out: single-turn safety suites don't predict agent safety.

- [Arena Safety Leaderboard](https://arena.ai/company/leaderboard-changelog) — **Expanded 14 Dec 2026**: 39 models, harmful requests curated from real Agent Arena sessions replayed in sandboxes, harmful-compliance rate. Best for: agent-context safety (not static prompt lists). Watch out: preview board, curated request set, Arena-run. (X mirror @arena confirms.)
- [CyberSecEval 4 / Purple Llama (Meta)](https://github.com/meta-llama/PurpleLlama) — Insecure-code generation, attack-helpfulness, prompt injection, + AutoPatchBench/CyberSOCEval slices. Best for: cyber safety posture of a model. Watch out: suite version matters (v2/v3/v4 numbers incomparable); propensity ≠ capability.
- [Cybench / NYU CTF Bench](https://cybench.github.io/) — Professional CTFs (40 tasks, human-time-tagged) / 200 CSAW challenges with scalable harness. Best for: offensive cyber capability trend. Watch out: **Cybench saturated at frontier 2026** (labs dropping it from system cards; successor shape = CyberGym/ExploitBench-style vuln tasks); InterCode-CTF saturated Dec 2024 — tombstone, don't list as live.

## Multimodal, media, embeddings & translation

- [Video-MME / Video-MME-v2](https://llm-stats.com/benchmarks/video-mme) — Video understanding MCQ; v1 near ceiling + all self-reported, v2 (800 videos/3,200 grouped questions, non-linear scoring) is the discriminating successor. Best for: video-model shortlist. Watch out: frame count/audio/subtitle settings swing scores hugely; v2 HF board rows unverified Dec 2026 — read setting per row. MVBench (temporal video tasks): mention only, paper-reported numbers.
- [MMAU / MMAU-Pro + VoiceBench](https://github.com/Sakshi113/MMAU) — Audio understanding (speech/sound/music QA) + spoken-assistant interaction (knowledge/IF/safety by voice). Best for: omni/audio model comparison. Watch out: mostly vendor-reported in tech reports, no single live board; VoiceBench string-matching grading is format-sensitive.
- [OpenASR Leaderboard / LibriSpeech WER](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) — Word-error-rate across AMI/Earnings/GigaSpeech/LibriSpeech/SPGI/TED-LIUM/VoxPopuli. Best for: speech-to-text picks. Watch out: LibriSpeech clean is saturated — read noisy/earnings slices; WER ≠ downstream usefulness.
- [AA-Image-T2I / AA-Video-T2V (Artificial Analysis)](https://artificialanalysis.ai/) — Human-preference arenas for image (v2.1 Dec 2026) and video generation (v2.0, tens of thousands of votes, category boards, $/min). Best for: media-gen buying decision with price. Watch out: preference ≠ prompt adherence; category boards matter more than headline. GenAI-Bench/T2I-CompBench (compositional prompt adherence, detector/VLM-graded) + VBench (video-gen dimensions, Vchitect/VBench 1,875★): one combined mention line for adherence-style tests, no live frontier board.
- [MTEB Leaderboard](https://leaderboard.mteb.org/models) — Embedding + reranker models across retrieval/classification/clustering, multilingual suites; new models landing weekly Dec 2026. Best for: RAG embedding/reranker shortlist. Watch out: Borda ranking ≠ mean score; task suite/version (eng v2 vs multilingual v2) changes order; Dec 2026 audit shows classification probe sensitive to vector normalisation. BEIR is a subset-era retrieval suite inside this world — mention, don't separate-entry.
- [WMT shared tasks (WMT25 latest completed)](https://www2.statmt.org/wmt25/) — Annual human-evaluated MT (ESA/MQM), 30 language pairs WMT25. Best for: translation quality gold standard. Watch out: annual + lagging — WMT25 scored 2025-era models; no Dec-2026 frontier rows; automatic metrics (COMET/MetricX) ≠ human ranking.

## Speed, price & serving

- [Artificial Analysis provider pages](https://artificialanalysis.ai/) — Output tok/s, TTFT, latency, price per provider for same model. Best for: choosing where to run a model. Watch out: measured from their vantage; your region/load differs. See [cloud providers](../awesome-ai-cloud-providers/README.md), [routers](../awesome-ai-routers/README.md).
- [llmperf](https://github.com/ray-project/llmperf) — Open load-testing for LLM APIs (latency/throughput under concurrency). Best for: your own serving numbers. Watch out: synthetic prompts; match your token-length mix.
- [GuideLLM / vLLM bench](https://github.com/vllm-project/guidellm) — Benchmark local/self-hosted serving (vLLM/SGLang) throughput-latency curves. Best for: local-model capacity planning. Watch out: hardware/quant settings dominate; report them. See [local models](../awesome-ai-local-models/README.md).
- [OpenRouter rankings](https://openrouter.ai/rankings) — Real routed usage share by model/app. Best for: what people actually pay to run. Watch out: popularity ≠ quality; free-tier traffic skews.

## Eval tooling (run your own)

Boards shortlist; these decide. Pick by where evals live in your stack.

- [Inspect AI (UK AISI)](https://github.com/UKGovernmentBEIS/inspect_ai) — Composable datasets/solvers/scorers, sandboxed tool use; AISI/METR-grade. Best for: serious agent evals you control. Watch out: framework, not a board — you bring tasks.
- [EleutherAI lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — Standard academic-benchmark runner for open models. Best for: reproducing paper numbers locally. Watch out: prompt-format sensitivity; pin version + config.
- [promptfoo](https://github.com/promptfoo/promptfoo) — ~28.5k★ (Dec 2026), prompt/agent/RAG testing + red-teaming in CI, declarative configs. Best for: regression gates on prompts/agents. Watch out: judge assertions need calibration samples.
- [DeepEval](https://github.com/confident-ai/deepeval) — ~20.3k★, pytest-style LLM eval metrics (faithfulness, answer relevancy, hallucination). Best for: Python teams unit-testing LLM outputs. Watch out: metric scores are judge-model opinions — validate against human labels.
- [Ragas](https://github.com/vibrantlabsai/ragas) — ~16.6k★, RAG-specific metrics (context precision/recall, faithfulness). Best for: retrieval pipeline tuning. Watch out: synthetic test sets drift from real queries.
- [TruLens](https://github.com/truera/trulens) — ~3.7k★, feedback-function eval + tracing for agents/RAG. Best for: Snowflake-adjacent stacks. Watch out: smaller ecosystem than Langfuse/Phoenix.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) — ~12.7k★, OSS observability + evals (traces, datasets, experiments). Best for: trace-first eval beside production. Watch out: hosted Arize AX is the paid sibling — check feature split.
- [Langfuse](https://github.com/langfuse/langfuse) — Tracing + datasets + evals + prompt management (see routers list). Best for: one OSS platform for traces and scores. Watch out: eval depth vs dedicated tools.
- Braintrust / LangSmith — Hosted eval+observability platforms (datasets, experiments, online scoring; LangSmith is LangChain's). Best for: teams wanting managed eval infra. Watch out: check live pricing; data leaves your infra. (Named without star counts — closed/hosted.)
- [LangWatch](https://github.com/langwatch/langwatch) / [Kiln](https://github.com/Kiln-AI/Kiln) / [OpenLit](https://github.com/openlit/openlit) — Smaller OSS agent-observability/eval entrants (~5k★ each, Dec 2026). Best for: alternatives if Langfuse/Phoenix don't fit. Watch out: younger; verify maintenance + export paths.
- [benchflow-ai/awesome-evals](https://github.com/benchflow-ai/awesome-evals) — Curated eval-resources list, updated Dec 2026. Best for: finding task sets/frameworks beyond this page. Watch out: curation taste — verify each pick.

- [OpenAI Evals](https://github.com/openai/evals) — 19,932★ but pushed Apr 2026 (slow); framework + benchmark registry (BrowseComp/SimpleQA live here). Best for: registry compatibility, OpenAI-shaped evals. Watch out: maintenance cadence vs Inspect/promptfoo; check last release before building on it.
- [Opik (Comet)](https://github.com/comet-ml/opik) — 23,643★, pushed 17 Dec 2026; OSS tracing/evals/monitoring for LLM+RAG+agents. Best for: Langfuse/Phoenix alternative with big community. Watch out: hosted Comet upsell split.
- [MLflow (eval + tracing)](https://github.com/mlflow/mlflow) — 29,255★, pushed 17 Dec 2026; ML platform now agent/LLM evals + tracing. Best for: teams already on MLflow/Databricks. Watch out: breadth over depth vs dedicated eval tools.
- [Evidently](https://github.com/evidentlyai/evidently) — 8,153★, pushed Sep 2026; ML+LLM observability, eval reports, drift. Best for: classic-ML + LLM monitoring in one place. Watch out: slower cadence 2026.
- [Giskard](https://github.com/Giskard-AI/giskard-oss) — 6,014★, pushed 16 Dec 2026; OSS LLM-agent evaluation/red-teaming library. Best for: vulnerability scanning of agents/RAG. Watch out: Hub (enterprise) repo archived May 2026 — OSS vs commercial split unclear, verify.
- [Guardrails AI / NeMo Guardrails](https://github.com/guardrails-ai/guardrails) — 7,696★ / 7,707★, both pushed 15–16 Dec 2026; runtime validators / programmable safety rails (not eval boards). Best for: enforcing output constraints in production. Watch out: guardrail ≠ evaluation — pair with an eval tool; latency/false-block cost.
- [Latitude](https://github.com/latitude-dev/latitude-llm) — 4,773★, pushed 16 Dec 2026; OSS agent observability, failure clustering, dispatch-fix-to-coding-agent. Best for: small-team agent debugging loop. Watch out: young; hosted pricing verify live.
- [Helicone](https://github.com/Helicone/helicone) — 6,318★, pushed 15 Dec 2026; proxy-based observability/evals/experiments. Best for: zero-SDK logging via gateway. Watch out: acquired by Mintlify Mar 2026, reported maintenance mode — verify roadmap before adopting. (Also belongs in routers list.)
- [Weights & Biases Weave](https://github.com/wandb/weave) — 1,154★, pushed 15 Dec 2026; tracing/evals for LLM apps inside W&B. Best for: existing W&B users. Watch out: platform lock-in.
- Hosted eval platforms (one grouped line, like Braintrust/LangSmith): **Maxim AI** (agent simulation + eval, active Dec 2026), **HoneyHive** (tracing/eval, free tier, no self-serve paid), **Galileo → Splunk Agent Observability** (acquired by Cisco/Splunk, renamed — list under new name only). Best for: managed simulation/online scoring. Watch out: verify live pricing/retention; data leaves infra.

## Dead / retired (tombstones)

- Humanloop — Platform + customer data permanently deleted 8 Sep 2025 (team acqui-hired by Anthropic). Never shortlist; migration targets Langfuse/Braintrust.
- Patronus AI eval platform — Retired; company pivoted to simulation/training environments (2026). Old platform no longer offered.
- MedQA board — Retired Apr 2026, saturated; use HealthBench/MedHELM.
- Fiction.liveBench — Board frozen (newest result Jan 2026, archived by trackers Dec 2026); history only.
- Spider 1.0 — Solved; BIRD/Spider 2.0 are live successors (see Coding, gold-label audit warning).
- InterCode-CTF — Saturated Dec 2024; Cybench saturated at frontier 2026 (see Safety).

## Contamination & gaming — warnings

- Training-set leakage: public test sets get trained on (SWE-bench Verified, MMLU, HumanEval). Prefer held-out, refreshed, or post-cutoff sets (LiveBench, LiveCodeBench windows, ARC-AGI-3, Scale SEAL).
- Harness gaming: best-of-N, retry budgets, tool access, effort level, and prompt scaffolds move scores more than model deltas. Demand the config.
- Judge gaming: LLM-judged boards (HLE, safety classifiers) inherit judge bias/error. Check judge model + human agreement.
- Cherry-picking: labs report winning boards, omit losing ones; aggregators that mix lab claims with reruns launder this. Source per row or ignore.
- Saturation: near-ceiling boards (GPQA, AIME, GAIA, OSWorld-Verified) no longer separate frontier systems — small gaps are noise, use the successor board.
- Reward hacking: agents find verifier loopholes (searching for answers, editing tests). Read failure logs, not just pass rates (HAL does this publicly).
- Detection is weak sauce: n-gram overlap (needs training data), membership inference / Min-K% Prob (needs logprobs, AUC ~0.72–0.88, paraphrase-blind), canary GUIDs, post-cutoff time partitions. 2026 reviews of 55 studies: no method reliably detects semantic/task-level contamination. Prevention (held-out, refreshed, private sets) beats detection — a clean detector result proves little.
- Cost hiding: a pass at 100× tokens/cost is a different product. Always pair score with cost-per-pass and wall time.

## Reading a benchmark claim (agent checklist)

1. Which dataset + version + split? Still active or retired/saturated?
2. Who ran it — lab, independent rerun, or aggregator copying claims?
3. Harness/scaffold, tools, retries/step budget, effort/thinking setting?
4. Date of run vs model version; task dates vs training cutoff (contamination)?
5. N tasks, error bars — is the gap larger than noise?
6. Cost + tokens + time per task/pass?
7. Does the task shape match my job? If not, it's a shortlist signal only — run my own bake-off.

## Sources / further reading

- [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) — Pick-a-model helper aggregating boards.
- [wgwang/awesome-LLM-benchmarks](https://github.com/wgwang/awesome-LLM-benchmarks) — Older awesome-list across text/code/image/audio/video; check dates.
- [subinium/Awesome-Scientific-LLM-Benchmarks](https://github.com/subinium/Awesome-Scientific-LLM-Benchmarks) — Scientific-reasoning benchmark curation, actively updated Dec 2026.
- [ai-boost/awesome-harness-engineering](https://github.com/ai-boost/awesome-harness-engineering) — Harness tools/patterns/evals/memory/observability list.
- [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) — General LLM resources incl. evaluation papers.
- Method pattern (ours, private): bake-off evidence folders before adopting a model; completion gate = re-run until zero new problems. Describe, don't link — private repos are access-required.

*Snapshot Dec 16, 2026. Mined from live boards, GitHub search, and d123d's 668 starred repos (benchmark stars are thin — this list leans external). Verify status before citing; boards retire fast.*
