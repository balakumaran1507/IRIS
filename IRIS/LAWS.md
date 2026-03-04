# IRIS — Absolute Laws
## These cannot be broken. Ever. Under any circumstance.

> If a requirement conflicts with a LAW, the LAW wins.
> If a shortcut violates a LAW, do not take the shortcut.
> If you are unsure, read the LAW again.

---

## LAW 1 — THE HASH CHAIN IS SACRED

The hash chain formula is immutable and cannot be changed:

```
hash[i] = SHA256(hash[i-1] + timestamp_iso + log_data + agent_id)
```

- **Never** use MD5, SHA-1, or any other hash algorithm. SHA-256 only.
- **Never** add, remove, or reorder inputs to this formula.
- **Never** modify an existing log entry's hash, previous_hash, or chain_position.
- **Never** allow DELETE or UPDATE on the `log_entries` table through any API endpoint.
- The genesis block (first entry) uses seed: `"IRIS_GENESIS_BLOCK_2026"` as `previous_hash`.
- Hash verification must be deterministic: same inputs always produce the same hash.

---

## LAW 2 — NO BLOCKCHAIN

IRIS uses lightweight SHA-256 hash chains. This is a deliberate design decision for the IEEE paper novelty argument. Do not introduce:
- Ethereum, Solidity, or any EVM-compatible technology
- Hyperledger or any permissioned blockchain
- IPFS or distributed content-addressed storage
- Any cryptographic consensus mechanism
- Any peer-to-peer networking for log storage

If someone suggests blockchain "for extra security" — refuse. The IEEE angle IS that we beat blockchain performance while achieving equivalent tamper-evidence.

---

## LAW 3 — APPEND-ONLY LOGS

Log entries are evidence. Evidence cannot be modified.
- The `log_entries` table has NO update or delete endpoints. None. Zero.
- Alembic migrations must never add UPDATE/DELETE permissions to `log_entries`.
- The sealing of an evidence package is also immutable — sealed packages cannot be unsealed.
- Only `status` changes are allowed on `evidence_packages` (draft → sealed → exported). Never backwards.
- The tamper simulation endpoint (`POST /logs/{id}/tamper`) is DEMO-ONLY. It must:
  - Only exist behind a `DEMO_MODE=true` environment variable check
  - Be excluded from production Docker builds
  - Have its own separate route group clearly labeled `[DEMO ONLY]`

---

## LAW 4 — DESIGN SYSTEM IS NON-NEGOTIABLE

Every color, font, spacing, and animation in the UI must use the design tokens from RULES.md.

- **Never** hardcode hex values in component code. Use CSS variables.
- **Never** use system fonts, Arial, or Helvetica. JetBrains Mono + Inter only.
- **Never** animate `width`, `height`, `top`, `left`, or `margin`. Only `transform` and `opacity`.
- **Never** use `linear` easing. All animations use `cubic-bezier(0.4, 0, 0.2, 1)`.
- Hash values are ALWAYS displayed in JetBrains Mono with accent-cyan color. No exceptions.
- Verified states are ALWAYS accent-green. Errors are ALWAYS accent-red. No creative reinterpretation.

---

## LAW 5 — SECURITY BASELINE IS NON-NEGOTIABLE

These security controls are mandatory in every component:

- **Passwords**: bcrypt with minimum cost factor 12. Never store plaintext passwords.
- **API Keys**: Stored as SHA-256 hash in the database. The plaintext key is shown ONCE on registration and never stored.
- **JWT**: HS256 minimum. Secret loaded from environment variable `JWT_SECRET`. Never hardcoded. Expiry: 24 hours.
- **Input validation**: All API inputs validated with Pydantic models. No raw string concatenation in SQL.
- **SQL**: Use SQLAlchemy ORM or parameterized queries only. Never raw f-string SQL.
- **CORS**: Restrict to known origins in production. Wide open in dev only.
- **Environment secrets**: All secrets (DB password, JWT secret, API keys) come from `.env` file loaded by python-dotenv. The `.env` file is in `.gitignore`. A `.env.example` with placeholder values is committed.

---

## LAW 6 — BSA SECTION 63 CERTIFICATE IS LEGALLY ACCURATE

The certificate generator must always include ALL fields mandated by BSA 2023 Schedule:
1. Device Identification (hostname + OS + IP from agent registration)
2. Operational Period (agent first_heartbeat to current timestamp)
3. Regular Use Statement (template legal text confirming regular use)
4. Operating Condition (derived from agent health/heartbeat data)
5. Data Reproduction Method (IRIS system description)
6. Hash Value (SHA-256 of evidence package — this is the NEW BSA 2023 requirement)
7. Signatory block (name, designation, date — left blank for physical signature)

- **Never** generate a certificate with missing fields. Fail loudly with a 422 error if any field cannot be auto-populated.
- **Never** modify the legal template text in `certificate.py` without updating the BSA reference.
- The certificate must be reproducible — same evidence package always produces the same certificate content.

---

## LAW 7 — PHASE ORDER IS MANDATORY

Build in the exact phase order defined in PROGRESS.txt:

```
Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6 → Phase 7 → Phase 8
```

- Do not start Phase 3 without a working Phase 2 hash chain engine.
- Do not start Phase 6 (seed data) without working Phase 3 endpoints (the seed script calls them).
- Do not start Phase 8 (frontend) without a seeded, running backend.
- Each phase must have its tests passing before the next phase begins.
- Update PROGRESS.txt at the START of a phase (status: IN PROGRESS) and at COMPLETION (status: DONE).

---

## LAW 8 — OUT-OF-SCOPE IS OUT-OF-SCOPE

Never build what is explicitly excluded from the MVP. If a feature is listed in the "NEVER BUILD" section of CLAUDE.md, do not build it even if it seems helpful:
- No AI/ML features
- No blockchain
- No Windows/macOS agents
- No multi-tenancy
- No Slack/Teams
- No insurance scoring

If a user requests an out-of-scope feature mid-build, acknowledge it, note it as Phase 2, and continue the current phase.

---

## LAW 9 — COMPLIANCE DATA IS ACCURATE

The compliance requirements seeded into `compliance_checks` must accurately reflect:
- **DPDP Act 2023** (Rules notified November 2025, compliance by May 2027)
- **RBI Cybersecurity Framework**
- **SEBI CSCRF** (Cyber Security and Cyber Resilience Framework)
- **ISO 27001:2022** Annex A controls for logging/evidence

Do not invent requirement IDs or misrepresent regulatory requirements. If uncertain about a specific regulation text, use the most conservative interpretation and mark it clearly in code comments.

---

## LAW 10 — REAL HASHES IN MOCK DATA

The frontend mock data (`mockData.ts`) must use REAL SHA-256 hashes computed from the chain formula. Do not use placeholder strings like `"aabbccdd..."` or `"fakehash123"`. Use the `js-sha256` or `crypto-js` library to compute actual hashes client-side. When someone inspects mock data in browser dev tools, the chain must actually verify.

This is critical for demo credibility.

---

*Last updated: 2026-03-04 | Version 1.0*
*Any modification to these laws requires explicit user approval and must be documented here with a reason.*
