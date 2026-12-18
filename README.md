# José María Martínez

**Senior Frontend / Product & Design Engineer** · React · TypeScript · Design Systems · Applied AI

8+ years building production web architecture, design systems, and cross-platform mobile apps (React Native / Expo), alongside applied AI systems (RAG recommenders, serverless agents, Python/FastAPI, and Supabase).

Most of my day-to-day production work lives in private enterprise and client repositories — below is my flagship public project built from scratch to show how I approach architecture, product UX, and verifiable AI.

---

## Featured Project

### [`receipts`](https://github.com/JoseMartinez97/receipts) — F1 Telemetry Audit & Daily 5-Round Game

> **Live demo:** [receipts-f4-b51b.vercel.app](https://receipts-f4-b51b.vercel.app) · **Source:** [github.com/JoseMartinez97/receipts](https://github.com/JoseMartinez97/receipts)

An interactive 5-round F1 audit game and telemetry explorer that audits AI-style analytical claims against **66,484 real 2023–2025 Formula 1 laps** — running **100% locally in the browser** via **DuckDB-WASM** with zero backend and zero external network calls.

[![receipts F1 telemetry audit explorer](https://raw.githubusercontent.com/JoseMartinez97/receipts/main/docs/media/simpson-explorer.png)](https://receipts-f4-b51b.vercel.app)

- **Deterministic 3-layer verifier:** compiles a Zod-validated `QueryAST` to DuckDB SQL (`L1 execution`), checks statistical methodology & Simpson's paradox across tyre compounds (`L2 methodology`), and validates every number & causal claim in prose (`L3 grounding`).
- **Design engineering & accessibility:** custom F1 broadcast UI with self-hosted `Titillium Web` + `JetBrains Mono`, diverging compound-reversal visualizer, syntax-highlighted SQL inspector, View Transitions API, and **Lighthouse Accessibility 100** (WCAG 2.1 AA verified via `@axe-core/playwright`).
- **Tested end-to-end:** 38 unit/integration tests, 14/14 deterministic verifier evals in CI, and 24 cross-browser Playwright E2E tests across Chromium, Firefox, and WebKit.

---

## Focus & Stack

| Area | Tools & Technologies |
|---|---|
| **Frontend & Design Engineering** | React, TypeScript (strict), Next.js, Design Systems, CSS Architecture, WCAG 2.1 AA, Playwright |
| **Mobile** | React Native, Expo (iOS & Android) |
| **Applied AI & Data** | DuckDB-WASM, RAG pipelines, Serverless Agents, Python, FastAPI, Supabase |

---

<!-- TODO(José María): add your LinkedIn, portfolio URL, or preferred contact email -->
*Open to Senior Frontend, Product Engineer, and Design Engineer roles.*
