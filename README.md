# Systems in Motion

Interactive lessons on distributed systems in the age of AI.
Static site (no backend yet); progress saved in localStorage.

## Lessons
1. Latency vs throughput — replica/token simulator
2. Replication & eventual consistency — write/read replica demo
3. CAP theorem — partition-and-spend demo
4. Consensus & quorums — node failure simulator
5. Queues & backpressure — arrival/worker simulator
6. Prompt caching & streaming — token bars + live stream demo
7. Prompt → GPU journey — 7-stage step-through (LB, tokenize, embed,
   prefill, KV cache, decode, stream), animated matrix multiply,
   float-precision explorer (FP32/BF16/FP8/INT4)

Each lesson ends with a one-question check; progress bar tracks completion.

## Run locally
`python3 -m http.server 8124 --directory public`

## Deploy (Amplify Gen3)
Push this folder to a GitHub repo and connect it in Amplify, or upload
as a zip. `amplify.jsonc` serves `public/` with SPA fallback.
No backend block yet — add one for accounts/synced progress/leaderboards.

## Roadmap ideas
- Sharding & hot partitions (viral agent workload)
- Idempotency & retries (agent tool calls, exactly-once illusion)
- Rate limiting & token buckets (per-tenant LLM quotas)
- Vector search as a distributed index (ANN, recall vs latency)
- Leader election visualizer (Raft term-by-term)
- Accounts + synced progress via Amplify backend
