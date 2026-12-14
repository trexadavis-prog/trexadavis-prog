# Hi, I'm Trex Davis 👋

**AI Solutions Builder & Product Manager** • Utah County / Silicon Slopes, UT  
[LinkedIn](https://www.linkedin.com/in/trex-d) • [Email](mailto:trexadavis@gmail.com)

I design and build **agentic software factories**—end-to-end systems that chain spec-driven architecture, modular AI agents (`SKILL.md`), automated auditor/eval gates, and human-in-the-loop review to ship production software and content fast.

> **Core engineering principle:** *Deterministic code decides when and whether something runs; specialized AI agents produce the artifacts; automated eval gates verify quality before humans sign off.*

---

## Featured Public Work

### [local-gpu-mcp](https://github.com/trexadavis-prog/local-gpu-mcp) — Local GPU Context Slicer & MCP Gatekeeper
Two-tier local GPU LLM service (**Ollama** + **Qwen2.5-Coder 3B / 7B**) exposed as an **MCP server**, CLI, and **Git pre-commit hook**:
- **Context Slicer (`jev_slice`):** Strips **85–98% of noise** from verbose test/build logs in ~1s (<2 GB VRAM) before cloud LLM calls.
- **Fast Decision Gate (`jev_decide`):** Runs structured boolean, choice, and 1–5 scoring gates with token-logprob confidence scoring and automatic 3B → 7B on-demand escalation.
- **Strict Guardrail:** Local model never edits code—only filters, slices, and classifies.

### [micro-hauling-site](https://github.com/trexadavis-prog/micro-hauling-site) — Local Business Web App
Production static site and marketing setup built end-to-end for a Utah County local business.

---

## Production Architecture Highlights *(Private / Enterprise)*

- **Autonomous Course & Content Factory:** Multi-agent production pipeline (Google ADK, Vertex AI / Gemini, Agent Runtime, Firestore, Cloud Storage, Terraform) managing 7 full-length K–8 courses. Features 8 versioned `SKILL.md` skills, a multi-round automated model-benchmarking & regression harness, and a self-improving skill loop that learns from human edits.
- **Figma-to-Prototype AI Editor:** Connected **Claude Code** directly to **Figma via MCP** to turn design files into a clickable, browser-verified interactive prototype of an embedded LMS AI assistant (contextual `✦ AI` skill menu, persistent thread state, and error/retry flows).
- **Policy-Gated K–8 Socratic AI Tutor Architecture:** Spec-driven (ADRs + `graphify` codebase graphs) COPPA-compliant tutor featuring a deterministic **Tutor Gate Pipeline** (kill switch → grade-band scope → Red/Yellow/Green Traffic-Light academic integrity lockout → Verifiable Parental Consent → turn budgets + safeguarding escalation).

---

## Core Stack

- **AI & Agents:** Google ADK, Claude Code, Model Context Protocol (MCP — Figma, Notion, Supabase, Custom), Modular `SKILL.md` Workflows, Automated Eval & Benchmark Harnesses, Ollama / Local GPU LLMs
- **Cloud & Backend:** Google Cloud Platform (Vertex AI, Agent Runtime, Firestore, Cloud Storage, Secret Manager), Terraform, Python, SQL, Supabase (Postgres / RLS)
- **Web & Tooling:** React, .NET, HTML/CSS/JS, Git Pre-Commit Gates, `graphify`
