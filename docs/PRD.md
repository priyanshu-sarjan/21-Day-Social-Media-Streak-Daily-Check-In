# Product Requirements Document (PRD) — AgriFresh Cold Chain AI

- **Version:** 0.2 (L2 Draft)
- **Date:** 2026-12-31
- **Build Stage:** L2 · Architecture & PRD Ready
- **Selected Track:** Sub-200ms Real-Time Inference

---

## 1. Overview & Problem Statement

Perishable agricultural cargo degrades quickly when cold-chain temperatures drift outside safe storage envelopes during warehousing, loading, or transit. When monitoring pipelines route every live temperature event through slow, multi-hop Retrieval-Augmented Generation (RAG) calls, alert delivery lags behind the excursion and teams lose the window to prevent spoilage.

**AgriFresh Cold Chain AI** solves this by separating **real-time anomaly detection and fast alert routing** (hot path, `< 200ms` target) from **deep contextual analysis** (async cold path).

---

## 2. Target Users

| Persona | Primary Need | Key Action |
| --- | --- | --- |
| Cold-Storage Operator | Immediate notice when a chamber or zone drifts out of range | Inspect cooling unit, adjust setpoint, move cargo |
| Fleet / Logistics Dispatcher | Live excursion alerts during reefer transit | Contact driver, verify unit power, reroute to nearest cold hub |
| Quality Assurance Manager | Traceable excursion history and remediation SOP context | Audit incidents, classify cargo shelf-life risk, tune thresholds |

---

## 3. Goals & Non-Goals

### Goals
1. Ingest real-time sensor telemetry streams (temperature, humidity, device/shipment metadata, timestamp).
2. Detect threshold breaches and temperature anomalies without blocking on multi-hop RAG calls.
3. Retrieve compact, relevant guidance via **sub-200ms Moss inference retrieval** on the hot path.
4. Automatically route alerts by severity (`info`, `warning`, `critical`) to the right operator channel with an actionable summary.
5. Offload detailed SOP lookup, multi-hop reasoning, and post-incident reports to an asynchronous cold path.

### Non-Goals (Current Scope)
- Replacing hardware IoT temperature controllers or PLC firmware.
- Running long-context multi-hop RAG synchronously inside the critical alert loop.
- Committing to unverified external benchmarks before prototype load testing (L3+).

---

## 4. Functional Requirements

| ID | Capability | Requirement | Priority |
| --- | --- | --- | --- |
| **FR-1** | Telemetry Ingestion | Accept validated JSON sensor events with sensor ID, shipment/zone ID, commodity class, temperature (°C), optional humidity (%), and event timestamp. | P0 |
| **FR-2** | Anomaly Detection | Evaluate incoming readings against commodity safe bands and rate-of-change rules immediately upon ingestion, decoupled from downstream RAG. | P0 |
| **FR-3** | Moss Inference Retrieval | On anomaly events only, query the low-latency **Moss** retrieval layer for fast context (relevant threshold rule, immediate remediation playbook snippet, historical micro-pattern) within the `< 200ms` budget. | P0 |
| **FR-4** | Automated Alert Routing | Classify severity and dispatch structured alerts to operator channels (webhook / dashboard / SMS or push adapter) with alert deduplication and cooldown windows. | P0 |
| **FR-5** | Async Cold-Path Enrichment | Publish anomalous events to a non-blocking queue so slower multi-hop RAG and detailed incident reporting run out-of-band without delaying urgent alerts. | P1 |
| **FR-6** | Telemetry & Audit Logging | Persist raw events, anomaly classifications, routing decisions, and latency breakdowns (`ingestion_ms`, `detect_ms`, `moss_retrieval_ms`, `route_ms`). | P1 |

---

## 5. Non-Functional Requirements

| Category | Target Specification |
| --- | --- |
| **Hot-path latency** | `< 200ms` end-to-end design target (anomaly detection + Moss retrieval + routing decision). |
| **Scalability** | Normal readings bypass retrieval entirely; anomaly detection scales independently of heavy RAG workers. |
| **Resilience** | If Moss retrieval times out past its slice of the latency budget, degrade gracefully to deterministic threshold-based alert routing rather than dropping the alert. |
| **Observability** | Per-stage latency timing fields recorded on every anomaly event to verify SLA compliance once implemented. |
| **Data integrity** | Schema validation at ingestion; out-of-order or duplicate event IDs flagged idempotently. |

---

## 6. Data Contracts (Initial L2 Schemas)

### Sensor Telemetry Event (`telemetry.event.v1`)

```json
{
  "event_id": "evt_example_001",
  "sensor_id": "reefer-04-zone-a",
  "shipment_id": "shp_example_01",
  "commodity": "leafy_greens",
  "temperature_c": 9.4,
  "humidity_pct": 88.0,
  "recorded_at": "2026-12-31T16:30:00Z"
}
```

### Automated Spoilage Alert (`spoilage.alert.v1`)

```json
{
  "alert_id": "alt_example_001",
  "event_id": "evt_example_001",
  "shipment_id": "shp_example_01",
  "severity": "critical",
  "reason": "temperature_above_safe_band",
  "recommended_action": "Verify reefer compressor and inspect zone-a door seal immediately.",
  "retrieval_source": "moss_hot_path",
  "enrichment_status": "queued_async",
  "target_channel": "ops_dispatch",
  "created_at": "2026-12-31T16:30:00.145Z"
}
```

*(Field values above are illustrative schema examples, not live sensor logs or measured latency results.)*

---

## 7. Build Stage Roadmap

| Stage | Milestone | Status |
| --- | --- | --- |
| **L1** | Problem & Track Picked (sub-200ms real-time inference) | Complete (Day 1) |
| **L2** | Architecture & PRD Ready | Complete (Day 2) |
| **L3+** | Implementation, telemetry simulator, Moss integration, alert routing prototype & latency verification | Upcoming |

---

## 8. Risks & Open Questions for L3+

- Exact per-commodity temperature thresholds, grace windows, and sustained-spike rules.
- Concrete Moss client integration, index corpus structure, and timeout fallback threshold.
- Transport choice for ingestion (HTTP ingest vs. MQTT/Kafka stream bridge) and notification sinks.
- Deduplication / hysteresis policy to prevent alert storms during oscillating sensor readings.
