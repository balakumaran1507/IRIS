# IRIS — Rules: Naming, UI, Security & Code Conventions
## Consistent conventions across every file, function, and component.

> These are enforced rules, not suggestions. Consistency is a feature.

---

## 1. FUNCTION & METHOD NAMING

### 1.1 Python (Backend + Agent)

All Python code uses **snake_case**.

#### Prefix Conventions

| Prefix | Meaning | Example |
|--------|---------|---------|
| `compute_` | Performs a calculation, returns a value | `compute_entry_hash()` |
| `verify_` | Validates integrity, returns bool + details | `verify_chain_integrity()` |
| `generate_` | Creates/builds a structured artifact | `generate_bsa_certificate()` |
| `ingest_` | Accepts and processes incoming data | `ingest_log_entry()` |
| `seal_` | Makes something immutable/finalized | `seal_evidence_package()` |
| `get_` | Retrieves from DB or state (no side effects) | `get_agent_by_id()` |
| `create_` | Inserts new record into DB | `create_log_entry()` |
| `update_` | Modifies existing mutable record | `update_agent_status()` |
| `export_` | Formats + outputs for external use | `export_evidence_package()` |
| `score_` | Evaluates and returns a numeric score | `score_framework_compliance()` |
| `check_` | Evaluates a single compliance requirement | `check_audit_log_retention()` |
| `send_` | Transmits data to external endpoint | `send_log_to_api()` |
| `simulate_` | Demo/test-only functions | `simulate_tamper_entry()` ← DEMO ONLY |

#### Module Naming

| Module | Purpose |
|--------|---------|
| `hashchain.py` | Hash chain compute + verify |
| `certificate.py` | BSA Section 63 generator |
| `compliance.py` | Compliance scoring engine |
| `security.py` | JWT + bcrypt + API key |
| `timestamp.py` | RFC 3161 timestamping |

#### Class Naming
- SQLAlchemy models: `PascalCase` → `Agent`, `LogEntry`, `EvidencePackage`, `ComplianceCheck`, `User`
- Pydantic schemas: `PascalCase` + suffix → `AgentCreate`, `AgentResponse`, `LogEntryIngest`, `EvidencePackageOut`
- Exception classes: `PascalCase` + `Error` or `Exception` → `ChainIntegrityError`, `CertificateGenerationError`

#### Variable Naming
- Database sessions: always named `db` in function parameters
- Current user: always named `current_user`
- API key: always named `api_key`
- Hash values: always `entry_hash`, `prev_hash`, `package_hash`, `genesis_hash`
- Chain position: always `chain_position`

### 1.2 TypeScript / JavaScript (Frontend)

All TypeScript code uses **camelCase** for variables/functions, **PascalCase** for components/types.

#### Prefix Conventions

| Prefix | Meaning | Example |
|--------|---------|---------|
| `fetch` | API call that returns data | `fetchDashboardStats()` |
| `compute` | Client-side calculation | `computeChainHash()` |
| `verify` | Client-side verification | `verifyMockChain()` |
| `render` | Returns JSX/component | Component name (PascalCase) |
| `handle` | Event handler | `handleVerifyClick()` |
| `animate` | Controls animation state | `animateHashComputation()` |
| `format` | Formats data for display | `formatTimestamp()`, `formatHash()` |
| `get` | Derive/compute a value | `getStatusColor()`, `getFrameworkIcon()` |

#### Component Naming (PascalCase, descriptive)

| Component | File |
|-----------|------|
| `Sidebar` | `components/Sidebar.tsx` |
| `StatsCard` | `components/StatsCard.tsx` |
| `HashChainVisualizer` | `components/HashChainVisualizer.tsx` |
| `LogFeed` | `components/LogFeed.tsx` |
| `AgentStatusGrid` | `components/AgentStatusGrid.tsx` |
| `ComplianceCard` | `components/ComplianceCard.tsx` |
| `ComplianceTerminal` | `components/ComplianceTerminal.tsx` |
| `EvidenceTable` | `components/EvidenceTable.tsx` |
| `SealingWorkflow` | `components/SealingWorkflow.tsx` |
| `CertificatePreview` | `components/CertificatePreview.tsx` |
| `LogPipeline` | `components/LogPipeline.tsx` |
| `ChainBlock` | `components/ChainBlock.tsx` |

#### Type/Interface Naming

```typescript
// API response types — suffix with Response
type AgentResponse = { ... }
type LogEntryResponse = { ... }

// Form input types — suffix with Input
type LogFilterInput = { ... }

// UI state types — suffix with State
type ChainVerificationState = { ... }
type PipelineState = { ... }
```

#### File/Directory Naming

- Pages: `app/[route]/page.tsx`
- All routes: lowercase, hyphen-separated → `/chain`, `/evidence`, `/compliance`, `/logs`, `/pipeline`
- Utility files: camelCase → `lib/api.ts`, `lib/mockData.ts`, `lib/hashUtils.ts`

---

## 2. API ENDPOINT NAMING

All endpoints prefixed with `/api/v1`. Consistent REST patterns.

### Pattern Rules

| Pattern | Rule | Example |
|---------|------|---------|
| Resource list | `GET /resource` | `GET /agents` |
| Single resource | `GET /resource/{id}` | `GET /logs/{id}` |
| Create | `POST /resource` | `POST /agents/register` |
| Action on resource | `POST /resource/{id}/action` | `POST /evidence/{id}/seal` |
| Sub-resource | `GET /resource/{id}/sub` | `GET /evidence/{id}/certificate` |
| Chain-specific | `GET /logs/chain/verb` | `GET /logs/chain/verify`, `GET /logs/chain/visualize` |
| Demo-only endpoints | Prefixed with `/demo/` | `POST /demo/logs/{id}/tamper` |

### Verb Rules
- Data retrieval → `GET`
- Creation of new resource → `POST`
- Full replacement → `PUT` (rarely used in IRIS)
- Partial update → `PATCH`
- No DELETE on logs/evidence (append-only)

---

## 3. DATABASE COLUMN NAMING

All columns: **snake_case**. All timestamps: suffix `_at`. All foreign keys: suffix `_id`.

| Pattern | Example |
|---------|---------|
| Primary key | `id` (UUID) or `id` (BIGSERIAL for log_entries) |
| Foreign key | `agent_id`, `sealed_by`, `start_log_id` |
| Timestamps | `created_at`, `sealed_at`, `last_heartbeat` |
| Hashes | `entry_hash`, `previous_hash`, `package_hash`, `api_key_hash` |
| Status fields | `status` (always VARCHAR with defined allowed values) |
| Boolean fields | `is_` prefix → `is_active`, `is_tampered` (DEMO only) |

---

## 4. UI RULES

### 4.1 Color Usage — Always Use Tokens

```css
/* CORRECT */
color: var(--accent-cyan);
background: var(--bg-secondary);
border-color: var(--border-default);

/* WRONG — NEVER DO THIS */
color: #00D4AA;
background: #12121F;
```

### 4.2 Semantic Color Assignment

| Use Case | Token |
|----------|-------|
| Hash values, crypto elements | `--accent-cyan` |
| Verified / success / healthy | `--accent-green` |
| Error / chain broken / FAIL | `--accent-red` |
| Warning / partial compliance | `--accent-yellow` |
| Evidence / sealed / legal features | `--accent-purple` |
| IRIS brand / CTAs / logo | `--accent-pink` |
| Primary actions / links | `--accent-blue` |

### 4.3 Typography Rules

| Content Type | Font | Weight | Size |
|-------------|------|--------|------|
| Page titles (h1) | JetBrains Mono | 700 | 28px |
| Section titles (h2) | JetBrains Mono | 600 | 22px |
| Card titles (h3) | JetBrains Mono | 600 | 16px |
| Body text | Inter | 400 | 14px |
| Labels / metadata | Inter | 500 | 12px (uppercase, letter-spacing 0.02em) |
| Hash values | JetBrains Mono | 400 | 13px (letter-spacing 0.05em) |
| Log messages | JetBrains Mono | 400 | 13px |
| Stat numbers | JetBrains Mono | 700 | 36px |
| Badge text | Inter | 600 | 11px (uppercase, letter-spacing 0.03em) |
| Button text | Inter | 600 | 13px |
| Terminal output | JetBrains Mono | 400 | 13px |

### 4.4 Card Standard

Every card in IRIS:
```css
background: var(--bg-secondary);
border: 1px solid var(--border-default);
border-radius: 12px;
padding: 20px 24px;
box-shadow: 0 4px 24px rgba(0,0,0,0.2);
transition: border-color 200ms cubic-bezier(0.4, 0, 0.2, 1);

/* On hover: */
border-color: var(--border-active);
/* Do NOT change background on hover */
```

### 4.5 Badge / Status Pill Standard

```css
padding: 4px 10px;
border-radius: 6px;
font-size: 11px;
font-weight: 600;
text-transform: uppercase;
letter-spacing: 0.03em;

/* Verified / Active / Compliant */
background: rgba(34,197,94,0.12);
color: #22C55E;
border: 1px solid rgba(34,197,94,0.25);

/* Warning / Partial */
background: rgba(245,158,11,0.12);
color: #F59E0B;
border: 1px solid rgba(245,158,11,0.25);

/* Error / Broken / FAIL */
background: rgba(239,68,68,0.12);
color: #EF4444;
border: 1px solid rgba(239,68,68,0.25);

/* Sealed / Evidence / Info */
background: rgba(139,92,246,0.12);
color: #8B5CF6;
border: 1px solid rgba(139,92,246,0.25);

/* Draft / Inactive / Neutral */
background: rgba(136,136,160,0.12);
color: #8888A0;
border: 1px solid rgba(136,136,160,0.25);
```

### 4.6 Animation Rules

```
Easing: cubic-bezier(0.4, 0, 0.2, 1) — ALWAYS. Never linear.
Micro-interactions: 150-200ms
State transitions: 300-400ms
Entry animations: 400ms with 50ms stagger per element
Number counting: 800ms ease-out using requestAnimationFrame
Page transitions: fade out 150ms → fade in 300ms + translateY(8px→0)
```

Allowed animatable properties: `transform`, `opacity`, `box-shadow`, `border-color`, `color`
NOT allowed: `width`, `height`, `top`, `left`, `margin`, `padding`

### 4.7 Sidebar Rules

- Fixed left, width 260px
- Background: `var(--bg-secondary)`
- Border right: `1px solid var(--border-default)`
- Active nav item: `background: var(--bg-tertiary)` + `border-left: 2px solid var(--accent-pink)`
- IRIS logo: "IRIS" in JetBrains Mono 24px bold + glowing cyan dot (6px, pulsing 0.4→1.0 opacity, 2s infinite)

### 4.8 Nav Order (fixed, do not reorder)

1. Dashboard (`LayoutDashboard` icon)
2. Log Pipeline (`Activity` icon)
3. Hash Chain Explorer (`Link` icon)
4. Evidence Vault (`Shield` icon)
5. Compliance Center (`CheckCircle` icon)
6. Log Explorer (`Search` icon)

---

## 5. SECURITY CODE RULES

### 5.1 Environment Variables

```python
# ALWAYS load from environment
import os
from dotenv import load_dotenv

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")         # Never hardcode
JWT_SECRET = os.getenv("JWT_SECRET")              # Never hardcode
DEMO_MODE = os.getenv("DEMO_MODE", "false") == "true"  # Default false
```

### 5.2 Password Handling

```python
# ALWAYS use bcrypt with cost 12
import bcrypt

def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode(), bcrypt.gensalt(rounds=12)).decode()

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed.encode())
```

### 5.3 API Key Handling

```python
import secrets, hashlib

def generate_api_key() -> tuple[str, str]:
    """Returns (plaintext_key, hashed_key). Store only the hash."""
    plaintext = secrets.token_hex(32)  # 64 chars
    hashed = hashlib.sha256(plaintext.encode()).hexdigest()
    return plaintext, hashed

def verify_api_key(provided: str, stored_hash: str) -> bool:
    computed = hashlib.sha256(provided.encode()).hexdigest()
    return secrets.compare_digest(computed, stored_hash)  # constant time
```

### 5.4 JWT Rules

```python
# Token payload must include: sub (user_id), role, exp, iat
# Expiry: 24 hours
# Algorithm: HS256 minimum
# Never put sensitive data (password, raw API key) in JWT payload
```

### 5.5 Input Validation

```python
# All API inputs go through Pydantic models first
# Use Pydantic Field validators for string length limits
# Agent hostname: max 255 chars
# Log message: max 10,000 chars
# Pagination: default limit=50, max limit=500
```

### 5.6 SQL Safety

```python
# CORRECT — SQLAlchemy ORM
result = await db.execute(select(LogEntry).where(LogEntry.agent_id == agent_id))

# WRONG — Never do this
query = f"SELECT * FROM log_entries WHERE agent_id = '{agent_id}'"
```

---

## 6. PYDANTIC SCHEMA RULES

```python
# Every schema file: request models + response models
# Request models: validate and restrict input
# Response models: control what data is returned (never leak hashes of passwords)

# Standard response wrapper for lists:
class PaginatedResponse(BaseModel):
    items: list[T]
    total: int
    page: int
    limit: int

# Standard error response:
class ErrorResponse(BaseModel):
    error: str
    detail: str | None = None
    code: str  # e.g. "CHAIN_INTEGRITY_ERROR", "INVALID_API_KEY"
```

---

## 7. FILE HEADER CONVENTION

Every Python file starts with:

```python
"""
IRIS — [Module Name]
[One sentence description]
"""
```

Every TypeScript/TSX file starts with:

```typescript
// IRIS — [Component/Module Name]
// [One sentence description]
```

---

## 8. COMMIT & PROGRESS RULES

- Update PROGRESS.txt when starting any phase (mark IN PROGRESS)
- Update PROGRESS.txt when completing any phase (mark DONE + date)
- Never commit `.env` files
- Always commit `.env.example` with placeholder values
- Always commit `docker-compose.yml` changes

---

*Last updated: 2026-03-04 | Version 1.0*
