# Awesome AI Stuff [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

One repo, eight sub-lists, the whole AI landscape — written so an **AI agent** can read it and know what exists, what it costs, and what to pick. Humans welcome too.

**Snapshot: December 16, 2026.** Prices, free tiers, star counts, and model names rot fast. Every figure here is "as of the snapshot, verify live before you spend money or promise a limit."

## The sub-lists

| List | Question it answers |
|---|---|
| [Awesome AI Free Cloud Providers](awesome-ai-free-cloud-providers/README.md) | Where can I run a model for $0, and what are the real limits? |
| [Awesome AI Cloud Providers](awesome-ai-cloud-providers/README.md) | The full cloud field: free tiers **plus** paid/frontier labs and aggregators. |
| [Awesome AI Local Models](awesome-ai-local-models/README.md) | What open-weight models can I run on my own hardware, by size tier? |
| [Awesome AI Engines / Inference / Harness](awesome-ai-engines-inference-harness/README.md) | What runs the model (llama.cpp, vLLM, Ollama…) and what agent harness drives it (OpenCode, Pi, Hermes…)? |
| [Awesome AI Routers](awesome-ai-routers/README.md) | One endpoint, many providers: OpenRouter, OmniRoute, LiteLLM, gateways — and their risks. |
| [Awesome AI Benchmarks](awesome-ai-benchmarks/README.md) | Which numbers mean anything, and how to read a benchmark claim without getting fooled. |
| [Awesome AI Skills](awesome-ai-skills/README.md) | SKILL.md packs, MCP servers, where to find them, how not to get prompt-injected by one. |
| [Awesome AI Tools](awesome-ai-tools/README.md) | The working toolbox by job: media, 3D, voice, RAG, training, automation. |

Machine-readable index: [data/index.json](data/index.json). Agent rules for using and updating this repo: [AGENTS.md](AGENTS.md).

## How an agent should read this

Pick by the job in front of you, not front to back:

- **"Run a model, no budget"** → Free Cloud Providers, then Routers if you need fallback across free pools.
- **"Run the best model, budget exists"** → Cloud Providers (frontier labs), Benchmarks to justify the pick, Routers for one-key access.
- **"Run it privately / offline / on this PC"** → Local Models (pick by VRAM), then Engines (pick the runner), then Harness (pick the agent shell).
- **"Which coding agent / harness?"** → Engines / Inference / Harness, harness section. Model-agnostic vs vendor-locked is the first fork.
- **"Is model X actually good?"** → Benchmarks. Check who ran it, on what harness, when, at what cost. A single leaderboard number is marketing until proven otherwise.
- **"Give the agent a new ability"** → Skills first (a SKILL.md is cheaper than code), MCP when it needs a live tool/API, Tools when it needs a whole application.
- **"Make media / 3D / voice"** → Tools, by job. Local media inference lives under Local Models + ComfyUI in Engines.

## The landscape in one page

- **Models** come from three places: frontier labs (closed, paid API), open-weight releases (run anywhere, including free cloud tiers and your own GPU), and aggregators that resell both behind one key.
- **Free cloud** is real but small: rate-limited free tiers from a dozen-plus providers. Aggregating them behind a router (OmniRoute-style) multiplies the pool; it also concentrates your keys and can break provider terms. See Routers, risks section.
- **Local** is real and private: a 7–35B open model on a consumer GPU handles drafting, classification, bulk document work, and offline agents. Frontier reasoning still lives in the cloud.
- **Harnesses** are where agents actually live: terminal coding agents (OpenCode and its 2026 competitors), always-on personal agents (Hermes, OpenClaw, Muse), and orchestrators that run several harnesses in parallel (Orca, T3 Code).
- **Skills + MCP** are how a harness gains abilities without new code: skills are instructions, MCP servers are tools.
- **Benchmarks** decide arguments badly when read naively. Contamination, harness differences, and cherry-picked runs are the norm; the Benchmarks list says how to discount them.

## Rules that apply everywhere

1. **Verify live.** Free tiers, prices, and limits in this repo are a dated snapshot. Check the provider page before acting.
2. **Keys are custody.** A router or gateway holding all your provider keys is a single point of compromise. Localhost-bind it, require its API key, never commit keys to a repo.
3. **Terms matter.** Multi-accounting free tiers and subscription-login scraping get accounts banned. If a route is flagged `tos: avoid` by its own tool, believe it.
4. **Free ≠ private.** Free tiers may log or train on prompts. Check the data policy before sending anything sensitive; local models are the private option.
5. **Read before you install.** Skills, MCP servers, and install scripts are code/instructions from strangers. Read the SKILL.md / source first.

## Sister lists

- [awesome-ai-lists](https://github.com/d123d/awesome-ai-lists) — index of all our lists; start there.

- [awesome-dnd](https://github.com/d123d/awesome-dnd) — D&D tools and resources.
- awesome-ai-tools (sister list by the same author; access may be required) — the full starred-repo inventory this repo's Tools list distills.

## Contributing

Corrections and additions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Every entry needs a working link and a one-line "best for". No affiliate links, no invented prices.

## License

[CC0](LICENSE) — the lists are public domain. Each listed project keeps its own license; check it before reuse.
