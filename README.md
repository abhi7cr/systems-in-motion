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
