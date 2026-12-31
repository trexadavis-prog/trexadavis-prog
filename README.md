# Hi, I'm Trex Davis 👋

**AI Solutions Builder & Product Manager** • Utah County / Silicon Slopes, UT  
[LinkedIn](https://www.linkedin.com/in/trex-d) • [Email](mailto:trexadavis@gmail.com)

I design and build **agentic software factories**—end-to-end systems that chain spec-driven architecture, modular AI agents (`SKILL.md`), automated auditor/eval gates, and human-in-the-loop review to ship production software and content fast.

> **Core engineering principle:** *Deterministic code decides when and whether something runs; specialized AI agents produce the artifacts; automated eval gates verify quality before humans sign off.*

---

## Featured Public Work

### [course-pipeline](https://github.com/trexadavis-prog/course-pipeline) — Multi-Agent Course Development Pipeline *(Public Showcase)*
Spec-driven, multi-agent course authoring pipeline built in Python with **2,000+ offline tests** and a **machine-enforced 15-layer architecture**:
- **Specialized Stage Agents (`Stage 0`–`Stage 5`):** Dedicated authoring agents bound to SHA-pinned static skill specs (`SKILL.md`) and typed input extracts, spanning parallel Lesson and Video tracks.
- **Quality-Check Auditor Agents:** Independent rubric-evaluation agents returning structured `PASS`/`FAIL` verdicts with quoted evidence and bounded self-correction retries (never overwriting human edits).
- **Guardrails & HITL Checkpoints:** Deterministic pre/post validation gates, Draft 2020-12 JSON Schema LMS contracts, single-writer SQLite commitment ledger, append-only trajectories, and 5-role human review checkpoints.

### [n8n-ai-triage-desk](https://github.com/trexadavis-prog/n8n-ai-triage-desk) — Generalized AI Triage & HITL Approval Desk
Domain-agnostic **n8n** + **Python FastAPI** + **Web Review Desk UI** intake triage and human-in-the-loop escalation engine powered by swappable YAML Policy Packs (`it_ops`, `saas_support`, `vendor_security`):
- **4-Layer Deterministic Safety Stack:** Pre-LLM PII & secret redaction, Hybrid BM25+keyword RAG policy citations, hard post-validation safety floors (overriding lenient LLM verdicts), and tamper-evident SHA-256 hash-chained audit logging.
- **Interactive Review Desk & Portability:** Zero-build Web UI with 1-click Green/Yellow/Red presets, stdio **MCP server**, pluggable `mock`/`ollama`/`gemini` classifiers, and Docker/Podman Compose portability.

### [agent-eval-lab](https://github.com/trexadavis-prog/agent-eval-lab) — Visual Agent Eval & Model Benchmark Lab
Reproducible evaluation harness and visual scorecard for benchmarking LLMs and tool-using AI agents across accuracy, latency, cost, and safety guardrails:
- **Hybrid 2-Tier Grader:** Combines deterministic code assertions (JSON Schema, PII/secret regex, ordered tool-call sequences, latency/cost caps) with binary `PASS`/`FAIL` LLM-as-a-Judge rubric scoring.
- **CI Regression Gate & Dual Visuals:** `eval-lab compare` blocks merges on `PASS -> FAIL` regressions, while generating standalone HTML scorecards (`report.html`) and serving a live FastAPI benchmark dashboard (`eval-lab serve`).

### [ai-guardrail-proxy](https://github.com/trexadavis-prog/ai-guardrail-proxy) — Drop-In Enterprise AI Guardrail Proxy
OpenAI-compatible **FastAPI** drop-in proxy (`/v1/chat/completions`) and sidecar policy API (`/guard/evaluate`) enforcing deterministic runtime safety across `mock`, `ollama`, `gemini`, and `openai` upstreams:
- **6-Stage Traffic-Light Pipeline:** Global/per-caller kill switch (`503`) → inbound & outbound PII/secret redaction → scope & prompt-injection gate → Red/Yellow/Green classifier (`403` / warn / forward) → global & per-caller turn/token/cost budgets (`429`) → SHA-256 hash-chained SQLite audit ledger (`/audit/verify`).
- **Live Inspector UI & Policy Packs:** Zero-build web dashboard with Red/Yellow/Green badges, redaction diffs, budget gauges, kill-switch toggle, and runtime switching across `default`, `strict_enterprise`, and `dev_sandbox` YAML policies.

### [spec-to-ship](https://github.com/trexadavis-prog/spec-to-ship) — Spec-to-Ship AI PM Toolkit *(MCP + Auditor Agent)*
End-to-end **Product-to-Engineering** verification loop linking structured Markdown PRDs (`REQ-NNN` + Given/When/Then) directly to tasks, test stubs, git diffs, and release scorecards:
- **PRD Linter & Generator:** Runs 6 deterministic PM quality gates (metadata, unique `REQ` IDs, Given/When/Then AC, ambiguity/weasel-word detection, Non-Goals, measurable metrics) and emits `tasks.md`, `issues.json`, and 1:1 `pytest` stubs.
- **Hybrid Diff-vs-Spec Auditor & MCP Server:** Combines Layer 1 code checks (coverage, `allowed_paths` scope creep, `TODO`/secret scans, test presence) with pluggable `mock`/`ollama`/`gemini`/`openai` rubric grading, exposed via CLI (`spec2ship`), zero-dependency stdio **MCP server** (`spec2ship-mcp`), and standalone HTML Release Readiness Scorecards.

### [lights-on-software-factory](https://github.com/trexadavis-prog/lights-on-software-factory) — Cross-Harness Lights-On Software Factory
Generalized, harness-agnostic software factory for **Antigravity**, **Claude Code**, **Cursor**, and **Codex** with zero-dependency Python 3 stdlib enforcement (`factory-gate`):
- **Human-in-the-Loop Control:** Pauses at explicit Gate 1 (Research + Design + Slice Plan), high-risk mid-flight slices, and Gate 2 (5-part Review Brief), spanning `fast`, `standard`, and `deep` tracks with 5 specialist roles.
- **Deterministic Enforcement (`factory-gate`):** Enforces phase transitions, line caps, 100% `spec -> plan` RTM coverage, live verification channels, diff/file budgets (`<= 400` lines / `<= 12` files), zero new lint suppressions or skipped tests, and SHA-256-bound approvals.

### [local-gpu-mcp](https://github.com/trexadavis-prog/local-gpu-mcp) — Local GPU Context Slicer & MCP Gatekeeper
Two-tier local GPU LLM service (**Ollama** + **Qwen2.5-Coder 3B / 7B**) exposed as an **MCP server**, CLI, and **Git pre-commit hook**:
- **Context Slicer (`jev_slice`):** Strips **85–98% of noise** from verbose test/build logs in ~1s (<2 GB VRAM) before cloud LLM calls.
- **Fast Decision Gate (`jev_decide`):** Runs structured boolean, choice, and 1–5 scoring gates with token-logprob confidence scoring and automatic 3B → 7B on-demand escalation.
- **Strict Guardrail:** Local model never edits code—only filters, slices, and classifies.

---

## Production Architecture Highlights *(Private / Enterprise)*

- **Full-Scale Course & Content Factory:** Production multi-agent pipeline (Google ADK, Vertex AI / Gemini, Agent Runtime, Firestore, Cloud Storage, Terraform) managing 7 full-length K–8 courses—featuring versioned `SKILL.md` skills, automated model-benchmarking & regression harnesses, and human-in-the-loop review workflows. *(Sanitized public architecture available in [course-pipeline](https://github.com/trexadavis-prog/course-pipeline).)*
- **Figma-to-Prototype AI Editor:** Connected **Claude Code** directly to **Figma via MCP** to turn design files into a clickable, browser-verified interactive prototype of an embedded LMS AI assistant (contextual `✦ AI` skill menu, persistent thread state, and error/retry flows).
- **Policy-Gated K–8 Socratic AI Tutor Architecture:** Spec-driven (ADRs + `graphify` codebase graphs) COPPA-compliant tutor featuring a deterministic **Tutor Gate Pipeline** (kill switch → grade-band scope → Red/Yellow/Green Traffic-Light academic integrity lockout → Verifiable Parental Consent → turn budgets + safeguarding escalation).

---

## Core Stack

- **AI & Agents:** Google ADK, Claude Code, Model Context Protocol (MCP — Figma, Notion, Supabase, Custom), Modular `SKILL.md` Workflows, Automated Eval & Benchmark Harnesses, Ollama / Local GPU LLMs
- **Cloud & Backend:** Google Cloud Platform (Vertex AI, Agent Runtime, Firestore, Cloud Storage, Secret Manager), Terraform, Python, FastAPI, SQL, Supabase (Postgres / RLS)
- **Web & Tooling:** React, .NET, HTML/CSS/JS, Git Pre-Commit Gates, `graphify`, `import-linter`
