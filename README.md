# José María Martínez

**Senior product engineer: frontend and applied AI.** Based in Valencia, Spain.

I have spent 8+ years building web and mobile products, and I am a partner at [Kaizencode](https://www.kaizencode.es/en/), a three-developer software company. Lately I put language models inside real products, with the checks that make them safe to use.

[LinkedIn](https://www.linkedin.com/in/jose-mar%C3%ADa-mart%C3%ADnez-840165172/) · [Kaizencode](https://www.kaizencode.es/en/)

## Selected work

### A WhatsApp bot that updates a client's website

[Lasercom](https://lasercom.es/) is a laser cutting workshop. They send a photo of a finished piece, and the bot writes the entry in Spanish and English, retouches the photo and replies with a preview. Nothing goes live until they tap "Publish". A voice note is enough to change their opening hours.

- **The model proposes, code decides.** Gemini reads photos, text and audio and returns JSON, which is validated with Zod.
- **Every website change is a Git branch.** It has to pass the site's type check and lint before it can be published.
- **It asks when it is unsure.** The model returns its doubts as questions for the owner instead of filling the gaps.

TypeScript · Gemini API · WhatsApp Cloud API · Astro

[Case study](https://www.kaizencode.es/en/projects/lasercom/) · [Website source](https://github.com/JoseMartinez97/lasercom-web) (the bot's code is private)

### receipts: spot the F1 stat lie

A daily game and data explorer that checks claims about Formula 1 against 66,484 real laps, entirely in the browser.

[![The receipts explorer showing a Simpson's paradox](https://raw.githubusercontent.com/JoseMartinez97/receipts/main/docs/media/simpson-explorer.png)](https://github.com/JoseMartinez97/receipts)

- **A three-layer verifier** re-runs the query, checks the statistical method, and checks every number in the sentence.
- **No language model yet.** The verifier is deterministic, and it is the groundwork for auditing what models claim about data.
- **Tested in CI**, with unit tests, verifier evals, browser tests and an accessibility audit.

React · TypeScript · DuckDB-WASM · Playwright

[Play it](https://receipts-f4-b51b.vercel.app) · [Source](https://github.com/JoseMartinez97/receipts)

## What I work with

- **Frontend:** React, TypeScript, Next.js, Astro, design systems, accessibility
- **Mobile:** React Native, Expo
- **Applied AI:** structured outputs, multimodal input, RAG with LangGraph and LanceDB, evals against real models
- **Backend:** Python, FastAPI, Node.js, Supabase

Open to senior product engineer, frontend and applied AI roles. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/jose-mar%C3%ADa-mart%C3%ADnez-840165172/).
