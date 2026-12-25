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

**Software Engineer (Full-Stack · Cloud · AI Systems) · Brisbane, Australia · QUT Master of IT (Computer Science)**

Full working rights in Australia (subclass 485, valid until Oct 2027) · Open to 2027 graduate, junior, full-stack, cloud, and AI roles in Brisbane (hybrid/on-site) or remote (AEST / UTC+10).

**Two projects to start with**

- [Bank Rate Radar](https://pcvaw5j25zdp2wkfwloe6i66tq0xdivl.lambda-url.ap-southeast-2.on.aws/) · I built an Australian rate comparison tool with Python, FastAPI and AWS Lambda. Some banks publish borrowing limits only in product names. I fixed a ranking bug that showed a 60% LVR loan to someone borrowing 80%. [See the reproducible case](https://github.com/Sheng-wei-Tsai/bank-rate-radar/blob/main/docs/product-story.md).
- [Gradland](https://gradland.au) · Built a live TypeScript, Next.js, and Supabase platform for international IT graduates in Australia (1,540+ commits, 1,050+ Vitest checks). A CI-gated evaluation set of 12 résumés exposed a token-limit bug; fixing it lifted pass rate to 83% while cutting per-analysis cost by 95%. [Read the engineering notes](https://github.com/Sheng-wei-Tsai/gradland-showcase).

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
| **[Gradland](https://gradland.au)** ([engineering showcase](https://github.com/Sheng-wei-Tsai/gradland-showcase)) | Live career platform and AI resume analyser for international IT graduates in Australia. | Next.js 16, React 19, TypeScript, Supabase (PostgreSQL + RLS), Stripe, Claude API; 1,540+ commits, 24 GitHub Actions workflows, 1,050+ Vitest checks across 117 suites, Sentry, CI-gated LLM evals (83% pass rate, 95% cost cut). |
| **[Bank Rate Radar](https://github.com/Sheng-wei-Tsai/bank-rate-radar)** ([live on AWS Sydney](https://pcvaw5j25zdp2wkfwloe6i66tq0xdivl.lambda-url.ap-southeast-2.on.aws/)) | Compare home loans, savings and term deposits. Estimate repayments. The repository includes a four-bank comparison chart. | Daily CDR ingestion, stable rate identities and partial-read recovery. SQLite on S3 in production, PostgreSQL in CI. [Test suite](https://github.com/Sheng-wei-Tsai/bank-rate-radar/tree/main/tests) · [Mobile preview](https://github.com/Sheng-wei-Tsai/bank-rate-radar/blob/main/docs/proof/compare-banks/mobile.png) |
| **[LearnForge](https://github.com/Sheng-wei-Tsai/learnforge)** ([live PWA](https://learnforge-alpha.vercel.app)) | Native macOS AI learning agent with anti-slop wiki, FSRS spaced repetition, and local-first privacy. | 11-crate Rust + Tauri v2 workspace, React/TypeScript, SQLite (FTS5), Gemini + local Ollama hybrid router, macOS resource telemetry, JSON-RPC 2.0 MCP server (4 tools), 57 Rust tests in CI. |
| **AusCyber Radar** | On-device Australian scam, URL, SMS, and ABN security engine with strict fail-closed validation and zero PII sent to servers. | Rust → WebAssembly (`wasm-bindgen`, 641 KB raw / 272 KB gzip, 0.023 ms SMS p50), 91 golden vectors, proptest & ReDoS bounds, Next.js 16 nonce CSP. |
| **[ApexGym](https://health-tracking-zeta.vercel.app)** | Cross-platform sports-science workout & recovery app with 24-sport periodization, 96h muscle fatigue heatmap, and Strong/Hevy import/export. | Expo / React Native (TypeScript) across iOS, Android & Web, offline-first AsyncStorage, automated unit & E2E browser checks. |
| **[OzExplore](https://github.com/Sheng-wei-Tsai/ozexplore)** | Go and PostGIS API for search and vector tiles. | [API tests](https://github.com/Sheng-wei-Tsai/ozexplore/blob/HEAD/internal/api/api_test.go) (`go test -race`) and PostGIS integration checks cover the service. |
| **[Coffee Encyclopedia](https://github.com/Sheng-wei-Tsai/coffee-encyclopedia)** | TypeScript interactive guide to 26 brewing methods, with a phone latte art simulator. | [Simulation tests](https://github.com/Sheng-wei-Tsai/coffee-encyclopedia/tree/HEAD/src/features/latte-sim/core/__tests__) for tilt, pouring and fluid motion. |
| **[Business Card Generator](https://github.com/Sheng-wei-Tsai/business-card-generator)** ([live studio](https://business-card-generator-lemon.vercel.app) · [my card](https://business-card-generator-lemon.vercel.app/card)) | 16-style DIY digital business card studio with iOS AirDrop, Android Quick Share, `.vcf` contacts, QR, and pluggable Apple/Google Wallet routes. | Next.js, TypeScript, Tailwind CSS v4, RFC 6350 vCard 3.0, zero-DB base64url share codec, PWA manifest, Vitest CI. |
| **[Devfolio Advisor](https://github.com/Sheng-wei-Tsai/devfolio-advisor)** | Developer portfolio review workbench powered by three specialised streaming AI advisors. | Next.js, TypeScript, Supabase, GitHub OAuth, deterministic CI eval suite (13 checks + 4 fixture expectations). |
| **[NeoQuest.nvim](https://github.com/Sheng-wei-Tsai/neoquest.nvim)** ([video](https://github.com/Sheng-wei-Tsai/neoquest.nvim/blob/HEAD/docs/demo/neoquest-demo.mp4)) | Open-source Neovim learning game delivering RPG-style editing missions inside live buffers. | Lua plugin architecture, live buffer validator, CI test workflow, adapts across 5+ Neovim/LSP setups. |

<p align="center">
  <img src="./assets/cyberpunk-divider.svg" alt="" width="100%" />
</p>

## Tools I use

- **Languages:** TypeScript, JavaScript, Python, Go, Rust, SQL, Lua
- **Frontend & Desktop:** React, Next.js (App Router), React Native / Expo, Tailwind CSS, Tauri v2, WebAssembly (WASM), PWA
- **Backend & Data:** Node.js, FastAPI, PostgreSQL, PostGIS, Supabase (RLS & Auth), SQLite (FTS5), REST APIs, Stripe
- **Cloud, Testing & Observability:** AWS (Lambda, S3, EventBridge, CloudFormation), Docker, GitHub Actions (CI/CD), Vercel, Vitest, pytest, Playwright, Sentry, CodeQL
- **AI Systems:** LLMs (Claude, Gemini, OpenAI, Ollama), CI-gated LLM Evals, AI Agents, Model Context Protocol (MCP)

---

Reach me via [email](mailto:henrytsaiqut@gmail.com) or [LinkedIn](https://www.linkedin.com/in/henry-tsai-dev).
