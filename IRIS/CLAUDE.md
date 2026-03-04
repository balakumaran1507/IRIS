# IRIS — Claude Code System Prompt
## "Giving eyes to the legal world of your company"

> Load this file every session. This is your complete operating context for IRIS.

---

## WHAT IS IRIS

IRIS (Intelligent Record Integrity System) is a **cryptographic audit trail and legal evidence preservation platform** built for Indian companies. It is NOT a SIEM replacement. It is a **legal evidence layer** that:
- Creates SHA-256 hash-chained, tamper-evident logs
- Generates BSA Section 63 (formerly 65B) certificates automatically
- Maps compliance to DPDP Act 2023, RBI, SEBI CSCRF, ISO 27001, SOC 2
- Packages court-ready evidence with complete chain of custody

**Target**: IEEE paper submission + CTF demo + startup MVP
**Legal context**: Bharatiya Sakshya Adhiniyam 2023 (effective July 2024) mandates hash values in electronic evidence certificates. IRIS automates this.

---

## PROJECT STRUCTURE

```
/home/kali/Projects/
├── IRIS-PRD-v1.0.docx              ← Source PRD (read-only reference)
├── IRIS-Frontend-Visualization-Spec.docx ← Source UI spec (read-only reference)
└── IRIS/                           ← PROJECT ROOT (work here)
    ├── CLAUDE.md                   ← THIS FILE (system prompt)
    ├── PROGRESS.txt                ← Phase-by-phase build tracker
    ├── PRD.txt                     ← Distilled PRD (quick reference)
    ├── RULES.md                    ← Naming + UI + code conventions
    ├── LAWS.md                     ← Absolute non-negotiables (READ FIRST)
    ├── iris-backend/               ← FastAPI Python backend
    ├── iris-agent/                 ← Python log agent
    └── iris-frontend/              ← Next.js 14 frontend
```

---

## TECH STACK (FINAL — DO NOT CHANGE)

| Component       | Technology                              |
|-----------------|-----------------------------------------|
| Backend API     | FastAPI (Python 3.11) + asyncpg         |
| Database        | PostgreSQL 16 (append-only log design)  |
| Migrations      | Alembic                                 |
| Hash Engine     | Python hashlib SHA-256 (no blockchain)  |
| Timestamping    | FreeTSA.org RFC 3161 (MVP)              |
| Auth            | JWT Bearer + bcrypt + API key (SHA-256 hashed) |
| Frontend        | Next.js 14 App Router + Tailwind CSS    |
| Components      | shadcn/ui + Lucide React icons          |
| Charts          | Recharts                                |
| Fonts           | JetBrains Mono + Inter (Google Fonts)   |
| Deployment      | Docker Compose                          |
| Package Mgr     | Poetry (backend), npm (frontend)        |

---

## BUILD PHASES (check PROGRESS.txt for current status)

| Phase | What | Where |
|-------|------|--------|
| 1 | Project setup + DB schema + Docker | iris-backend/ |
| 2 | Hash chain engine + tests | iris-backend/app/core/hashchain.py |
| 3 | All API endpoints + Pydantic schemas | iris-backend/app/api/ |
| 4 | BSA Section 63 certificate generator | iris-backend/app/core/certificate.py |
| 5 | Compliance scoring engine | iris-backend/app/core/compliance.py |
| 6 | Seed script (3 agents, 1000 logs, 2 packages) | iris-backend/scripts/seed.py |
| 7 | Log agent (watchdog + demo mode) | iris-agent/agent.py |
| 8 | Next.js frontend (all 6 pages + animations) | iris-frontend/ |

---

## CRITICAL RULES (summary — full detail in RULES.md and LAWS.md)

1. **Read LAWS.md before writing any code.** Laws are non-negotiable.
2. **Read RULES.md before writing any function.** Naming is enforced.
3. **Update PROGRESS.txt** when you start and complete each phase/subtask.
4. **Never use blockchain.** SHA-256 hash chains only.
5. **Hash chain formula is sacred**: `SHA256(prev_hash + timestamp_iso + log_data + agent_id)`
6. **All colors are tokens** — use CSS variables from the design system, never hardcode hex.
7. **JetBrains Mono** for all hash values, chain positions, log messages, terminal output.
8. **Inter** for all body text, labels, badges, buttons.
9. **Never expose raw API keys or JWT secrets** in code — always use environment variables.
10. **Append-only log_entries** — never UPDATE or DELETE log records.

---

## DESIGN SYSTEM (critical tokens)

```css
--bg-primary:    #0A0A12  /* Main background */
--bg-secondary:  #12121F  /* Cards, sidebar */
--bg-tertiary:   #1A1A2E  /* Hover states, inputs */
--border-default:#2A2A3E  /* All borders */
--border-active: #3A3A5E  /* Active/focused borders */
--text-primary:  #E8E8F0  /* Body text */
--text-secondary:#8888A0  /* Metadata, timestamps */
--text-muted:    #55556A  /* Disabled, subtle */
--accent-blue:   #3B82F6  /* Primary actions */
--accent-cyan:   #00D4AA  /* Hash values, crypto, verified */
--accent-green:  #22C55E  /* Success, verified, healthy */
--accent-red:    #EF4444  /* Errors, chain breaks, FAIL */
--accent-yellow: #F59E0B  /* Warnings, WARN level, partial */
--accent-purple: #8B5CF6  /* Evidence, sealed, legal */
--accent-pink:   #E94560  /* IRIS brand, CTAs, logo */
--glow-cyan:     0 0 20px rgba(0,212,170,0.3)
--glow-green:    0 0 15px rgba(34,197,94,0.25)
--glow-red:      0 0 20px rgba(239,68,68,0.3)
```

---

## NEVER BUILD (out of scope for MVP)

- AI/RAG natural language log queries
- Incident replay visualization
- Insurance readiness score
- Witness Mode (auto-seal on anomaly)
- Slack/Teams integrations
- Windows/macOS agents
- Multi-tenancy
- Complex RBAC beyond: admin / analyst / legal / viewer
- Actual RFC 3161 TSA (use FreeTSA for demo)

---

## DEMO SEQUENCE (for reference)

1. Dashboard tour → stats, active agents, chain integrity 100%
2. Pipeline page → watch real-time log ingestion + hash computation
3. Chain Explorer → verify chain (all green) → tamper one entry → re-verify (RED) → "CHAIN BROKEN"
4. Evidence Vault → seal a package → watch 5-step animation → BSA certificate
5. Compliance Center → run DPDP Act check → terminal output → 76.7% score

---

## SESSION STARTUP CHECKLIST

When starting a new session on IRIS, always:
1. Read `PROGRESS.txt` to find current phase
2. Read `LAWS.md` for absolute rules
3. Read `RULES.md` for naming conventions
4. Check what was last completed and continue from there
5. Update PROGRESS.txt when starting/completing tasks
