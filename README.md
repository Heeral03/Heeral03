<p align="center">
  <img src="assets/header.svg" width="100%" alt="Heeral Mandolia, Engineer. I build reliable clinical AI systems that show their evidence."/>
</p>

<p align="center">
  <a href="https://heeral-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-f2a814?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/heeral-mandolia-1a68b1209"><img src="https://img.shields.io/badge/LinkedIn-1d2433?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:mandoliaheeral@gmail.com"><img src="https://img.shields.io/badge/Say_hello-5d9145?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

Hi! I'm an engineer, in my final year of CS at LNMIIT Jaipur, and **I build reliable clinical AI systems**. An AI that sounds confident is easy to build. I care about the part after that: **can it show where the answer came from, and does it know when to say "not sure"?**

## Things I've built

| Project | What it does | The evidence |
|---|---|---|
| [**Clinotrust**](https://github.com/Heeral03/Clinotrust) | Checks AI-written clinical notes against the consultation, claim by claim | Held-out set: caught 16 of 24 errors, 3 false alarms |
| [**HealRAG**](https://github.com/Heeral03/HealRAG) | Corrective RAG for digital health rules like GDPR, EHDS and HIPAA | Scores its evidence before it answers |
| [**Barney**](https://github.com/Heeral03/Barney) | Multi-agent shopping assistant that asks you when there's a real trade-off | 205 offline tests |
| [**SlotGuard**](https://github.com/Heeral03/SlotGuard) | Booking engine with an agent that books clinic slots in plain language | 50 users race for 1 seat, exactly 1 wins |
| [**StratumGrid**](https://github.com/Heeral03/StratumGrid) | Stops a warehouse robot and a picker claiming the same space | 20 threads race for 1 node, exactly 1 wins |
| [**SwarSakhi**](https://github.com/Heeral03/SwarSakhi) | Voice-first newborn home-visit records for ASHA workers | Hackathon prototype, mock data |

### How Clinotrust thinks

```mermaid
flowchart LR
    A([Consultation]) --> B[SOAP note] --> C[Atomic claims] --> D{Evidence?}
    D -- quoted and checked --> E([Supported])
    D -- anything else --> F([Clinician reviews])
```

## Out in the real world

**Research Intern, King's College London**

**Product Developer Intern, Across Medical** (MedTech venture at King's College London), Jun to Sep 2026

- Owned the family dashboard from scoping to release, after talking to 20+ users
- Moved it from mock data to a live Azure PostgreSQL schema with 45+ tables
- Built **Nion**, a multi-agent healthcare provider search (0.97 precision)

**Research:** *CardioTrust FL*, federated learning for healthcare where hospitals train together without sharing patient records *(under review)*

## Small wins I'm proud of

- **1st Prize**, TON Dev Experience Lab (TON Foundation and Telegram)
- **2nd Runner-Up**, The Open Hack 2025, India Blockchain Week
- **Incubatee**, Uniswap Hook Incubator

## Toolbox

| | |
|---|---|
| **AI** | LangGraph · LangChain · RAG · Qdrant · FAISS · DeepEval |
| **Backend** | Python · FastAPI · Node.js · Express · PostgreSQL · Redis · BullMQ |
| **Frontend** | TypeScript · React · Next.js |
| **Infra** | Docker · Azure · Nginx · Terraform · k6 |
| **Also speaks** | C · C++ · SQL · Solidity · Hyperledger Fabric |

---

<p align="center">
  <b>Looking for Applied AI Engineer roles, mostly in AI healthtech.</b><br/>
  Internships, and full-time from 2027.
</p>
