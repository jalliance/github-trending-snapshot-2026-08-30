# GitHub Trending Repositories Snapshot — 2026-08-30

**Source:** [https://github.com/trending](https://github.com/trending) (date range: **Today**, spoken language: **Any**, programming language: **Any**)  
**Captured:** Sunday, 30 August 2026, ~11:15 AM BST  
**Official page count:** 19 repositories  
**Purpose:** Persistent, detailed reference so you can review, compare, and decide which (if any) to explore, install, or deploy later — at a time of your choosing.

This is a **static snapshot**. GitHub Trending changes throughout the day. Star totals below are what the trending page showed at capture time.

- Live HTML dashboard (same data): open [`index.html`](./index.html) in any browser.
- Rolling Pages copy: **https://jalliance.github.io/github-trending-dashboard/** (may take a minute to republish after this push).
- Snapshot repo: **https://github.com/jalliance/github-trending-snapshot-2026-08-30**

---

## Theme of the day

Agent **skills, plugins, and routing** still dominate: architecture diagrams (`archify`), science workflows (`scientific-agent-skills`), official and community Claude skill catalogs, Addy Osmani’s production engineering skills, JetBrains’ “write modern Go” guide, and a new cost-cutting model router (`workweave/router`).

Stand-out non-skill spikes:

- **`gods-eye-view`** (+1,855) — photorealistic live globe using real public flight / ship / satellite feeds.
- **`tailcat`** (+789) — Tailscale’s netcat-without-a-tailnet, shipping v0.2.0 today.
- **`OpenMAIC`** (+907) — one-click multi-agent classroom from Tsinghua’s MAIC lab.
- **`open-seo`** (+517) — open-source Semrush / Ahrefs alternative with an MCP server.

Infrastructure noise at the bottom: `google/googletest` and `actions/checkout` (+5). Those two are perennial workflow artifacts, not “hot new projects.”

**Biggest gainer today:** `tt-a1i/archify` (+3,902).  
**Highest total stars on the list:** `addyosmani/agent-skills` (~90.8k), then `abi/screenshot-to-code` (~76.2k) and `ComposioHQ/awesome-claude-skills` (~74.0k).

Trending is a popularity signal, not a quality ranking. Several entries are catalogs or skills packs rather than runnable products.

---

## Quick table

| Rank | Repository | Language | Stars today | Total stars | Forks | One-line pitch |
|------|------------|----------|-------------|-------------|-------|----------------|
| 1 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | JavaScript | 3,902 | 32,580 | 2,052 | Agent skill: architecture / sequence / data-flow → self-contained HTML diagrams |
| 2 | [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) | JavaScript | 1,855 | 13,164 | 2,592 | Browser spy-satellite sim; live public data on a 3D globe |
| 3 | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Python | 1,587 | 38,284 | 3,598 | 165 science skills + 100+ databases for biology, chemistry, medicine |
| 4 | [tailscale/tailcat](https://github.com/tailscale/tailcat) | Go | 789 | 3,870 | 120 | netcat over Tailscale’s data plane, no control plane or account |
| 5 | [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) | TypeScript | 907 | 22,717 | 4,372 | One-click multi-agent interactive classroom |
| 6 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | Python | 150 | 28,854 | 3,177 | Automatic refusal / safety-alignment reduction for local LMs |
| 7 | [bigskysoftware/htmx](https://github.com/bigskysoftware/htmx) | JavaScript | 32 | 49,198 | 1,641 | High-power HTML tools: interactivity without a SPA framework |
| 8 | [JetBrains/go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines) | Go | 303 | 2,942 | 82 | Stop coding agents writing 2015 Go |
| 9 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Python | 73 | 74,023 | 8,475 | Curated list of Claude Skills, resources, and workflow tools |
| 10 | [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) | Python | 806 | 54,321 | 6,734 | Agentic video production studio (12 pipelines, 100+ tools) |
| 11 | [every-app/open-seo](https://github.com/every-app/open-seo) | TypeScript | 517 | 14,814 | 1,776 | Open-source Semrush / Ahrefs alternative (BYO DataForSEO key) |
| 12 | [Osmantic/ODS](https://github.com/Osmantic/ODS) | Python | 35 | 5,115 | 748 | One-command local AI server: LLM, RAG, voice, agents, images |
| 13 | [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code) | Python | 550 | 76,183 | 9,276 | Screenshot → HTML / Tailwind / React / Vue |
| 14 | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Python | 358 | 35,542 | 3,965 | Official Anthropic-managed Claude Code plugin directory |
| 15 | [google/googletest](https://github.com/google/googletest) | C++ | 128 | 39,356 | 10,879 | Google C++ testing and mocking framework |
| 16 | [actions/checkout](https://github.com/actions/checkout) | TypeScript | 5 | 8,824 | 2,756 | GitHub Action that checks out a repository (CI plumbing) |
| 17 | [kaifcodec/user-scanner](https://github.com/kaifcodec/user-scanner) | Python | 39 | 3,806 | 429 | Email / username OSINT across 465+ public scan vectors |
| 18 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | JavaScript | 196 | 90,837 | 9,714 | Production-grade engineering skills for AI coding agents |
| 19 | [workweave/router](https://github.com/workweave/router) | Go | 284 | 2,945 | 83 | Model router for agents: <50ms, claimed 40–70% cost cut |

---

## What they do and what they are good for

See the same-repo `index.html` dashboard for a searchable table. Full per-repo explanations are in this README on GitHub.

### 1. [tt-a1i/archify](https://github.com/tt-a1i/archify) — JavaScript
**What it does.** Agent skill that turns architecture, workflow, sequence, data-flow, and lifecycle descriptions into self-contained HTML diagrams with motion and clean export.
**Good for.** Shareable design docs and onboarding diagrams from a coding agent. Not a replacement for architecture review.

### 2. [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) — JavaScript
**What it does.** Browser spy-satellite over a photorealistic 3D globe using real public flight, ship, and satellite feeds.
**Good for.** Demos, geospatial teaching, situational-awareness sketches. Not a professional ISR platform.

### 3. [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — Python
**What it does.** 165 science skills plus connectors to 100+ scientific databases (biology, chemistry, medicine, drug discovery).
**Good for.** Giving a coding agent lab-adjacent tools. Verify outputs against primary literature.

### 4. [tailscale/tailcat](https://github.com/tailscale/tailcat) — Go
**What it does.** Netcat over Tailscale data plane without the control plane or an account. v0.2.0 shipped today.
**Good for.** One-off encrypted pipes and embedding userspace connectivity. Not a VPN or mesh.

### 5. [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) — TypeScript
**What it does.** One-click multi-agent classroom: slides, quizzes, simulations, AI teachers. Next.js + LangGraph.
**Good for.** Lesson prototypes and turning a document into a taught session. Needs an LLM key.

### 6. [p-e-w/heretic](https://github.com/p-e-w/heretic) — Python
**What it does.** Automatic refusal / safety-alignment reduction for local transformer models.
**Good for.** Alignment research. Residual refusal and legal issues remain. Do not use it to generate criminal content.

### 7. [bigskysoftware/htmx](https://github.com/bigskysoftware/htmx) — JavaScript
**What it does.** HTML attributes for AJAX, WebSockets, SSE so you can skip a SPA framework.
**Good for.** Server-rendered apps. Mature staple, not a new launch.

### 8. [JetBrains/go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines) — Go
**What it does.** Guidelines so coding agents write modern Go instead of 2015 Go.
**Good for.** Dropping into Claude Code / Cursor / Codex project instructions.

### 9. [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) — Python
**What it does.** Curated list of Claude Skills and workflow tools.
**Good for.** Discovery. Review each skill before enabling it.

### 10. [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) — Python
**What it does.** Agentic video production system: 12 pipelines, 100+ tools.
**Good for.** Short-form / explainer drafts. Still needs a human editor.

### 11. [every-app/open-seo](https://github.com/every-app/open-seo) — TypeScript
**What it does.** Open-source Semrush / Ahrefs alternative with MCP. BYO DataForSEO key.
**Good for.** SEO workflows without a seat license. Usage is not free.

### 12. [Osmantic/ODS](https://github.com/Osmantic/ODS) — Python
**What it does.** One-command local AI server: LLM, chat UI, voice, n8n, RAG, ComfyUI.
**Good for.** Homelab / privacy-first setups. Wants a GPU.

### 13. [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code) — Python
**What it does.** Screenshot to HTML / Tailwind / React / Vue.
**Good for.** UI bootstrapping. Clean structure yourself before shipping.

### 14. [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — Python
**What it does.** Official Anthropic-managed Claude Code plugin directory.
**Good for.** First-party plugins with less supply-chain guesswork.

### 15. [google/googletest](https://github.com/google/googletest) — C++
**What it does.** Google C++ testing and mocking framework.
**Good for.** C++ unit tests. Infrastructure staple, not a new project.

### 16. [actions/checkout](https://github.com/actions/checkout) — TypeScript
**What it does.** GitHub Action that checks out a repository. +5 stars today.
**Good for.** CI only. Treat as trending noise.

### 17. [kaifcodec/user-scanner](https://github.com/kaifcodec/user-scanner) — Python
**What it does.** Email / username OSINT across 465+ public vectors.
**Good for.** Authorized research and your own footprint. Not for stalking or doxxing.

### 18. [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — JavaScript
**What it does.** Production-grade engineering skills for AI coding agents. Highest total stars on the board (~90.8k).
**Good for.** Raising the floor of agent output on frontend performance and architecture.

### 19. [workweave/router](https://github.com/workweave/router) — Go
**What it does.** Model router for agentic systems. Claims <50ms routing and 40-70% cost cut via an endpoint change.
**Good for.** Teams overpaying for every coding turn. Verify savings on your mix.

---

## How to use this later

1. Open this README on GitHub whenever you want the frozen table.
2. Open [`index.html`](./index.html) for a searchable dashboard.
3. Rolling Pages copy: [https://jalliance.github.io/github-trending-dashboard/](https://jalliance.github.io/github-trending-dashboard/)
4. Official source: [https://github.com/trending](https://github.com/trending)
