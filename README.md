# Hi, I'm Khanh Du Vu

**Forward Deployed AI Engineer** — I deploy AI agents into real business workflows and measure whether they actually work: evals, guardrails, and observability included, not bolted on.

5 years as a Software Engineer. Currently at One Mount (Hanoi), building an AI meeting-notes product across web, app, desktop, and a FastAPI backend. In public, I ship AI systems against real data and report the measured scores — including the misses.

## What I've deployed

| Project | The business problem | Measured |
|---|---|---|
| [shopify-support-agent](https://github.com/dwvu0812/shopify-support-agent) | Shop support teams answer the same order/policy/size questions all day. This agent answers from the store's real catalog and policies, looks up live orders with tracking, and refuses instead of guessing when retrieval is weak | Live Shopify dev store, real test order; 101 tests; eval 34/34 offline and live; CI green |
| [agent-observability](https://github.com/dwvu0812/agent-observability) | Once an agent is live, you need to know what it costs, where it's slow, and when quality drifts | Per-request tracing, token/cost/latency, eval-as-dataset, drift detection; 53 tests; eval 34/34 (v1), 33/34 after removing one grounding paragraph — drift you can measure |
| [langgraph-support-agent](https://github.com/dwvu0812/langgraph-support-agent) | Support workflows need state, retries, and tools other systems can call — exposed over MCP | 7-node LangGraph agent + MCP server; 60 tests; 27/28 live ticket eval |
| [vietnamese-rag-chatbot](https://github.com/dwvu0812/vietnamese-rag-chatbot) | Vietnamese users need grounded answers with citations, not fluent guesses | Chroma + Gemini/OpenAI, cited answers, refusal on out-of-scope; 9 tests, CI green |

All four run on real data — a real store catalog and policies, not seed data — because seed data isn't credible.

## Stack I actually use

Python, FastAPI, TypeScript, React, Next.js · RAG (Chroma, hybrid BM25 + vector, RRF) · LangGraph, MCP · Gemini / OpenAI / Groq APIs · evals + LLM-as-judge, guardrails, tracing · Docker, GitHub Actions, pytest.

## Currently

- Hardening the Shopify agent toward a live demo: Docker CI verification in progress, structured outputs, guardrail precision/recall measured on a holdout.
- Open to Forward Deployed Engineer / AI Engineer roles.

📫 khanhdu1211@gmail.com · [LinkedIn](https://www.linkedin.com/in/khandu97/)
