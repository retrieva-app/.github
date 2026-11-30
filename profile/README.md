# Retrieva

> **AI-native third-party ICT risk management for DORA** — Regulation (EU) 2022/2554.

![DORA](https://img.shields.io/badge/DORA-EU%202022%2F2554-0b5fff)
![RoI](https://img.shields.io/badge/Register%20of%20Information-RT.02.01%20(EU%202024%2F2956)-1f6feb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![Node](https://img.shields.io/badge/Node-Express%205-339933?logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-CrewAI%20A2A-3776ab?logo=python&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-17-4169e1?logo=postgresql&logoColor=white)

Retrieva helps a regulated financial entity run its **ICT third-party risk** programme under DORA:
register providers, services and contractual **arrangements**; gather vendor **evidence**; run
**AI-assisted compliance assessments** (DORA Art. 28/30) behind a **human-in-the-loop maker-checker**
gate; **reconcile contradictions** across contracts, service records and supplier data; and produce the
regulatory **Register of Information (RT.02.01, Implementing Regulation (EU) 2024/2956)** on demand — plus
concentration/SPOF analysis, exit strategy, surveillance and audit-readiness.

> **Guiding principle:** AI discovers, reasons and *proposes*; **humans own every material and regulatory
> decision** (separation of duties — maker ≠ checker — enforced in code, not just convention).

## Repositories

| Repository | What it is | Stack |
|---|---|---|
| **[retrieva](https://github.com/retrieva-app/retrieva)** | Frontend (BFF) + product docs + the product OpenWiki | Next.js 16 · React · TypeScript |
| **[retrieva-backend](https://github.com/retrieva-app/retrieva-backend)** | System of record + API + AI assessment orchestration | Express 5 · TypeScript · Drizzle · Postgres 17 · Qdrant |
| **[retrieva-assessment-crew](https://github.com/retrieva-app/retrieva-assessment-crew)** | Multi-agent gap-analysis crew over A2A | Python · CrewAI |

## Architecture

```
Browser ─▶ Next.js BFF (retrieva) ─▶ Express/Drizzle API (retrieva-backend) ─┐
                                        │  system of record + orchestration   │
                                        │                                     ▼
            Postgres 17 · Qdrant · Redis · R2                  CrewAI A2A crew (retrieva-assessment-crew)
            (relational · evidence vectors · jobs · files)      clause-mapper → gap-analyst → control-scorer
```

The ICT **arrangement** is the regulated fact (a star schema: legal entity × business function × provider
× service); the Register of Information is a **projection** of that graph, not a maintained form.

## Highlights

- **Register of Information (RT.02.01)** generated on demand — EBA ITS templates B_01/B_02/B_03/B_05 +
  subcontracting, with completeness gaps surfaced, XLSX/CSV export.
- **Cross-source reconciliation** — deterministic rules detect contradictions across contract terms,
  service/function records and supplier data, routed to the responsible role.
- **AI assessment pipeline** — a LangGraph state machine with a human-confirm gate and halt-on-doubt;
  findings carry deterministic, source-grounded citations.
- **Evidence intelligence** — PDF/scan OCR, per-arrangement RAG, source documents retained in object
  storage (DORA audit retention).
- **Agent-ready docs** — every repo ships an [OpenWiki](https://docs.langchain.com/oss/openwiki/overview)
  (`openwiki/`, OKF v0.2) with **Grounded Claims** tracked to versioned source evidence.

## Documentation

Each repository carries human docs (`docs/`) **and** an agent knowledge layer (`openwiki/`) — start at a
repo's `openwiki/index.md`.
