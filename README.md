# 👋 Hi, I'm Sandeep Reddy – Senior Full-Stack & AI-Native Engineer

I'm a senior engineer who can **bootstrap an entire application from zero across every layer of the stack** — from data models, transactional storage, and high-throughput backends to native desktop/mobile apps, web UIs, and **AI-native multi-agent workflows**. Over the past 6 years, I've gone deep on **TypeScript**, **React**, **Node.js**, **Python**, **Rust**, and **Kotlin** — shipping everything from scalable commerce and data systems to ultra-fast native tools and autonomous agent orchestration.

My sweet spot? **End-to-end ownership** — architecting reliable data layers, eliminating concurrency bugs, squeezing out real native performance, and directing AI agent workflows with strict verification and engineering discipline.

> **Open to Work (Remote):** Looking for remote senior roles building **high-performance, scalable applications**, **AI-native solutions & agentic / multi-agent workflows**, and **cross-platform / native experiences** across web, Android, desktop, and cloud platforms.

---

## 🛠 What I Work With

**Languages:** TypeScript · JavaScript · Python · Rust · Kotlin · Solidity · CSS

**Client & Native:** React · Next.js · React Native · Tauri v2 · Jetpack Compose (M3) · Tailwind · Radix UI · shadcn/ui

**Backend & Data:** Node.js · Express · FastAPI · PostgreSQL · MongoDB · Redis · Room DB (SQLite) · Firestore · Cloudflare R2

**AI-Native & Agentic:** LangGraph · LangChain · MCP · Multi-Agent / Swarm Orchestration · AI-Assisted Engineering · STT/LLM Pipelines (Groq, OpenAI, Sarvam AI, Ollama) · ML Pipelines

**Web3 & Smart Contracts:** Solidity · Hardhat · Ethers.js · Chainlink

**DevOps & Quality:** Docker · CI/CD · Git workflows · Jest · RTL · Vitest · Pytest · Deterministic testing

**APIs & Contracts:** REST · GraphQL · tRPC · WebSockets · SQL/NoSQL · Data modeling

---

## 💼 What I've Built

### **Rapid Text — Ultra-Lightweight Native AI Dictation** [`rapid-text`](https://github.com/sandeep97reddy/rapid-text)
Built a cross-platform (Windows, macOS, Linux) native AI dictation and voice-notes engine with a **~3.85 MB installer (~90× smaller than ~320 MB Electron alternatives)** and **~0% idle CPU**. Audio capture, DSP filtering, VAD chunking, STT dispatch, LLM cleanup, and OS keystroke synthesis all run on a **100% native Rust hot-path** with decoupled multi-provider STT & LLM engines (Groq, OpenAI, Sarvam AI, plus fully offline local Whisper + Ollama) and zero telemetry.

*Tech: Rust, Tauri v2, React, TypeScript, Whisper, Ollama, Sarvam AI*

### **ShankaRavam — Offline-First Native Android App** [`shankaravam`](https://github.com/sandeep97reddy/shankaravam)
Shipped a production native Android app for temple and festival committees to record donations, track expenses with receipts, and broadcast live Telugu announcements over Bluetooth horn speakers. Built **100% offline-first** on Room DB (**<10 ms local SQLite commits**), featuring dual-engine voice (offline Android `te-IN` TTS + cached Sarvam AI cloud TTS), a **non-destructive audit-logged ledger**, PDF/CSV/WhatsApp exports, and optional zero-cost team sync via Firebase Firestore and Cloudflare R2.

*Tech: Kotlin 2.0+, Jetpack Compose (M3), Room DB (SQLite), Firebase Firestore, Cloudflare R2, Sarvam AI*

### **Autonomous AI Software Engineering Team** [`software-agentic-team`](https://github.com/sandeep97reddy/software-agentic-team)
Designed and shipped an AI-native multi-agent orchestration system that **plans, codes, tests, and reviews software autonomously**. Enforces the **"Builder-as-Architect" philosophy** — design first, then atomic execution via specialized agents with bounded autonomy, persistent state machines, and deterministic sandboxing built to minimize hallucinations and prevent infinite loops.

*Tech: LangGraph, LangChain, Python, Pydantic, FastAPI, LangSmith tracing, PostgreSQL, Docker*

### **Full-Stack E-Commerce at Scale** [`Smart-shop`](https://github.com/sandeep97reddy/Smart-shop)
Built a production-grade e-commerce platform handling real payments, international commerce, and ML-driven recommendations. Owned everything from **Next.js 15 + React 19** frontends to **MongoDB** schemas, **Stripe/PayPal** integrations, and **realtime interaction tracking**.

*Tech: Next.js 15, React 19, TypeScript, MongoDB, Stripe/PayPal, NextAuth, Real-time tracking*

---

## 🌐 Open Source Contributions

- **`PostHog/posthog-js`** — Merged [PR #6399](https://github.com/PostHog/posthog-js/pull/6399) fixing `SiteApps` duplicate setup, listener stacking, and stuck buffering edge cases in the browser SDK (with regression tests); also reported [#6392](https://github.com/PostHog/posthog-js/issues/6392) (`Object.prototype` operator lookup), resolved upstream.
- **`Infisical/infisical`** — Open PRs [#10867](https://github.com/Infisical/infisical/pull/10867) (auth cookie path clearing) and [#10869](https://github.com/Infisical/infisical/pull/10869) (cross-tab theme storage sync).
- **`mcp-use/mcp-use`** — Open PRs [#3347](https://github.com/mcp-use/mcp-use/pull/3347) (OAuth proxy consent page identity) and [#3354](https://github.com/mcp-use/mcp-use/pull/3354) (Claude resource domain validation).
- **`traceroot-ai/traceroot-cli`** — Open PRs [#388](https://github.com/traceroot-ai/traceroot-cli/pull/388) (non-finite JSON baseline matching) and [#393](https://github.com/traceroot-ai/traceroot-cli/pull/393) (Windows `.cmd` shim resolution).
- **`thirdweb-dev/docs`** — Merged [PR #1111](https://github.com/thirdweb-dev/docs/pull/1111) clarifying `useContractRead` usage.
- **Security Research & Responsible Disclosure** — Identified **10+ security and hardening issues** across **`PostHog/posthog-js`**, **`Infisical/infisical`**, **`traceroot-cli`**, and **`mcp-use`**, reported privately via Bugcrowd VDP, GitHub Security Advisories, and direct maintainer email (unpatched details kept confidential).

---

## 🎯 What Drives Me

**Full-Stack Bootstrapping & Data Integrity** – Whether standing up a greenfield product or hardening a high-traffic backend, I own every layer — schema design, transactional safety, race-condition elimination, API contracts, and client performance.

**AI-Native Engineering & Guided Multi-Agent Workflows** – I use AI extensively as a force multiplier — architecting **agentic workflows**, orchestrating **multi-agent / multi-swarm development loops**, and pairing fast iteration with strict human verification, deterministic tests, and tight scoping.

**Native Performance Over Bloat** – If a desktop dictation engine can run in ~3.85 MB with ~0% idle CPU in Rust, or an Android ledger can commit offline in <10 ms, I'll build it right instead of shipping heavyweight wrappers.

**Shipping with Confidence** – Strong typing, reproducible tests, clean architecture, security awareness, and observability from day one.

---

## 📊 A Few Highlights

✨ **Shipped ~90× smaller native AI tooling** (`Rapid Text`: ~3.85 MB Rust/Tauri installer vs. ~320 MB Electron competitors, ~0% idle CPU).

✨ **Built offline-first native Android software** (`ShankaRavam`: Kotlin + Compose + Room DB `<10 ms` local commits, non-destructive audit ledger, dual-engine Telugu TTS).

✨ **Bootstrapped deterministic multi-agent AI systems** using LangGraph state machines and bounded autonomy to avoid hallucination cascades and runaway loops.

✨ **Eliminated data race conditions** in a high-traffic backend by pushing transactional safety down to atomic database operations.

✨ **Shipped production dapps & ML pipelines** spanning Solidity/Chainlink smart contracts and real-time recommendation systems.

---

## 💻 Current Obsessions

- **AI-Native Systems & Multi-Agent Swarms** – Bounded autonomy, evaluation loops, MCP tooling, and reliable human-guided agent workflows.
- **Distributed & Data-Intensive Systems** – Consistency, scalability, latency trade-offs, and high-throughput analytics (PostgreSQL, Redis, Hadoop, Solr).
- **Native Cross-Platform Performance** – Rust/Tauri desktop engines, Kotlin/Compose Android apps, and strongly typed TypeScript web clients.
- **Security & Correctness** – Auditing auth boundaries, SSRF/redirect flows, concurrency races, and state machines before code hits production.

---

## 🚀 Let's Build Something

I'm actively looking for **remote** opportunities. If you're working on:
- High-performance, scalable applications or data-intensive backends you want built right from the ground up
- AI-native products, agentic workflows, or multi-agent orchestration systems
- Cross-platform or native apps across web, Android, and desktop (TypeScript, Rust, Kotlin)
- Full-stack systems spanning schema design, APIs, security, and polished UIs

...I'm interested. Reach out.

---

**Portfolio:** [my-portfolio-sepia-alpha.vercel.app](https://my-portfolio-sepia-alpha.vercel.app/) · **LinkedIn:** [in/sandeepr12](https://www.linkedin.com/in/sandeepr12/) · **Email:** sandeep.starliteinfo@gmail.com  
**Vibe:** Building AI-native systems that scale. Shipping native performance. Always learning.
