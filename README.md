<p align="center">
  <img src="./assets/cyberpunk-hero.svg" alt="Henry (Sheng-Wei) Tsai — Software Engineer (Full-Stack & AI Systems)" width="100%" />
</p>

<p align="center">
  <a href="https://byhenrytsai.com/"><code>🌐 byhenrytsai.com</code></a> &nbsp;·&nbsp;
  <a href="https://gradland.au"><code>⚡ gradland.au</code></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/henry-tsai-dev"><code>◈ LinkedIn</code></a> &nbsp;·&nbsp;
  <a href="mailto:henrytsaiqut@gmail.com"><code>✉ henrytsaiqut@gmail.com</code></a> &nbsp;·&nbsp;
  <a href="https://business-card-generator-lemon.vercel.app/card"><code>▣ Digital Business Card</code></a>
</p>

**Junior Software Engineer · Brisbane, Australia · QUT Master of IT (Computer Science)**

I’m looking for graduate or junior roles in full-stack and cloud engineering in Brisbane, or remote roles open to someone working from Australia (AEST).

**Two projects to start with**

- [Bank Rate Radar](https://github.com/Sheng-wei-Tsai/bank-rate-radar) · I built a Python pipeline on AWS that processes around 22,700 rates from 115 Australian banks in under two minutes. One challenge was distinguishing real rate changes from reordered results. [Browse the tests](https://github.com/Sheng-wei-Tsai/bank-rate-radar/tree/main/tests).
- [Gradland](https://gradland.au) · I built a TypeScript and React platform for international IT graduates in Australia. A test set of 12 résumés exposed a token limit bug. After I revised the workflow, the pass rate reached 83% and the cost per analysis fell by 95%. [Read the engineering notes](https://github.com/Sheng-wei-Tsai/gradland-showcase).

[Try LearnForge](https://learnforge-alpha.vercel.app) · [See the OzExplore API tests](https://github.com/Sheng-wei-Tsai/ozexplore/blob/main/internal/api/api_test.go)

<p align="center">
  <a href="https://business-card-generator-lemon.vercel.app/card">
    <img src="./assets/business-card-cta.svg" alt="Formal Digital Business Card — iOS AirDrop, Android Quick Share, Native vCard, 16 DIY Styles" width="100%" />
  </a>
</p>

<p align="center">
  <img src="./assets/cyberpunk-divider.svg" alt="" width="100%" />
</p>

## Selected projects

| Project | What it does | Engineering evidence |
| --- | --- | --- |
| **[Two Shores Portfolio](https://byhenrytsai.com/)** ([source](https://github.com/Sheng-wei-Tsai/two-shores-portfolio)) | Interactive 3D Taiwan ↔ Brisbane portfolio (rideable Wild Wolf motorcycle + zero-JS 2D engineering index). | Three.js, cannon-es physics, procedural Blender (Python) GLB scenes, Web Audio synth, custom domain on GitHub Pages. |
| **[Gradland](https://gradland.au)** ([engineering showcase](https://github.com/Sheng-wei-Tsai/gradland-showcase)) | Live career platform and AI resume analyser for international IT graduates in Australia. | Next.js, TypeScript, Supabase (PostgreSQL + RLS), Stripe, Claude API; 1,350+ commits, 20+ GitHub Actions workflows, 1,037 Vitest checks, Sentry, CI-gated LLM evals (83% pass rate, 95% cost cut). |
| **[Bank Rate Radar](https://github.com/Sheng-wei-Tsai/bank-rate-radar)** ([live on AWS Sydney](https://pcvaw5j25zdp2wkfwloe6i66tq0xdivl.lambda-url.ap-southeast-2.on.aws/)) | Tracks Australian home-loan and savings rates daily from 115 banks via Consumer Data Right (CDR) APIs (~22,700 rates). | Python, FastAPI, PostgreSQL, SQLite in S3, AWS Lambda, EventBridge, CloudFormation (~US$0/mo, <2 min run), Docker, 45 pytest checks across SQLite & Postgres in CI, strict CSP web UI. |
| **[LearnForge](https://github.com/Sheng-wei-Tsai/learnforge)** ([live PWA](https://learnforge-alpha.vercel.app)) | Native macOS AI learning agent with anti-slop wiki, FSRS spaced repetition, and local-first privacy. | 11-crate Rust + Tauri v2 workspace, React/TypeScript, SQLite (FTS5), Gemini + local Ollama hybrid router, macOS resource telemetry, JSON-RPC 2.0 MCP server (4 tools), 21 Rust checks in CI. |
| **[OzExplore](https://github.com/Sheng-wei-Tsai/ozexplore)** | Go and PostGIS API for search and vector tiles. | [API tests](https://github.com/Sheng-wei-Tsai/ozexplore/blob/HEAD/internal/api/api_test.go) cover the service. |
| **[Coffee Encyclopedia](https://github.com/Sheng-wei-Tsai/coffee-encyclopedia)** | TypeScript interactive guide to 26 brewing methods, with a phone latte art simulator. | [Simulation tests](https://github.com/Sheng-wei-Tsai/coffee-encyclopedia/tree/HEAD/src/features/latte-sim/core/__tests__) for tilt, pouring and fluid motion. |
| **[Learn AI Coding Starter](https://github.com/Sheng-wei-Tsai/learn-ai-coding-starter)** (coursework) | Built a tree-walking interpreter for SlopLang in Python on Boot.dev. | Syntax checking and expression evaluation. |
| **[Business Card Generator](https://github.com/Sheng-wei-Tsai/business-card-generator)** ([live studio](https://business-card-generator-lemon.vercel.app) · [my card](https://business-card-generator-lemon.vercel.app/card)) | 16-style DIY digital business card studio with iOS AirDrop, Android Quick Share, `.vcf` contacts, QR, and pluggable Apple/Google Wallet routes. | Next.js, TypeScript, Tailwind CSS v4, RFC 6350 vCard 3.0, zero-DB base64url share codec, PWA manifest, Vitest CI. |
| **[Devfolio Advisor](https://github.com/Sheng-wei-Tsai/devfolio-advisor)** | Developer portfolio review workbench powered by three specialised streaming AI advisors. | Next.js, TypeScript, Supabase, GitHub OAuth, deterministic CI eval suite (13 checks + 4 fixture expectations). |
| **[NeoQuest.nvim](https://github.com/Sheng-wei-Tsai/neoquest.nvim)** ([video](https://github.com/Sheng-wei-Tsai/neoquest.nvim/blob/HEAD/docs/demo/neoquest-demo.mp4)) | Open-source Neovim learning game delivering RPG-style editing missions inside live buffers. | Lua plugin architecture, live buffer validator, CI test workflow, adapts across 5+ Neovim/LSP setups. |

<p align="center">
  <img src="./assets/cyberpunk-divider.svg" alt="" width="100%" />
</p>

## Tools I use

- **Languages:** TypeScript, JavaScript, Python, Go, Rust, SQL, Lua
- **Frontend & Desktop:** React, Next.js (App Router), Tailwind CSS, Tauri v2, PWA
- **Backend & Data:** Node.js, FastAPI, PostgreSQL, PostGIS, Supabase (RLS & Auth), SQLite (FTS5), REST APIs, Stripe
- **Cloud, Testing & Observability:** AWS (Lambda, S3, EventBridge, CloudFormation), Docker, GitHub Actions (CI/CD), Vercel, Vitest, pytest, Playwright, Sentry, CodeQL
- **AI Systems:** LLMs (Claude, Gemini, OpenAI, Ollama), CI-gated LLM Evals, AI Agents, Model Context Protocol (MCP)

---

Reach me via [email](mailto:henrytsaiqut@gmail.com) or [LinkedIn](https://www.linkedin.com/in/henry-tsai-dev).
