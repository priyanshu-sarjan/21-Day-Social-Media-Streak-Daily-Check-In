# Architecture Sketch — Fast Agentic Routing vs Standard RAG

> **Updated in L2:** This Day 1 conceptual sketch is expanded into the full system architecture in [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md) and product spec in [PRD.md](PRD.md).

This Day 1 conceptual diagram captures the core design insight behind picking the **sub-200ms real-time inference** track.

## Hot Path vs Cold Path

```mermaid
flowchart LR
    Sensor["Cold-Chain Sensor Event (Temp / Timestamp)"] --> Router["Fast Agentic Router (<200ms target)"]

    Router -->|"Normal range"| Log["Telemetry Store"]
    Router -->|"Threshold breach"| HotAlert["Immediate Alert Dispatch (Severity + Action)"]
    Router -->|"Async enrichment"| ColdPath["RAG / SOP & Context Analysis (Non-blocking)"]
    ColdPath --> Report["Detailed Remediation & Post-Incident Report"]
```

## Design Principle

- **Never block urgent alerts on slow retrieval.**
- **Route first, enrich second.** Temperature spikes trigger immediate triage through fast agentic routing, while standard RAG runs asynchronously for deeper guidance.
