# Henry (Sheng-Wei) Tsai

**Software Engineer (Full-Stack & AI Systems)** · Brisbane, Australia (Hybrid / Remote, AEST)

I build and operate production web applications, serverless cloud data pipelines, and reliable AI systems across **TypeScript, Python, Go, Rust, PostgreSQL, and AWS** — backed by automated tests, CI/CD gates, and production observability.

[gradland.au](https://gradland.au) · [LinkedIn](https://www.linkedin.com/in/henry-tsai-973438294) · [Email](mailto:henrytsaiqut@gmail.com)

## Selected work

| Project | What it does | Engineering evidence |
| --- | --- | --- |
| **[Gradland](https://gradland.au)** ([engineering showcase](https://github.com/Sheng-wei-Tsai/gradland-showcase)) | Live career platform and AI resume analyser for international IT graduates in Australia. | Next.js, TypeScript, Supabase (PostgreSQL + RLS), Stripe, Claude API; 1,350+ commits, 20+ GitHub Actions workflows, 1,037 Vitest checks, Sentry, CI-gated LLM evals (83% pass rate, 95% cost cut). |
| **[Bank Rate Radar](https://github.com/Sheng-wei-Tsai/bank-rate-radar)** ([live on AWS Sydney](https://pcvaw5j25zdp2wkfwloe6i66tq0xdivl.lambda-url.ap-southeast-2.on.aws/)) | Tracks Australian home-loan and savings rates daily from all 115 banks via Consumer Data Right (CDR) APIs (~22,700 rates). | Python, FastAPI, PostgreSQL, SQLite in S3, AWS Lambda, EventBridge, CloudFormation (~US$0/mo, <2 min run), Docker, 45 pytest checks across SQLite & Postgres in CI, strict CSP web UI. |
| **[LearnForge](https://github.com/Sheng-wei-Tsai/learnforge)** ([live PWA](https://learnforge-alpha.vercel.app)) | Native macOS AI learning agent with anti-slop wiki, FSRS spaced repetition, and local-first privacy. | 11-crate Rust + Tauri v2 workspace, React/TypeScript, SQLite (FTS5), Gemini + local Ollama hybrid router, macOS resource telemetry, JSON-RPC 2.0 MCP server (4 tools), 21 Rust checks in CI. |
| **[OzExplore](https://github.com/Sheng-wei-Tsai/ozexplore)** | Fast geospatial vector-tile API for Australian mineral deposits and mining tenements. | Go, PostGIS (`ST_AsMVT`, EPSG:3857, GiST + trigram fuzzy search), LRU tile cache (`ETag`/`304`), Docker Compose, `go test -race` unit & PostGIS integration CI. |
| **[Devfolio Advisor](https://github.com/Sheng-wei-Tsai/devfolio-advisor)** | Developer portfolio review workbench powered by three specialised streaming AI advisors. | Next.js, TypeScript, Supabase, GitHub OAuth, deterministic CI eval suite (13 checks + 4 fixture expectations). |
| **[NeoQuest.nvim](https://github.com/Sheng-wei-Tsai/neoquest.nvim)** | Open-source Neovim learning game delivering RPG-style editing missions inside live buffers. | Lua plugin architecture, live buffer validator, CI test workflow, adapts across 5+ Neovim/LSP setups. |

## Technical focus

- **Languages:** TypeScript, JavaScript, Python, Go, Rust, SQL, Lua
- **Frontend & Desktop:** React, Next.js (App Router), Tailwind CSS, Tauri v2, PWA
- **Backend & Data:** Node.js, FastAPI, PostgreSQL, PostGIS, Supabase (RLS & Auth), SQLite (FTS5), REST APIs, Stripe
- **Cloud, Testing & Observability:** AWS (Lambda, S3, EventBridge, CloudFormation), Docker, GitHub Actions (CI/CD), Vercel, Vitest, pytest, Playwright, Sentry, CodeQL
- **AI Systems:** LLMs (Claude, Gemini, OpenAI, Ollama), CI-gated LLM Evals, AI Agents, Model Context Protocol (MCP)

---

Open to Graduate / Junior **Software Engineer, Full-Stack, Backend, and AI Systems** roles in Brisbane (hybrid/on-site) or Australia/APAC remote (AEST). Full unrestricted Australian work rights (subclass 485 until Oct 2027). Reach me via [email](mailto:henrytsaiqut@gmail.com) or [LinkedIn](https://www.linkedin.com/in/henry-tsai-973438294).
