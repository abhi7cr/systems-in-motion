# Systems in Motion

A Christmas storybook course: you are the newest elf in Santa's
AI-modernized North Pole workshop, guided by Head Elf Pippa Hollybrook.
From zero to building your own LLM and agent harness in production on AWS.
Interactive, beginner-first (no prior knowledge assumed; every term defined
on first use), single-file static site. Progress (quizzes + Feynman
explain-it-backs) saved in localStorage.

Live: https://systems-in-motion.amplify.app/

## Structure
- **Start here** — what you need, the five foundational words
- **Ch 1 · The Prompt Journey** — 7-stage animated journey, matrix-multiply
  animation, precision explorer, BPE merge demo, embedding cosine explorer
  with 2-D scatter, attention worked example with heatmap, temperature/top-p
  sampling explorer, KV-cache memory calculator
- **Ch 2 · Build Your Own LLM** — data pipeline, pretraining loop +
  scaling/FLOPs calculator, checkpointing, SFT, preference tuning, evals
- **Ch 3 · Serve It in Production on AWS** — Bedrock vs SageMaker vs
  self-hosted vLLM, Amplify Gen3 + Lambda Web Function streaming,
  token-vs-GPU cost calculator
- **Ch 4 · RAG & Memory** — chunking calculator, ANN/HNSW internals,
  hybrid search, reranking, freshness
- **Ch 5 · Build an Agent Harness** — tool-calling loop step-through,
  retries/idempotency, sandboxing, human-in-the-loop, agent evals
- **Ch 6 · Distributed Systems Core** — latency/throughput, replication,
  CAP, quorums, queues/backpressure, caching/streaming (simulators)
- **Ch 7 · Production Hardening** — auth/multi-tenancy, token-bucket rate
  limiting simulator, SLOs/error budgets, cost controls, prompt injection
- **Glossary** — every term in one plain sentence

Every lesson ends with an interactive check (immediate feedback); every
chapter ends with a Feynman "explain it back" box (keyword/concept
detection + self-check rubric + model explanation). Beginner/Technical
toggle: Beginner (default) shows analogy boxes and hides dense numeric
footnotes.

## Run locally
`python3 -m http.server 8124 --directory public`

## Deploy (Amplify Gen3)
Repo: github.com/abhi7cr/systems-in-motion — pushes to main auto-deploy.
`amplify.jsonc` serves `public/` with SPA fallback. No backend yet;
progress is localStorage-only.

## Roadmap ideas
- Sharding & hot partitions; Raft leader-election visualizer
- Accounts + synced progress via Amplify backend
- More per-lesson predict-the-output checks

## Story-book UI (2026-12-19)
Physical book: hardcover cover page (click to open, 3D flip), printed
contents page with dotted leaders, 45 parchment pages (chapter title
page + one page per lesson), red bookmark ribbon, dictionary thumb-tabs,
dog-ear page corners, arrow keys + swipe, page X of Y + badge progress.
Picture-book text cut: visible words ~9,675 -> ~4,811 (-50%); depth
behind 47 "📖 More" collapsibles (auto-open in Head Elf mode).
19 new animated SVG diagrams lead lessons (flows, cycles, fan-outs,
KV growth, batching seats, HNSW hops, quorum, partition, queue...),
all inline, reduced-motion safe.

## Game layer (2026-12-19)
Engaging-game pass, Feynman-simple, less text:
- **XP + levels** (New Elf → Toy Maker → … → Head Elf): +10 per challenge,
  +5 per predict/interactive, +50 per chapter boss; animated XP bar,
  +XP floaters, level-up toast + confetti (reduced-motion safe).
  Existing progress migrates (10 XP per previously completed check).
- **North Pole Path map** (🗺️): 9 chapter stops, locked until the
  previous chapter boss falls — soft lock, skip-ahead always allowed.
- **Challenges, not quizzes**: ⚔️ reframed checks, 🔥 streak counter
  (wrong answer resets + shake; right answer pops), 16 🔮 predict-first
  prompts before interactives.
- **Boss levels**: each chapter's Feynman box is 👑 Teach the Reindeer;
  ≥60% concept coverage beats the boss, wins the chapter badge (+5 toys),
  unlocks the next stop. Badge shelf (🏅): 7 boss badges + 10 achievement
  badges (first win, streaks, explorer, fortune teller…).
- **Counters**: toys built, daily streak (📅), all in localStorage
  (`sim-game`, alongside legacy `sim-done`/`sim-page`/`sim-mode`).
- **Less text**: visible words/page (New Elf, excl. collapsed depth and
  answer options) 61.7 → 56.2 avg incl. glossary; 48.9 avg excl.
  glossary reference page. One simple sentence + analogy + diagram +
  interaction per concept; depth stays behind 📖 More / Head Elf.
