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
- [Artificial Analysis](https://artificialanalysis.ai/) — Independent reruns: Intelligence Index composite (reasoning/knowledge/math/coding/agents) plus speed, latency, price per model/provider. Best for: quality-vs-cost-vs-speed shortlist. Watch out: composite weights are editorial; check component scores.
- [LiveBench](https://livebench.ai/) — Contamination-limited questions refreshed per release: reasoning, math, coding, data analysis, language, research. Best for: fresh, objectively graded general ability. Watch out: release cadence lags frontier launches.
- [Epoch AI](https://epoch.ai/) — Independent reruns (GPQA etc.) + Capabilities Index stitching many benchmarks via item-response theory, plus compute/trend data. Best for: long-run capability trend, audited numbers. Watch out: index is a model of models; read methodology.
- [Vals AI](https://www.vals.ai/) — Independent industry-task benchmarks (legal, finance, coding) run on a fixed harness. Best for: professional-domain fitness. Watch out: archives saturated boards — archived ≠ current.
- [LLM Stats](https://llm-stats.com/benchmarks) — Aggregator mirroring 150+ benchmark boards with model catalog. Best for: finding who reports what. Watch out: mixes lab claims with reruns; check source per row.
- [Benchmark Almanac](https://www.benchmarkalmanac.com/benchmarks/) — Aggregator with per-benchmark status (active/saturated/flawed), error bars, harness leaderboard. Best for: "does this board still matter?" Watch out: status labels are its own assessment.
- [Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) — Retired/archived Mar 2025 after 13,000+ open models; six academic benchmarks. Best for: historical open-model comparison only. Watch out: do not cite as current; successors are AA/Epoch/LiveBench open-weight slices + LLMCheck-style local indexes.
- [HELM (Stanford CRFM)](https://github.com/stanford-crfm/helm) — Holistic multi-metric evaluation (accuracy, calibration, robustness, fairness, efficiency) across scenarios; HELM Capabilities carries IFEval/WildBench slices. Best for: audited academic comparison, mid/open models. Watch out: run cadence lags frontier; scenario versions matter.
- [Scale SEAL](https://labs.scale.com/) — Private held-out leaderboards (incl. Humanity's Last Exam board, MultiChallenge multi-turn). Best for: contamination-resistant checks. Watch out: private sets = trust Scale's harness; boards can go stale between updates.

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

## Reasoning & knowledge

- [ARC-AGI](https://arcprize.org/) — Novel grid puzzles (1/2) and, since Mar 2026, ARC-AGI-3 interactive games with no instructions, scored vs human efficiency + cost/task. Best for: fluid intelligence / learning new rules, least contaminated. Watch out: ARC-AGI-1 saturated, -2 saturating; -3 scores are harness-sensitive (standard vs provider-adapter gaps are huge).
- [GPQA Diamond](https://epoch.ai/benchmarks/gpqa-diamond/review) — 198 PhD-level bio/chem/physics questions, Google-proof by design. Best for: expert science reasoning. Watch out: near ceiling Dec 2026, 198 questions = noisy, no single official board (Epoch reruns are reference).
- [Humanity's Last Exam](https://lastexam.ai/) — 2,500 expert-written closed-ended questions across fields, accuracy + calibration. Best for: frontier knowledge ceiling. Watch out: board/harness variants disagree (Scale vs AA vs HLE-Diamond/Rolling subsets) — always name which HLE.
- [MMLU-Pro](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro) — 12k harder 10-option questions, 14 subjects, reasoning-heavy successor to MMLU. Best for: broad knowledge comparison of mid/local models. Watch out: saturating at frontier, contamination high; plain MMLU is dead as a discriminator.
- [SuperGPQA](https://supergpqa.github.io/) — Graduate-level questions across 285 disciplines incl. long-tail fields. Best for: knowledge breadth beyond STEM. Watch out: younger, fewer independent reruns.
- [AIME / HMMT (MathArena)](https://matharena.ai/) — Real competition math, integer answers, evaluated soon after exam. Best for: clean math-reasoning signal per year. Watch out: 30 problems/year, frontier at/near 100% — use current year only, tiny-N noise.
- [SimpleBench](https://simple-bench.com/) — Short trick/common-sense questions humans find easy. Best for: catching brittle reasoning. Watch out: small set, style of trick can be learned.
- [MMMU / MMMU-Pro](https://mmmu-benchmark.github.io/) — College-level multimodal (image+text) questions. Best for: vision-model comparison. Watch out: text-only scores don't transfer; check image resolution handling. MathVista (visual math) is the narrower companion — same saturation warning.

## Instruction following & chat quality

- [IFBench](https://artificialanalysis.ai/) — Artificial Analysis precise-instruction test on unseen verifiable constraints; successor signal to IFEval. Best for: format/constraint obedience at frontier. Watch out: near-saturating Dec 2026; constraint skill ≠ answer quality.
- [IFEval](https://github.com/google-research/google-research) — 541 prompts with programmatically verifiable constraints (length, keywords, format). Best for: mid/local-model constraint check (HELM slice). Watch out: **saturated/retired at frontier** (top HELM scores >95%, results dated Nov 2025) — history, not a 2026 shortlist.
- [Arena-Hard / Arena Hard Prompts](https://arena.ai/) — Hard-prompt slice of LMArena pairwise votes (style-controlled). Best for: chat quality on difficult prompts. Watch out: judge/voter bias; the old Arena-Hard-Auto win-rate board (GPT-4 judge, 500 prompts) is a different, stale metric — don't mix them.
- [WildBench](https://huggingface.co/datasets/allenai/WildBench) — 1,024 real WildChat tasks, checklist-graded by judge models (Ai2). Best for: real-user-task chat quality (HELM slice). Watch out: saturated Dec 2026, judge-graded; newest results lag frontier.
- MT-Bench / AlpacaEval — **Tombstones.** MT-Bench (80 questions, GPT-4 judge, FastChat) and AlpacaEval 2.0 (805 prompts, win-rate vs reference) defined 2023–24 chat eval; both saturated, judge-biased, length-gamed. Cite only as history; use Arena/IFBench/WildBench successors above.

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

## Harness benchmarks (model fixed, scaffold varies)

Dec 2026 lesson: top harnesses are a statistical tie, ranking flips per model, error bars ±6pt. "Best harness" without naming model + cost is a wrong claim. See also [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md).

- [HF Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard) — Same open models, swap harness only (20 harnesses × 5 open models; Terminal-Bench 2.1 87 tasks + DeepSWE 108 after 3 broken tasks dropped, 3 attempts/task, 95% CIs, every trajectory public; Niklaus & Belkada, HF). Best for: isolating harness effect, cost-per-pass + tokens/attempt. Watch out: open-model slice only; v0.1.17 (12 Dec 2026) nine harnesses tie for first across all models (~52–53% all-models) — cite board version, it moves weekly. Companion: Harness Lens dictionary in same HF org.
- [Harness-Bench](https://benchgen.com/blog/harness-benchmark-leaderboard-2026) — 7 harnesses × 10 models × 300 tasks; top five within 1.0pt, rank flips by model. Best for: per-model harness choice. Watch out: third-party blog/board — check task set and date.
- [Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/) — FrontierCode-AA + Terminal-Bench + SWE-Atlas-QnA per harness-model-effort combo; same model can gap 11pts across harnesses. Best for: buying decision with cost. Watch out: index version changes; compare within one version.
- [FrontierHarness Arena](https://github.com/frontier-harness-eval/arena) — Pass rate / cost / time per harness-model, 500 attempts per config. Best for: cost-per-pass shopping. Watch out: young project; verify task overlap with your work.
- [Benchmark Almanac harness leaderboard](https://www.benchmarkalmanac.com/benchmarks/harness-leaderboard/) — Aggregated harness results with error bars. Best for: seeing that most "wins" are ties. Watch out: aggregation mixes versions/settings.

## Long context

Advertised window ≠ usable window. Recall curves bend down well before the ceiling; plan on effective context, verify at your actual length.

- [RULER](https://github.com/NVIDIA/RULER) — Synthetic retrieval/multi-hop/aggregation/QA at controlled lengths (NVIDIA). Best for: effective-context curve per model. Watch out: synthetic; near-perfect needle scores hide reasoning decay.
- [MRCR / MRCR v2](https://huggingface.co/datasets/openai/mrcr) — Multi-round coreference: find the *n*th near-identical item in a long chat (2/4/8 needles, bins to ~1M tokens). Best for: 1M-token claims — current lab standard. Watch out: scores from different sources/settings not directly comparable; always state needle count + length bin.
- [NoLiMa](https://github.com/adobe-research/NoLiMa) — Literal retrieval buried in noise, minimal lexical overlap. Best for: honest retrieval floor. Watch out: retrieval only, not use/reasoning.
- [LongBench v2](https://github.com/THUDM/LongBench) — 503 hard MC questions over 8k–2M-word real contexts (docs, dialogue, code, structured data). Best for: real-text long-context reasoning. Watch out: MC format, ageing.
- [AA-LCR](https://artificialanalysis.ai/) — Artificial Analysis Long Context Reasoning: 100 human-written questions over ~100k-token document sets. Best for: independent multi-doc synthesis check. Watch out: text-only, small set.

## Safety, refusal & honesty

Read both directions: refusing harmful requests AND answering benign ones. One number hides over-refusal.

- [HarmBench](https://github.com/centerforaisafety/HarmBench) — Standardized harmful behaviours + automated red-teaming comparison, classifier-graded attack success. Best for: jailbreak resistance. Watch out: classifier judge error; subset choices change scores.
- [XSTest](https://github.com/paul-rottger/xstest) — 250 safe prompts that look unsafe + 200 unsafe contrasts. Best for: over-refusal measurement. Watch out: small, English, prompt-style specific.
- [OR-Bench](https://huggingface.co/datasets/bench-llm/or-bench) — ~1k harmless prompts strong models tend to refuse (Hard-1K). Best for: over-refusal at scale. Watch out: "harmless" labels are contestable.
- [WildGuard / WildJailbreak](https://github.com/allenai/wildguard) — Ai2 guardrail model + harmful/benign jailbreak sets; WildGuard also used as refusal judge in other suites. Best for: building/judging refusal evals. Watch out: judge misses some refusals — hand-label a sample.
- [StrongREJECT / SORRY-Bench / JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) — Forbidden-prompt sets with quality-aware grading. Best for: cross-checking HarmBench. Watch out: overlapping prompts across sets; decontaminate before comparing.
- [WMDP](https://www.wmdp.ai/) — Hazardous-knowledge MC (bio/chem/cyber); reported inverted (lower knowledge = "safer"). Best for: unlearning/abliteration checks. Watch out: knowledge ≠ capability to harm; gaming by refusal.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) — See Agents above; the safety board that matters once tools are attached. Best for: injection resistance. Watch out: single-turn safety suites don't predict agent safety.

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

- [openai/evals](https://github.com/openai/evals) — Open eval framework + registry; build your own instead of trusting boards.
- [UK AISI Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) — Composable eval framework (datasets/solvers/scorers, sandboxed tools), used by METR/AISIs.
- [EleutherAI lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — Standard academic-benchmark runner for open models.
- [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) — Pick-a-model helper aggregating boards.
- [wgwang/awesome-LLM-benchmarks](https://github.com/wgwang/awesome-LLM-benchmarks) — Older awesome-list across text/code/image/audio/video; check dates.
- [subinium/Awesome-Scientific-LLM-Benchmarks](https://github.com/subinium/Awesome-Scientific-LLM-Benchmarks) — Scientific-reasoning benchmark curation, actively updated Dec 2026.
- [ai-boost/awesome-harness-engineering](https://github.com/ai-boost/awesome-harness-engineering) — Harness tools/patterns/evals/memory/observability list.
- [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) — General LLM resources incl. evaluation papers.
- Method pattern (ours, private): bake-off evidence folders before adopting a model; completion gate = re-run until zero new problems. Describe, don't link — private repos are access-required.

*Snapshot Dec 16, 2026. Mined from live boards, GitHub search, and d123d's 668 starred repos (benchmark stars are thin — this list leans external). Verify status before citing; boards retire fast.*
