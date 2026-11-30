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
| **[retrieva](https://github.com/retrieva-app/retrieva)** | Frontend (BFF) + product UI | Next.js 16 · React · TypeScript |
| **[retrieva-backend](https://github.com/retrieva-app/retrieva-backend)** | System of record + API + AI assessment orchestration (carries its own code-adjacent OpenWiki) | Express 5 · TypeScript · Drizzle · Postgres 17 · Qdrant |
| **[retrieva-assessment-crew](https://github.com/retrieva-app/retrieva-assessment-crew)** | Multi-agent gap-analysis crew over A2A | Python · CrewAI |
| **[documentation](https://github.com/retrieva-app/documentation)** | The shared docs site + the cross-cutting OpenWiki (frontend/crew/workspace) + BMAD stories | Docusaurus · OpenWiki (OKF v0.2) |

## Architecture

![Retrieva — System Architecture](https://raw.githubusercontent.com/retrieva-app/.github/main/profile/architecture.png)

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
- **Agent-ready docs** — an [OpenWiki](https://docs.langchain.com/oss/openwiki/overview) (OKF v0.2) with
  **Grounded Claims** tracked to versioned source evidence: the cross-cutting wiki lives in the
  [documentation](https://github.com/retrieva-app/documentation) repo, and `retrieva-backend` keeps its own
  code-adjacent `openwiki/`.

## Documentation

The shared docs site, the cross-cutting OpenWiki, and the BMAD stories live in the
[documentation](https://github.com/retrieva-app/documentation) repo — start at
[`documentation/openwiki/index.md`](https://github.com/retrieva-app/documentation/tree/main/documentation/openwiki)
there, or browse the OpenWiki on the [published docs site](https://retrieva-app.github.io/documentation/openwiki).
`retrieva-backend` additionally carries its own code-adjacent `openwiki/` next to the code it describes.
