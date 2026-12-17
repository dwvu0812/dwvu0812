# Hi, I'm Khanh Du Vu

**Full-Stack AI Engineer** — I deploy AI agents into real business workflows and measure whether they actually work: evals, guardrails, and observability included, not bolted on.

5 years as a Software Engineer. Currently at One Mount (Hanoi), building an AI meeting-notes product across web, app, desktop, and a FastAPI backend. In public, I ship AI systems against real data and report the measured scores — including the misses.

**[See my work in pictures → dwvu0812.github.io](https://dwvu0812.github.io/)**

## What I've deployed

| Project | The business problem | Measured |
|---|---|---|
| [shopify-support-agent](https://github.com/dwvu0812/shopify-support-agent) | Shop support teams answer the same order/policy/size questions all day. This agent answers from the store's real catalog and policies, looks up live orders with tracking, and refuses instead of guessing when retrieval is weak | Live Shopify dev store, real test order; 135 tests; SSE streaming (`POST /chat/stream`) across OpenAI/Gemini/Groq with refusal-safe token hold (a refusal arrives only as `refused=true`, never streamed as answer text), provider fallback only before the first token, shared rate limit with `/chat` returning an honest `Retry-After` (real seconds until the window opens, bounded per-IP state) (live streaming TTFT not measured — no provider key in the dev environment); live order lookup follows Shopify cursor pagination past the first 250 orders (capped at 5,000 per lookup, then human handoff — never a guess); multi-turn chat (history resolves follow-up references, prior turns guardrail-checked) and a structured human-handoff packet (`handoff {reason, summary, conversation}`) when the customer asks for a person, confidence is low, or the order isn't found; eval 34/34 offline under a stricter scorer that enforces the `refused` flag (live table predates that check); CI green |
| [agent-observability](https://github.com/dwvu0812/agent-observability) | Once an agent is live, you need to know what it costs, where it's slow, and when quality drifts | Per-request tracing, token/cost/latency, eval-as-dataset, drift detection, trace-based alerting (`GET /alerts` flags p95-latency/cost offenders), multi-turn chat traced via `history_turns` spans, and SSE streaming (`POST /chat/stream`) with time-to-first-token recorded in the trace — an LLM refusal is never streamed as tokens, it arrives only as `refused=true`; `GET /metrics` breakdowns by model and prompt version (requests, refusal/error rate, tokens, cost, p50/p95) so a prompt/model change shows its trade-off, not just a top-level average; 72 tests; eval 34/34 (v1), 33/34 after removing one grounding paragraph — drift you can measure |
| [langgraph-support-agent](https://github.com/dwvu0812/langgraph-support-agent) | Support workflows need state, retries, and tools other systems can call — exposed over MCP | 7-node LangGraph agent + MCP server, SSE streaming (`POST /tickets/stream`); 77 tests; rate-limit middleware returns an honest `Retry-After` with bounded per-IP state; offline per-ticket latency measured 2026-12-17 over 150 turns: median 6.61 ms, p95 8.67 ms (deterministic path only — live LLM latency/cost not measured); offline ticket eval 28/28 after a heading-weighted rerank closed the last miss (live rows predate the rerank), CI regression gate floor `--min-pass 27` |
| [vietnamese-rag-chatbot](https://github.com/dwvu0812/vietnamese-rag-chatbot) | Vietnamese users need grounded answers with citations, not fluent guesses | Hybrid BM25 + vector retrieval fused with RRF over Chroma chunks, Vietnamese accent-folding so diacritic-free queries match, BM25-only fallback without an embedding key; cited answers, structured `refused` flag on out-of-scope, SSE streaming (`POST /chat/stream`) with refusal-safe token hold so a refusal never streams as tokens; multi-turn history (≤10 turns, stateless — retrieval uses the last two user turns plus the current question, assistant turns never steer retrieval, responses report `history_turns`); 31 tests, CI green |
| [prompt-guardrail-eval](https://github.com/dwvu0812/prompt-guardrail-eval) | A guardrail without measured precision/recall is a claim, not a control — this harness measures rules + a local TF-IDF centroid on labeled prompt-injection/PII data with a train/validation/test protocol | 2,000-row held-out test: precision 0.946, recall 0.895, p95 1.09 ms; bars (0.95 / 0.90) not both met — reported with the failure log; every report also carries threshold-free ROC-AUC and average precision (the quickium numbers above predate those fields); bootstrap 95% CIs on the test metrics (precision 0.932–0.960, recall 0.876–0.913) put both bars inside the interval, so the miss is not distinguishable from meeting them on 2,000 rows; 23 tests, CI green |

The four agents run on real data — a real store catalog and policies, not seed data — because seed data isn't credible. All four agents share one API contract: a refusal is a structured `refused=true` with no citations, never something clients have to parse out of answer text.

## Stack I actually use

Python, FastAPI, TypeScript, React, Next.js · RAG (Chroma, hybrid BM25 + vector, RRF) · LangGraph, MCP · Gemini / OpenAI / Groq APIs · evals + LLM-as-judge, guardrails, tracing · Docker, GitHub Actions, pytest.

## Currently

- Hardening the Shopify agent toward a live demo: Docker build verified in CI, structured refusal contract shipped across all four agents, and guardrail precision/recall now measured on a held-out test set (0.946 / 0.895 — bars not both met, failure log in prompt-guardrail-eval).
- Open to Full-Stack AI Engineer / AI Engineer roles.

📫 khanhdu1211@gmail.com · [LinkedIn](https://www.linkedin.com/in/khandu97/)
