# AgriFresh Cold Chain AI — 21-Day Build Streak

> Daily build log and codebase for **AgriFresh Cold Chain AI**, tracking progress across the **21-Day Social Media Streak (Daily Check-In)** challenge.

## Streak Summary

| Metric | Value |
| --- | --- |
| Current Day | Day 2 / 21 |
| Current Build Stage | **L2 · Architecture & PRD Ready** |
| Confirmed Coins Earned | **5 coins** *(Day 2 coin count pending confirmation)* |
| Selected Track | Sub-200ms Real-Time Inference |
| Goal | Prevent post-harvest spoilage with decoupled anomaly detection, sub-200ms Moss inference retrieval, and automated alert routing |

---

## Problem Statement

Post-harvest spoilage occurs when perishable agricultural produce is exposed to temperature excursions during storage and transit. Slow alerting pipelines delay corrective action until quality degradation is already underway.

**AgriFresh Cold Chain AI** decouples **real-time sensor telemetry anomaly detection** from slow multi-hop RAG calls, pairing a **sub-200ms Moss inference retrieval** hot path with automated spoilage alert routing so operators can act immediately when conditions drift above safe thresholds.

---

## Key Docs

- **PRD (L2):** [docs/PRD.md](docs/PRD.md)
- **System Architecture (L2):** [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md)
- **Track & Problem Notes (L1):** [docs/DAY_01_PROBLEM_AND_TRACK.md](docs/DAY_01_PROBLEM_AND_TRACK.md)
- **Initial Routing Sketch (L1):** [docs/ARCHITECTURE_SKETCH.md](docs/ARCHITECTURE_SKETCH.md)

---

## Repository Structure

```text
.
├── README.md                          # Project overview & 21-day streak tracker
├── streak_log.json                    # Structured machine-readable check-in log
├── config/
│   └── track-spec.json                # Locked track, latency target & L2 artifacts
├── check-ins/
│   ├── day-01.md                      # Day 1 daily check-in (+5 coins)
│   └── day-02.md                      # Day 2 daily check-in (L2)
└── docs/
    ├── DAY_01_PROBLEM_AND_TRACK.md    # L1 problem statement & track notes
    ├── ARCHITECTURE_SKETCH.md         # L1 fast routing vs standard RAG sketch
    ├── PRD.md                         # L2 Product Requirements Document
    └── SYSTEM_ARCHITECTURE.md         # L2 detailed system architecture & latency budget
```

---

## 21-Day Check-In Log

| Day | Coins | Build Stage | Summary | Log |
| --- | :---: | --- | --- | --- |
| Day 1 | +5 | L1 · Problem & Track Picked | Locked in AgriFresh Cold Chain AI problem statement and sub-200ms real-time inference track. | [day-01.md](check-ins/day-01.md) |
| Day 2 | TBD | L2 · Architecture & PRD Ready | Designed system architecture & PRD covering real-time telemetry ingestion, sub-200ms Moss inference retrieval, and automated spoilage alert routing. | [day-02.md](check-ins/day-02.md) |
| Day 3–21 | — | Pending | To be added daily. | — |
