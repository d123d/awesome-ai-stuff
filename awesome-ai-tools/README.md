# Awesome AI Tools

The working toolbox around the models: coding agents, media/3D pipelines, voice, RAG/data, evals, browser agents, automation, training, cloud GPU — curated by job for an AI agent assembling a stack. Dec 2026 snapshot; stars Dec 2026, verify live. Distilled from d123d's sister list [d123d/awesome-ai-tools](https://github.com/d123d/awesome-ai-tools) (sister list, access may be required — 420+ entries Nov 2026) plus live starred repos (668, Dec 2026).

Siblings: [root](../README.md) · [free cloud providers](../awesome-ai-free-cloud-providers/README.md) · [cloud providers](../awesome-ai-cloud-providers/README.md) · [local models](../awesome-ai-local-models/README.md) · [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md) · [routers](../awesome-ai-routers/README.md) · [benchmarks](../awesome-ai-benchmarks/README.md) · [skills](../awesome-ai-skills/README.md)

## How to choose / use

1. Pick by job, not hype: one tool per job, open/free-tier first, paid only where quality gap is proven by your own bake-off (see [benchmarks](../awesome-ai-benchmarks/README.md)).
2. Prefer tools agents can drive: CLI/API/MCP + machine-readable output beats a pretty GUI. If it has a skill, install the skill too (see [skills](../awesome-ai-skills/README.md)).
3. Check license + data path before use: local/open-weights for private material; hosted tools see your inputs.
4. Read source before installing agent-facing tools (skills/MCP/routers): credentials, unexpected network calls, instruction overrides = stop.
5. Expect churn: media-model tools especially. Pin versions, keep pipelines in plain files/scripts so a dead tool is swappable.

## ChatGPT, Codex and Claude alternatives and extensions

These repositories are free to browse. Local tools may need a running model or a paid provider account. Review permissions before enabling plugins or desktop control.

**Applications**

- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — Run Codex, Claude Code and other local agents in one interface and approve commands from a phone.
- [saadkamal/opensky](https://github.com/saadkamal/opensky) — Control desktop apps by voice or text on Windows, macOS and Linux. Supports local models.
- [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) — Use local speech recognition, a visible pointer and approval checks for desktop actions.
- [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) — Generate editable design artifacts locally with a choice of model providers.

**Plugins and examples**

- [obra/superpowers](https://github.com/obra/superpowers) — Add planning, test-driven development and code review skills to coding agents.
- [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) — Capture lessons from completed work and reuse them in later planning and review.
- [openai/plugins](https://github.com/openai/plugins) — Study official Codex plugin manifests and how skills and integrations fit together.
- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — Browse Anthropic’s own plugins for Claude Code and inspect their configuration.
- [openai/openai-apps-sdk-examples](https://github.com/openai/openai-apps-sdk-examples) — Build interactive ChatGPT components with example MCP servers. Check current SDK compatibility before reuse.

**Awesome lists**

- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Find Claude Code workflows, tools and extensions.
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) — Browse role-specific Claude Code subagents and compare their tool permissions.
- [hashgraph-online/awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) — Find Codex and ChatGPT plugins, skills and packaging resources.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — Discover MCP integrations by service and task.

**Archived reference**

- [langchain-ai/open_deep_research](https://github.com/langchain-ai/open_deep_research) — **Archived.** Study how a configurable research agent gathers sources and writes reports. Treat the code as a historical reference.

## Coding agents & harnesses (detail in sibling list)

Full comparison: [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md). Shortlist only here.

- [Claude Code](https://claude.com/product/claude-code) — Anthropic terminal coding agent. Best for: deep repo work. Watch out: paid; harness rank flips per model (see benchmarks).
- [OpenAI Codex](https://openai.com/codex/) — OpenAI coding agent. Best for: parallel/cloud tasks. Watch out: paid.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) — Google open-source terminal agent. Best for: free-tier Gemini in terminal. Watch out: limits change.
- [OpenCode](https://opencode.ai/) — Open-source provider-agnostic coding agent. Best for: any-model/local. Watch out: quality = model you plug in.
- [Aider](https://github.com/Aider-AI/aider) — Pair-programming in terminal over your git repo. Best for: controlled edits + commits. Watch out: less autonomous by design.
- [OpenHands](https://github.com/OpenHands/OpenHands) — Open AI-driven development platform. Best for: self-hosted agent dev. Watch out: infra to run.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) — Issue→patch agent, any LM. Best for: benchmark/research scaffold. Watch out: research tool, not product.
- [Continue](https://github.com/continuedev/continue) — Open-source coding agent in editor. Best for: IDE-native, model choice. Watch out: extension churn.
- [Crush](https://github.com/charmbracelet/crush) — Charm terminal coding agent. Best for: TUI lovers, multi-provider. Watch out: younger ecosystem.
- [OpenClaw](https://github.com/openclaw/openclaw) — Self-hosted personal-agent gateway (chat channels, schedules, skills). Best for: always-on personal agent. Watch out: you operate it; security is yours.
- [Muse Code](https://dev.meta.ai/products/muse-code) — Meta terminal/CI coding agent on Muse Spark/Ember/Wonder. Best for: cheapest frontier-ish coding subscription ($5/mo Everyday, Dec 2026). Watch out: Contributor mode (training on your content) default — turn off for private code.
- [Muse](https://muse.ai) — Meta personal AI agent (app/web/WhatsApp) running on its own cloud VM: email, calendar, bookings, purchases with approval, goals that keep working. Best for: always-on personal agent without self-hosting. Watch out: US/Canada, free tier capped (Power $20/Maximum $100); closed product, no model choice.

## Agent frameworks, memory & orchestration

- [LangChain](https://github.com/langchain-ai/langchain) — Agent engineering platform, 150k★ (Dec 2026). Best for: ecosystem breadth. Watch out: abstraction weight; pin versions.
- [LangGraph](https://github.com/langchain-ai/langgraph) — Resilient stateful agent graphs, 46k★ (Dec 2026). Best for: controllable multi-step agents. Watch out: learning curve.
- [Langflow](https://github.com/langflow-ai/langflow) — Visual agent/RAG workflow builder, 157k★ (Dec 2026). Best for: prototyping pipelines visually. Watch out: visual graphs rot; export to code.
- [Dify](https://github.com/langgenius/dify) — Agentic workflows + RAG platform, self-host/cloud. Best for: team LLM apps. Watch out: platform lock-in shapes.
- [CrewAI](https://github.com/crewAIInc/crewAI) — Role-playing multi-agent orchestration, 62k★ (Dec 2026). Best for: quick multi-agent demos. Watch out: token burn; determinism weak.
- [smolagents](https://github.com/huggingface/smolagents) — Barebones code-thinking agents (HF). Best for: minimal scaffold to learn/extend. Watch out: bring your own everything.
- [mem0](https://github.com/mem0ai/mem0) — Memory layer for agents/apps, 70k★ (Dec 2026). Best for: persistent user/agent memory. Watch out: memory = private data; scope + retention.
- [Letta](https://github.com/letta-ai/letta) — Stateful agents with self-editing memory. Best for: long-lived agents. Watch out: operational complexity.
- [Graphiti](https://github.com/getzep/graphiti) — Temporal knowledge graphs for agent memory, 33k★ (Dec 2026); hosted parent is Zep (Flex $125/mo Dec 2026 — not free hosted). Best for: facts that change over time. Watch out: graph infra overhead.
- [Temporal](https://temporal.io/) — Durable workflow engine. Best for: long-running agent turns/jobs that must not die mid-step. Watch out: serious infra; overkill for scripts.
- [LlamaIndex](https://github.com/run-llama/llama_index) — Document/RAG-first agent framework + LlamaParse document platform, 53,271★ MIT, pushed Dec 16, 2026. Free self-host; LlamaParse pay-as-you-go, 10,000 free credits/mo then $1.25/1,000 credits, Pro $500/mo with 500,000 credits + $1.00/1,000 overage; tiers 1–25 credits/page (Dec 2026; $1.50 quotes stale after vendor cut). Best for: private-document retrieval with citations. Watch out: LlamaIndex.TS deprecated upstream; hosted parsing is the bill.
- [DSPy](https://github.com/stanfordnlp/dspy) — Program-don't-prompt: typed signatures + optimizers compile prompts/fine-tunes per model, 39,550★ MIT, pushed Dec 2026. Free; pay your model provider. Best for: ML teams tuning pipelines against a metric. Watch out: optimizer runs burn tokens; needs eval data to shine.
- [Mastra](https://github.com/mastra-ai/mastra) — TypeScript agent framework (agents/workflows/memory/evals/Studio), 30,234★, pushed Dec 2026; core Apache-2.0, enterprise `ee/` dirs separately licensed. Hosted Free / Starter $25/mo / Team $250/mo (Dec 2026). Best for: TS web products. Watch out: check which folders your feature lives in before assuming Apache.
- [Agno](https://github.com/agno-agi/agno) — Python agent SDK + AgentOS runtime (REST/MCP serving), 43,524★ Apache-2.0, pushed Dec 16, 2026. SDK/runtime free at any scale; live control plane Pro $150/mo (Dec 2026). Best for: self-hosted agent platform. Watch out: you operate the runtime.
- [PydanticAI](https://github.com/pydantic/pydantic-ai) — Typed Python agents: validated tools/outputs, durable execution, realtime voice, 21,732★ MIT, pushed Dec 2026. Free; paired Logfire observability Team $49/mo (Dec 2026). Best for: structured records from agents. Watch out: hosting is your stack.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) — Lean multi-agent loop: handoffs, guardrails, sessions, tracing, voice; Python 31,307★ + JS, MIT, pushed Dec 2026, still pre-1.0 (0.26/0.27 Dec 2026; 1.0 alpha). Free; pay OpenAI tokens. Best for: OpenAI-native specialist handoffs. Watch out: pin versions; non-OpenAI adapters beta.
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) — The Claude Code loop as a library (files/shell/subagents/hooks/permissions), Python 8,805★ MIT + TypeScript (proprietary terms), pushed Dec 16, 2026, pre-1.0. Free SDK; pay Claude tokens. Best for: coding/computer-work agents. Watch out: Claude-only; TS package is not open source.
- [Google ADK](https://github.com/google/adk-python) — Code-first agent toolkit, Python 22,688★ Apache-2.0 + TS/Go/Java/Kotlin, 2.16 Dec 2026, pushed Dec 2026. Free; Google Cloud Agent Runtime billed per vCPU-hour (Dec 2026). Best for: Gemini/Google Cloud, multi-language teams. Watch out: Gemini-first gravity.
- [Vercel AI SDK](https://github.com/vercel/ai) — TypeScript AI toolkit: unified provider API, streaming chat UI hooks, tool-calling agents, 28,596★ Apache-2.0, v7.1 Dec 2026. Free; Vercel hosting paid. Best for: agents inside Next.js/web apps. Watch out: not a durable workflow engine by itself.
- [AG2](https://github.com/ag2ai/ag2) — Community fork of AutoGen by its original authors; 1.x async rewrite (`import ag2`), 5,134★ Apache-2.0, pushed Dec 16, 2026; old 0.2 API continues as AG2 Classic (maintenance). Best for: AutoGen-lineage multi-agent work. Watch out: three incompatible things answer to "AutoGen" — package names matter (`ag2` vs `autogen` vs `pyautogen`).
- [Haystack](https://github.com/deepset-ai/haystack) — deepset RAG/agent pipeline framework, 27,254★ Apache-2.0, pushed Dec 16, 2026; framework free/self-hosted, Studio free tier, Enterprise Platform custom (Dec 2026). Best for: production RAG pipelines with explicit components. Watch out: paid platform pricing unpublished — sales call.
- [Zep](https://github.com/getzep/zep) — Hosted temporal context-graph memory (Graphiti's commercial parent; Graphiti already listed), examples/integrations repo 5,048★ Apache-2.0. Free 10,000 credits/mo; Flex $125/mo, Flex Plus $375/mo (Dec 2026). Best for: shared multi-user memory with time-aware facts. Watch out: steep entry price vs mem0/Supermemory; pay on ingest.
- [Cognee](https://github.com/topoteretes/cognee) — Open-source agent memory SDK: knowledge graph + embeddings from your data, 34,045★ Apache-2.0, pushed Dec 16, 2026. Self-host free; cloud Standard $0 with 100M tokens then $0.10/1M, Premium $99/mo (Dec 2026). Best for: graph memory you run. Watch out: graph building calls your LLM — token bill is yours.
- [Supermemory](https://github.com/supermemoryai/supermemory) — Memory/context engine + app, local-runnable core, 32,218★ MIT (engine partly closed), pushed Dec 16, 2026. Free $5 credits/mo; Pro $19/mo, Max $100, Scale $399 with self-host option (Dec 2026). Best for: one memory across agents/apps. Watch out: metered credits; self-host gated to Scale.
- [Basic Memory](https://github.com/basicmachines-co/basic-memory) — Agent memory as plain Markdown files you own (MCP; Obsidian reads the same files), 4,977★ AGPL-3.0, pushed Dec 2026. Local free; Cloud $19/mo, Pro $99, Business $249 (Dec 2026). Best for: human-editable, no-lock-in memory. Watch out: model must remember to call the tools.
- Obsidian — Local Markdown vault app; the human half of Basic Memory-style setups. App free incl. commercial use, no account; optional Sync $4/user/mo billed yearly ($5 monthly), Publish $8/site/mo yearly (Dec 2026); closed source. Best for: notes-as-files agents and humans share. Watch out: community plugins run unsandboxed — vet like skills.
- [Hindsight](https://github.com/hindsightai/hindsight) — "Agent memory that learns," 74,042★ MIT, pushed Dec 16, 2026 (GitHub search find, not in brief). Cloud pay-per-token, $5 starter credit (Dec 2026). Best for: evaluating vs mem0/Zep. Watch out: new, benchmark claims self-reported — bake off before adopting.
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — Managed agent platform + open core, 189k★ (Dec 2026). Best for: hosted agent teams (research/content/ops). Watch out: platform, not a library; token burn.
- [AFFiNE](https://github.com/toeverything/AFFiNE) — Open knowledge-base/workspace (docs+whiteboard+DB), 83k★ (Dec 2026); cluster: AppFlowy, Memos, Logseq, Joplin. Best for: self-hosted second brain beside Obsidian. Watch out: pick one notes home; sync/backup is yours.
- [gbrain](https://github.com/garrytan/gbrain) — Opinionated OpenClaw/Hermes agent brain, 34k★ (Dec 2026). Best for: memory layer on personal agents. Watch out: opinionated; harness-coupled.
- [AWS Strands Agents](https://github.com/strands-agents/harness-sdk) — AWS model-driven agent SDK (Python/TypeScript, Rust preview), 9,503★ Apache-2.0, pushed Dec 16, 2026; free, pay model/hosting. Best for: Bedrock teams wanting an in-process agent loop. Watch out: fast churn, Bedrock defaults, old tutorials/tools package deprecated — canonical repo is harness-sdk.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) — Microsoft Python/.NET agent framework (Semantic Kernel + AutoGen successor line), MIT, pushed Dec 16, 2026; free OSS. Best for: Azure/.NET shops. Watch out: 387★ is post-incident reset (was ~14.5k); PyPI 1.26.1/1.26.2 were malicious (Nov 2026) — pin 1.26.0 and verify provenance.

## Image & video

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) — Node-graph diffusion studio/backend, 151k★ (Dec 2026); local inference hub for image/video/audio/3D. Best for: controllable local media pipelines. Watch out: custom-node supply chain — vet nodes like skills.
- [MiniMax H3 + mmx CLI](https://www.minimax.io/) — Text/image-to-video with sound; API + local int8 routes in ComfyUI. Best for: film finishing/repaint pass. Watch out: paid API; prompting is its own skill (`h3-prompt-writing`).
- [FLUX (Black Forest Labs)](https://github.com/black-forest-labs/flux) — Open image models + inference repo. Best for: local image gen/edit. Watch out: license varies by variant.
- [Wan / LTX-Video / CogVideo / HunyuanVideo](https://github.com/Wan-Video/Wan2.1) — Open video-generation model families. Best for: local video without API. Watch out: VRAM + temporal consistency limits.
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) — Creative engine UI for image/video models. Best for: artists over node graphs. Watch out: less pipeline control than ComfyUI.
- [Fooocus](https://github.com/lllyasviel/Fooocus) — Prompt-focused Stable Diffusion UI. Best for: zero-tuning images. Watch out: ageing vs ComfyUI ecosystem.
- [HyperFrames](https://github.com/heygen-com/hyperframes) — Editable AI video editor, open source, 108k★ (Dec 2026). Best for: code-editable video. Watch out: young, fast-moving.
- [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) — Agentic video production system (pipelines + 700+ skill files), 89k★ (Dec 2026). Best for: coding agent as video studio. Watch out: many moving parts; verify outputs.
- [Remotion](https://github.com/remotion-dev/remotion) — Programmatic video in React. Best for: templated/data-driven video. Watch out: license terms for companies.
- [Upscayl / Real-ESRGAN](https://github.com/upscayl/upscayl) — Free AI upscaling/restoration. Best for: finishing stills. Watch out: hallucinated detail.
- Open-Higgsfield wave — dozens of open ComfyUI studios (character swap, re-shoot, lip-sync, film) on open weights; index: [jutsuhq/open-source-higgsfield](https://github.com/jutsuhq/open-source-higgsfield). Best for: Higgsfield-style apps without credits. Watch out: challenge-born repos, uneven maintenance.
- Midjourney — Best-looking stills; V8.2 default since Jul 24, 2026. No free tier; Basic $10/mo ($8 annual), Standard $30, Pro $60, Mega $120 (Dec 2026). Best for: hero images/art direction. Watch out: no real API story for agents; GPU-hour metering.
- Runway — Editorial video platform around Gen-4.5 + Aleph editing + resold models (Kling/Seedance/Veo). Free 125 one-time credits; Standard $15/mo ($12 annual, 625 credits), Pro $35, Max $95 (Dec 2026); API ~$0.12/s Gen-4.5. Best for: filmmaker pipelines, edit existing footage. Watch out: credits burn fast; free credits never refresh.
- Kling (Kuaishou) — Kling 4.0 (Oct 15, 2026): 3–30s, 4K, native audio, multi-keyframe. Free Basic 66 credits/mo non-commercial; Standard $8.80/mo list $10 (660 credits), Pro ~$32.56 (Dec 2026). Best for: long clips, value. Watch out: free tier watermark/non-commercial; also resold inside Runway/Higgsfield/Luma — compare per-clip.
- Luma — Ray 3.2 video + agent-planned projects; multi-model (Seedance/Kling/Veo/H3/FLUX). Plus $30/mo ($25 annual, 10,000 credits), Pro $90, Ultra $300 (Dec 2026); no free plan. Best for: HDR/restyle, keyframe-directed clips. Watch out: Ray has no native audio; Genie 3D is dead (below) — Luma is video now.
- Pika — Cheap social clips + effects/apps; Pika H3 Flex drafts with sound. Free plan; Starter $10/mo ($8 annual) (Dec 2026; credit count conflicts 600 vs 900 across trackers — verify). Best for: low-cost daily clips. Watch out: 1080p+ upscaled from 768p; no timeline.
- HeyGen — Avatar/presenter video (700+ avatars, 175+ languages, cloning, dubbing); sibling of listed HyperFrames. Free plan; Creator $29/mo ($24 annual, 600 credits), Business $149 (Dec 2026). Best for: training/localized talking-head at scale. Watch out: different job from scene generation; consent for cloned likenesses.
- Higgsfield (hosted) — Multi-model creative platform (35+ models: Seedance 2.5, Kling 4.0, Veo 3.1, Cinema Studio 4.0, character consistency, ads studio); the hosted original the listed open-Higgsfield wave clones. Free plan (no monthly credits); Starter $19/mo (270 credits), Plus $59 (1,200), Ultra $129 (3,000) list Dec 2026 — annual/sale rates churn weekly ($30 Plus annual seen Dec 15–16). Best for: one subscription, many models, ad variants. Watch out: top models gated to Plus; prices moved 5× since Dec 1 — date-stamp and recheck.
- Ideogram — Text-in-image specialist (posters/logos/covers). Plus $20/mo (2,400 priority credits), Pro $60, Team $30/user (Dec 2026; annual Plus quoted $15–16 — conflict, verify; free credits for new accounts disputed). Best for: readable typography in generated art.
- Recraft — Vector/brand design generator (native SVG, palettes, custom styles). Free limited, no commercial rights; Basic $12/mo ($10 annual, 1,000 credits), Pro from $20 (Dec 2026). Best for: editable design assets.
- Leonardo — Multi-model art workspace, canvas + style training, game-art friendly. Free 150 tokens/day; Essential $12/mo ($10 annual), Premium $30, Ultimate $60 (Dec 2026). Best for: strongest daily free start. Watch out: token math per model varies.
- Google Veo / Gemini video — Veo 3.1 (realistic + native dialogue) via Google Flow or Google Cloud; Gemini Omni 1.2 Flash is the Gemini-API lane (~$0.07/s 720p, 15s). Flow: 50 free credits/day, AI Plus $4.99/mo; Veo 3.1 API $0.40/s Standard, $0.05/s Lite (Dec 2026). Best for: closest Sora replacement. Watch out: churn — Flow retired Veo 3.1 Fast/Quality Dec 5, 2026 (Lite + Omni Flash only); Veo 3.1 previews shut Oct 22, 2026.
- Seedance (ByteDance) — Seedance 2.5 (Jul 31, 2026): 30s, native audio 11 languages, top-tier dialogue. Via Dreamina from $15/mo or BytePlus ModelArk API ~$0.23/s 720p, $34.12/min 1080p (Dec 2026). Best for: cinematic multilingual dialogue. Watch out: premium API pricing; model-not-app — access route decides terms.
- ~~Sora (OpenAI)~~ — **Dead:** app/web closed Apr 26, 2026, API Sep 24, 2026. Do not build on it; export window likely closed Dec 2026.
- [ArtCraft](https://github.com/storytold/artcraft) — Open crafting engine for artists/designers/filmmakers, 43,839★ Apache-2.0, pushed Dec 16, 2026 (starred harvest). Best for: open alternative to hosted studios. Watch out: young ecosystem vs ComfyUI.
- [FFmpeg](https://github.com/FFmpeg/FFmpeg) — The media plumbing under every pipeline above, 69,641★, pushed Dec 16, 2026 (starred harvest). Best for: transcode/mux/filters agents script directly. Watch out: license depends on build flags (LGPL/GPL).
- [Synthesia](https://www.synthesia.io/pricing) — Avatar presenter/training video from scripts, 125+ avatars Starter / 180+ Pro; free 10 min/mo watermarked, Starter $19/mo ($14 yearly), Pro $89/mo ($59 yearly) (Dec 2026). Best for: corporate training/explainers without filming. Watch out: credit metering across Studio/dubbing/Syren agent; holiday promo prices ≠ list.
- [PixVerse](https://app.pixverse.ai/subscribe) — Text/image-to-video generator, own V6 + third-party models on Pro; free daily credits watermarked, Standard $10/mo ($8 yearly), Pro $30/mo ($24 yearly), Premium $60/mo ($48 yearly), Ultra $149/mo yearly (Dec 2026). Best for: cheap high-volume short video. Watch out: credits burn by resolution/duration; Ultra monthly flips $199 promo / $249 list.
- [Krea](https://www.krea.ai/pricing) — Multi-model image/video/3D creative suite with realtime canvas and LoRA/style tools; free 100 units/day non-commercial, Basic $9/mo ($5.25 yearly), Pro $35/mo ($21 yearly), Max from $70/mo ($42 yearly) (Dec 2026). Best for: realtime image work and model aggregation in one UI. Watch out: compute-unit math opaque (one 5s 720p video ≈856 units); individual-plan units don't roll over.
- [OpenArt](https://openart.ai/suite/pricing?interval=month) — Aggregator suite for 100+ image/video/audio models with consistent characters and multi-shot Director; Starter $14/mo, Plus $34/mo (cheapest commercial tier), Pro $56/mo, Wonder $240/mo, annual ~25% less (Dec 2026). Best for: character-consistent shorts across models. Watch out: Starter has no commercial rights; credits expire monthly.
- Adobe Firefly — Adobe + partner-model image/video/audio generation inside Creative Cloud; free limited, Standard $9.99/mo (2,000 credits), Pro $19.99/mo (4,000), Pro Plus $49.99/mo (10,000), Premium $199.99/mo (50,000) (Dec 2026, adobe.com/products/firefly/plans). Best for: Creative Cloud users wanting commercially-oriented generation in-app. Watch out: generative credits burn fast on premium/partner video; annual-commitment variants quoted lower — verify at checkout.
- [Hailuo](https://hailuoai.video/tools/minimax-h3) — MiniMax consumer video app (H3); free trial watermarked, Standard $10.50/mo ($8.40 yearly), Pro $38/mo ($30.40 yearly), Master $89/mo, Max $216/mo; H3 API $0.04–$0.13/sec by tier/resolution (Dec 2026). Best for: cheap H3 generations without API plumbing. Watch out: shown prices discounted off higher list; 2025 terms page still indexed with old plans.

## 3D, Blender & worlds

- [Blender](https://www.blender.org/) — 3D staging/modeling/animation/render; drive headless + MCP + skills. Best for: everything 3D starts here. Watch out: Python execution = trusted scenes only.
- [Meshy](https://www.meshy.ai/) — Text/image-to-3D, texture/remesh/rig/animate; Pro $20/mo, free 100 credits/mo (Dec 2026). Best for: fast game-ready assets. Watch out: paid; check topology before production.
- [World Labs (Marble)](https://www.worldlabs.ai/) — Gaussian-splat 3D worlds from text/image. Best for: explorable environments. Watch out: paid API; splats ≠ meshes.
- [Scenario](https://www.scenario.com/) — Consistent character/brand image/video/3D + model picking + Blender plugin/skills; Starter $15/mo (Dec 2026). Best for: production consistency. Watch out: paid; price before spending.
- [TRELLIS.2 (Microsoft)](https://github.com/microsoft/TRELLIS) — Image-to-3D, open. Best for: local picture→mesh. Watch out: GPU hungry.
- [Hunyuan3D (Tencent)](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) — Image-to-3D + HunyuanWorld world gen, open. Best for: local alternative/comparison route. Watch out: license + VRAM.
- [MPFB](https://github.com/makehumancommunity/mpfb2) — Rigged humans in Blender (Mixamo-standard rigs). Best for: characters fast. Watch out: body variety limits.
- [Mesh2Motion](https://mesh2motion.org/) — CC0 auto-rigging (humanoid/animals/creatures). Best for: rigging generated meshes. Watch out: cleanup still needed.
- [Kimodo (NVIDIA)](https://github.com/nv-tlabs/kimodo) — Text-to-motion clips. Best for: motion-library gaps. Watch out: retarget/QA required.
- [Three.js](https://github.com/mrdoob/three.js) — Browser 3D + Gaussian-splat viewers. Best for: web worlds/games. Watch out: performance budgeting is on you.
- [CesiumJS](https://cesium.com/platform/cesiumjs/) / [MapLibre GL](https://maplibre.org/) — Terrain/globe/map rendering. Best for: geo-true worlds. Watch out: tile/data licensing.
- [Godot](https://github.com/godotengine/godot) — Open game engine + MCP servers/skills. Best for: agent-built games. Watch out: agent tooling maturity varies.
- Tripo — Text/image/multi-view-to-3D at volume; P2.0 native quad mesh (Sep 2026), segmentation, rig/animate, Blender/Unity/Unreal/Godot bridges, MCP for agents (late Nov 2026). Free 200 credits/mo (public, non-commercial); Pro $20/mo (3,000 credits ≈200 models), Max $90, Team $110/seat (Dec 2026). Best for: Meshy's closest rival; agent-built asset workflows. Watch out: free outputs not yours commercially.
- Rodin / Hyper3D (Deemos) — Detail/control-first generator, Gen-2.5, quad + Smart Low-Poly outputs. Free pay-per-result $1.50; Creator $30/mo ($24 annual, ~60 models), Business $120 with full API (Dec 2026). Best for: high-detail props/product models. Watch out: no auto-rig; API gated to Business.
- Spline AI — Text/image-to-3D inside a web 3D editor (engines incl. Hunyuan/TRELLIS.2/Meshy). Free editor, AI gen paid: Hobby $15/seat/mo ($12 annual), Pro $25 (Dec 2026). Best for: interactive web/UI 3D. Watch out: Oct 29, 2026 ToS lets Spline make de-identified training data from your content/prompts — read before client work.
- Kaedim — 3D production platform (sketch/photo/brief → reviewed assets) for studios. **Pricing conflict:** trackers list Indie $400/mo + $50 trial; Dec 2, 2026 check found pricing page 404 / contact-sales only. Best for: outsourced production-grade assets. Watch out: retreated from self-serve — verify it will sell to you at all before listing a price.
- Unity AI — In-editor Assistant + generators (sprites/textures/3D/sound/animation), credit-metered. Personal free + 1,000 credits/mo, AI trial then $10/mo; Pro $210/mo/seat (required >$200K revenue/funding) + 2,000 credits (Dec 2026). Official MCP/CLI/plugin free; outside agents via gateway don't spend credits. Best for: Unity teams, agent-in-editor. Watch out: beta, credit rates change without notice; generated assets metadata-tagged.
- Unreal Engine AI / Unreal MCP — UE 5.9 (Dec 10, 2026): experimental Unreal MCP + Assistant panel running your own agent (Claude Code/Codex/Cursor/OpenCode) on your subscription; $0/agent seat. Engine free under $1M lifetime gross, then 5% royalty; non-game free cap raised to $10M Dec 2026. Best for: high-end worlds, film/linear at $0 seat. Watch out: MCP local server has **no authentication** (auto-start localhost) — any local page can call editor tools; experimental APIs.
- ~~Luma Genie~~ — **Dead** Jan 1, 2026 (above). ~~CSM~~ — **Dead** Jan 2026 acquisition (above).
- [Modly](https://github.com/lightningpixel/modly) — Desktop local image/prompt-to-3D on your GPU, 9,047★ MIT, pushed Dec 9, 2026 (starred harvest). Best for: private/offline Meshy alternative. Watch out: quality = bundled models.
- [Pascal Editor](https://github.com/pascalorg/editor) — Open 3D architecture editor, scan-to-BIM, agent-friendly browser-first + MCP/CLI, 26,256★ MIT, pushed Dec 15, 2026 (starred harvest). Best for: archviz agents can drive.
- [Bevy](https://github.com/bevyengine/bevy) — Rust data-driven game engine, 50,528★ Apache-2.0/MIT, pushed Dec 16, 2026 (starred harvest). Best for: code-first games beside Godot. Watch out: pre-1.0 API churn.
- [FreeCAD](https://github.com/FreeCAD/FreeCAD) — Parametric CAD modeler, 36,626★ LGPL-2.1, pushed Dec 2026 (starred harvest). Best for: printable/mechanical parts, scriptable. Watch out: not a sculpting tool.
- [react-three-fiber](https://github.com/pmndrs/react-three-fiber) (+ drei) — React renderer for Three.js, 34,447★ MIT, pushed Dec 8, 2026 (starred harvest). Best for: 3D inside React apps.
- [gsplat](https://github.com/nerfstudio-project/gsplat) — CUDA Gaussian-splatting rasterization, 6,076★ Apache-2.0, pushed Dec 3, 2026 (starred harvest). Best for: splat training/rendering under World Labs-style outputs.
- [Infinigen](https://github.com/princeton-vl/infinigen) — Procedural photorealistic world generation, 7,592★ BSD-3, pushed Dec 9, 2026 (starred harvest). Best for: synthetic environments/terrain.
- [VGGT](https://github.com/facebookresearch/vggt) — Feed-forward 3D reconstruction from images (CVPR 2025), 14,783★, last push May 19, 2026 (starred harvest). Best for: photo→geometry research route. Watch out: license NOASSERTION on GitHub — check before commercial use; slowing cadence.
- [FreeMoCap](https://github.com/freemocap/freemocap) — Free markerless motion capture, 11,054★ AGPL-3.0, pushed Dec 2, 2026 (starred harvest). Best for: DIY mocap feeding Blender/Kimodo gaps.
- [Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3) — Monocular depth estimation, 6,831★ Apache-2.0, last push Jul 27, 2026 (starred harvest). Best for: 2.5D/parallax pipelines.
- [Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) — Community Unity MCP/skills/CLI, 4,861★ Apache-2.0, pushed Dec 15, 2026 (starred harvest). Watch out: Unity now ships official MCP — prefer official, keep this as fallback. (Community unreal-mcp, 2,164★, untouched since Apr 22, 2025: superseded by official Unreal MCP, skip.)
- [Sloyd](https://www.sloyd.ai/pricing) — Parametric/game-ready 3D prop generation with LODs/UVs and engine plugins; free 1 generation/day personal, Plus $15/mo commercial, Pro $50/mo with reselling rights (Dec 2026). Best for: game props at volume. Watch out: credits gate advanced ops, API billed separately, annual sale pricing/end-date contradictory on vendor page.

## Voice, audio & music

- [Whisper](https://github.com/openai/whisper) / [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — Transcription, local. Best for: recordings/voice notes. Watch out: diarization is separate.
- [Kokoro](https://github.com/hexgrad/kokoro) — Small open TTS (82M). Best for: fast local narration. Watch out: voice range limited.
- [Chatterbox](https://github.com/resemble-ai/chatterbox) — Open TTS with emotion control. Best for: expressive local voice. Watch out: voice-cloning consent/ethics.
- [CosyVoice](https://github.com/QwenAudio/CosyVoice) / [F5-TTS](https://github.com/SWivid/F5-TTS) — Multilingual/zero-shot voice generation. Best for: cloned-voice pipelines (own voice). Watch out: F5-TTS weights non-commercial (Dec 2026 licence tables); misuse risk; watermark/consent.
- [edge-tts](https://github.com/rany2/edge-tts) — Edge online TTS via Python; easy OpenAI-compatible shim. Best for: default narration route. Watch out: unofficial service dependency.
- [Pipecat](https://github.com/pipecat-ai/pipecat) / [LiveKit](https://github.com/livekit/livekit) — Realtime voice-agent frameworks/transport. Best for: talking agents. Watch out: latency engineering is real work.
- [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5) — Local music generation in ComfyUI. Best for: score/underscore. Watch out: quality vs paid music models.
- Lip-sync/retake studios — H3 audio-retake, LatentSync, Wav2Lip family in ComfyUI. Best for: fixing dialogue without re-render. Watch out: uncanny-valley QA.
- ElevenLabs — Expressive TTS/cloning/dubbing/agents + Eleven Music; quality benchmark. Free 10k credits/mo; Starter $6/mo, Creator $22, Pro $99, Scale $299, Business $990 (Dec 2026; one tracker says $5 Starter — $6 corroborated by 3 Dec sources). API $80/1M chars flagship, $40 turbo/flash. Best for: narration/characters. Watch out: priciest per character; cloning consent.
- Cartesia — Low-latency Sonic TTS + Ink STT + managed voice agents. Free 20K credits/mo; Pro $5/mo (100K credits), Startup $49, Scale $299 (Dec 2026). Best for: realtime voice agents, cheap entry. Watch out: credit = character math at volume.
- Deepgram — STT (Nova/Flux) + Aura/Flux TTS + per-minute Voice Agent API. $200 free credit, no card; Voice Agent $0.075/min all-in, Aura-2 TTS $30/1M chars, Nova-3 streaming ~$0.29/h (Dec 2026). Best for: phone/voice-agent volume. Watch out: Growth tier is $4,000/yr prepaid.
- AssemblyAI — Transcription + audio intelligence (diarization, sentiment), now TTS too. Free start (185h transcription claimed); Universal-2 $0.15/h, newer model $0.21/h, TTS-1.1 $15/1M chars (Nov–Dec 2026). Best for: call analysis, cheap TTS. Watch out: TTS is new vs ElevenLabs/Cartesia maturity.
- Suno — Full songs with vocals; v6 (Sep 9, 2026), Suno Studio DAW on Premier. Free 50 credits/day, no downloads/commercial; Pro $10/mo ($8 annual, 2,500 credits, **20 downloads/mo**), Premier $30 (60 downloads), Platinum $120 (Dec 2026). Best for: finished vocal songs. Watch out: download caps are the product now; UMG/Sony suit filed Sep 18, 2026 — rights picture unsettled.
- Udio — Song creation/remix in-app only. Free 10 credits/day; Standard $10/mo, Pro $30 (Dec 2026) — **no downloads on any plan, personal use only** since Oct 2025 UMG settlement. Best for: in-app songwriting experiments. Watch out: output cannot leave; do not pay expecting files.
- Stable Audio (Stability) — Instrumental music/SFX, clearest license: commercial on every plan incl. free. Free 50 credits/mo; Solo $12/mo, Session $30, Producer $90, Studio $199; API ~$0.08/generation (Dec 2026). Open weights: Stable Audio Open under Stability Community License (free <$1M revenue); stable-audio-tools 3,934★ MIT code, pushed Nov 1, 2026. Best for: beds/loops/samples you can ship. Watch out: no intelligible vocals by design.
- [MusicGen / AudioCraft](https://github.com/facebookresearch/audiocraft) — Meta open music/SFX models, 24,037★, last push Mar 3, 2026. Code MIT, **weights CC-BY-NC 4.0 — non-commercial only**. Best for: research/personal local music. Watch out: the license trap; ACE-Step/YuE/Stable Audio Open are the commercial-safe open routes.
- [Bark](https://github.com/suno-ai/bark) — Suno generative audio (speech/music/SFX/nonverbal), 39,412★ MIT, untouched since Aug 2024; free/open, no official successor (Dec 2026). Best for: legacy sound-effect/nonverbal experiments. Watch out: left behind on quality/speed for pure TTS — use Dia2/Chatterbox/Kokoro.
- [Dia2](https://github.com/nari-labs/dia2) — Nari Labs streaming dialogue TTS (Dia successor, Nov 2025), 1B/2B, 1,195★ Apache-2.0; free/open. Best for: expressive two-speaker local TTS. Watch out: English only, ≤2 min clips, repo quiet since Nov 29, 2025; original Dia dormant.
- ~~Hume (Octave/EVI)~~ — **Dead** Nov 13, 2026 (above); company now audio analysis only.
- [VoiceStudio](https://github.com/debpalash/VoiceStudio) — Fully-local ElevenLabs alternative (cloning/design/dubbing), 129,047★ AGPL-3.0, pushed Dec 16, 2026 (GitHub search find). Best for: private voice work. Watch out: AGPL; verify model licenses inside.
- [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) — Few-shot voice cloning from ~1 min audio, 64,643★ MIT, pushed Nov 11, 2026 (GitHub search find). Best for: cloned-voice pipelines (own voice). Watch out: misuse/consent, as with CosyVoice/F5.
- [VoxCPM](https://github.com/OpenBMB/VoxCPM) — Tokenizer-free multilingual TTS + voice design/cloning, 44,204★ Apache-2.0, pushed Nov 9, 2026 (GitHub search find). Best for: open multilingual TTS candidate vs Kokoro/Chatterbox — bake off.
- [YuE](https://github.com/multimodal-art-projection/YuE) — Open full-song generation with vocals, 14,055★ Apache-2.0, pushed Nov 1, 2026 (GitHub search find). Best for: commercial-safe open songs beside ACE-Step.
- [MediaPipe](https://github.com/google-ai-edge/mediapipe) — On-device ML for live/streaming media (face/hand/pose/audio), 38,192★ Apache-2.0, pushed Dec 16, 2026 (starred harvest). Best for: realtime capture/tracking feeding avatars/mocap.
- [Fish Audio](https://fish.audio/plan/) — TTS/voice cloning with huge credit allowances; free ~7 min/mo non-commercial, Plus $15/mo ($11 yearly, ~200 min, commercial), Pro $100/mo ($75 yearly); API $15 per 1M UTF-8 bytes (Dec 2026). Best for: high-volume narration/cloning cheap. Watch out: web credits reset monthly and don't cover API; drama-3 launch pricing expired Dec 14, 2026.
- [Vapi](https://vapi.ai/pricing) — Developer voice-agent platform, bring your own STT/LLM/TTS/telephony; $0.05/min hosting + pass-through (≈$0.08–$0.13/min default stack), support packages from $29/mo (Dec 2026). Best for: assembling a custom phone-agent stack. Watch out: headline $0.05 is hosting only — real cost is the stack on top.
- [Retell AI](https://www.retellai.com/pricing) — Production phone/chat agents with less assembly than Vapi; pay-as-you-go, $10 free credits, typical $0.11–$0.20/min all-in by stack (Dec 2026). Best for: inbound/outbound call workflows fast. Watch out: infra + voice + LLM + telephony + concurrency all stack; vendor headline range widened to $0.07–$0.44/min.
- [Inworld AI](https://inworld.ai/pricing) — Realtime TTS/STT/speech-to-speech APIs (ex-game-character platform); PAYG free tier, plans $25–$1,500/mo returned as credits, TTS-2 $25→$12.50 per 1M chars by tier, STT $0.10–$0.15/hr (Dec 2026). Best for: low-latency voice in games/apps. Watch out: Enterprise floor quoted $5 and $10 on different vendor pages; old character-studio positioning is dead.

## Data, RAG & search

- [Firecrawl](https://github.com/firecrawl/firecrawl) — Web search/scrape→agent-ready data API, 221k★ (Dec 2026). Best for: giving agents the web. Watch out: paid tiers; respect site terms/robots.
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) — Agent eyes on Twitter/Reddit/YouTube/GitHub etc., one CLI, 121k★ (Dec 2026). Best for: social/web research. Watch out: platform ToS + credential handling.
- [Scrapling](https://github.com/D4Vinci/Scrapling) — Adaptive scraping framework, 109k★ (Dec 2026). Best for: resilient extraction. Watch out: anti-bot arms race; legality per site.
- [Docling](https://github.com/docling-project/docling) / [MinerU](https://github.com/opendatalab/MinerU) — PDF/Office→LLM-ready Markdown/JSON. Best for: document ingestion. Watch out: tables/formulas need QA.
- [Qdrant](https://github.com/qdrant/qdrant) / [Chroma](https://github.com/chroma-core/chroma) / [Milvus](https://github.com/milvus-io/milvus) — Vector databases. Best for: RAG retrieval (Qdrant prod, Chroma quick self-host only — Chroma Cloud shuts down Dec 22, 2026 as Chroma joins Replit, OSS continues; Milvus scale). Watch out: embedding model choice matters more than DB.
- [Graphify](https://github.com/Graphify-Labs/graphify) — Codebase→knowledge graph, 161k★ (Dec 2026). Best for: agent code comprehension. Watch out: graph staleness.
- [Context7](https://github.com/upstash/context7) — Current library docs via MCP. Best for: anti-hallucinated APIs. Watch out: version pinning.
- [Crawl4AI](https://github.com/unclecode/crawl4ai) — Open-source LLM-friendly web crawler/scraper, 89,081★ Apache-2.0 (Dec 2026, pushed Dec 16); hosted cloud API now too (free key, 1,000 credits). Best for: self-hosted Firecrawl alternative. Watch out: anti-bot/ToS per site.
- [MarkItDown (Microsoft)](https://github.com/microsoft/markitdown) — Files/Office→Markdown, 202,347★ MIT (Dec 2026). Best for: quick local doc conversion in pipelines. Watch out: shallow vs Docling/MinerU on layout/tables.
- [Marker](https://github.com/datalab-to/marker) / [Surya](https://github.com/datalab-to/surya) — PDF→Markdown/JSON (41,281★) + OCR/layout/table recognition 90+ languages (21,685★), Apache-2.0, pushed Dec 16, 2026. Best for: high-accuracy local PDF extraction. Watch out: model weights license separate — check.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) — Document ETL for RAG, 15,975★ Apache-2.0 (Dec 2026); hosted API ~$10/1,000 pages Balanced (Dec 2026). Best for: many-format ingestion pipelines. Watch out: hosted vs OSS feature split.
- [GraphRAG (Microsoft)](https://github.com/microsoft/graphrag) — Graph-based RAG, 37,109★ MIT (Dec 2026). Best for: corpus-level/thematic questions. Watch out: indexing cost (LLM calls per chunk).
- [pgvector](https://github.com/pgvector/pgvector) — Vector search inside Postgres, 24,044★ (Dec 2026). Best for: RAG where Postgres already runs (Supabase/Neon hosted). Watch out: scale/HNSW tuning is yours.
- [Weaviate](https://github.com/weaviate/weaviate) — Open-source vector DB, hybrid search, 16,997★ (Dec 2026), cloud option. Best for: hybrid keyword+vector prod. Watch out: resource footprint.
- [LanceDB](https://github.com/lancedb/lancedb) — Embedded multimodal retrieval library, 12,093★ Apache-2.0 (Dec 2026). Best for: local/serverless RAG, no server. Watch out: younger ops story.
- [Pinecone](https://www.pinecone.io/pricing/) — Managed vector search, zero-ops; free Starter (2 GB, 1M reads/mo), Builder $20/mo flat, Standard $50/mo min + usage ($0.33/GB-mo, reads $16–$18/M units), Enterprise $500/mo min (Dec 2026). Best for: managed RAG without infra. Watch out: read cost scales with namespace size; Enterprise unit rates higher, not discounted. Chroma Cloud refugees land here.
- [turbopuffer](https://turbopuffer.com/) — Object-storage vector + full-text search, many namespaces; no free tier, $16/mo Launch minimum, storage $0.33/GB-mo indexed, writes $2/GB (Dec 2026). Best for: cheap-at-scale search over huge namespace counts. Watch out: monthly minimums ($256 Scale, ≥$4,096 Enterprise), cold-query latency, proprietary.
- [RAGFlow](https://github.com/infiniflow/ragflow) — Agent-native RAG engine/context infra, 95,608★ Apache-2.0 (Dec 2026). Best for: self-hosted team RAG with deep doc understanding. Watch out: heavy stack to operate.
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) — Local-first all-in-one AI app/agents over your docs, 69,318★ MIT (Dec 2026). Best for: household/private doc chat. Watch out: breadth over depth.
- [Onyx](https://github.com/onyx-dot-app/onyx) — Open-source AI chat/search over company tools, 33,835★ (Dec 2026). Best for: team knowledge search, self-host. Watch out: connector permissions = data exposure surface.
- [Khoj](https://github.com/khoj-ai/khoj) — Self-hostable AI second brain, 38,456★ AGPL-3.0 — but last push Aug 2, 2026. Best for: personal doc/web answers. Watch out: development slowed 2026; verify before adopting.

### Search & embedding APIs
- [Exa](https://exa.ai/) — Neural search API; Lite $4, Auto $7, Deep $12; $10/mo free credit, no card. Best for: semantic/agent search quality. Watch out: page text/summaries extra.
- [Tavily](https://tavily.com/) — Agent search/extract/crawl; basic $8 pay-as-you-go ($5–7.50 on plans), 1,000 free credits/mo, no card. Best for: one key search+extract. Watch out: credit math (advanced = 2).
- [Brave Search API](https://brave.com/search/api/) — Independent index; $5, $5/mo free credit (card required), 50 QPS. Best for: not-Google/Bing results. Watch out: storing results needs custom plan.
- [Perplexity Search / Agent API](https://docs.perplexity.ai/) — Search $5 standard / $1 Fast (up to 5 queries/request, text included); Agent API web_search $2.50 + tokens. Sonar chat endpoint dead Sep 27, 2026. Best for: cited answers/grounding. Watch out: no free tier listed.
- [Serper](https://serper.dev/) — Google SERP JSON; $1.00→$0.30 by prepaid pack, 2,500 free queries, packs expire 6 months (Dec 2026). Best for: cheapest raw Google results at volume. Watch out: links only, no page text; Google ToS grey zone.
- [Kagi Search API](https://kagi.com/) — Ad-free quality search API (public preview since May 21, 2026); $12/1,000 + $4/1,000 extracted pages, no free tier. Best for: result quality over price. Watch out: priciest here; preview status.
- [Jina Reader / Search Foundation](https://github.com/jina-ai/reader) — URL→LLM text via `r.jina.ai/` prefix (12,337★ Apache-2.0); Reader+Embeddings+Reranker+Search on one key/balance, 10M free tokens (non-commercial), then ~$0.05/1M tokens (Nov–Dec 2026). Jina owned by Elastic since Oct 9, 2025. Best for: zero-setup page→Markdown. Watch out: free-key license non-commercial; keyless Reader 20 RPM.
- [Voyage AI](https://www.voyageai.com/) — Embeddings voyage-4-lite/4/large $0.02/$0.06/$0.12 per 1M tokens, first 200M free; rerank-3 $0.05, rerank-3-lite $0.02 per 1M. Best for: retrieval quality per dollar. Watch out: vendor benchmark claims; bake off.
- [Cohere Embed / Rerank](https://cohere.com/) — Embed 5 Pro/Fast $0.12/$0.08 per 1M (Dec 2026); Rerank 4 Pro/Fast ~$2.50/$2.00 per 1,000 searches (query + ≤100 docs). Best for: enterprise rerank default. Watch out: search-unit billing ≠ token billing; trial keys non-production.
- Open rerank/embed note: bge-reranker-v2-m3 / Qwen3 embedding+reranker / EmbeddingGemma run local; Jina v3/v3.5 weights non-commercial — license trap. Rule of thumb: add reranker before upgrading embedder.

## Evals & observability

Detail: [benchmarks](../awesome-ai-benchmarks/README.md).

- [promptfoo](https://github.com/promptfoo/promptfoo) — Test prompts/agents/RAG, red-team scans, model comparison; OpenAI acquired Mar 2026, stays MIT (OpenAI hosted Evals shut Nov 30, 2026 — promptfoo is the successor). Best for: CI evals. Watch out: judge-model bias.
- [Langfuse](https://github.com/langfuse/langfuse) — Open LLM observability/evals/prompt management (OpenTelemetry); ClickHouse acquired Jan 2026, core stays MIT. Best for: production tracing. Watch out: self-host ops.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) — AI observability + evaluation; Arize acquired by Dynatrace Oct 2026, Phoenix stays open source. Best for: RAG/agent debugging. Watch out: overlap with Langfuse — pick one.
- [Inspect (UK AISI)](https://github.com/UKGovernmentBEIS/inspect_ai) — Composable eval framework, 200+ evals, sandboxed tools. Best for: rigorous agent evals. Watch out: framework, not a board.
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — Academic benchmark runner for open models. Best for: local-model scoring. Watch out: saturated sets; see benchmarks list.
- [AgentOps](https://github.com/AgentOps-AI/agentops) — Agent observability/evals SDK. Best for: multi-agent traces. Watch out: slowing — repo not pushed since Jun 2026 (Dec 2026).
- [DeepEval](https://github.com/confident-ai/deepeval) — Pytest-style LLM eval framework, 20,289★ Apache-2.0 (Dec 2026). Best for: CI evals in Python. Watch out: judge-model cost/bias.
- [Ragas](https://github.com/vibrantlabsai/ragas) — RAG evaluation metrics, 16,622★ Apache-2.0 (pushed Nov 14, 2026; moved org). Best for: faithfulness/context scoring. Watch out: metric validity per domain.
- [TruLens](https://github.com/truera/trulens) — Eval/tracking for LLM apps+agents, 3,724★ MIT (Dec 2026). Best for: feedback-function evals. Watch out: smaller community.
- [Braintrust](https://www.braintrustdata.com/) — Hosted eval-first platform (datasets/scorers/experiments, PR eval comments); free Starter, Pro $249/mo (Nov 2026); $80M Series B Feb 2026. SDKs open, platform proprietary, self-host Enterprise-only. Best for: experiment-driven releases. Watch out: vendor lock-in of datasets/traces.
- [Opik (Comet)](https://github.com/comet-ml/opik) — Open LLM eval/observability, 23,642★ Apache-2.0 (Dec 2026). Best for: self-hosted Langfuse alternative. Watch out: pick one platform, not three. *(Missing major.)*
- [LangSmith](https://www.langchain.com/pricing) — Tracing/evals/deployment for LangChain/LangGraph agents; free Developer (1 seat, 5k traces/mo), Plus $39/seat/mo (10k traces incl., then $5/1k, 14-day retention), Enterprise custom/self-hosted (Dec 2026). Best for: LangGraph shops. Watch out: seat + trace metering; free-Plus promo ends Dec 31, 2026.
- [W&B Weave](https://github.com/wandb/weave) — Eval/tracing toolkit, 1,154★ Apache-2.0 (Dec 2026); W&B now under CoreWeave. Best for: teams already on W&B. Watch out: platform gravity.
- ~~Helicone~~ — **Tombstone:** maintenance mode Mar 2026, sold again Dec 2026, last release Aug 2025; migrate to Langfuse/Phoenix. ~~Galileo~~ → Splunk Agent Observability (Cisco, May 2026). ~~OpenAI hosted Evals~~ — dead Nov 30, 2026; use promptfoo.

## Browser agents

- [browser-use](https://github.com/browser-use/browser-use) — Python browser-agent library + cloud stealth browsers, 123k★ (Dec 2026). Best for: web task automation. Watch out: logged-in actions = your identity; supervise.
- [Stagehand (Browserbase)](https://github.com/browserbase/stagehand) — SDK to extract/act on sites, works with coding agents. Best for: reliable structured web actions. Watch out: cloud dependency for hard sites.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) — AI browser workflow automation. Best for: form-heavy workflows. Watch out: AGPL; reliability varies by site.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Microsoft browser MCP. Best for: agent + real browser, inspectable. Watch out: bot detection on some sites.
- [Browserbase](https://www.browserbase.com/) — Cloud browsers for agents (Stagehand's home); Free 3 concurrent/1 hr, Developer $20/mo 100 hrs, Startup $99/mo 500 hrs, extra $0.10–0.12/browser-hr (Nov–Dec 2026). Best for: stealth/captcha/logged-in sessions at scale. Watch out: per-hour + proxy ($10–12/GB) metering.
- Note existing Stagehand entry: 26,344★ MIT pushed Dec 16, 2026 — add stars. Skyvern 23,698★ AGPL. Playwright MCP 41,137★ Apache-2.0. browser-use 123,699★ MIT.

## Automation & bridges

- [n8n](https://github.com/n8n-io/n8n) — Workflow automation, 400+ integrations, native AI nodes, self-host. Best for: glue between services. Watch out: fair-code license; credential vault care.
- Telegram bridge pattern — cloud agent → Telegram bot → PC-side bridge (Telethon) → local coding-agent inbox/outbox; instructions out, reports back. Best for: directing a home-PC agent from anywhere. Watch out: bot token = keys to the PC; private chat only, allowlist senders.
- GitHub-API-only pattern — when git transport is blocked/unavailable, all repo writes via REST API helpers (create/push/PR/tarball). Best for: cloud-VM agents. Watch out: rate limits (hit during this list's research); batch + cache.
- [Open WebUI](https://github.com/open-webui/open-webui) / [LibreChat](https://github.com/LibreChat-AI/LibreChat) — Self-hosted chat UIs over Ollama/OpenAI-compatible APIs, MCP/skills support. Best for: household/team front door. Watch out: auth/exposure hardening.
- [Pinokio](https://github.com/pinokiocomputer/pinokio) — One-click local AI app browser/installer. Best for: trying local tools. Watch out: install scripts — inspect first.
- Reverse-engineering cluster — [morluto/rea](https://github.com/morluto/rea) (agent reverse-engineers apps/binaries, 501k★ Dec 2026, most-starred in our set), [awesome-reverse-engineered](https://github.com/alexgaoth/awesome-reverse-engineered) (17k+ tools index). Best for: understanding closed tools you own/use. Watch out: legality/ToS per target.
- [Activepieces](https://github.com/activepieces/activepieces) — Open workflow automation, pieces→MCP servers, 26,146★ MIT core (Dec 2026); cloud Free 1,000 credits/mo, Plus $20/mo 10,000 (1 credit/run any steps). Best for: n8n alternative, agent-callable connectors. Watch out: ee/ features commercial.
- [Windmill](https://github.com/windmill-labs/windmill) — Code-first workflows/internal tools, 19,124★ AGPL core (Dec 2026); self-host free unlimited, Enterprise from $120/mo. Best for: developers who'd rather write scripts. Watch out: SSO/audit gated.
- [Zapier](https://zapier.com/) — Largest connector catalog + Agents/MCP; Free 100 tasks/mo, Pro $19.99/mo annual 750 tasks (Dec 2026). Best for: non-technical glue, fastest start. Watch out: per-task billing scales badly; cloud only.
- [Make](https://www.make.com/) — Visual automation; Free 1,000 credits/mo, Core $12/mo annual 10,000 credits (raised from $9; Dec 2026). Best for: visual branching per dollar. Watch out: per-module credits; cloud only.
- [Pipedream](https://pipedream.com/) — Hosted code-first integrations/Connect/MCP, 11,816★ (Dec 2026); Startup $99/mo annual. **Workflows shut down Mar 31, 2027** — Connect/MCP continue. Best for: embedded integrations. Watch out: don't build new Workflows.
- [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) — Durable background jobs/agents in your codebase, 16,964★ Apache-2.0 (Dec 2026); free/Hobby $10/Pro $50. Best for: long agent jobs from your repo. Watch out: another runtime to operate. *(Pipedream-refugee pick.)*
- [Composio](https://composio.dev/pricing/platform) — Authenticated app actions/toolkits/MCP for agents, 31,622★ MIT SDK; Hobby free (100k tool calls/mo), Pro $29/mo + overage $0.0003/call, Enterprise custom (Dec 2026). Best for: agents that must act in real SaaS accounts. Watch out: credential custody; managed-app add-on metering on top.
- [E2B](https://github.com/e2b-dev/E2B) — Open-source agent code sandboxes (Firecracker), 15,270★ Apache-2.0 (Dec 2026); Hobby free one-time $100 credit, 1-hr sessions; Pro $150/mo + usage (~$0.166/hr for 2 vCPU+4GiB), 24-hr sessions. Best for: untrusted code execution, self-hostable. Watch out: Pro fee ≫ compute; no GPU.
- [Daytona](https://www.daytona.io/) — Hosted stateful agent sandboxes (fast start, GPU/Windows/macOS classes), usage-priced; **OSS repo archived Jun–Oct 2026, closed-source now**. Best for: managed sandbox breadth. Watch out: no self-host path anymore; Nightona fork immature.

## Training & fine-tuning

- [Unsloth](https://github.com/unslothai/unsloth) — Fast local fine-tuning + run/GGUF/MLX, 84k★ (Dec 2026). Best for: single-GPU LoRA/full FT. Watch out: model support matrix.
- [LLaMA-Factory](https://github.com/hiyouga/LlamaFactory) — Unified fine-tuning 100+ LLMs/VLMs, UI+CLI. Best for: standard SFT/DPO recipes. Watch out: config sprawl.
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) — Config-driven fine-tuning. Best for: reproducible training runs. Watch out: YAML debugging.
- [TRL](https://github.com/huggingface/trl) / [PEFT](https://github.com/huggingface/peft) — HF RL training (DPO/GRPO…) / parameter-efficient methods. Best for: building custom training. Watch out: research-grade sharp edges.
- [Transformers](https://github.com/huggingface/transformers) + [huggingface_hub](https://github.com/huggingface/huggingface_hub) — Model definitions + Hub CLI/client. Best for: everything model-shaped. Watch out: dependency weight.
- GGUF safety: [Root0ne/gguf-radar](https://github.com/Root0ne/gguf-radar) — Scan GGUF for hidden malware/poisoned chat templates before loading. Best for: untrusted local models. Watch out: scanner ≠ proof; see [local models](../awesome-ai-local-models/README.md).
- [torchtune](https://github.com/meta-pytorch/torchtune) — PyTorch-native post-training, 5,838★ BSD-3 (pushed Nov 19, 2026). Best for: hackable PyTorch recipes. Watch out: smaller model matrix.
- [LitGPT](https://github.com/Lightning-AI/litgpt) — Pretrain/finetune/deploy 20+ LLMs, 13,792★ Apache-2.0 (Dec 2026). Best for: readable training code. Watch out: Lightning ecosystem gravity.
- [verl](https://github.com/verl-project/verl) — RL post-training framework (HybridFlow), 24,605★ Apache-2.0 (Dec 2026). Best for: GRPO/PPO at scale. Watch out: cluster ops complexity.
- [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) — Scalable agentic RL on Ray, 10,225★ Apache-2.0 (pushed Nov 27, 2026). Best for: PPO/DAPO/REINFORCE++ recipes. Watch out: Ray sharp edges.
- [MS-Swift](https://github.com/modelscope/ms-swift) — CPT/SFT/DPO/GRPO for 600+ LLMs/VLMs, 16,327★ Apache-2.0 (Dec 2026). Best for: newest open-model day-0 support. Watch out: docs/community partly Chinese-first.
- [Argilla](https://github.com/argilla-io/argilla) / [distilabel](https://github.com/argilla-io/distilabel) — Dataset curation/annotation (5,234★) + synthetic-data/AI-feedback pipelines (3,490★), Apache-2.0 (Dec 2026, HF). Best for: building training data, not just training. Watch out: data quality still human work.
- [HF Datasets](https://github.com/huggingface/datasets) — Dataset loading/hub client, 22,257★ Apache-2.0 (Dec 2026). Best for: standard data plumbing. Watch out: dataset licenses vary — check each.
- Star refresh for existing: LLaMA-Factory 76,590★, Axolotl 12,795★, TRL 20,027★, PEFT 22,025★ (all Dec 2026, pushed Dec 11–16).

## Cloud GPU & hosted inference

Pricing/free tiers: [cloud providers](../awesome-ai-cloud-providers/README.md) · [free cloud providers](../awesome-ai-free-cloud-providers/README.md) · [routers](../awesome-ai-routers/README.md).

- [Modal](https://modal.com/) — Serverless GPU/functions, Python-native. Best for: bursty inference/training jobs. Watch out: cold starts; cost metering.
- [Replicate](https://replicate.com/) — Hosted open-model API catalog. Best for: try a model in minutes. Watch out: per-run pricing adds up.
- [fal](https://fal.ai/) — Fast hosted media-model serving. Best for: image/video APIs at speed. Watch out: paid; queue variance.
- [RunPod / Vast.ai](https://www.runpod.io/) — Rent GPUs by hour (datacenter / marketplace). Best for: big local-model/training runs. Watch out: marketplace host trust; wipe data.
- [Hugging Face Spaces / ZeroGPU](https://huggingface.co/spaces) — Hosted demos + free GPU slices. Best for: evaluating models/tools. Watch out: queues; no production SLA.
- [Lambda](https://lambda.ai/) — Self-serve GPU instances + 1-Click Clusters; 8×H100 $4.59/GPU-hr, 1×H100 SXM $4.89, 8×B200 $7.69 (Dec 5, 2026; raised Nov 6). Best for: simple cluster rental. Watch out: capacity/region limits.
- [CoreWeave](https://www.coreweave.com/) — Enterprise GPU cloud (K8s/Slurm); HGX H100 $64.56/hr per 8-GPU node ($8.07/GPU-hr), B200 $115.04/node (Dec 5, 2026; +29–117% Dec 1). Best for: large training fleets. Watch out: enterprise pricing/commitments; also owns W&B.
- [Nebius](https://nebius.com/) — H100 $4.50, H200 $5.40, B200 $8.50, B300 $9.50/GPU-hr; free managed K8s/Slurm/egress (Dec 2026). Best for: EU/US clusters without egress fees. Watch out: preemptible vs on-demand mix.
- [Shadeform](https://www.shadeform.ai/) — GPU marketplace aggregator, one API across clouds; H100 SXM from $2.70/GPU-hr (Dec 15, 2026, listings vary). Best for: price-shopping capacity. Watch out: reseller — underlying host/region varies.
- [SaladCloud](https://salad.com/) — Consumer RTX GPUs in homes/small businesses, containers; RTX 4090 $0.16/hr lowest priority–$0.44 high, 5090 from $0.25, 3090 from $0.09 (Dec 2026). Best for: interruptible batch inference. Watch out: host can reclaim; no datacenter cards.
- [Thunder Compute](https://www.thundercompute.com/pricing) — Flat-price GPUs; A6000 $0.35, A100 80GB $1.09, H100 SXM $3.20/hr (Dec 16, 2026). Best for: predictable single-GPU rental. Watch out: short card list/regions.
- [DigitalOcean GPU Droplets / Paperspace legacy](https://docs.digitalocean.com/reference/paperspace/gradient/) — H100 $4.41/hr Droplets; Paperspace Gradient legacy-only for existing users. Best for: DO-stack teams. Watch out: don't start new on Paperspace.

## Office, docs & meetings

- [Gemini Notebook (ex-NotebookLM)](https://notebooklm.google.com/) — Source-grounded research over your docs; free 50 sources/notebook, higher limits via Google AI Plus $4.99/mo (Dec 2026). Best for: Q&A/citations over a corpus. Watch out: Google account/data path; renamed Jul 2026.
- [Gamma](https://gamma.app/) — Prompt→slides/docs; free 400 signup credits, Plus $9/mo annual. Best for: first-draft decks. Watch out: credit metering; export cleanup.
- [Napkin](https://www.napkin.ai/) — Text→editable diagrams/charts; free 500 credits/week, Plus $9/mo annual. Best for: diagrams from prose. Watch out: branding on free exports.
- [Granola](https://www.granola.ai/) — Bot-free meeting notes (no recording); free 30-day history, Business $14/mo. Best for: notes without a bot in the call. Watch out: platform support; consent rules still apply.
- [Otter](https://otter.ai/) / [Fireflies](https://fireflies.ai/) — Meeting transcription/search; Otter free 300 min/mo, Pro $8.33/mo annual; Fireflies free 400 min storage, Pro $10/mo annual (Dec 2026). Best for: searchable meeting archive. Watch out: bot joins calls; recording consent/retention.
- [Descript](https://www.descript.com/pricing) — Edit audio/video by editing the transcript, AI voices/filler removal; free 60 min/mo, Hobbyist $16/mo annual (10 hrs), Creator $24/mo annual (30 hrs, 4K), Business $50/mo annual (Dec 2026). Best for: podcasts/talking-head video. Watch out: $16 vs $24 is Hobbyist vs Creator, both annual — monthly billing is $24/$35.
- [Canva (Cora)](https://www.canva.com/canva-cora/) — Design suite; Cora AI assistant replaced Canva AI Dec 8, 2026, builds editable projects in-editor; free tier, Pro $144/yr, Business $250/person/yr, no separate Cora fee (Dec 2026). Best for: fast social/marketing design. Watch out: gradual rollout — may not be in your account; AI allowance published only as multiples of Free.
- [Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot) — AI in Word/Excel/PowerPoint/Outlook/Teams; consumer via M365 Personal $9.99/mo, Copilot Business $21/user/mo annual ($18 first-year promo to Dec 31, 2026), enterprise add-on $30/user/mo (Dec 2026). Best for: Microsoft-stack offices. Watch out: per-seat + usage credits for advanced agents.
- [Gemini in Google Workspace](https://workspace.google.com/) — Gemini included in Workspace Business $7/$14/$22/user/mo annual (Starter/Standard/Plus); Gemini Team from $20, Enterprise from $30 (Dec 2026). Best for: Google-stack offices. Watch out: tier limits; packaging churns.

## Learning

- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) — Build an LLM in PyTorch step by step, 110k★ (Dec 2026). Best for: understanding, not shipping.
- [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) — Learn AI engineering by building, 83k★ (Dec 2026).
- [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) — Structured beginner course, 125k★ (Dec 2026).
- [aishwaryanr/awesome-generative-ai-guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) — GenAI research/interview/notebook hub, 30k★ (Dec 2026).
- [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) / [llm.c](https://github.com/karpathy/llm.c) — Minimal GPT training in PyTorch (65,652★) / raw C-CUDA (31,727★), MIT. Best for: understanding training end-to-end. Watch out: teaching code, last pushes Nov 2025/Jun 2025 — stable, not maintained-as-product.
- [mlabonne/llm-course](https://github.com/mlabonne/llm-course) — LLM roadmap + Colab notebooks, 85,764★ Apache-2.0 (pushed Feb 2026). Best for: structured self-study path. Watch out: link rot in roadmaps.
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) — Prompt/context-engineering + RAG guide, 80,859★ MIT (pushed Mar 2026). Best for: technique reference. Watch out: breadth; date-check claims.
- [huggingface/smol-course](https://github.com/huggingface/smol-course) — Aligning small models course, 6,838★ Apache-2.0 (pushed Nov 2026). Best for: hands-on SFT/DPO on small models. Watch out: HF-stack centric.

## Lifetime-deal chat aggregators (no agent API key — chat only)

- ChatPlayground Unlimited — $55.30 one-time with code GIFT30 thru Dec 20, 2026. Watch out: no API key for agents; "unlimited" = fair-use caps.
- 1minAI — $39/$59/$99 lifetime tiers (Dec 2026). Watch out: credit-metered inside; no agent API.
- AskAnyModel — $27.97 with code SAVE12 (was thru Dec 6, 2026 — check if still live). Watch out: chat aggregator only.
- vi3ecode Lifetime — $98.99 once, coding tool (Dec 2026). Watch out: verify actual model access/allowance before buying; lifetime = vendor-lifetime risk on all of these.

## Sources / further reading

- [d123d/awesome-ai-tools](https://github.com/d123d/awesome-ai-tools) — Sister list this page distills (access may be required); full starred inventory + stack handout there.
- [mahseema/awesome-ai-tools](https://github.com/mahseema/awesome-ai-tools) — Curated top-tools list (GitHub-search top hit).
- [eudk/awesome-ai-tools](https://github.com/eudk/awesome-ai-tools) — Very large 2026 tools list; quantity, verify each.
- [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — 100+ agent/RAG apps, free/open.
- [e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) — Autonomous-agent list.
- [ai-for-developers/awesome-ai-coding-tools](https://github.com/ai-for-developers/awesome-ai-coding-tools) — Coding-tools curation.
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) — Self-hosted everything, incl. AI services.
- Private sister inventory (access required, not linked).

*Snapshot Dec 16, 2026; gap-filled same day (frameworks/memory, hosted media majors, search/embedding APIs, office/docs, tombstones: Sora, AutoGen, Hume, Luma Genie, CSM, Helicone, Chroma Cloud). Mined from sister list, 668 live starred repos, GitHub search (~90 repos checked), Dec 2026 web. Verify license, price, and aliveness before adopting.*
