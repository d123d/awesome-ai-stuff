# Awesome AI Routers

> Gateways, routers, and proxies that put one endpoint/key in front of many model providers — hosted aggregators, self-hosted gateways, smart model routers, observability proxies, and local endpoints.
> Snapshot: **16 Dec 2026**. This category churned hard in 2026 (acquisitions, maintenance mode, exits) — verify a router is alive and check live pricing/limits before committing.
> Siblings: [Awesome AI Cloud Providers](../awesome-ai-cloud-providers/README.md) (what sits behind a router) · [Awesome AI Free Cloud Providers](../awesome-ai-free-cloud-providers/README.md) (the free pools routers aggregate).

## How to choose

1. **Fastest to many models, zero infra?** OpenRouter (hosted, one balance, ~5.5% credit fee Dec 2026). Runner-up: Requesty (EU endpoint) or Vercel AI Gateway (zero markup, Vercel shops).
2. **Self-host, own your keys/budgets/logs?** LiteLLM (widest coverage) vs Bifrost (Go, low overhead) vs new-api (team key/billing panel, CN ecosystem). You run it, you patch it.
3. **Max free tokens through your own free keys?** OmniRoute or freellmapi — self-hosted aggregators over free pools. Read ToS/security warnings first; headline token counts are marketing.
4. **Already on Cloudflare/Vercel?** Their AI Gateways are free-core caching/rate-limit/analytics layers in front of your provider keys.
5. **Governance/guardrails is the point?** Portkey's OSS gateway (hosted product is now Prisma AIRS AI Gateway via Palo Alto Networks — sales-led) or Kong/Higress if you already run an API gateway.
6. **Observability only?** Helicone-style proxy logging — but Helicone is maintenance-mode since Mar 2026; evaluate successors before new adoption.
7. **"Pick the best model per prompt" automatically?** Smart routers (Not Diamond-style) integrate with a gateway; Martian/Unify left this category in 2026. Test on your own traffic — leaderboard routing claims have been gamed.
8. **Local models as just another endpoint?** llama.cpp router / Ollama / LM Studio expose OpenAI-compatible local APIs any gateway above can front. See local/engines lists in this repo.

## Hosted aggregators / routers (one key, one balance)

- [OpenRouter](https://openrouter.ai) — Hundreds of models from 80+ providers behind one OpenAI-compatible key; provider fallback, BYOK, `:free` pool. Access: API key + prepaid credits. Free: `:free` models 20 RPM, 50 RPD (1,000 RPD after buying 10 credits all-time, Dec 2026, verify live). Best for: time-to-first-token across the widest catalog, model comparison, fallback chains. Watch out: 5.5% fee on credit purchases (Standard, Dec 2026); BYOK fee past a monthly allowance; free pool is small (~11–17 entries) and rotates; prompts transit a third party — check data/logging settings per route.
- [Requesty](https://www.requesty.ai) — Hosted router, 600+ models, dedicated EU (Frankfurt) endpoint, spend controls, caching. Access: API key, PAYG +5% markup on model access bought through Requesty (Dec 2026, verify live). Free: small free-model allowance reported (~200 RPD). Best for: EU residency with OpenRouter-like UX. Watch out: smaller ecosystem; inference stays in EU only if you pick EU deployments.
- [Vercel AI Gateway](https://vercel.com/ai-gateway) — Models via Vercel AI SDK; GA 3 Dec 2026, zero token markup incl. BYOK fallback-on (Dec 2026; BYOK fallback-off $0.20/1,000 requests from 1 Dec). Access: Vercel account, PAYG 0% token markup — provider list price. Free: $5 credit/mo reported — **conflict:** some Dec 2026 sources say every month, others say monthly only until first payment; verify live. Token Pass $30/team/mo = $150/mo Gateway credit (raised from $80 on 13 Nov 2026, no rollover). Best for: Next.js/Vercel teams. Watch out: free tier covers a subset of models; governance add-ons (ZDR/allowlist) metered per request.
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) — Edge proxy in front of your provider keys (or Workers AI): caching, rate limiting, analytics, unified billing option. Access: Cloudflare account, your keys at provider rates. Free: core features free on all plans (Dec 2026, verify live); Unified Billing credits add +5% on credit purchases (Dec 2026). Best for: free caching/limits/analytics layer on Cloudflare. Watch out: routing depth is basic vs LiteLLM/OpenRouter; a proxy, not a catalog.
- [Eden AI](https://www.edenai.co) — Unified API for 500+ models plus vision/OCR/speech, EU-based. Access: API key, platform fee ~5.5% reported — check live pricing/limits. Free: check live. Best for: EU multi-modal aggregation. Watch out: verify model fidelity/pricing per route.
- [Kilo Gateway](https://kilo.ai) — Coding-oriented gateway, keyless free-model pool + paid routes. Access: none for free pool, key for paid; PAYG 500+ models at exact provider rates, no token markup (Dec 2026). Free: 200 req/hour/IP (Dec 2026). Best for: keyless coding-agent trials, provider-rate paid models. Watch out: **5% processing fee** on card credit/Kilo Pass purchases (Dec 2026; seats/non-card excluded) — resolved live, $20 credits = $21. Free upstream providers may log prompts/outputs. Dec 2026: Solar Mini 4.5 free on Gateway thru 21 Dec, then $0.10/$0.40 per M tokens (in/out).
- [LLM Gateway](https://github.com/theopenco/llmgateway) — Open-source OpenRouter alternative, hosted or self-hosted (AGPLv3 core). Access: hosted account or self-host; hosted PAYG provider list rates + flat 5% platform fee on credit top-ups (+1.5% non-US cards on direct top-ups; hosted Stripe Checkout doesn't add it), BYOK free, self-host free (vendor pricing page, Dec 2026). Free: free plan with rate-limited free models reported — check live. Best for: OSS aggregator you can run yourself; DevPass subscription on top (see cloud list). Watch out: far smaller catalog than OpenRouter (300+ models/40+ providers vendor claim).
- [DevPass by LLM Gateway](https://devpass.llmgateway.io) — Subscription layer on LLM Gateway: Lite $29 = $58 usage, Pro $79 = $158, Max $179 = $358 (2× provider rates, Dec 2026), 140+ models (vendor claim; directory/terms counts conflict — see cloud list), built into OpenCode `/connect` (X: @LLMDevPass). Daily pacing 8%/9%/10%, weekly frontier cap 10%/12%/15%, Reset Passes, carryover ≤50%. Best for: flat-rate frontier+open coding without per-token billing. Watch out: personal use only, no provider pinning; detail in [cloud providers](../awesome-ai-cloud-providers/README.md).
- OrcaRouter — 200+ models, zero markup PAYG; Hacker free tier, Team $499 (Dec 2026). Best for: zero-markup hosted routing. Watch out: young; verify provider roster/fallback depth live.
- AI/ML API — 139 models PAYG aggregator (Dec 2026). Best for: broad catalog one key. Watch out: check markup vs provider list per model.
- [Hugging Face Inference Providers](https://huggingface.co) — one token routing to partner hosts, no markup; PRO $9/mo incl. $2 credits (Dec 2026; free accounts get no included credit). Best for: open models without per-host accounts. Watch out: partner-host pricing/retention varies by route.
- Manifest — gateway, self-host free / Cloud $19/mo, 700+ models, BYOK + subscription-reuse routes (Dec 2026). Best for: self-hosted gateway with cloud option. Watch out: subscription-reuse routes carry provider-ToS risk — check each.
- Experiential — zero-markup gateway (Dec 2026; Helicone's parent is Experiential Labs — verify relation/terms live). Best for: zero-markup claim comparison. Watch out: thin public detail; verify before routing production keys.

### PAYG markup at a glance (Dec 2026, verify live)

| Router | Markup | Notes |
|---|---|---|
| OpenRouter | +5.5% on credit purchases | Tokens at provider list; BYOK fee past monthly allowance |
| Requesty | +5% on model access | EU endpoint option |
| OrcaRouter | 0% claimed | Hacker free, Team $499 (Dec 2026) |
| Eden AI | +5.5% platform fee | ~1,000 models (Dec 2026) |
| HF Inference Providers | 0% | PRO $9 incl. $2 credits |
| Vercel AI Gateway | 0% token markup (GA 3 Dec 2026, incl. BYOK fallback) | $5 free credit/mo reported — conflict: may end at first payment; Token Pass $30 = $150 credit |
| Kilo Gateway | Provider rates, 0% token markup | 5% fee on card credit purchases (resolved live Dec 2026) |
| Cloudflare AI Gateway | 0% with your keys; +5% on Unified Billing credits | Core gateway features free |
| LLM Gateway | Provider list rates +5% on credit top-ups | +1.5% non-US cards direct; BYOK/self-host free |

## Self-hosted gateways (your keys, your infra)

- [LiteLLM](https://github.com/BerriAI/litellm) — ~65k★ (Dec 2026), MIT core; Python SDK + proxy/gateway (Rust core in current releases) calling 100+ providers in OpenAI format, virtual keys, budgets, spend tracking, fallbacks, guardrails, admin UI. Access: self-host, your provider keys; Enterprise paid. Free: OSS core $0. Best for: default self-hosted gateway for platform teams. Watch out: you operate/patch it; 2026 supply-chain incidents — pin a tested version, never `latest`; enterprise features separately licensed.
- [OmniRoute](https://github.com/cheaper-inference/OmniRoute) — ~94.5k★, MIT, self-hosted OpenAI-compatible gateway aggregating hundreds of providers incl. ~78 with free access, quota-aware routing, bring-your-own keys. Access: self-host (Docker), your keys. Free: software; supply = your keys' free pools. Best for: one endpoint failing over across free pools (biggest: Groq, Cloudflare Workers AI, Gemini Flash, GLM-Flash, OpenRouter `:free`). Watch out: headline "~11.8B free tokens/mo" is mostly expired offers — real recurring ~135M/mo across ~34 pools (Dec 2026); default listen-all-interfaces/no API key = open relay holding your keys — lock down, Docker loopback safer; stay within each provider's ToS (own accounts, no multi-accounting).
- [freellmapi](https://github.com/tashfeenahmed/freellmapi) — ~66k★, MIT, self-hosted aggregator: 87 free providers / 1,300+ free model endpoints behind one `/v1`, plus custom endpoints (Dec 2026). Access: self-host, your keys. Free: software; supply = your free pools. Best for: OmniRoute alternative — compare coverage/security. Watch out: "10.1B tokens/month" headline is same marketing arithmetic — discount it; same ToS/key-custody warnings; audit auth defaults.
- [new-api](https://github.com/QuantumNous/new-api) — ~53.6k★, AGPL-3.0, self-hosted gateway/relay, OpenAI/Claude/Gemini-compatible, routing, access control, usage/cost accounting; huge in CN ecosystem. Access: self-host, your upstream keys. Free: OSS $0. Best for: internal quota allocation with billing panel, CN-model access. Watch out: AGPL; critical billing/auth advisories in 2026 — patch fast; hosted relays running it say nothing about their trustworthiness.
- [Bifrost](https://github.com/maximhq/bifrost) — Apache-2.0 Go gateway (Maxim): routing, failover, load balancing, semantic caching, budgets, MCP gateway. Access: self-host, your keys; Enterprise paid. Free: OSS $0. Best for: high-RPS self-hosting. Watch out: younger coverage; past default-open management API — enable auth, run current.
- [Portkey Gateway (OSS)](https://github.com/Portkey-AI/gateway) — MIT gateway: routing, fallbacks, guardrails, semantic caching, observability. Access: self-host OSS; hosted product became **Prisma AIRS AI Gateway** (Palo Alto Networks acquired Portkey, May 2026), sales-led. Free: OSS $0. Best for: governance-first self-hosting. Watch out: hosted pricing now enterprise-sales; OSS streaming/protocol gaps reported — test your client path.
- [Kong AI Gateway](https://github.com/Kong/kong) — Mature API gateway (~44.5k★) with AI plugins: semantic cache/routing, prompt guard, token rate limiting. Access: self-host or Kong-hosted. Free: OSS core; AI/audit partly paid. Best for: orgs already on Kong/K8s. Watch out: heavy platform for small teams.
- [Higress](https://github.com/higress-group/higress) — Alibaba AI-native gateway on Envoy/Istio, ~10k★. Access: self-host K8s. Free: OSS. Best for: K8s-native AI routing. Watch out: run patched (critical advisories Nov 2026).
- [Envoy AI Gateway / Agent Router](https://github.com/theagentrouter/agent-router) — GenAI routing on Envoy Gateway, v1.0 in 2026, renamed Agent Router. Access: self-host K8s. Free: OSS. Best for: Envoy/K8s platform teams. Watch out: K8s operational weight.
- [agentgateway](https://github.com/agentgateway/agentgateway) — Governs MCP/agent-to-agent traffic alongside model calls, same policy engine. Access: self-host. Free: OSS — check live. Best for: MCP + model policy in one place. Watch out: fast-moving MCP spec; verify protocol support.
- [Plano](https://github.com/katanemo/plano) — AI-native proxy/data plane for agents (formerly Arch Gateway). Access: self-host. Free: OSS. Best for: agent-traffic routing. Watch out: smaller community.
- [9router](https://github.com/decolua/9router) — ~33.5k★ (Dec 2026), self-hosted free-coding router fronting Claude Code/Codex/Cursor/Cline/Copilot-style clients over free pools. Access: self-host, your keys/accounts. Free: software; supply = your free pools. Best for: OmniRoute/freellmapi alternative. Watch out: same headline/ToS/key-custody warnings; audit auth defaults before trusting it with subscription logins.
- [coai](https://github.com/coaidev/coai) — ~9.3k★, multi-tenant AI platform with admin/billing (new-api class, CN ecosystem). Access: self-host. Free: OSS — check license live. Best for: team relay with billing panel. Watch out: last push Mar 2026 (checked Dec 2026) — staleness risk vs new-api; verify maintenance before adopting.
- [Tyk](https://github.com/TykTechnologies/tyk) — ~10.9k★ OSS API + AI gateway (REST/GraphQL/TCP/gRPC/MCP). Access: self-host or Tyk-hosted. Free: OSS core; paid tiers for dashboard/analytics. Best for: orgs already on Tyk wanting AI/MCP policy in the same gateway. Watch out: general API gateway first, LLM catalog second — routing depth vs LiteLLM.

## Smart routing, observability, and adjacent layers

- [Not Diamond](https://www.notdiamond.ai) — Model router (not gateway): picks model per prompt, integrates with your gateway. Access: API key/SDK — check live pricing/limits. Free: check live. Best for: cost/quality routing atop LiteLLM/OpenRouter. Watch out: gains are workload-specific; benchmark on your traffic.
- [RouteLLM](https://github.com/lm-sys/RouteLLM) — ~5.8k★, LMSYS framework for serving/evaluating learned strong-vs-weak model routers (the research baseline most smart routers cite). Access: self-host library. Free: OSS. Best for: building/measuring your own cost router. Watch out: last push Aug 2024 (checked Dec 2026) — research code, not a maintained product; retrain on your traffic.
- [Semantic Router](https://github.com/aurelio-labs/semantic-router) — ~4.1k★, embedding-based decision layer: route by meaning (utterance matching) before any LLM call, multi-modal. Access: library, your embedding model. Free: OSS. Best for: cheap intent routing / guardrail pre-filter in front of a gateway. Watch out: thresholds are yours to tune; embedding drift breaks routes silently.
- [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) — ~6.7k★ (Dec 2026), programmable decision layer for models/compute in the vLLM ecosystem. Access: self-host. Free: OSS. Best for: vLLM shops routing across local models by request type. Watch out: young; check compatibility with your serving stack.
- [GPTCache](https://github.com/zilliztech/GPTCache) — ~8.2k★, semantic cache for LLM responses (LangChain/LlamaIndex integrated). Access: library + vector store. Free: OSS. Best for: cutting repeat-question spend beside any gateway. Watch out: stale/wrong-hit risk — similarity threshold + TTL are safety settings, not tuning trivia; never cache personalised answers across users.
- [Helicone](https://www.helicone.ai) — Observability-first proxy: logging, cost analytics, caching. Access: hosted/self-host. Free: hobby ~10,000 requests; Pro ~$79/mo (Dec 2026, verify live). Best for: existing users. Watch out: **maintenance mode since Mar 2026, new signups closed** — no new projects without exit plan.
- [Langfuse](https://github.com/langfuse/langfuse) — OSS AI engineering platform: tracing, evals, prompt management, OpenTelemetry-based. Access: self-host/cloud. Free: OSS core. Best for: observability+evals beside any gateway. Watch out: observability, not a routing catalog.
- [Monid](https://github.com/monid-ai/monid) — ~6k★, MIT; "OpenRouter for agent tools" — routes agent *tool* calls, not model calls. Access: check live. Free: check live pricing/limits. Best for: unified tool access for agents. Watch out: new category; vet credential handling.
- [cc-switch](https://github.com/farion1231/cc-switch) — ~161.9k★, MIT desktop provider/config switcher for Claude Code, Codex, OpenCode, DeepSeek Harness+. Access: local, your keys/subscriptions. Free: OSS $0. Best for: juggling coding-harness providers. Watch out: only official site ccswitch.io; subscription routing can carry ToS risk — own accounts, within terms.
- [Headroom](https://github.com/headroomlabs-ai/headroom) — ~82k★, Apache-2.0 token-compression proxy (~20% fewer tokens claimed for coding agents). Access: local layer harness↔provider. Free: OSS $0. Best for: cutting spend on tool-heavy agents. Watch out: compression can drop detail — measure quality, not just tokens.

## Adjacent: structured output + agent frameworks (router-adjacent, detail in tools)

Not gateways — the layer above/beside one. They decide *which model and shape* inside your app; a gateway above still handles keys/budgets/failover. Full entries in [tools](../awesome-ai-tools/README.md).

- [Instructor](https://github.com/567-labs/instructor) — ~14.2k★, Pydantic structured outputs + retries across providers. Best for: typed extraction without a gateway. Watch out: retry loops burn tokens — cap them.
- [Outlines](https://github.com/dottxt-ai/outlines) — ~16.1k★, constrained/structured generation (regex/JSON-schema grammars), local-model friendly. Best for: guaranteed-shape local output. Watch out: grammar constraint ≠ correctness.
- [DSPy](https://github.com/stanfordnlp/dspy) — ~39.6k★, program-and-optimise LLM pipelines instead of hand-prompting; compiles prompts per model. Best for: pipelines you will re-optimise per model swap. Watch out: optimiser runs cost real tokens; needs an eval set first (see benchmarks).
- Frameworks with model routing built in (Dec 2026 stars): [LangChain](https://github.com/langchain-ai/langchain) ~150.9k★ + [LangGraph](https://github.com/langchain-ai/langgraph) ~46.4k★ (fallbacks, model-per-node), [LlamaIndex](https://github.com/run-llama/llama_index) ~53.3k★ (router query engines), [Haystack](https://github.com/deepset-ai/haystack) ~27.3k★, [Semantic Kernel](https://github.com/microsoft/semantic-kernel) ~28.9k★, [Mastra](https://github.com/mastra-ai/mastra) ~30.2k★ (TS), [Vercel AI SDK](https://github.com/vercel/ai) ~28.6k★ (provider abstraction; gateway above), [Pydantic AI](https://github.com/pydantic/pydantic-ai) ~21.7k★, [Agno](https://github.com/agno-agi/agno) ~43.5k★, [CrewAI](https://github.com/crewAIInc/crewAI) ~62.0k★, [AG2](https://github.com/ag2ai/ag2) ~5.1k★. Watch out: **AutoGen (microsoft/autogen) archived Nov 2026** — AG2 is the live fork; framework routing is app-level, not key/budget governance.

## Local endpoints (routers can front these; detail in local/engines lists)

- llama.cpp llama-server router mode — MIT; serves multiple GGUF models, OpenAI+Anthropic-compatible, optional API key. Access: local binary/Docker. Free: $0, your hardware. Best for: lean local endpoint. Watch out: loopback + api-key flag before network exposure; default port changed 2026 (9931), pass port explicitly. Repo: ggml-org/llama.cpp on GitHub.
- Ollama — MIT local model service, OpenAI-compatible /v1 port 11434, Anthropic-compatible too. Access: local. Free: $0. Best for: fastest local agent endpoint. Watch out: no key check by default, do not expose raw. Repo: ollama/ollama on GitHub.
- LM Studio — Desktop app + headless daemon, OpenAI/Anthropic-compatible server port 1234. Access: local, free local tier. Free: $0. Best for: GUI browsing + local API. Watch out: Apple Silicon on Mac; enable network serving deliberately.

## Dead / exited (tombstones)

- Martian — Was per-prompt router/gateway. Dec 2026: repositioned as interpretability research lab; pricing gone, endpoint unreachable. Watch out: stale comparisons still rank it.
- Unify — Was routing+evals. Left gateway category 2026. Watch out: check doc dates.
- TensorZero (tensorzero/tensorzero on GitHub) — Was Rust gateway+observability/evals. Repo archived Jun 2026, company wound down; Apache-2.0 forks remain. Watch out: no upstream security patches.
- Portkey hosted — Acquired by Palo Alto Networks May 2026, now Prisma AIRS AI Gateway, contact-sales. MIT OSS gateway lives on. Watch out: old hosted pricing is dead.

## Risks / rules for agents

- **A gateway sees everything.** Prompts, outputs, often your keys. Hosted = trust decision; self-hosted = patching duty. Check logging/retention/ZDR per route.
- **Key custody.** Secret store, scoped budgets, rotation, never in repos/prompts/chat. Defaults have shipped open (OmniRoute listen-all/no-key, Bifrost management API) — auth + loopback first.
- **Free-pool aggregation ToS.** Failover across *your own* legitimate free keys is intended use; multi-accounting, pooling others' accounts/subscriptions, or reselling free access violates terms and risks bans. Flag it, don't set it up silently.
- **Relay fidelity.** Cheap unnamed-upstream relays may serve different/quantized models, skew token accounting, or log prompts. Canary-test identity and usage before trusting billing.
- **Supply chain.** Pin versions, verify signatures, read advisories (LiteLLM/new-api/Portkey/Bifrost criticals in 2026). Never `latest` holding production keys.
- **Protocol fidelity.** Anthropic-client to OpenAI-upstream translation breaks tool calls first. Test streaming+tools+usage on your exact triple.
- **Smart-routing claims.** Leaderboards have been gamed (routers removed Oct 2026). Evaluate on held-out traffic of your own.

## Sources / further reading

- [cuihuan/awesome-ai-gateway](https://github.com/cuihuan/awesome-ai-gateway) — 280+ gateways, cost/security/retention matrices, overhead benchmarks; source for tombstones/advisories.
- [ai-gateways/awesome-ai-gateways](https://github.com/ai-gateways/awesome-ai-gateways) — OSS + commercial, MCP/agent gateways, specs.
- [yenanjing/awesome-model-routing](https://github.com/yenanjing/awesome-model-routing) — routing frameworks/gateways/tools.
- [mnfst/awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis) — free pools these routers aggregate.

## Related

- [Awesome AI Cloud Providers](../awesome-ai-cloud-providers/README.md) — providers behind the router.
- [Awesome AI Free Cloud Providers](../awesome-ai-free-cloud-providers/README.md) — free tiers in detail.
