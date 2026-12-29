# Day 1 — Problem Statement & Track Selection (L1)

## Project
**AgriFresh Cold Chain AI**

## Build Stage
**L1 · Problem & Track Picked**

## 1. Problem Statement
Perishable food and agricultural cargo lose freshness rapidly when cold-chain temperatures spike above safe storage limits during transit, loading, or warehousing. Delayed detection or slow alert triage leads directly to avoidable post-harvest spoilage and waste.

AgriFresh Cold Chain AI aims to monitor live cold-chain temperature events and route timely alerts and corrective actions fast enough to intervene before cargo quality degrades.

## 2. Selected Track
**Sub-200ms Real-Time Inference Track**

| Dimension | Locked Decision |
| --- | --- |
| Primary objective | Prevent post-harvest spoilage via timely alerts |
| Inference latency target | `< 200ms` end-to-end on the alert hot path |
| Core architectural pattern | Fast agentic routing (hot path) + async deep context (cold path) |
| Current stage | L1 · Problem & Track Picked |

## 3. Why Standard RAG Is Not Enough for Live Alerts
A conventional RAG pipeline chains several sequential operations:

1. Incoming alert normalization & query construction
2. Embedding model call
3. Vector database similarity search
4. Prompt / context assembly from retrieved chunks
5. Long-context LLM generation

For **static Q&A, compliance lookup, or post-incident analysis**, that trade-off is acceptable. For **live cold-chain temperature spikes**, putting full RAG on the critical path adds unnecessary latency and variance.

Instead, **fast agentic routing** separates the workflow into two speeds:
- **Hot Path (`< 200ms` target):** Lightweight rule/classifier check + fast router to dispatch immediate alert priority and action immediately when thresholds are breached.
- **Cold / Async Path:** Enriched RAG retrieval (SOPs, cargo history, route alternatives) executed after the urgent alert is already out.

## 4. Open Decisions for Upcoming Days
- Choose runtime stack and telemetry ingestion schema
- Define per-commodity safe temperature bands and alert severity levels
- Implement the initial fast-router prototype and measure real latency
