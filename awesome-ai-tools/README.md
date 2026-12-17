# Awesome AI Tools

The working toolbox around the models: coding agents, media/3D pipelines, voice, RAG/data, evals, browser agents, automation, training, cloud GPU — curated by job for an AI agent assembling a stack. Dec 2026 snapshot; stars Dec 2026, verify live. Distilled from d123d's sister list [d123d/awesome-ai-tools](https://github.com/d123d/awesome-ai-tools) (sister list, access may be required — 420+ entries Nov 2026) plus live starred repos (668, Dec 2026).

Siblings: [root](../README.md) · [free cloud providers](../awesome-ai-free-cloud-providers/README.md) · [cloud providers](../awesome-ai-cloud-providers/README.md) · [local models](../awesome-ai-local-models/README.md) · [engines/inference/harness](../awesome-ai-engines-inference-harness/README.md) · [routers](../awesome-ai-routers/README.md) · [benchmarks](../awesome-ai-benchmarks/README.md) · [skills](../awesome-ai-skills/README.md)

## How to choose / use

1. Pick by job, not hype: one tool per job, open/free-tier first, paid only where quality gap is proven by your own bake-off (see [benchmarks](../awesome-ai-benchmarks/README.md)).
2. Prefer tools agents can drive: CLI/API/MCP + machine-readable output beats a pretty GUI. If it has a skill, install the skill too (see [skills](../awesome-ai-skills/README.md)).
3. Check license + data path before use: local/open-weights for private material; hosted tools see your inputs.
4. Read source before installing agent-facing tools (skills/MCP/routers): credentials, unexpected network calls, instruction overrides = stop.
5. Expect churn: media-model tools especially. Pin versions, keep pipelines in plain files/scripts so a dead tool is swappable.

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

## Agent frameworks, memory & orchestration

- [LangChain](https://github.com/langchain-ai/langchain) — Agent engineering platform, 150k★ (Dec 2026). Best for: ecosystem breadth. Watch out: abstraction weight; pin versions.
- [LangGraph](https://github.com/langchain-ai/langgraph) — Resilient stateful agent graphs. Best for: controllable multi-step agents. Watch out: learning curve.
- [Langflow](https://github.com/langflow-ai/langflow) — Visual agent/RAG workflow builder, 157k★ (Dec 2026). Best for: prototyping pipelines visually. Watch out: visual graphs rot; export to code.
- [Dify](https://github.com/langgenius/dify) — Agentic workflows + RAG platform, self-host/cloud. Best for: team LLM apps. Watch out: platform lock-in shapes.
- [CrewAI](https://github.com/crewAIInc/crewAI) — Role-playing multi-agent orchestration. Best for: quick multi-agent demos. Watch out: token burn; determinism weak.
- [smolagents](https://github.com/huggingface/smolagents) — Barebones code-thinking agents (HF). Best for: minimal scaffold to learn/extend. Watch out: bring your own everything.
- [mem0](https://github.com/mem0ai/mem0) — Memory layer for agents/apps, 70k★ (Dec 2026). Best for: persistent user/agent memory. Watch out: memory = private data; scope + retention.
- [Letta](https://github.com/letta-ai/letta) — Stateful agents with self-editing memory. Best for: long-lived agents. Watch out: operational complexity.
- [Graphiti](https://github.com/getzep/graphiti) — Temporal knowledge graphs for agent memory, 33k★ (Dec 2026). Best for: facts that change over time. Watch out: graph infra overhead.
- [Temporal](https://temporal.io/) — Durable workflow engine. Best for: long-running agent turns/jobs that must not die mid-step. Watch out: serious infra; overkill for scripts.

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

## 3D, Blender & worlds

- [Blender](https://www.blender.org/) — 3D staging/modeling/animation/render; drive headless + MCP + skills. Best for: everything 3D starts here. Watch out: Python execution = trusted scenes only.
- [Meshy](https://www.meshy.ai/) — Text/image-to-3D, texture/remesh/rig/animate. Best for: fast game-ready assets. Watch out: paid; check topology before production.
- [World Labs (Marble)](https://www.worldlabs.ai/) — Gaussian-splat 3D worlds from text/image. Best for: explorable environments. Watch out: paid API; splats ≠ meshes.
- [Scenario](https://www.scenario.com/) — Consistent character/brand image/video/3D + model picking + Blender plugin/skills. Best for: production consistency. Watch out: paid; price before spending.
- [TRELLIS.2 (Microsoft)](https://github.com/microsoft/TRELLIS) — Image-to-3D, open. Best for: local picture→mesh. Watch out: GPU hungry.
- [Hunyuan3D (Tencent)](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) — Image-to-3D + HunyuanWorld world gen, open. Best for: local alternative/comparison route. Watch out: license + VRAM.
- [MPFB](https://github.com/makehumancommunity/mpfb2) — Rigged humans in Blender (Mixamo-standard rigs). Best for: characters fast. Watch out: body variety limits.
- [Mesh2Motion](https://mesh2motion.org/) — CC0 auto-rigging (humanoid/animals/creatures). Best for: rigging generated meshes. Watch out: cleanup still needed.
- [Kimodo (NVIDIA)](https://github.com/nv-tlabs/kimodo) — Text-to-motion clips. Best for: motion-library gaps. Watch out: retarget/QA required.
- [Three.js](https://github.com/mrdoob/three.js) — Browser 3D + Gaussian-splat viewers. Best for: web worlds/games. Watch out: performance budgeting is on you.
- [CesiumJS](https://cesium.com/platform/cesiumjs/) / [MapLibre GL](https://maplibre.org/) — Terrain/globe/map rendering. Best for: geo-true worlds. Watch out: tile/data licensing.
- [Godot](https://github.com/godotengine/godot) — Open game engine + MCP servers/skills. Best for: agent-built games. Watch out: agent tooling maturity varies.

## Voice, audio & music

- [Whisper](https://github.com/openai/whisper) / [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — Transcription, local. Best for: recordings/voice notes. Watch out: diarization is separate.
- [Kokoro](https://github.com/hexgrad/kokoro) — Small open TTS (82M). Best for: fast local narration. Watch out: voice range limited.
- [Chatterbox](https://github.com/resemble-ai/chatterbox) — Open TTS with emotion control. Best for: expressive local voice. Watch out: voice-cloning consent/ethics.
- [CosyVoice](https://github.com/QwenAudio/CosyVoice) / [F5-TTS](https://github.com/SWivid/F5-TTS) — Multilingual/zero-shot voice generation. Best for: cloned-voice pipelines (own voice). Watch out: misuse risk; watermark/consent.
- [edge-tts](https://github.com/rany2/edge-tts) — Edge online TTS via Python; easy OpenAI-compatible shim. Best for: default narration route. Watch out: unofficial service dependency.
- [Pipecat](https://github.com/pipecat-ai/pipecat) / [LiveKit](https://github.com/livekit/livekit) — Realtime voice-agent frameworks/transport. Best for: talking agents. Watch out: latency engineering is real work.
- [ACE-Step](https://github.com/ace-step/ACE-Step) — Local music generation in ComfyUI. Best for: score/underscore. Watch out: quality vs paid music models.
- Lip-sync/retake studios — H3 audio-retake, LatentSync, Wav2Lip family in ComfyUI. Best for: fixing dialogue without re-render. Watch out: uncanny-valley QA.

## Data, RAG & search

- [Firecrawl](https://github.com/firecrawl/firecrawl) — Web search/scrape→agent-ready data API, 221k★ (Dec 2026). Best for: giving agents the web. Watch out: paid tiers; respect site terms/robots.
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) — Agent eyes on Twitter/Reddit/YouTube/GitHub etc., one CLI, 121k★ (Dec 2026). Best for: social/web research. Watch out: platform ToS + credential handling.
- [Scrapling](https://github.com/D4Vinci/Scrapling) — Adaptive scraping framework, 109k★ (Dec 2026). Best for: resilient extraction. Watch out: anti-bot arms race; legality per site.
- [Docling](https://github.com/docling-project/docling) / [MinerU](https://github.com/opendatalab/MinerU) — PDF/Office→LLM-ready Markdown/JSON. Best for: document ingestion. Watch out: tables/formulas need QA.
- [Qdrant](https://github.com/qdrant/qdrant) / [Chroma](https://github.com/chroma-core/chroma) / [Milvus](https://github.com/milvus-io/milvus) — Vector databases. Best for: RAG retrieval (Qdrant prod, Chroma quick, Milvus scale). Watch out: embedding model choice matters more than DB.
- [Graphify](https://github.com/Graphify-Labs/graphify) — Codebase→knowledge graph, 161k★ (Dec 2026). Best for: agent code comprehension. Watch out: graph staleness.
- [Context7](https://github.com/upstash/context7) — Current library docs via MCP. Best for: anti-hallucinated APIs. Watch out: version pinning.

## Evals & observability

Detail: [benchmarks](../awesome-ai-benchmarks/README.md).

- [promptfoo](https://github.com/promptfoo/promptfoo) — Test prompts/agents/RAG, red-team scans, model comparison. Best for: CI evals. Watch out: judge-model bias.
- [Langfuse](https://github.com/langfuse/langfuse) — Open LLM observability/evals/prompt management (OpenTelemetry). Best for: production tracing. Watch out: self-host ops.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) — AI observability + evaluation. Best for: RAG/agent debugging. Watch out: overlap with Langfuse — pick one.
- [Inspect (UK AISI)](https://github.com/UKGovernmentBEIS/inspect_ai) — Composable eval framework, 200+ evals, sandboxed tools. Best for: rigorous agent evals. Watch out: framework, not a board.
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — Academic benchmark runner for open models. Best for: local-model scoring. Watch out: saturated sets; see benchmarks list.
- [AgentOps](https://github.com/AgentOps-AI/agentops) — Agent observability/evals SDK. Best for: multi-agent traces. Watch out: vendor gravity.

## Browser agents

- [browser-use](https://github.com/browser-use/browser-use) — Python browser-agent library + cloud stealth browsers, 123k★ (Dec 2026). Best for: web task automation. Watch out: logged-in actions = your identity; supervise.
- [Stagehand (Browserbase)](https://github.com/browserbase/stagehand) — SDK to extract/act on sites, works with coding agents. Best for: reliable structured web actions. Watch out: cloud dependency for hard sites.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) — AI browser workflow automation. Best for: form-heavy workflows. Watch out: AGPL; reliability varies by site.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Microsoft browser MCP. Best for: agent + real browser, inspectable. Watch out: bot detection on some sites.

## Automation & bridges

- [n8n](https://github.com/n8n-io/n8n) — Workflow automation, 400+ integrations, native AI nodes, self-host. Best for: glue between services. Watch out: fair-code license; credential vault care.
- Telegram bridge pattern — cloud agent → Telegram bot → PC-side bridge (Telethon) → local coding-agent inbox/outbox; instructions out, reports back. Best for: directing a home-PC agent from anywhere. Watch out: bot token = keys to the PC; private chat only, allowlist senders.
- GitHub-API-only pattern — when git transport is blocked/unavailable, all repo writes via REST API helpers (create/push/PR/tarball). Best for: cloud-VM agents. Watch out: rate limits (hit during this list's research); batch + cache.
- [Open WebUI](https://github.com/open-webui/open-webui) / [LibreChat](https://github.com/LibreChat-AI/LibreChat) — Self-hosted chat UIs over Ollama/OpenAI-compatible APIs, MCP/skills support. Best for: household/team front door. Watch out: auth/exposure hardening.
- [Pinokio](https://github.com/pinokiocomputer/pinokio) — One-click local AI app browser/installer. Best for: trying local tools. Watch out: install scripts — inspect first.
- Reverse-engineering cluster — [morluto/rea](https://github.com/morluto/rea) (agent reverse-engineers apps/binaries, 501k★ Dec 2026, most-starred in our set), [awesome-reverse-engineered](https://github.com/alexgaoth/awesome-reverse-engineered) (17k+ tools index). Best for: understanding closed tools you own/use. Watch out: legality/ToS per target.

## Training & fine-tuning

- [Unsloth](https://github.com/unslothai/unsloth) — Fast local fine-tuning + run/GGUF/MLX, 84k★ (Dec 2026). Best for: single-GPU LoRA/full FT. Watch out: model support matrix.
- [LLaMA-Factory](https://github.com/hiyouga/LlamaFactory) — Unified fine-tuning 100+ LLMs/VLMs, UI+CLI. Best for: standard SFT/DPO recipes. Watch out: config sprawl.
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) — Config-driven fine-tuning. Best for: reproducible training runs. Watch out: YAML debugging.
- [TRL](https://github.com/huggingface/trl) / [PEFT](https://github.com/huggingface/peft) — HF RL training (DPO/GRPO…) / parameter-efficient methods. Best for: building custom training. Watch out: research-grade sharp edges.
- [Transformers](https://github.com/huggingface/transformers) + [huggingface_hub](https://github.com/huggingface/huggingface_hub) — Model definitions + Hub CLI/client. Best for: everything model-shaped. Watch out: dependency weight.
- GGUF safety: [Root0ne/gguf-radar](https://github.com/Root0ne/gguf-radar) — Scan GGUF for hidden malware/poisoned chat templates before loading. Best for: untrusted local models. Watch out: scanner ≠ proof; see [local models](../awesome-ai-local-models/README.md).

## Cloud GPU & hosted inference

Pricing/free tiers: [cloud providers](../awesome-ai-cloud-providers/README.md) · [free cloud providers](../awesome-ai-free-cloud-providers/README.md) · [routers](../awesome-ai-routers/README.md).

- [Modal](https://modal.com/) — Serverless GPU/functions, Python-native. Best for: bursty inference/training jobs. Watch out: cold starts; cost metering.
- [Replicate](https://replicate.com/) — Hosted open-model API catalog. Best for: try a model in minutes. Watch out: per-run pricing adds up.
- [fal](https://fal.ai/) — Fast hosted media-model serving. Best for: image/video APIs at speed. Watch out: paid; queue variance.
- [RunPod / Vast.ai](https://www.runpod.io/) — Rent GPUs by hour (datacenter / marketplace). Best for: big local-model/training runs. Watch out: marketplace host trust; wipe data.
- [Hugging Face Spaces / ZeroGPU](https://huggingface.co/spaces) — Hosted demos + free GPU slices. Best for: evaluating models/tools. Watch out: queues; no production SLA.

## Learning

- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) — Build an LLM in PyTorch step by step, 110k★ (Dec 2026). Best for: understanding, not shipping.
- [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) — Learn AI engineering by building, 83k★ (Dec 2026).
- [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) — Structured beginner course, 125k★ (Dec 2026).
- [aishwaryanr/awesome-generative-ai-guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) — GenAI research/interview/notebook hub, 30k★ (Dec 2026).

## Sources / further reading

- [d123d/awesome-ai-tools](https://github.com/d123d/awesome-ai-tools) — Sister list this page distills (access may be required); full starred inventory + stack handout there.
- [mahseema/awesome-ai-tools](https://github.com/mahseema/awesome-ai-tools) — Curated top-tools list (GitHub-search top hit).
- [eudk/awesome-ai-tools](https://github.com/eudk/awesome-ai-tools) — Very large 2026 tools list; quantity, verify each.
- [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — 100+ agent/RAG apps, free/open.
- [e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) — Autonomous-agent list.
- [ai-for-developers/awesome-ai-coding-tools](https://github.com/ai-for-developers/awesome-ai-coding-tools) — Coding-tools curation.
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) — Self-hosted everything, incl. AI services.
- Private sister inventory (access required, not linked).

*Snapshot Dec 16, 2026. Mined from sister list (Nov 2026, 420+ entries), TOOLS handout, 668 live starred repos, GitHub search, Dec 2026 web. Verify license, price, and aliveness before adopting.*
