<div align="center">

<img src="docs/assets/logo.svg" alt="NETRA violet network intelligence emblem" width="144" />

# N E T R A

### Network Threat Intelligence

*See the traffic. Understand the threat.*

![Status](https://img.shields.io/badge/STATUS-PLANNING-7C3AED?style=for-the-badge)
![Focus](https://img.shields.io/badge/FOCUS-NETWORK%20SECURITY-18181B?style=for-the-badge)
![Design](https://img.shields.io/badge/DESIGN-OFFLINE%20FIRST-7C3AED?style=for-the-badge)

[Overview](#overview) · [Architecture](#proposed-architecture) · [Stack](#planned-technology-stack) · [Roadmap](#development-roadmap) · [Security](#security-and-ethics)

</div>

---

## Overview

**NETRA** is a planned offline-first network security intelligence platform for packet analysis, intrusion detection and digital forensics.

Designed as a defensive cybersecurity portfolio project, NETRA aims to turn authorized network captures into explainable findings, correlated incidents and actionable investigation priorities.

> [!NOTE]
> NETRA is currently in the planning stage. The architecture, features and technologies below are proposed, not implemented or validated. No stable release is available yet.

## Planned capabilities

| Domain | Target capability |
|:--|:--|
| Evidence ingestion | Bounded, read-only PCAP and PCAPNG processing with SHA-256 fingerprints |
| Packet intelligence | Ethernet, IP, TCP, UDP and supported application protocol metadata |
| Flow analysis | Session summaries, traffic statistics and communication topology |
| Intrusion detection | Explainable rules for suspicious network behavior |
| IDS integration | Optional offline Suricata analysis and alert normalization |
| Behavioral analytics | Experimental anomaly detection with separate evaluation datasets |
| Investigation | Correlated findings, evidence references and explainable risk scoring |
| SOC dashboard | Interactive network topology, alerts, timelines and investigation views |
| Reporting | Scoped PDF investigation reports and detached integrity manifests |

## Proposed architecture

```mermaid
flowchart TD
    A[Authorized PCAP / PCAPNG] --> B[Read-only ingestion and integrity checks]
    B --> C[Packet and protocol analysis]
    C --> D[Network flow intelligence]
    D --> E[Deterministic detection]
    B --> F[Optional Suricata analysis]
    D --> G[Optional experimental ML]
    E --> H[Correlation and risk scoring]
    F --> H
    G --> H
    H --> I[Investigation storage]
    I --> J[FastAPI]
    J --> K[React SOC dashboard]
    I --> L[PDF reporting]
```

The initial scope prioritizes offline capture analysis. Live capture, automated response and remote deployment are outside the initial scope.

## Planned technology stack

<div align="center">

![Python](https://img.shields.io/badge/Python-planned-18181B?style=flat-square&logo=python&logoColor=A78BFA)
![Scapy](https://img.shields.io/badge/Scapy-planned-18181B?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-optional-7C3AED?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-planned-18181B?style=flat-square&logo=fastapi&logoColor=A78BFA)
![React](https://img.shields.io/badge/React-planned-18181B?style=flat-square&logo=react&logoColor=A78BFA)
![TypeScript](https://img.shields.io/badge/TypeScript-planned-18181B?style=flat-square&logo=typescript&logoColor=A78BFA)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-planned-18181B?style=flat-square&logo=postgresql&logoColor=A78BFA)
![Docker](https://img.shields.io/badge/Docker-planned-18181B?style=flat-square&logo=docker&logoColor=A78BFA)

</div>

| Layer | Proposed technology |
|:--|:--|
| Core | Python, Pydantic, Typer |
| Network analysis | Scapy |
| IDS | Suricata |
| Experimental ML | NumPy, scikit-learn |
| API | FastAPI |
| Frontend | React, TypeScript, Vite |
| Storage | PostgreSQL |
| Reporting | ReportLab |
| Quality | Pytest, Ruff, frontend tests, GitHub Actions |
| Infrastructure | Docker Compose |

Final dependencies and versions will be selected during architecture review.

## Visual identity

Obsidian black, graphite and electric violet define NETRA's independent visual identity.

| Token | Color | Role |
|:--|:--|:--|
| Obsidian | `#09090B` | Main background |
| Graphite | `#18181B` | Panels and navigation |
| Electric Violet | `#7C3AED` | Primary accent |
| Soft Violet | `#A78BFA` | Charts and highlights |
| Platinum | `#F4F4F5` | Primary text |

## Development roadmap

| Phase | Deliverable | Status |
|:--|:--|:--|
| 01 | Architecture & Initialization | Next |
| 02 | Secure PCAP Ingestion | Planned |
| 03 | Packet & Protocol Analysis | Planned |
| 04 | Network Flow Intelligence | Planned |
| 05 | Intrusion Detection Engine | Planned |
| 06 | Suricata Integration | Planned |
| 07 | Machine Learning & Risk Scoring | Planned |
| 08 | FastAPI & Investigation Database | Planned |
| 09 | Professional SOC Dashboard | Planned |
| 10 | PDF Reporting & Security Audit | Planned |
| 11 | Final Release & Documentation | Planned |

Each phase will require documented requirements, atomic commits, tests, review and explicit integration approval.

## Getting started

Implementation has not started. To obtain the initial repository:

```bash
git clone https://github.com/admoujta/NETRA.git
cd NETRA
```

Installation and demonstration commands will be added once the corresponding functionality is implemented.

## Security and ethics

- Analyze only synthetic captures or traffic collected with explicit authorization.
- Preserve original evidence and minimize sensitive data exposure.
- Never commit private packet captures, credentials, secrets or investigation databases.
- Treat alerts and anomaly scores as investigative leads, not proof of compromise.
- Validate resource limits, parser behavior and evidence integrity before publishing results.
- Do not claim production readiness, detection accuracy or forensic certification without supporting evidence.

## Related project

[**LogSentinel**](https://github.com/admoujta/logsentinel) — Offline security log forensics and threat detection, released as [v1.0.0](https://github.com/admoujta/logsentinel/releases/tag/v1.0.0).

NETRA extends the portfolio into network traffic analysis rather than replacing LogSentinel.

## Author

**Adam Moujtahid** — Cybersecurity Engineer in Training · EMSI Casablanca

[GitHub](https://github.com/admoujta) · [Portfolio](https://adam-moujtahid-portfolio.vercel.app/en)

## License

MIT is the proposed license; the repository license file will be confirmed during initialization.

---

<div align="center">

**NETRA** · Network intelligence. Evidence-driven defense.

</div>
