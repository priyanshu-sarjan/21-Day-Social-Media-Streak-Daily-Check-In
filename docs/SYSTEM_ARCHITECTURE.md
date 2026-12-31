# System Architecture — AgriFresh Cold Chain AI (L2)

- **Build Stage:** L2 · Architecture & PRD Ready
- **Date:** 2026-12-31
- **Design Companion:** [PRD.md](PRD.md)

This document expands the [Day 1 Architecture Sketch](ARCHITECTURE_SKETCH.md) into a decoupled two-path architecture designed around **real-time sensor telemetry ingestion**, **sub-200ms Moss inference retrieval**, and **automated spoilage alert routing**.

---

## 1. Core Architectural Principle

**Decouple anomaly detection from slow multi-hop RAG.**

As cold-chain telemetry volume grows, only a fraction of events represent real excursions. By running lightweight anomaly detection directly at the front of the pipeline and keeping **multi-hop RAG completely off the critical path**, the alert pipeline stays fast and predictable under load:

- **Hot Path (`< 200ms` design target):** Ingest → Detect → Moss Retrieval (anomalies only) → Automated Alert Routing.
- **Cold Path (Asynchronous / Non-blocking):** Multi-hop RAG, SOP correlation, historical trend synthesis, and post-incident reporting.

---

## 2. High-Level System Architecture

```mermaid
flowchart TD
    subgraph Sources["Telemetry Sources"]
        S1["Reefer Truck Sensors"]
        S2["Cold-Room Zone Probes"]
    end

    subgraph HotPath["Hot Path (Sub-200ms Target SLA)"]
        Ingest["Telemetry Ingestion & Schema Validator"]
        Detect["Decoupled Anomaly Detector (Safe Bands + Rate of Change)"]
        Moss["Moss Inference Retrieval Layer (Low-Latency Playbooks & Context)"]
        Router["Automated Spoilage Alert Router (Severity + Dedupe + Fallback)"]
    end

    subgraph Actions["Alert Delivery"]
        Ops["Ops / Dispatch Channel"]
        QA["Dashboard / Webhook Sink"]
    end

    subgraph ColdPath["Cold Path (Async / Decoupled)"]
        Queue["Async Event Queue"]
        RAG["Multi-Hop RAG & Deep Context Worker"]
        Store["Telemetry & Incident Store"]
        Report["Remediation & Compliance Report"]
    end

    S1 --> Ingest
    S2 --> Ingest
    Ingest --> Detect

    Detect -->|"Normal reading"| Store
    Detect -->|"Anomaly detected"| Moss
    Detect -->|"Anomaly event (non-blocking)"| Queue

    Moss -->|"Fast context"| Router
    Detect -.->|"Timeout fallback rule"| Router

    Router --> Ops
    Router --> QA
    Router --> Store

    Queue --> RAG
    RAG --> Report
    RAG --> Store
```

---

## 3. Sequence Flow (Anomaly Event)

```mermaid
sequenceDiagram
    participant Sensor as Cold-Chain Sensor
    participant Ingest as Ingestion API
    participant Detect as Anomaly Detector
    participant Moss as Moss Retrieval
    participant Router as Alert Router
    participant Queue as Async Queue
    participant RAG as Multi-Hop RAG Worker

    Sensor->>Ingest: telemetry.event.v1
    Ingest->>Detect: Validated reading
    Detect->>Detect: Evaluate safe band & spike rate

    alt Normal reading
        Detect-->>Ingest: Record only (no retrieval call)
    else Temperature anomaly
        par Hot path (<200ms target)
            Detect->>Moss: Low-latency context query
            Moss-->>Router: Compact action snippet
            Router->>Router: Assign severity & dedupe
        and Cold path (non-blocking)
            Detect--)Queue: Enqueue event for deep analysis
            Queue--)RAG: Multi-hop SOP & incident synthesis
        end
    end
```

---

## 4. Component Breakdown

| Component | Responsibility | Coupling / Scaling Notes |
| --- | --- | --- |
| **Telemetry Ingestion** | Authenticates, validates schema, normalizes units/timestamps, drops/marks duplicate event IDs. | Stateless; scales horizontally with sensor count. |
| **Anomaly Detector** | Checks temperature bands, spike slope, and breach duration against in-memory commodity rules. | Completely decoupled from Moss and RAG so normal traffic incurs minimal compute. |
| **Moss Inference Retrieval** | Returns low-latency, compact retrieval context (remediation snippets, excursion signatures) only for flagged anomalies. | Bounded timeout; triggers deterministic rule fallback if unavailable. |
| **Automated Alert Router** | Assigns severity (`info` / `warning` / `critical`), applies cooldown/deduplication, and dispatches alerts to target channels. | Never waits on cold-path RAG workers. |
| **Async Event Queue & RAG Worker** | Handles slow multi-hop RAG queries, SOP synthesis, and post-incident reports out-of-band. | Backpressure isolated from real-time alerting. |
| **Telemetry & Incident Store** | Stores raw readings, alert payloads, and per-stage latency timings for audit and SLA tracking. | Append-friendly write path. |

---

## 5. Hot-Path Latency Budget (Design Target)

> These values are **target engineering budgets** for the L2 design, not measured benchmarks. Actual latencies will be profiled during implementation (L3+).

| Pipeline Stage | Target Budget | Fallback / Guardrail |
| --- | :---: | --- |
| Ingestion & validation | `<= 25ms` | Reject malformed payloads early |
| Decoupled anomaly detection | `<= 20ms` | In-memory rule lookup; zero network hops |
| Moss inference retrieval | `<= 100ms` | Hard timeout falls back to deterministic rule action |
| Severity routing & dispatch enqueue | `<= 35ms` | Non-blocking outbound adapter |
| Headroom | `20ms` | Buffer for serialization / GC variance |
| **Total Hot-Path Target** | **`< 200ms`** | **Guaranteed alert even under Moss/RAG lag** |

---

## 6. Why This Scales Better Than Coupled RAG

1. **Filtered retrieval volume:** Healthy readings never touch the retrieval layer, sharply reducing inference load during steady-state operation.
2. **Fault & latency isolation:** Slow multi-hop RAG spikes or queue backlogs cannot stall urgent spoilage alerts.
3. **Graceful degradation:** If the retrieval layer exceeds its time slice, operators still receive a deterministic threshold-based alert inside the latency budget.
