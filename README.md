# Hi, I'm Khanh Du Vu

**Full-Stack AI Engineer** — I deploy AI agents into real business workflows and measure whether they actually work: evals, guardrails, and observability included, not bolted on.

5 years as a Software Engineer. Currently at One Mount (Hanoi), building an AI meeting-notes product across web, app, desktop, and a FastAPI backend. In public, I ship AI systems against real data and report the measured scores — including the misses.

**[See my work in pictures → dwvu0812.github.io](https://dwvu0812.github.io/)**

## What I've deployed

| Project | What it does | Measured |
|---|---|---|
| [shopify-support-agent](https://github.com/dwvu0812/shopify-support-agent) | Answers shop questions from the store's real catalog and policies, looks up live orders with tracking, and refuses instead of guessing when retrieval is weak | Live Shopify dev store with a real test order; offline eval 34/34; 284 tests |
| [langgraph-support-agent](https://github.com/dwvu0812/langgraph-support-agent) | The same support workflow as an explicit LangGraph state machine, with guardrails before triage, human escalation, and an MCP server | Offline eval 28/28 with a CI regression gate; 198 tests |
| [agent-observability](https://github.com/dwvu0812/agent-observability) | Per-request tracing, token/cost/latency tracking, eval datasets, drift detection, versioned prompts, and alerts for LLM agents | Live eval 34/34; 241 tests |
| [vietnamese-rag-chatbot](https://github.com/dwvu0812/vietnamese-rag-chatbot) | Vietnamese RAG with hybrid BM25 + vector retrieval, accent folding, syllable bigrams, streaming, and prompt-injection guardrails | 174 tests |
| [prompt-guardrail-eval](https://github.com/dwvu0812/prompt-guardrail-eval) | Measures a prompt-injection guardrail instead of asserting it works, including per-rule attribution and prevalence sensitivity | 2,000-row test: precision 0.946, recall 0.895 — both self-set bars missed, reported as-is; 71 tests |

Design rules across these systems: deterministic code owns facts and money-adjacent lookups; the LLM handles language. Weak retrieval means refusal or human handoff, not a confident guess. Security boundaries — rate limits, admin tokens, CORS, proxy headers — are validated at startup and covered by tests.

## Stack I actually use

TypeScript, React, Next.js · Python, FastAPI · LangGraph, LangChain, MCP · RAG, hybrid retrieval, ChromaDB · PostgreSQL, Redis · Docker, GitHub Actions

## Currently

Building toward Full-Stack AI Engineer roles where agents meet real workflows: support, operations, and internal tools. Open to conversations about deploying RAG and agents with evals, guardrails, and observability from day one.
