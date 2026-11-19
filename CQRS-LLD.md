# CQRS — Customer Query Resolution System
# Low-Level Design (LLD)

| Field | Value |
|---|---|
| Document | CQRS Low-Level Design (LLD) — Go implementation |
| Version | 1.3 |
| Status | Draft for engineering review |
| Date | 28 October 2026 |
| Classification | Internal |
| Parent | `CQRS-HLD.md` v1.3 (DD-01…DD-21 apply; §9.4 is the deploy list; §20 is the cost baseline; §11.7–§11.9 are the payment, statement and locale rules) |
| Implementation language | Go 1.23+ for all CQRS services (HLD DD-07); Python permitted for offline evaluation and embedding batch jobs; TypeScript for the MB/NB SDK |
| Platform | GKE + ASM/Istio, Cloud SQL PostgreSQL 16 + pgvector, Memorystore Redis 7, Pub/Sub, BigQuery, **Neev AI Models** (private in-region API), Secret Manager, Cloud SQL Auth Proxy / Workload Identity |

> Confluence mapping: HLD §0.3. Each `##` heading below is intended to be one child page under "LLD".

---

## 1. Scope and conventions

### 1.1 Scope

Detailed design for every CQRS service in HLD §9.2, the Drishti Safe API contract (consumer side plus the sanitizer specification that Drishti implements), data model, events, algorithms, reliability, security implementation, configuration, observability, deployment, testing and runbooks.

### 1.2 Conventions

| Topic | Convention |
|---|---|
| API style | REST + JSON over HTTPS externally; gRPC (Connect) internally; versioned paths `/v1/cqrs/q/**` (Query plane) and `/v1/cqrs/c/**` (Command plane) |
| IDs | `resolutionId` = ULID; `correlationId` = channel-provided (UUIDv4 or bank format), validated by regex; ticket references `CRM…`, `INC…`, provisional `CQR-<ulid>` |
| Time | RFC 3339 UTC in APIs; `timestamptz` in PostgreSQL; display in IST at the channel |
| Errors | RFC 9457 problem details `{type, title, status, detail, instance, code, correlationId}`; codes in §5.6 |
| Idempotency | `Idempotency-Key` header mandatory on all Command-plane POSTs; stored 24 h |
| Headers | `X-Correlation-Id` (mandatory), `X-Channel` (`MB`/`NB`), `X-FPN` (`MBR` or `NB`, mandatory), `X-Audience` (`STAFF` for CRM, `CUSTOMER` for release 2), `X-App-Version`, `X-Device-Id` (hashed), `Authorization: Bearer <channel JWT or CRM token>`, `Accept-Language` |
| Logging | Structured JSON; never log request bodies, prompts or completions; PII masked; INFO is one summary line per request at the gateway, WARN/ERROR elsewhere; every line carries `correlationId`, `resolutionId`, `service`, `version` |
| Naming | Services `cqrs-<name>`; Go modules `github.com/<org>/cqrs`; packages lower-case; Pub/Sub topics `cqrs.<domain>.<event>.v<n>` |
| Config | 12-factor env vars + ConfigMaps; secrets only from Secret Manager; feature flags from `cqrs-admin` (cached) |
| Code quality | `golangci-lint`, `go vet`, `staticcheck`; ≥ 80 % unit coverage on domain packages; contract tests for all adapters |

---

## 2. Service catalogue

HLD §9.4 is the deploy list (DD-19, DD-21). Package names in §4 stay the code packages. The process that runs them is this table. `cqrs-rca-gate` and `cqrs-rules` are libraries inside `cqrs-decision`. `cqrs-intake` is a package inside `cqrs-orchestrator`. `drishti-safe-api` is not a CQRS deployment.

| Service | Plane | Responsibility | Protocol | Min/Max replicas (prod) | P95 budget | Owner |
|---|---|---|---|---|---|---|
| `cqrs-api` | Q+C | Auth, validation, PII masking, rate limit, FPN, audience. Was `cqrs-gateway` | HTTPS in / gRPC out | 6 / 120 | 60 ms | CQRS platform |
| `cqrs-orchestrator` | Q | Case, dedup, F7, deadline, iteration cap. Was `cqrs-intake` plus the workflow half of `cqrs-resolution` | gRPC in. A2A in release 2 | 6 / 100 | 40 ms plus the loop | CQRS core |
| `cqrs-agent` | Q | Bounded loop. The only MCP client. Was the loop half of `cqrs-resolution` | gRPC in / MCP out | 8 / 150 | 300 ms (+RCA) | CQRS core |
| `cqrs-mcp` | Q | Fixed tool catalogue, authz, audit | MCP Streamable HTTP in / gRPC out | 6 / 100 | inside the loop | CQRS core |
| `cqrs-intent` | Q | Catalogue, fingerprint, in-process classifier. Neev only via the model gateway | gRPC | 6 / 100 | 150 ms | CQRS core |
| `cqrs-context` | Q | Ownership check and the DD-17 status read | gRPC | 6 / 80 | 250 ms | CQRS core |
| `cqrs-decision` | Q | Rules adapter and C1–C7 / F1–F7. Was `cqrs-rules` and `cqrs-rca-gate` | gRPC | 6 / 80 | 80 ms | CQRS core |
| `cqrs-knowledge` | Q | pgvector search, runbook and similar-error retrieval | gRPC | 4 / 60 | 80 ms | CQRS AI |
| `cqrs-evidence` | Q | Drishti Safe API client. One tool for MB and NB, selected by FPN | gRPC in / HTTPS to Drishti | 4 / 40 | 2.5 s | CQRS core |
| `cqrs-health` | Q | Redis snapshot of service and partner-bank health | gRPC | 3 / 20 | 20 ms | CQRS core |
| `cqrs-guidance` | Q | Templates, forbidden terms, frozen sentence. Was `cqrs-explain` | gRPC | 6 / 100 | 50 ms / 1.2 s | CQRS CX |
| `cqrs-model-gateway` | Q | Sole Neev client. Caps, cache, daily shed. Was `model-gateway` | gRPC in / HTTPS to Neev | 3 / 40 | 1.2 s | CQRS AI |
| `cqrs-tickets` | C | Outbox, HITL, CRM and ServiceNow. Was `cqrs-ticket` | gRPC + Pub/Sub | 3 / 40 | async | CQRS integrations |
| `cqrs-learning` | C | Feedback, fingerprint statistics, pattern promotion | Pub/Sub | 2 / 10 | async | CQRS AI |
| `cqrs-projections` | C | BigQuery summary tables to PostgreSQL. The only BigQuery identity. Was `cqrs-projection-workers` | cron + Pub/Sub | 2 / 10 | 15-min heartbeat | CQRS data |
| `cqrs-indexer` | — | Batch embeddings through the model gateway | CronJob | 0 when idle | — | CQRS AI |
| `cqrs-admin` | C | Catalogue, templates, flags, kill switch, HITL API | HTTPS internal | 2 / 6 | — | CQRS platform |
| `cqrs-notify` | C | Release 2 only. Push and SMS | Pub/Sub | not deployed in release 1 | async | CQRS CX |
| `drishti-safe-api` | — | Sanitiser in the Drishti namespace (DD-02) | HTTPS | 3 / 40 | 2.5 s | Drishti + CQRS |

---

## 3. Repository and package layout (Go monorepo)

```
cqrs/
├── cmd/
│   ├── api/                main.go   was gateway
│   ├── orchestrator/                 was intake + workflow
│   ├── agent/                        MCP client, was the resolution loop
│   ├── mcp/
│   ├── intent/
│   ├── context/
│   ├── decision/                     rules + rca gate
│   ├── knowledge/
│   ├── evidence/                     safe RCA client
│   ├── health/
│   ├── guidance/                     was explain
│   ├── modelgateway/
│   ├── tickets/
│   ├── learning/
│   ├── projections/
│   ├── indexer/
│   ├── admin/
│   └── notify/                       release 2
├── internal/
│   ├── domain/             core types: Resolution, IntentDecision, RCADecision, SafeRCA, Ticket, Template
│   ├── gateway/            auth, ratelimit, fraudguard, masking, routing
│   ├── intent/             catalog, classifier, fingerprint
│   ├── resolution/         orchestrator (ReAct), subagents, tools, policy
│   ├── rcagate/            conditions C1..C7, suppressors F1..F7, window counters
│   ├── explain/            templates, composer, validator (forbidden terms), i18n
│   ├── ticket/             decision, outbox, crm adapter, snow adapter, hitl
│   ├── knowledge/          embeddings, pgvector repo, retrieval
│   ├── rules/              rules client, cache, snapshot
│   ├── learning/           consumers, stats, promotion
│   ├── projections/        bq readers, pg writers, schedulers
│   ├── safe/               Safe RCA client, schema validation, cache
│   ├── modelgw/            provider adapters, prompt registry, budgets
│   ├── platform/           otel, logging, pgx, redis, pubsub, config, health, flags, secrets
│   └── audit/              audit event builder + sink
├── api/
│   ├── openapi/            cqrs-query.v1.yaml, cqrs-command.v1.yaml, admin.v1.yaml, drishti-safe.v1.yaml
│   ├── proto/              intake.proto, intent.proto, resolution.proto, explain.proto, knowledge.proto, rules.proto, modelgw.proto
│   └── events/             JSON schemas for Pub/Sub topics
├── db/
│   ├── migrations/         goose/atlas SQL migrations
│   └── seeds/              error catalogue, templates, forbidden terms (versioned)
├── deploy/
│   ├── helm/cqrs/          charts per service; HPA, PDB, NetworkPolicy, VirtualService, ServiceEntry
│   └── envs/               dev, sit, uat, preprod, prod values
├── test/
│   ├── contract/           Pact/consumer tests: CRM, SNOW, Drishti Safe API, rules
│   ├── leak/               forbidden-term corpus + detector tests
│   ├── load/               k6 scenarios
│   └── e2e/                scenario tests (Cases A–D, outage, async)
├── sdk/
│   └── cqr-assistant-js/   TypeScript SDK for React / React Native
└── docs/                   ADRs, runbooks
```

---

## 4. Component designs

### 4.1 `cqrs-api` (was `cqrs-gateway`)

**Pipeline (per request):** TLS termination is upstream (Istio). Middleware chain:

1. `correlation` — require `X-Correlation-Id` (regex `^[A-Za-z0-9._:-]{8,128}$`); reject `400 CQRS-4001` if absent in prod; bind to OTel trace.
2. `auth` — validate channel JWT: `iss`, `aud=cqrs`, `exp`, `nbf`, signature via JWKS (cached 10 min, rotated keys supported); extract `sub` (customer token), `deviceId`, `sessionId`, `channel`. Fail → `401 CQRS-4010`. Device binding check (`X-Device-Id` hash equals JWT claim) → `401 CQRS-4011`.
3. `schema` — validate body against OpenAPI schema; enforce max sizes (free text ≤ 1,000 chars).
4. `mask` — PII masker: detect & replace mobile numbers, account numbers, PAN, Aadhaar-like numbers, emails, card numbers (Luhn) in free text with tokens `<MOBILE>`, `<ACCT>`, etc.; never persist unmasked text.
5. `ratelimit` — Redis token buckets (Lua script, atomic): per customer 10/min burst 20; per device 15/min; per module per customer 5/min; global per-pod local limiter as fallback. Exceed → `429 CQRS-4290` with `Retry-After`.
6. `fraudguard` — rules: velocity across devices for same customer, known-bad device list, impossible travel (from channel context), scripted patterns (identical payload cadence). Outcome: `allow | challenge | block`; `challenge` returns `403 CQRS-4031` instructing the app to step-up via existing auth; `block` logs to fraud topic.
7. `route` — `/v1/cqrs/q/**` → Query services; `/v1/cqrs/c/**` → Command services (requires `Idempotency-Key`).
8. `banner` — if global/module banner is active and request is a failure event for that module, short-circuit with banner response (no downstream call), unless `forceSupport=true` (C7).

**Go interfaces**

```go
type Authenticator interface {
    Authenticate(ctx context.Context, bearer string, hdr Headers) (Principal, error)
}
type RateLimiter interface {
    Allow(ctx context.Context, keys []LimitKey) (Decision, error) // multi-key atomic
}
type FraudGuard interface {
    Evaluate(ctx context.Context, p Principal, req RequestMeta) FraudDecision
}
type Masker interface {
    Mask(s string) (masked string, found []PIIKind)
}
```

**Failure handling:** JWKS unavailable → use cached keys up to 1 h, else `503`; Redis unavailable → local limiter with 50 % of limits + alert; fraud service unavailable → rules-only mode.

### 4.2 Intake package inside `cqrs-orchestrator` (was `cqrs-intake`)

- `Resolve(ctx, ResolveRequest) (ResolveResponse)` — synchronous pipeline coordinator with a **deadline budget** (configurable: 6 s sync, after which it returns `202` with `resolutionId`).
- Steps, running inside `cqrs-orchestrator`: dedup key `sha256(customerToken|correlationId|errorCode)` in Redis (`SETNX`, 60 s) → if exists return the frozen sentence (`cache:res:<key>`), honouring F7. Persist `resolution_request` (status `RECEIVED`). Call `cqrs-agent`. The agent calls MCP. MCP calls intent, context, decision, guidance, and the other tools. Persist `resolution_result`. Publish `cqrs.resolution.completed.v1`. Cache result (TTL 10 min).
- Async completion: when deadline hits, `resolution_request.status=PENDING_ASYNC`; resolution continues in a worker goroutine pool with its own budget (30 s); result stored; push notification request emitted (`cqrs.notification.requested.v1`) and available via `GET /v1/cqrs/q/resolutions/{id}`.

### 4.3 `cqrs-intent`

**Input:** normalised request. **Output:** `IntentDecision`.

```go
type IssueType string // FUNCTIONAL | TECHNICAL | UNKNOWN
type IntentDecision struct {
    IssueType        IssueType
    Module           string   // UPI, IMPS, NEFT, RTGS, CARDS, BILLPAY, LOGIN, FT, SI, GENERAL
    Known            bool
    Fingerprint      string   // sha256 hex, see §10.3
    SafeReasonCode   string   // e.g., INSUFFICIENT_BALANCE (functional) or PARTNER_BANK_SLOW
    CandidateTemplate string
    Confidence       float32
    Context          ExtractedContext // errorCode, txnId, deviceClass, appVersion, amountBand
    Sources          []string // CATALOG, RULES, FINGERPRINT, CLASSIFIER
}
```

**Algorithm (§10.1):** catalogue → rules → fingerprint → in-process classifier, deterministic-first. The in-process classifier runs only when the catalogue returns `UNKNOWN` or free text is present. It is a logistic regression / fastText-style model over token n-grams, trained offline, loaded into the process — **zero Neev tokens**. Neev (via `model-gateway`, Tier S) is called only when that classifier's confidence is below 0.6 and the exact-cache misses. Confidence still below 0.6 after Neev, or `BUDGET_EXHAUSTED`, yields `UNKNOWN` and the approved template. The ReAct loop does not call Neev.

**Caches:** error catalogue in memory (reload on `cqrs.catalog.changed`); fingerprint summary via Redis read-through to PostgreSQL `fingerprint_summary`.

### 4.4 `cqrs-agent` (ReAct loop, was `cqrs-resolution`)

The case row and the deadline live in `cqrs-orchestrator`. This process only runs the loop. `ToolRegistry` in production is an MCP client of `cqrs-mcp`. The Go interface below is the port. Tests use an in-memory fake. Production `Invoke` is one MCP call, then `cqrs-mcp` makes the gRPC call to the owner in §2. Max steps remain 3. One `get_safe_rca`. One `neev.chat`, and that chat is executed by `cqrs-model-gateway`, not by this process.

**Loop controller**

```go
type Step struct{ Plan string; Tool string; Args map[string]any; Obs any; Err error }
type Orchestrator struct {
    tools   ToolRegistry      // customer-safe tools only (policy enforced)
    policy  Policy            // OPA: which tools per plane/role, budgets
    budget  Budget            // maxSteps=3, maxTokens, deadline
}
func (o *Orchestrator) Run(ctx context.Context, in Input) (Decision, Trace, error)
```

**Deterministic plan by issue type (no LLM planning in v1):**

| IssueType | Plan |
|---|---|
| FUNCTIONAL | `business_rule_engine` → `search_safe_patterns` (optional personalisation) → `propose_customer_resolution` |
| TECHNICAL known | `get_service_health_summary` + `get_partner_bank_status` → template by `SafeReasonCode` → `propose_customer_resolution` (ticket only if severity HIGH) |
| TECHNICAL/UNKNOWN | `evaluate_rca_triggers` → if run: `get_safe_rca` (sync ≤ 2.5 s, else async) → `search_similar_errors` → decide → `propose_customer_resolution` and/or `propose_crm_ticket`+`propose_snow_ticket` |

**Tool registry (customer-safe, HLD §10.5)** — each tool has: name, input/output schema, timeout, retry policy, plane allowed (`Q`/`C`), side-effect flag, PII policy, cache policy, audit flag.

```go
type Tool interface {
    Name() string
    Schema() ToolSchema
    Invoke(ctx context.Context, args json.RawMessage) (json.RawMessage, error)
}
```

Tools: `business_rule_engine`, `get_customer_context`, `search_safe_patterns`, `evaluate_rca_triggers`, `get_safe_rca`, `get_service_health_summary`, `get_partner_bank_status`, `search_runbooks`, `search_similar_errors`, `propose_customer_resolution`, `propose_crm_ticket`, `propose_snow_ticket`, `validate_response`, `log_decision`. **No tool returns raw logs.** Write side effects (`propose_*`) only enqueue decisions; execution is in `cqrs-ticket` (Command plane).

**Decision output**

```go
type Decision struct {
    Category        string  // FUNCTIONAL_ERROR, KNOWN_TECHNICAL, SYSTEM_UNSTABLE, SYSTEM_UNAVAILABLE, UNKNOWN_TECHNICAL
    SafeReasonCode  string
    NextBestAction  string  // RETRY, WAIT, ADD_FUNDS, UPDATE_KYC, CONTACT_SUPPORT, NONE
    ShouldRetry     bool
    RetryAfterSec   int
    TicketRequired  bool
    Severity        string  // NORMAL | HIGH
    TemplateID      string
    EstimatedRecoveryMin int
    RCA             *SafeRCA // nil if not run
    Degraded        bool
    Confidence      float32
}
```

### 4.5 `cqrs-rca-gate` (library inside `cqrs-decision`)

Pure function over inputs + two lookups (frequency window, health tables). It is not a Deployment. `cqrs-decision` calls it while handling the MCP tool `decide`. Admin "what-if" uses the same function through `cqrs-admin`. Logic in §10.2.

### 4.6 Safe RCA client (`internal/safe`)

- `Resolve(ctx, SafeRequest) (SafeRCA, error)` → `POST /api/drishti/safe-rules/resolve`; `Get(ctx, correlationId) (SafeRCA, bool, error)` → `GET /cqr/safe-rca?correlationId=`.
- **Response validation (consumer side, defence in depth):** JSON-schema validate; forbidden-term scan on `customerMessage`, `retryAdvice`, `ticketPayload.*`; reject → treat as `SANITIZE_FAILED`.
- **Cache:** Redis `rca:fp:<fingerprint>` (TTL from response `ttlSeconds`, default 900 s) and `rca:cid:<correlationId>` (TTL 1800 s). Cache hit satisfies F7.
- **Timeouts/retries:** 2.5 s sync; one retry on connection errors only; circuit breaker (50 % errors over 20 s → open 30 s). On open/timeout → `AsyncRCA` job (Pub/Sub) with 30 s budget.

### 4.7 `drishti-safe-api` (Safe Abstraction Layer) — sanitizer specification

Implemented in the Drishti namespace; CQRS owns the contract tests and the forbidden-term corpus jointly.

**Pipeline stages (in order, all mandatory):**

| # | Stage | Implementation |
|---|---|---|
| 1 | PII removal | Regex + dictionary (mobile, account, PAN, card, email, names from customer context) |
| 2 | Strip infra details | Remove K8s objects (pod, namespace, cluster, node, deployment, replicaset, configmap, secret names), LB/backends, IPs, hostnames, ports |
| 3 | Strip stack traces / code | Drop frames, file paths, function names, exception classes, SQL statements, memory dumps, debug logs |
| 4 | Strip service names | Replace service registry names with role classes (`PAYMENT_SERVICE` → "our systems"; partner names allowed only as "partner bank") |
| 5 | Remove internal context | Developer notes, CI/CD signals, cost data, security posture, Jira/SNOW internal fields, repo names |
| 6 | Map technical RCA → functional reason | Table: internal category (DATABASE, TIMEOUT, AUTH, NULL_POINTER, DOWNSTREAM_DEPENDENCY, CONFIG, DEPLOYMENT, LB, RUNTIME) × impact → `category`, `safeReasonCode` |
| 7 | Map internal error → customer message | Template lookup by `safeReasonCode` + locale (templates approved by HITL) |
| 8 | Map internal error → SNOW/CRM category | Assignment group, category/subcategory, impact/urgency |
| 9 | Extract only actionable guidance | `shouldRetry`, `retryAfterSeconds`, `nextStep`, `estimatedRecoveryMinutes`, `ticketRequired` |
| 10 | Validate | Output schema; forbidden-term scan (block list + generated regexes); max lengths; language whitelist. Any failure → `SANITIZE_FAILED`, nothing emitted, alert |
| 11 | Audit | Log `{correlationId, rcaRef, internalCategory, safeCategory, removedKinds[], sanitizerVersion}` to Drishti audit (internal only) |

**Mapping table (seed):**

| Internal category / cause | Safe category | safeReasonCode | shouldRetry | ticketRequired |
|---|---|---|---|---|
| DOWNSTREAM_DEPENDENCY timeout (partner bank) | KNOWN_TECHNICAL | PARTNER_BANK_SLOW | true (300 s) | if frequency high |
| DOWNSTREAM_DEPENDENCY unavailable (partner bank) | SYSTEM_UNSTABLE | PARTNER_BANK_UNAVAILABLE | true (600 s) | true |
| DATABASE connection refused / max connections | SYSTEM_UNSTABLE | HEAVY_TRAFFIC | true (120 s) | true if persists |
| TIMEOUT internal | SYSTEM_UNSTABLE | PROCESSING_DELAY | true (300 s) | true |
| CONFIG missing / DEPLOYMENT crashloop | SYSTEM_UNAVAILABLE | INTERNAL_ISSUE | true (600 s) | true (HIGH) |
| AUTH service failure | SYSTEM_UNAVAILABLE | LOGIN_ISSUE | true (300 s) | true |
| NULL_POINTER / RUNTIME | SYSTEM_UNAVAILABLE | INTERNAL_ISSUE | true (600 s) | true |
| LB backend unhealthy (503) | SYSTEM_UNSTABLE | PROCESSING_DELAY | true (300 s) | true |
| Business rule outcome detected in logs | FUNCTIONAL_ERROR | per rule | false | false |
| Platform-wide incident flag | SYSTEM_UNAVAILABLE | OUTAGE | false (banner) | parent incident |

### 4.8 `cqrs-rules`

- Client to MB/NB business-rule services via Common Services (gRPC/REST), with `RuleSnapshot` cache in Redis (TTL 5 min) and in-memory LRU.
- `Evaluate(ctx, RuleQuery{customerToken, module, errorCode, amount, beneficiaryAgeDays, txnId}) RuleResult{applies bool, ruleId, safeReasonCode, params}`.
- Rules covered: cooling periods, daily/transaction limits, account & transaction rules (memo/freeze/dormant), module-specific rules, error → functional mapping, next-best-action rules, KYC status.
- Versioned snapshot ID stored on every decision for audit.

### 4.9 `cqrs-guidance` (was `cqrs-explain`)

- `Compose(ctx, Decision, Locale, Channel) (CustomerResponse)`.
- **Template engine:** Go `text/template` with strict allow-listed variables (`{{.RetryAfterMin}}`, `{{.TicketRef}}`, `{{.EstimatedRecoveryMin}}`); templates stored in `safe_message_template` (versioned, HITL-approved, per locale).
- **LLM paraphrase (optional):** only for `FUNCTIONAL_ERROR` free-text queries and `GENERAL` guidance; prompt = approved template + constrained instructions; output must pass schema + forbidden-term validator + semantic similarity to template ≥ 0.85; else fall back to template verbatim.
- **Validator:** forbidden-term scan, max length, no URLs except allow-listed deep links, no numbers that look like identifiers except the ticket reference.
- **UI hints:** deep links (add funds, update KYC, beneficiary list), banner flag, retry button config.

### 4.10 `cqrs-ticket`

- Consumes `cqrs.ticket.requested.v1` from the **transactional outbox** (written in the same PostgreSQL transaction as `resolution_result`).
- **Decision execution:**
  - `TicketRequired=false` → no-op.
  - Severity HIGH or category in {SYSTEM_UNAVAILABLE, UNKNOWN_TECHNICAL} → CRM + SNOW.
  - Category SYSTEM_UNSTABLE with frequency ≥ threshold → CRM + SNOW; else CRM only (customer tracking) — configurable.
  - Active parent incident for module → link customer CRM case to incident; **do not create new SNOW incident**.
  - Confidence < 0.7 or impact HIGH → **HITL queue** (status `PENDING_VERIFICATION`, SLA 15 min, auto-approve after SLA if policy allows).
- **Dedup:** `ticket_dedup(customer_hash, fingerprint, window_start)` unique index; also open CRM case lookup by correlation ID.
- **Adapters:** `CRMClient.CreateCase/UpdateCase/GetCase`; `SNOWClient.CreateIncident/UpdateIncident/GetIncident` (ServiceNow Table API `incident` or Import Set; fields: `short_description`, `description` (safe), `category`, `subcategory`, `impact`, `urgency`, `assignment_group`, `correlation_id`, `u_crm_reference`, `u_rca_ref`). OAuth client credentials; retries with exponential backoff (max 5, jitter), DLQ after.
- **Status sync:** webhook receivers (`/v1/cqrs/c/webhooks/crm`, `/snow`) with HMAC verification; fallback poller every 5 min; emits `cqrs.ticket.updated.v1` and customer notification requests.

### 4.11 `cqrs-knowledge`

- Embedding model via `model-gateway` `Embed` (Neev Tier E, 768-d), **batch only**, on KB publish or the nightly job. A chunk whose `content_sha256` is already stored is not sent. The customer request path never calls `Embed`.
- Tables: `kb_chunk` (sanitised runbook/KB chunks), `safe_pattern` (safe reasons, functional patterns, mappings, retry rules, advice patterns), each with `embedding vector(768)`; HNSW index (`m=16, ef_construction=200`), cosine distance.
- APIs: `SearchSimilarErrors(fingerprintText, module, k)`, `SearchRunbooks(query, module, k)`, `SearchSafePatterns(context, k)`; all results carry `safety=SANITISED` flag and source version; non-sanitised rows cannot exist (CHECK constraint on `sanitized_by_version IS NOT NULL`).
- Ingestion: batch job pulls **sanitised** chunks from Drishti (through the Safe API export endpoint), never raw runbooks.

### 4.12 `cqrs-learning`

- Consumers: `cqrs.resolution.completed.v1`, `cqrs.feedback.received.v1`, `cqrs.ticket.updated.v1`.
- Updates `fingerprint_stats` (count, first/last seen, resolution success rate, feedback score), `template_stats`.
- **Promotion rule:** unknown fingerprint with ≥ 50 occurrences, ≥ 80 % positive feedback on a consistent safe reason and ticket resolution category stable for 7 days → proposal `pattern_promotion` (status `PROPOSED`) → HITL approve → `fingerprint_summary.known=true` with `safeReasonCode` and template.
- Exports anonymised evaluation datasets to BigQuery `cqrs_summary.eval_*`.

### 4.13 `cqrs-projection-workers`

- Scheduled (every 15 min, Cloud Scheduler → Pub/Sub) incremental reads from BigQuery output tables (watermark per table) into PostgreSQL T-2 tables; `MAX_BYTES_BILLED` set per job; partition-pruned queries only (`WHERE window_start >= @watermark`).
- Event projections: ticket updates, feedback → `resolution_result` enrichments.

### 4.14 `cqrs-admin`

- Internal HTTPS API behind SSO + RBAC (`viewer`, `operator`, `approver`, `admin`), audit on every mutation.
- Resources: `error_catalog`, `safe_message_template`, `forbidden_term`, `rule_snapshot` (read), `feature_flag`, `kill_switch`, `banner`, `hitl_queue`, `pattern_promotion`, dashboards queries.

### 4.15 `model-gateway` (Neev AI Models)

Sole holder of the Neev credential (Workload Identity → Secret Manager CSI, mounted once, not fetched per call). No other service account can call the Neev host; Istio egress allow-lists that host only from this service. Non-prod overlays replace the adapter with `stub`, which returns canned enum output and increments `cqrs_neev_stub_calls_total`. A test that sees a real Neev dial fails CI.

**gRPC**

| RPC | Neev tier | When the caller may invoke it |
|---|---|---|
| `Classify(text, schema, resolutionId)` | S — small classification model | In-process classifier confidence < 0.6 |
| `Paraphrase(templateId, vars, resolutionId)` | G — smallest approved generative model | `LLM_PARAPHRASE_ENABLED=true` and the rendered template passed the forbidden-term validator |
| `Embed(texts[])` | E — 768-d embedding | Batch job only (`cqrs-knowledge` ingestion). Rejected when `caller != knowledge-batch` |

**Adapter order for `Classify` and `Paraphrase`**

1. Kill switch `llm` or channel budget exhausted → `BUDGET_EXHAUSTED`, no socket opened.
2. PII scan on the dynamic suffix. Hit → `PII_IN_PROMPT`, no socket opened.
3. Token-count the suffix with the Neev tokenizer. Above the cap → truncate on a whitespace boundary. Still above the cap after truncation → refuse locally.
4. Exact cache `neev:exact:<sha256(model|prompt_version|canonical)>`. Hit → return, record `tokens=0`.
5. Paraphrase only: semantic cache lookup against stored template vectors, cosine ≥ 0.97. Hit → return.
6. Bulkhead (max in-flight) and token-per-second smoother. If either is saturated → `BUDGET_EXHAUSTED` (caller uses the template; the customer request does not wait).
7. HTTP POST to the Neev private endpoint. Body: cached-prefix id, dynamic suffix, `maxOutputTokens`, `temperature=0`, `candidateCount=1`, JSON schema, idempotency key `resolutionId:op`. Timeout 1.0 s. **No retry on timeout** (the platform may already have billed the call).
8. On schema failure, one shorter repair call, same idempotency scope, counted in the budget. Second failure → error to caller, caller falls back to the template.
9. Forbidden-term scan on the completion. Fail → discard completion, template fallback.
10. Store exact-cache entry. Increment Prometheus counters. Do not write the prompt or the completion to a log, a table, a trace attribute or a Pub/Sub message.

**Caps (defaults, ConfigMap, lower in production if the price card changes)**

| Operation | Input | Output | Notes |
|---|---|---|---|
| Classify | 256 | 32 | Dynamic suffix only; system prompt is the cached prefix |
| Paraphrase | 200 dynamic | 120 | Prefix is the approved template instructions, cached |
| Embed | 8,000 tokens per batch request | — | Up to 64 chunks per request; skip chunk when `content_sha256` already has a vector |

**Budget counters (Redis, UTC day bucket)**

| Key | Limit default | On breach |
|---|---|---|
| `neev:inr:day:<yyyymmdd>` | Global daily INR ceiling | Shed all tiers |
| `neev:inr:day:<yyyymmdd>:<channel>` | Per-channel ceiling | Shed that channel |
| `neev:calls:day:<yyyymmdd>:<customerHash>` | 20 | Shed that customer |
| `neev:embed:inr:day:<yyyymmdd>` | Separate embedding ceiling | Pause the batch |

The INR estimate uses the price card in `neev_price_card` (input, output, cache-read, embedding, per 1,000 tokens). After the call, the estimate is corrected with `usageMetadata` from the Neev response (`promptTokenCount`, `cachedContentTokenCount`, `candidatesTokenCount`). The correction is applied to the same day bucket so the shed tracks the invoice, not the guess.

**Persistence.** No per-call row. High volume makes a row per call its own cost. The system of record for tokens is Prometheus (`cqrs_neev_tokens_total{op,tier,kind}` where `kind` is `input|output|cached|embedding`). A nightly rollup writes one row per day per op into `model_usage_daily` for FinOps, and compares it to the Neev usage export. Drift > 5 % raises `cqrs_neev_reconcile_drift_ratio`.

**Idempotency.** `neev:idem:<resolutionId>:<op>` for 10 minutes. A redelivery returns the cached structured output. The HTTP idempotency key is forwarded so a Neev-side retry storm cannot double-bill when Neev honours it; the local key covers the case where Neev does not.

### 4.16 CQR Assistant SDK (TypeScript)

- `CqrAssistant.init({ baseUrl, getToken, channel, appVersion })`
- `onFailure(event: FailureEvent)` auto-trigger hook (debounced per correlation ID); `askCqr(freeText?)`; `renderResolution(res)`; `pollResolution(id)`; `getBanner(module)`; `createTicket(resolutionId, consent)`; `getTicket(ref)`; `sendFeedback(resolutionId, helpful, text?)`.
- Correlation ID: reuse the failing request's ID from the app's HTTP layer. If it is missing, do not invent one. Show the static safe message and the complaint link (`CQRS-4001` is not sent with a synthetic id).
- Debounce `onFailure` per correlation ID for 60 s. Persist the last `resolutionId` so a process restart can poll.
- Offline: show the cached banner when present. On a payment module, after the customer has submitted and the device has no network, show the local pending string ("We are still confirming this payment. Please do not pay again."). Do not show a retry affordance.
- Render `customerMessage` as native text with the channel's accessibility traits. Do not draw it to a bitmap.
- Every render includes the complaint action, including kill-switch and degraded responses.

---

## 5. API specifications

### 5.1 Query plane (`/v1/cqrs/q/**`)

#### `POST /v1/cqrs/q/resolve`

Request

```json
{
  "channel": "MB",
  "correlationId": "7c1e9a6e-4d1c-4a9f-9a1e-0b6c3f9d2a11",
  "transactionId": "TXN20261022093012",
  "module": "NEFT",
  "errorCode": "FT-009",
  "errorMessage": "Something went wrong",
  "freeText": null,
  "occurredAt": "2026-10-22T09:30:12Z",
  "device": { "class": "android", "osVersion": "14", "appVersion": "12.4.1", "network": "wifi" },
  "trigger": "AUTO_FAILURE",
  "forceSupport": false,
  "locale": "en-IN"
}
```

Response `200`

```json
{
  "resolutionId": "01JB0K2S7W5X8QZ4R3N6M9P1T2",
  "status": "COMPLETED",
  "category": "FUNCTIONAL_ERROR",
  "customerMessage": "Your payment could not be processed due to insufficient balance.",
  "nextBestAction": "ADD_FUNDS",
  "steps": ["Add funds to your account", "Retry the payment"],
  "moneyMovement": "NOT_DEBITED",
  "retry": { "shouldRetry": true, "retryAfterSeconds": 0 },
  "estimatedResolutionMinutes": null,
  "ticket": null,
  "ui": { "deepLink": "app://accounts/add-funds", "showBanner": false },
  "feedbackToken": "fb_…"
}
```

Response `202` (async) `{ "resolutionId": "...", "status": "PENDING", "customerMessage": "We're checking this for you. This may take a moment.", "pollAfterSeconds": 3 }`

Response with ticket: `"ticket": { "status": "CREATED", "crmReference": "CRM123456", "snowReference": "INC789101", "message": "We have created a ticket for your issue. We will keep you updated." }` (or `"status": "PROVISIONAL", "provisionalReference": "CQR-01JB…"`).

#### `GET /v1/cqrs/q/resolutions/{resolutionId}` → same body as above; `404` if not owner.

#### `GET /v1/cqrs/q/status-banner?module=UPI` → `{ "active": true, "scope": "MODULE", "message": "Incident ongoing — we are working on it. Please try after some time.", "since": "...", "expectedResolutionMinutes": 45 }`

#### `GET /v1/cqrs/q/tickets/{reference}` → `{ "crmReference", "snowReference", "status": "OPEN|IN_PROGRESS|RESOLVED|CLOSED", "lastUpdate", "customerMessage", "complaintOpenedAt", "tatDueAt" }`

`customerMessage` on both the resolution and the ticket is the frozen sentence. It is not re-rendered from the current template.

### 5.2 Command plane (`/v1/cqrs/c/**`) — `Idempotency-Key` required

#### `POST /v1/cqrs/c/tickets` — customer-initiated ticket (e.g., after functional guidance did not help, or "Raise a complaint")

```json
{ "resolutionId": "01JB…", "consent": { "given": true, "version": "v3", "at": "2026-10-22T09:31:00Z" }, "note": "<masked free text>" }
```

→ `202 { "ticket": { "status": "PROVISIONAL", "provisionalReference": "CQR-…" } }`

#### `POST /v1/cqrs/c/feedback` → `{ "resolutionId", "helpful": false, "reason": "NOT_CLEAR|NOT_RESOLVED|WRONG|OTHER", "text": "<masked>" }` → `202`

#### `POST /v1/cqrs/c/webhooks/crm`, `POST /v1/cqrs/c/webhooks/snow` — HMAC-signed status callbacks (internal network only).

### 5.3 Drishti Safe API (consumed by CQRS)

| Endpoint | Purpose | SLA |
|---|---|---|
| `POST /api/drishti/safe-rules/resolve` | Trigger-gated sanitised RCA for `{correlationId, errorCode, transactionId, module, channel, timestamp, metadata}` | P95 ≤ 2.5 s sync; `202` + `rcaRef` if longer |
| `GET /cqr/safe-rca?correlationId=X` | Fetch cached/async Safe RCA Object | P95 ≤ 100 ms |
| `GET /api/drishti/safe-export/kb?since=` | Paged sanitised runbook/KB chunks for `cqrs-knowledge` | batch |
| `POST /api/drishti/safe-events` (Drishti → CQRS, Pub/Sub preferred) | `drishti.rca.sanitized.v1` trending safe RCAs, outage flags | async |

Safe RCA Object schema (JSON Schema excerpt)

```json
{
  "type": "object",
  "required": ["category", "safeReasonCode", "customerMessage", "shouldRetry", "ticketRequired", "severity", "sanitizerVersion"],
  "additionalProperties": false,
  "properties": {
    "category": { "enum": ["FUNCTIONAL_ERROR", "KNOWN_TECHNICAL", "SYSTEM_UNSTABLE", "SYSTEM_UNAVAILABLE", "UNKNOWN_TECHNICAL"] },
    "safeReasonCode": { "type": "string", "pattern": "^[A-Z_]{3,48}$" },
    "customerMessage": { "type": "string", "maxLength": 240 },
    "retryAdvice": { "type": "string", "maxLength": 160 },
    "shouldRetry": { "type": "boolean" },
    "retryAfterSeconds": { "type": "integer", "minimum": 0, "maximum": 86400 },
    "ticketRequired": { "type": "boolean" },
    "severity": { "enum": ["NORMAL", "HIGH"] },
    "impactLevel": { "enum": ["LOW", "MEDIUM", "HIGH"] },
    "estimatedRecoveryMinutes": { "type": "integer", "minimum": 0 },
    "ticketPayload": { "type": "object", "properties": { "crm": { "type": "object" }, "snow": { "type": "object" } }, "additionalProperties": false },
    "rcaRef": { "type": "string", "maxLength": 64 },
    "sanitizerVersion": { "type": "string" },
    "cacheable": { "type": "boolean" },
    "ttlSeconds": { "type": "integer", "minimum": 0, "maximum": 3600 }
  }
}
```

`additionalProperties: false` is the structural guarantee that no raw-log field can be added without a contract change.

### 5.4 Business rules (internal)

`POST /internal/v1/rules/evaluate` `{customerToken, module, errorCode, amount, txnId}` → `{applies, ruleId, safeReasonCode, params, snapshotId}`.

### 5.5 Admin API (internal, SSO + RBAC)

`GET/PUT /admin/v1/catalog/{errorCode}`, `GET/POST/PUT /admin/v1/templates`, `POST /admin/v1/templates/{id}/approve`, `GET/PUT /admin/v1/forbidden-terms`, `GET/PUT /admin/v1/flags`, `POST /admin/v1/kill-switch`, `GET/PUT /admin/v1/banner`, `GET /admin/v1/hitl`, `POST /admin/v1/hitl/{id}/approve|reject`, `POST /admin/v1/promotions/{id}/approve`, `GET /admin/v1/metrics/*`.

`GET /internal/v1/cqrs/statements/{crmReference}` — SSO role `agent` or `approver`. Returns `{customerMessage, locale, shownAt, templateId, templateVersion, category, ticketStatus, complaintOpenedAt, tatDueAt, correlationId}`. Does not return `decision_trace`, RCA text, or service names. Audited.

`POST /internal/v1/cqrs/erasure` — called only by the bank erasure workflow, role `erasure`. Body `{customerHash, requestId}`. Tokenises direct identifiers. Skips rows with `legal_hold=true`. Does not delete the frozen sentence inside the 180-day CERT-In window.

### 5.6 Error codes

| Code | HTTP | Meaning |
|---|---|---|
| CQRS-4001 | 400 | Missing/invalid correlation ID |
| CQRS-4002 | 400 | Schema validation failed |
| CQRS-4010 | 401 | Invalid/expired token |
| CQRS-4011 | 401 | Device binding mismatch |
| CQRS-4031 | 403 | Fraud guard challenge (step-up required) |
| CQRS-4032 | 403 | Not owner of resource |
| CQRS-4040 | 404 | Resolution/ticket not found |
| CQRS-4090 | 409 | Idempotency key reuse with different payload |
| CQRS-4290 | 429 | Rate limit exceeded |
| CQRS-5030 | 503 | Kill switch active / dependency unavailable (safe generic message returned in body) |

---

## 6. Data model

### 6.1 Entity-relationship overview

```mermaid
erDiagram
    RESOLUTION_REQUEST ||--o| RESOLUTION_RESULT : produces
    RESOLUTION_RESULT ||--o{ TICKET : "may create"
    RESOLUTION_RESULT ||--o{ FEEDBACK : receives
    RESOLUTION_RESULT }o--|| SAFE_MESSAGE_TEMPLATE : uses
    RESOLUTION_RESULT }o--o| RCA_CACHE : references
    TICKET ||--o{ TICKET_EVENT : has
    TICKET }o--o| INCIDENT_PARENT : "linked to"
    ERROR_CATALOG ||--o{ SAFE_MESSAGE_TEMPLATE : maps
    FINGERPRINT_SUMMARY ||--o{ RESOLUTION_RESULT : classifies
    PATTERN_PROMOTION }o--|| FINGERPRINT_SUMMARY : promotes
    HITL_ITEM }o--o| TICKET : verifies
    AUDIT_EVENT }o--|| RESOLUTION_REQUEST : traces

    RESOLUTION_REQUEST {
        ulid resolution_id PK
        text correlation_id
        text customer_hash
        text channel
        text module
        text error_code
        text free_text_masked
        timestamptz occurred_at
        text status
        timestamptz created_at
    }
    RESOLUTION_RESULT {
        ulid resolution_id PK
        text category
        text safe_reason_code
        text issue_type
        bool known
        text fingerprint
        text template_id
        bool ticket_required
        text severity
        bool rca_ran
        text rca_ref
        jsonb decision_trace
        bool degraded
        real confidence
        int latency_ms
        timestamptz completed_at
    }
    TICKET {
        ulid ticket_id PK
        ulid resolution_id FK
        text correlation_id
        text crm_reference
        text snow_reference
        text provisional_reference
        text status
        text category
        text impact
        text safe_summary
        bool consent_given
        timestamptz created_at
    }
```

### 6.2 PostgreSQL DDL (key tables)

```sql
CREATE TABLE resolution_request (
  resolution_id      TEXT PRIMARY KEY,                 -- ULID
  correlation_id     TEXT NOT NULL,
  customer_hash      TEXT NOT NULL,                    -- HMAC(customer token)
  channel            TEXT NOT NULL CHECK (channel IN ('MB','NB')),
  module             TEXT NOT NULL,
  error_code         TEXT,
  error_message_masked TEXT,
  free_text_masked   TEXT,
  trigger            TEXT NOT NULL CHECK (trigger IN ('AUTO_FAILURE','ASK_CQR','COMPLAINT')),
  force_support      BOOLEAN NOT NULL DEFAULT FALSE,
  device             JSONB,
  locale             TEXT NOT NULL DEFAULT 'en-IN',
  occurred_at        TIMESTAMPTZ NOT NULL,
  status             TEXT NOT NULL CHECK (status IN ('RECEIVED','CLASSIFIED','RESOLVING','PENDING_ASYNC','COMPLETED','FAILED_SAFE')),
  created_at         TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);
CREATE INDEX ON resolution_request (correlation_id);
CREATE INDEX ON resolution_request (customer_hash, created_at DESC);

CREATE TABLE resolution_result (
  resolution_id      TEXT PRIMARY KEY REFERENCES resolution_request(resolution_id),
  issue_type         TEXT NOT NULL,
  category           TEXT NOT NULL,
  safe_reason_code   TEXT NOT NULL,
  known              BOOLEAN NOT NULL,
  fingerprint        TEXT,
  template_id        TEXT NOT NULL,
  template_version   INT NOT NULL,
  advice_locale      TEXT NOT NULL,
  customer_message   TEXT NOT NULL,                  -- frozen at show-time (DD-18)
  advice_shown_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  money_movement     TEXT NOT NULL CHECK (money_movement IN ('NOT_A_PAYMENT','NOT_DEBITED','SUCCEEDED','REVERSED','PENDING_UNKNOWN')),
  next_best_action   TEXT NOT NULL CHECK (next_best_action IN ('NONE','ADD_FUNDS','CHECK_STATUS','VIEW_RECEIPT','RETRY_LATER','CONTACT_US','WAIT')),
  should_retry       BOOLEAN NOT NULL,
  retry_after_sec    INT,
  ticket_required    BOOLEAN NOT NULL,
  severity           TEXT NOT NULL,
  rca_ran            BOOLEAN NOT NULL,
  rca_ref            TEXT,
  rca_decision       JSONB NOT NULL,                  -- {run, reasons[], suppressedBy[]}
  rules_snapshot_id  TEXT,
  decision_trace     JSONB NOT NULL,                  -- steps, tools, sources, versions (no internal text)
  degraded           BOOLEAN NOT NULL DEFAULT FALSE,
  confidence         REAL,
  latency_ms         INT,
  completed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
  legal_hold         BOOLEAN NOT NULL DEFAULT FALSE,
  CONSTRAINT retry_requires_safe_money_state CHECK (
    should_retry = FALSE OR money_movement IN ('NOT_DEBITED', 'NOT_A_PAYMENT')
  )
);
CREATE FUNCTION cqrs_freeze_advice() RETURNS trigger AS $$
BEGIN
  IF NEW.customer_message IS DISTINCT FROM OLD.customer_message
     OR NEW.template_id IS DISTINCT FROM OLD.template_id
     OR NEW.template_version IS DISTINCT FROM OLD.template_version
     OR NEW.advice_locale IS DISTINCT FROM OLD.advice_locale THEN
    RAISE EXCEPTION 'advice is frozen';
  END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql;
CREATE TRIGGER resolution_result_freeze
  BEFORE UPDATE ON resolution_result
  FOR EACH ROW EXECUTE FUNCTION cqrs_freeze_advice();

CREATE TABLE error_catalog (
  error_code        TEXT NOT NULL,
  module            TEXT NOT NULL,
  channel           TEXT NOT NULL DEFAULT 'ALL',
  issue_type        TEXT NOT NULL CHECK (issue_type IN ('FUNCTIONAL','TECHNICAL','UNKNOWN')),
  safe_reason_code  TEXT,
  default_template  TEXT,
  user_mistake      BOOLEAN NOT NULL DEFAULT FALSE,     -- suppressor
  version           INT NOT NULL,
  active            BOOLEAN NOT NULL DEFAULT TRUE,
  PRIMARY KEY (error_code, module, channel, version)
);

CREATE TABLE safe_message_template (
  template_id       TEXT NOT NULL,
  version           INT NOT NULL,
  locale            TEXT NOT NULL,
  category          TEXT NOT NULL,
  safe_reason_code  TEXT NOT NULL,
  customer_message  TEXT NOT NULL,
  retry_advice      TEXT,
  steps             JSONB,
  next_best_action  TEXT NOT NULL,
  deep_link         TEXT,
  approved_by       TEXT,
  approved_at       TIMESTAMPTZ,
  active            BOOLEAN NOT NULL DEFAULT FALSE,
  PRIMARY KEY (template_id, version, locale)
);

CREATE TABLE forbidden_term (
  id          BIGSERIAL PRIMARY KEY,
  kind        TEXT NOT NULL CHECK (kind IN ('LITERAL','REGEX','SERVICE_NAME','NAMESPACE','HOST')),
  pattern     TEXT NOT NULL,
  source      TEXT NOT NULL,          -- MANUAL | SERVICE_REGISTRY | K8S_SYNC
  version     INT NOT NULL,
  active      BOOLEAN NOT NULL DEFAULT TRUE
);

-- T-2 read models (projected from BigQuery output tables every 15 minutes)
CREATE TABLE fingerprint_summary (
  fingerprint        TEXT PRIMARY KEY,
  module             TEXT NOT NULL,
  error_code         TEXT,
  known              BOOLEAN NOT NULL DEFAULT FALSE,
  safe_reason_code   TEXT,
  template_id        TEXT,
  count_1h           INT NOT NULL DEFAULT 0,
  count_24h          INT NOT NULL DEFAULT 0,
  first_seen         TIMESTAMPTZ,
  last_seen          TIMESTAMPTZ,
  resolution_success_rate REAL,
  updated_at         TIMESTAMPTZ NOT NULL
);
CREATE TABLE error_summary (
  window_start   TIMESTAMPTZ NOT NULL,
  module         TEXT NOT NULL,
  error_code     TEXT NOT NULL,
  fingerprint    TEXT,
  failure_count  INT NOT NULL,
  customer_count INT NOT NULL,
  PRIMARY KEY (window_start, module, error_code, fingerprint)
);
CREATE TABLE module_failure_rollup (
  window_start  TIMESTAMPTZ NOT NULL, module TEXT NOT NULL, channel TEXT NOT NULL,
  failure_rate  REAL NOT NULL, p95_latency_ms INT, anomaly BOOLEAN NOT NULL DEFAULT FALSE,
  PRIMARY KEY (window_start, module, channel)
);
CREATE TABLE partner_bank_status (
  partner_code   TEXT NOT NULL, window_start TIMESTAMPTZ NOT NULL,
  status         TEXT NOT NULL CHECK (status IN ('HEALTHY','DEGRADED','DOWN')),
  success_rate   REAL, p95_latency_ms INT, sla_breached BOOLEAN NOT NULL DEFAULT FALSE,
  PRIMARY KEY (partner_code, window_start)
);
CREATE TABLE service_health_summary (           -- sanitised: service_class, never service names
  service_class  TEXT NOT NULL, window_start TIMESTAMPTZ NOT NULL,
  status         TEXT NOT NULL CHECK (status IN ('HEALTHY','DEGRADED','UNHEALTHY')),
  reason_class   TEXT,                           -- ROLLOUT | CAPACITY | DEPENDENCY | UNKNOWN
  PRIMARY KEY (service_class, window_start)
);
CREATE TABLE kubernetes_status (                -- sanitised flags only
  module         TEXT NOT NULL, window_start TIMESTAMPTZ NOT NULL,
  healthy        BOOLEAN NOT NULL, degraded_reason_class TEXT,
  PRIMARY KEY (module, window_start)
);
CREATE TABLE correlation_lookup (
  correlation_id TEXT PRIMARY KEY, module TEXT, failure_count INT NOT NULL,
  unstable_flow  BOOLEAN NOT NULL DEFAULT FALSE, last_seen TIMESTAMPTZ NOT NULL
);

CREATE TABLE rca_cache (
  cache_key        TEXT PRIMARY KEY,            -- fp:<fingerprint> | cid:<correlationId>
  safe_rca         JSONB NOT NULL,
  sanitizer_version TEXT NOT NULL,
  expires_at       TIMESTAMPTZ NOT NULL
);

CREATE TABLE ticket (
  ticket_id             TEXT PRIMARY KEY,
  resolution_id         TEXT NOT NULL REFERENCES resolution_request(resolution_id),
  correlation_id        TEXT NOT NULL,
  customer_hash         TEXT NOT NULL,
  fingerprint           TEXT,
  provisional_reference TEXT UNIQUE,
  crm_reference         TEXT UNIQUE,
  snow_reference        TEXT,
  parent_incident_ref   TEXT,
  status                TEXT NOT NULL CHECK (status IN ('PENDING_VERIFICATION','QUEUED','CREATING','CREATED','UPDATE_PENDING','RESOLVED','CLOSED','FAILED','DEDUPED')),
  category              TEXT NOT NULL,
  impact                TEXT NOT NULL,
  safe_summary          TEXT NOT NULL,
  consent_given         BOOLEAN NOT NULL,
  consent_version       TEXT,
  complaint_opened_at   TIMESTAMPTZ,                  -- set once, on Raise a complaint
  tat_due_at            TIMESTAMPTZ,                  -- complaint_opened_at + GRIEVANCE_TAT
  idempotency_key       TEXT UNIQUE,
  created_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ticket_dedup ON ticket (customer_hash, fingerprint, date_trunc('hour', created_at))
  WHERE status NOT IN ('FAILED','DEDUPED');
CREATE TABLE ticket_event (
  id BIGSERIAL PRIMARY KEY, ticket_id TEXT NOT NULL REFERENCES ticket(ticket_id),
  source TEXT NOT NULL, event_type TEXT NOT NULL, payload_safe JSONB, at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE incident_parent (
  incident_ref TEXT PRIMARY KEY, scope TEXT NOT NULL, module TEXT, active BOOLEAN NOT NULL,
  banner_message TEXT, started_at TIMESTAMPTZ NOT NULL, expected_resolution_min INT, ended_at TIMESTAMPTZ
);

CREATE TABLE outbox (
  id BIGSERIAL PRIMARY KEY, aggregate_id TEXT NOT NULL, topic TEXT NOT NULL,
  payload JSONB NOT NULL, created_at TIMESTAMPTZ NOT NULL DEFAULT now(), published_at TIMESTAMPTZ
);
CREATE INDEX ON outbox (published_at) WHERE published_at IS NULL;

CREATE TABLE feedback (
  id BIGSERIAL PRIMARY KEY, resolution_id TEXT NOT NULL REFERENCES resolution_request(resolution_id),
  helpful BOOLEAN NOT NULL, reason TEXT, text_masked TEXT, created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE hitl_item (
  id TEXT PRIMARY KEY, kind TEXT NOT NULL CHECK (kind IN ('TICKET','TEMPLATE','PROMOTION','BANNER')),
  ref_id TEXT NOT NULL, status TEXT NOT NULL, sla_due_at TIMESTAMPTZ NOT NULL,
  decided_by TEXT, decided_at TIMESTAMPTZ, note TEXT, created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE pattern_promotion (
  id TEXT PRIMARY KEY, fingerprint TEXT NOT NULL, proposed_reason_code TEXT NOT NULL,
  proposed_template TEXT NOT NULL, evidence JSONB NOT NULL, status TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE idempotency (
  key TEXT PRIMARY KEY, request_hash TEXT NOT NULL, response JSONB, expires_at TIMESTAMPTZ NOT NULL
);
CREATE TABLE audit_event (
  id BIGSERIAL PRIMARY KEY, at TIMESTAMPTZ NOT NULL DEFAULT now(), correlation_id TEXT, resolution_id TEXT,
  actor TEXT NOT NULL, action TEXT NOT NULL, resource TEXT, before_safe JSONB, after_safe JSONB,
  versions JSONB  -- {catalog, template, prompt, model, sanitizer, rules_snapshot}
) PARTITION BY RANGE (at);

-- Neev cost (aggregates only; never prompt or completion text)
CREATE TABLE prompt (
  prompt_id TEXT NOT NULL, version INT NOT NULL, op TEXT NOT NULL CHECK (op IN ('CLASSIFY','PARAPHRASE','EMBED')),
  body_hash TEXT NOT NULL, cached_prefix_id TEXT, approved BOOLEAN NOT NULL DEFAULT false,
  max_input_tokens INT NOT NULL, max_output_tokens INT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(), PRIMARY KEY (prompt_id, version)
);
CREATE TABLE neev_price_card (
  effective_from DATE PRIMARY KEY,
  inr_per_1k_input_s NUMERIC(12,6) NOT NULL, inr_per_1k_output_s NUMERIC(12,6) NOT NULL,
  inr_per_1k_input_g NUMERIC(12,6) NOT NULL, inr_per_1k_output_g NUMERIC(12,6) NOT NULL,
  inr_per_1k_cache_read NUMERIC(12,6) NOT NULL, inr_per_1k_embed NUMERIC(12,6) NOT NULL
);
CREATE TABLE model_usage_daily (
  day DATE NOT NULL, channel TEXT NOT NULL, op TEXT NOT NULL, tier TEXT NOT NULL,
  calls BIGINT NOT NULL, cache_hits BIGINT NOT NULL,
  tokens_input BIGINT NOT NULL, tokens_output BIGINT NOT NULL, tokens_cached BIGINT NOT NULL,
  inr_estimated NUMERIC(14,2) NOT NULL, inr_neev_export NUMERIC(14,2),
  PRIMARY KEY (day, channel, op, tier)
);

-- Knowledge (pgvector)
CREATE EXTENSION IF NOT EXISTS vector;
CREATE TABLE kb_chunk (
  chunk_id TEXT PRIMARY KEY, source TEXT NOT NULL, module TEXT, title TEXT, text_safe TEXT NOT NULL,
  content_sha256 TEXT NOT NULL UNIQUE,             -- skip Neev Embed when unchanged
  sanitized_by_version TEXT NOT NULL CHECK (sanitized_by_version <> ''),
  embedding vector(768) NOT NULL, created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON kb_chunk USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 200);
CREATE TABLE safe_pattern (
  pattern_id TEXT PRIMARY KEY, kind TEXT NOT NULL CHECK (kind IN ('SAFE_REASON','FUNCTIONAL_PATTERN','ERROR_MAPPING','RETRY_RULE','ADVICE')),
  module TEXT, safe_reason_code TEXT, text_safe TEXT NOT NULL,
  sanitized_by_version TEXT NOT NULL CHECK (sanitized_by_version <> ''),
  embedding vector(768) NOT NULL, stats JSONB, updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON safe_pattern USING hnsw (embedding vector_cosine_ops);
```

### 6.3 Redis key design

| Key | Type | TTL | Purpose |
|---|---|---|---|
| `rl:cust:<hash>` / `rl:dev:<hash>` / `rl:mod:<hash>:<module>` | token bucket (Lua) | 60 s | Rate limits |
| `dedup:<sha256(cust|cid|code)>` | string | 60 s | Intake dedup |
| `cache:res:<sha256>` | JSON | 600 s | Cached customer response (F7 at request level) |
| `freq:fp:<fingerprint>` | sorted set of timestamps (ms) | 600 s | Sliding window for C3 (`ZADD`, `ZREMRANGEBYSCORE`, `ZCARD`) |
| `freq:cid:<correlationId>` | counter | 600 s | C6 repeated failures in one transaction |
| `rca:fp:<fingerprint>` / `rca:cid:<cid>` | JSON | from `ttlSeconds` (default 900 s) | Safe RCA cache (F7) |
| `health:<module>` / `partner:<code>` | JSON | 60 s | Read-through of health tables |
| `banner:global` / `banner:<module>` | JSON | until cleared | Outage banner |
| `rules:snap:<id>` | JSON | 300 s | Rules snapshot |
| `flags` | hash | 30 s | Feature flags / kill switch |
| `idem:<key>` | JSON | 24 h | Idempotency (mirror of table for fast path) |
| `neev:exact:<sha256>` | JSON (structured output only, no prompt) | 24 h classify / 7 d paraphrase | Exact Neev response cache |
| `neev:idem:<resolutionId>:<op>` | JSON | 10 min | Stop a redelivery calling Neev again |
| `neev:inr:day:<yyyymmdd>` | string (paise) | 48 h | Global daily Neev spend |
| `neev:inr:day:<yyyymmdd>:<channel>` | string (paise) | 48 h | Per-channel daily Neev spend |
| `neev:calls:day:<yyyymmdd>:<customerHash>` | counter | 48 h | Per-customer daily Neev call cap |
| `neev:embed:inr:day:<yyyymmdd>` | string (paise) | 48 h | Embedding batch ceiling |

### 6.4 BigQuery `cqrs_summary` output tables (produced by the Drishti/Dataflow pre-aggregation pipeline, read by projections)

| Table | Partition / cluster | Columns (abridged) |
|---|---|---|
| `error_summary` | partition `window_start` (day), cluster `module, error_code, fingerprint` | window_start, module, channel, error_code, fingerprint, failure_count, customer_count |
| `error_fingerprint` | partition `last_seen` (day), cluster `fingerprint` | fingerprint, module, error_code, internal_category (Drishti only column, not projected), known, safe_reason_code, first_seen, last_seen |
| `module_failure_rollup` | partition `window_start`, cluster `module, channel` | failure_rate, p95_latency_ms, anomaly |
| `partner_bank_status` | partition `window_start`, cluster `partner_code` | status, success_rate, p95_latency_ms, sla_breached |
| `service_health_summary` | partition `window_start`, cluster `service_class` | status, reason_class |
| `correlation_lookup` | partition `last_seen`, cluster `correlation_id` | failure_count, unstable_flow |

Projection queries always filter on the partition column and set `maximum_bytes_billed` (e.g., 2 GB per job).

### 6.5 Data retention jobs

Partition drop: `resolution_request`/`audit_event` monthly partitions beyond policy (90 d / 180 d online) → export to Cloud Storage (CMEK) before drop. `rca_cache` and `idempotency` purged by `expires_at` hourly. `model_usage_daily` retained 400 days (aggregates only, small). Redis Neev keys expire by TTL; they are not persisted to Postgres.

---

## 7. Event model (Pub/Sub)

| Topic | Schema (JSON, versioned in `api/events`) | Ordering key | Consumers |
|---|---|---|---|
| `cqrs.resolution.requested.v1` | `{resolutionId, correlationId, channel, module, errorCode, trigger, at}` | `resolutionId` | learning, analytics |
| `cqrs.resolution.completed.v1` | `{resolutionId, correlationId, category, safeReasonCode, known, fingerprint, templateId, ticketRequired, rcaRan, degraded, latencyMs, at}` | `resolutionId` | learning, projections, analytics |
| `cqrs.ticket.requested.v1` | `{resolutionId, correlationId, customerHash, fingerprint, category, impact, severity, safeSummary, consent, ticketPayload{crm,snow}, idempotencyKey}` | `correlationId` | ticket workers |
| `cqrs.ticket.updated.v1` | `{ticketId, crmReference, snowReference, status, at}` | `ticketId` | notifications, projections, learning |
| `cqrs.feedback.received.v1` | `{resolutionId, helpful, reason, at}` | `resolutionId` | learning |
| `cqrs.notification.requested.v1` | `{customerHash, channel, kind, resolutionId|ticketId, locale, incidentId?}` | `customerHash` | in-app / push only. SMS is not a consumer. Collapse to one push per customer per `incidentId` |
| `cqrs.banner.changed.v1` | `{scope, module, active, message, expectedResolutionMinutes, at}` | `scope` | gateway, SDK config |
| `cqrs.rca.async.v1` | `{resolutionId, correlationId, errorCode, transactionId, module}` | `resolutionId` | resolution async workers |
| `drishti.rca.sanitized.v1` | Safe RCA Object + `{fingerprint, module, trending}` | `fingerprint` | cache warmers |
| `cqrs.audit.v1` | audit_event shape | `correlationId` | audit sink → BigQuery/GCS |

Dead-letter topics `*.dlq` with alerting at depth > 100 or age > 10 min. Exactly-once is not assumed; all consumers are idempotent.

---

## 8. Sequence diagrams

Participants use the HLD §9.4 names. An arrow from `cqrs-agent` to a tool service is an MCP call to `cqrs-mcp`, which then makes the gRPC call. The diagrams omit that hop where it would only repeat.

### 8.1 Case A — functional failure (no RCA, no logs)

```mermaid
sequenceDiagram
    autonumber
    participant SDK as MB/NB SDK
    participant GW as cqrs-api
    participant IN as cqrs-orchestrator
    participant IT as cqrs-intent
    participant RU as cqrs-rules
    participant RS as cqrs-agent
    participant EX as cqrs-guidance
    SDK->>GW: POST /v1/cqrs/q/resolve (UPI, errorCode U30, correlationId)
    GW->>GW: JWT, device binding, mask, rate limit, fraud guard
    GW->>IN: Resolve(req)
    IN->>IN: dedup + cache check (miss)
    IN->>IT: Classify(req)
    IT->>IT: catalogue: U30 → FUNCTIONAL / INSUFFICIENT_BALANCE
    IT->>RU: Evaluate(rules)
    RU-->>IT: applies=true ruleId=BAL-01 snapshot=s-124
    IT-->>IN: IntentDecision(FUNCTIONAL, known, conf 0.98)
    IN->>RS: Decide(intent)
    RS->>RS: plan FUNCTIONAL → business_rule_engine → propose_customer_resolution
    RS-->>IN: Decision(FUNCTIONAL_ERROR, ADD_FUNDS, no ticket)
    IN->>EX: Compose(decision, en-IN, MB)
    EX->>EX: template T-BAL-01 v3 → validator OK
    EX-->>IN: CustomerResponse
    IN->>IN: persist result, outbox(completed), cache
    IN-->>GW: 200
    GW-->>SDK: "Your balance is insufficient for this transaction." + deep link
```

### 8.2 Case C/D — unknown technical with sanitised RCA and ticket

```mermaid
sequenceDiagram
    autonumber
    participant SDK as MB/NB SDK
    participant IN as cqrs-orchestrator
    participant IT as cqrs-intent
    participant RS as cqrs-agent
    participant GT as rca-gate
    participant RD as Redis
    participant SA as drishti-safe-api
    participant DR as Drishti RCA engine
    participant EX as cqrs-guidance
    participant PS as Pub/Sub
    participant TK as cqrs-ticket
    participant CRM as CRM
    participant SN as ServiceNow
    SDK->>IN: resolve (NEFT, FT-009, correlationId)
    IN->>IT: Classify
    IT-->>IN: TECHNICAL, unknown fingerprint fp-9a1
    IN->>RS: Decide
    RS->>GT: evaluate_rca_triggers(fp-9a1, module, cid)
    GT->>RD: ZADD/ZCARD freq:fp:fp-9a1 (window 120 s)
    RD-->>GT: count=7
    GT->>RD: GET health:NEFT, partner:PB-12
    RD-->>GT: NEFT degraded, PB-12 DEGRADED
    GT-->>RS: run=true severity=HIGH reasons=[C1,C2,C3,C4,C5]
    RS->>RD: GET rca:fp:fp-9a1 (miss)
    RS->>SA: POST /api/drishti/safe-rules/resolve
    SA->>DR: internal RCA (BigQuery, Cloud Logging, K8s, runbooks)
    DR-->>SA: internal RCA (DOWNSTREAM_DEPENDENCY, impacted service, trace)
    SA->>SA: sanitize 11 stages → schema + forbidden-term validation
    SA-->>RS: SafeRCA {SYSTEM_UNSTABLE, PARTNER_BANK_UNAVAILABLE, ticketRequired, HIGH}
    RS->>RD: SET rca:fp:fp-9a1 TTL 900
    RS-->>IN: Decision(ticketRequired=true, severity HIGH)
    IN->>EX: Compose
    EX-->>IN: "We are facing delays in processing transactions…" + provisional ticket text
    IN->>IN: persist result + outbox(ticket.requested) in one tx
    IN-->>SDK: 200 (ticket PROVISIONAL CQR-01JB…)
    IN->>PS: publish cqrs.ticket.requested.v1
    PS->>TK: deliver
    TK->>TK: dedup, parent-incident check, HITL rule (impact HIGH → verify)
    TK->>TK: HITL approved (or SLA auto)
    TK->>CRM: create case (safe summary, correlationId)
    CRM-->>TK: CRM123456
    TK->>SN: create incident (safe RCA, impact, CRM ref, rcaRef)
    SN-->>TK: INC789101
    TK->>PS: cqrs.ticket.updated.v1 + notification.requested
    PS-->>SDK: push "We have created a ticket… Reference ID: CRM123456"
```

### 8.3 Async RCA path

```mermaid
sequenceDiagram
    autonumber
    participant SDK as MB/NB SDK
    participant IN as cqrs-orchestrator
    participant RS as cqrs-agent
    participant SA as drishti-safe-api
    participant PS as Pub/Sub
    participant W as resolution async worker
    SDK->>IN: resolve
    IN->>RS: Decide (budget 6 s)
    RS->>SA: resolve (timeout 2.5 s)
    SA-->>RS: 202 rcaRef=r-77 (still running)
    RS-->>IN: Decision(PENDING, provisional safe message)
    IN-->>SDK: 202 {resolutionId, pollAfterSeconds 3}
    IN->>PS: cqrs.rca.async.v1
    PS->>W: deliver
    loop until result or 30 s
        W->>SA: GET /cqr/safe-rca?correlationId=X
    end
    SA-->>W: SafeRCA
    W->>W: finish decision, compose, persist, outbox
    W->>PS: notification.requested
    SDK->>IN: GET /v1/cqrs/q/resolutions/{id}
    IN-->>SDK: 200 COMPLETED
```

### 8.4 System-wide outage / banner

```mermaid
sequenceDiagram
    autonumber
    participant PJ as projections / outage detector
    participant AD as cqrs-admin (HITL)
    participant RD as Redis
    participant GW as cqrs-api
    participant TK as cqrs-ticket
    participant SN as ServiceNow
    participant SDK as MB/NB SDK
    PJ->>PJ: module_failure_rollup anomaly across modules (threshold)
    PJ->>AD: propose banner (scope GLOBAL/MODULE)
    AD->>AD: operator confirms (or auto after N minutes)
    AD->>RD: SET banner:<scope>
    AD->>TK: create parent incident (critical)
    TK->>SN: create incident P1
    SN-->>TK: INC-parent
    SDK->>GW: resolve (failure in affected module)
    GW->>RD: GET banner
    GW-->>SDK: banner response (no downstream call, no new ticket)
    SDK->>GW: POST /v1/cqrs/c/tickets (customer insists)
    GW->>TK: ticket.requested
    TK->>TK: link CRM case to INC-parent, no new SNOW incident
```

### 8.5 Feedback and pattern promotion

```mermaid
sequenceDiagram
    autonumber
    participant SDK as MB/NB SDK
    participant GW as cqrs-api
    participant PS as Pub/Sub
    participant LN as cqrs-learning
    participant AD as cqrs-admin (HITL)
    participant DB as PostgreSQL
    SDK->>GW: POST /v1/cqrs/c/feedback {helpful:true}
    GW->>PS: cqrs.feedback.received.v1
    PS->>LN: deliver
    LN->>DB: update fingerprint_stats, template_stats
    LN->>LN: promotion rule met for fp-9a1
    LN->>DB: insert pattern_promotion PROPOSED + hitl_item
    AD->>DB: approve → fingerprint_summary.known=true, safe_reason_code, template
    AD->>PS: cqrs.catalog.changed (cache invalidation)
```

---

## 9. State machines

### 9.1 Resolution request lifecycle

```mermaid
stateDiagram-v2
    [*] --> RECEIVED
    RECEIVED --> CLASSIFIED: intent decided
    CLASSIFIED --> RESOLVING: plan selected
    RESOLVING --> COMPLETED: decision + response within budget
    RESOLVING --> PENDING_ASYNC: budget exceeded (RCA async)
    PENDING_ASYNC --> COMPLETED: async result composed
    PENDING_ASYNC --> FAILED_SAFE: async budget exceeded → generic safe message
    RESOLVING --> FAILED_SAFE: dependency failure → generic safe message
    COMPLETED --> [*]
    FAILED_SAFE --> [*]
```

### 9.2 Ticket lifecycle

```mermaid
stateDiagram-v2
    [*] --> QUEUED: ticket.requested
    QUEUED --> DEDUPED: open ticket exists / parent incident link only
    QUEUED --> PENDING_VERIFICATION: HITL rule
    PENDING_VERIFICATION --> QUEUED: approved
    PENDING_VERIFICATION --> DEDUPED: rejected
    QUEUED --> CREATING: worker picks up
    CREATING --> CREATED: CRM (+ SNOW) references stored
    CREATING --> FAILED: retries exhausted → DLQ
    FAILED --> QUEUED: manual replay
    CREATED --> UPDATE_PENDING: status webhook
    UPDATE_PENDING --> CREATED: synced
    CREATED --> RESOLVED: CRM/SNOW resolved
    RESOLVED --> CLOSED: customer confirmed / auto-close
    DEDUPED --> [*]
    CLOSED --> [*]
```

### 9.3 Sanitised RCA job (Drishti side, as seen by CQRS)

`REQUESTED → RUNNING → SANITIZING → READY | SANITIZE_FAILED | TIMED_OUT`; CQRS maps `SANITIZE_FAILED`/`TIMED_OUT` to category-level fallback with `degraded=true`.

---

## 10. Algorithms and pseudocode

### 10.1 Intent classification

```go
func Classify(ctx context.Context, r Request) IntentDecision {
    d := IntentDecision{IssueType: UNKNOWN, Module: r.Module, Confidence: 0}
    if e, ok := catalog.Lookup(r.ErrorCode, r.Module, r.Channel); ok {
        d.IssueType, d.SafeReasonCode, d.CandidateTemplate = e.IssueType, e.SafeReasonCode, e.DefaultTemplate
        d.Confidence = 0.95; d.Sources = append(d.Sources, "CATALOG")
        if e.UserMistake { d.IssueType = FUNCTIONAL }
    }
    if d.IssueType != TECHNICAL { // confirm/override functional via rules
        if rr := rules.Evaluate(ctx, r); rr.Applies {
            d.IssueType, d.SafeReasonCode, d.Confidence = FUNCTIONAL, rr.SafeReasonCode, max(d.Confidence, 0.97)
            d.Sources = append(d.Sources, "RULES")
        }
    }
    d.Fingerprint = Fingerprint(r)                      // §10.3
    if fs, ok := fpRepo.Get(ctx, d.Fingerprint); ok {
        d.Known = fs.Known
        if fs.Known && d.IssueType == UNKNOWN { d.IssueType = TECHNICAL; d.SafeReasonCode = fs.SafeReasonCode }
        d.Sources = append(d.Sources, "FINGERPRINT")
    }
    if d.IssueType == UNKNOWN || r.FreeText != "" {
        c := classifier.Predict(ctx, r)                 // enum output only
        if c.Confidence >= 0.6 { d.IssueType, d.Confidence = c.IssueType, c.Confidence }
        d.Sources = append(d.Sources, "CLASSIFIER")
    }
    d.Context = ExtractContext(r)
    return d
}
```

### 10.2 RCA trigger evaluation (C1–C7 / F1–F7)

```go
func Evaluate(ctx context.Context, in GateInput) RCADecision {
    out := RCADecision{}
    // Suppressors first (cheap, deterministic)
    if in.Intent.IssueType == FUNCTIONAL || in.Catalog.UserMistake { return out.Suppress("F1") }
    if in.Intent.Known && in.Fingerprint.HasResolution        { return out.Suppress("F2") }
    if cached, ok := rcaCache.Get(ctx, in.Fingerprint.ID, in.CorrelationID); ok { out.Cached = cached; return out.Suppress("F7") }

    // Signals
    n := freq.CountWindow(ctx, "freq:fp:"+in.Fingerprint.ID, cfg.Window(in.Module))   // default 120 s
    spike := n > cfg.Threshold(in.Module)                                            // default 5
    partner := partnerRepo.Status(ctx, in.PartnerCode)                               // HEALTHY|DEGRADED|DOWN
    k8s := healthRepo.Module(ctx, in.Module)                                         // healthy flag + reason class
    corr := corrRepo.Get(ctx, in.CorrelationID)                                      // unstable_flow, failure_count
    anomaly := rollupRepo.Anomaly(ctx, in.Module)

    if in.Intent.IssueType == TECHNICAL && !in.Intent.Known { out.Add("C1") }
    if !in.Fingerprint.Exists                               { out.Add("C2") }
    if spike                                                { out.Add("C3") }
    if partner != HEALTHY                                   { out.Add("C4") }
    if !k8s.Healthy                                         { out.Add("C5") }
    if corr.UnstableFlow || corr.FailureCount >= 2 || anomaly { out.Add("C6") }
    if in.ForceSupport                                      { out.Add("C7") }

    if len(out.Reasons) == 0 {
        // remaining suppressors for audit
        if !spike { out.Suppress("F3") }
        if partner == HEALTHY { out.Suppress("F4") }
        if k8s.Healthy { out.Suppress("F5") }
        if !anomaly { out.Suppress("F6") }
        return out // run=false → isolated technical fail → retry guidance
    }
    out.Run = true
    out.Severity = NORMAL
    if partner == DOWN || !k8s.Healthy || (spike && out.Has("C1","C2")) { out.Severity = HIGH }
    return out
}
```

Threshold defaults: `window=120s`, `threshold=5`, per-module overrides in config; `freq` uses Redis `ZADD now; ZREMRANGEBYSCORE -inf now-window; ZCARD` in one Lua script.

### 10.3 Fingerprint computation

```
normalized = lower(module) | normalize(errorCode) | interfaceClass | failureClass | partnerCode?
where normalize strips digits that look like IDs/timestamps/amounts and collapses whitespace
fingerprint = hex(sha256(normalized))
```

The CQRS fingerprint must be computed identically to Drishti's (shared Go package `internal/intent/fingerprint` published as a module to Drishti) so `fingerprint_summary` joins are exact.

### 10.4 Response composition and validation

```go
func Compose(ctx context.Context, d Decision, loc Locale, ch Channel) (CustomerResponse, error) {
    if d.MoneyMovement != NOT_DEBITED && d.MoneyMovement != NOT_A_PAYMENT {
        d.TemplateID = moneyTemplate(d.MoneyMovement)  // SUCCEEDED | REVERSED | PENDING_UNKNOWN
        d.ShouldRetry = false
        d.FreeTextQuery = false                        // no Neev paraphrase on money-final states
    }
    t := templates.GetApproved(d.TemplateID, loc)      // else en-IN; error if neither is approved
    msg := render(t, vars(d))                          // strict allow-listed vars
    if d.MoneyMovement == NOT_DEBITED && d.Category == FUNCTIONAL_ERROR && d.FreeTextQuery && flags.LLMParaphrase {
        if p, err := modelgw.Paraphrase(ctx, t.ID, vars(d)); err == nil && similar(p, msg) >= 0.85 && validator.OK(p) {
            msg = p
        }
    }
    if !validator.OK(msg) { return fallback(d.Category, loc), ErrValidationFallback } // never emit unvalidated text
    return build(d, msg, t), nil
}
```

Validator = forbidden-term literal + regex scan (service registry names, namespaces, pod regex `[a-z0-9-]+-[a-f0-9]{8,10}-[a-z0-9]{5}`, stack-trace signatures `at .*\(.*\.go:\d+\)`, SQL keywords in sequence, file paths, IPs, hostnames, "CrashLoopBackOff", "ConfigMap", "downstream", "backend unhealthy", "Aerospike", HTTP status words like "503").

### 10.5 Ticket dedup and parent-incident linking

```
key = (customer_hash, fingerprint, hour_bucket)
if open ticket with same correlation_id → return existing refs (do not touch complaint_opened_at)
if parent incident active for module/global → create CRM case only, link parent_incident_ref
else if unique index conflict on key → DEDUPED, return existing refs and the original complaint_opened_at
else create CRM (+ SNOW if required)
if trigger == COMPLAINT and complaint_opened_at is null → set it now and tat_due_at = now + GRIEVANCE_TAT
```

### 10.6 Forbidden-term corpus generation

Nightly job: pull service names from the service registry/Istio (`ServiceEntry`, `VirtualService` hosts), namespaces, deployment names, partner internal codes; generate `forbidden_term` rows (`source=SERVICE_REGISTRY|K8S_SYNC`), version bump, and run the leak test suite against all active templates and recent responses (sample 1 %). Failures page on-call and block the admin publish pipeline.

### 10.7 Cost guardrails

Implements HLD §20. The hot-path order is local refusal, then cache, then a capped Neev call. BigQuery and audit-log controls sit beside that, because a cheap model call on top of a `DATA_READ` log per SQL statement is still an expensive request.

**Neev (see §4.15 for the adapter).** Additional invariants:

- Prompt files in git are hashed into `prompt.body_hash`. The release gate fails when the evaluated tokens/call on the golden set rise more than 15 % versus the previous approved version.
- `go/ast` lint (`internal/cost/logforbid`) fails the build if a `slog` attribute key is `prompt`, `completion`, `body`, `authorization`, `sql`, or `pan`.
- k6 and shadow jobs set `NEEV_ADAPTER=stub`. The stub's HTTP client is nil. A dial to the production Neev host from a non-prod namespace is denied by NetworkPolicy and by the absence of the secret.

**BigQuery.** Projection SQL lives in `sql/projection/` and is rejected in CI unless it (a) references a partition column in the `WHERE`, (b) lists columns explicitly, (c) sets `maximum_bytes_billed` (default 2 GiB). At runtime the worker dry-runs the job and skips submission when `totalBytesProcessed` exceeds the cap, incrementing `cqrs_bq_jobs_skipped_total`. Labels: `cqrs=projection`. Tables are created with `require_partition_filter=true` and partition expiry 30 days. CQRS has no reservation; it uses on-demand.

**Pub/Sub.** `proto`/JSON schema max serialised size 8 KB, checked before publish. Subscriptions set `retain_acked_messages=false`, message retention 24 h, exactly one consumer group each. Dead-letter `max_delivery_attempts=5`.

**Redis and Postgres.** Cache values are size-capped (16 KB). A value over the cap is not stored. Postgres row growth alert at 70 % of allocated disk; logs are not a table.

**Traces and metrics.** Tracer sampler: `ParentBased(TraceIDRatio(0.01))` with a forced record on error and on `rca.ran=true`. Metric label allow-list enforced in the registry constructor; registering a label outside `{plane, module, status, op, tier, kind, cache, reason, service}` panics at startup in tests.

### 10.8 Production log and Data Access audit configuration

**Emit policy (process).** Gateway writes one INFO line per completed request: `ts, level, service, version, correlationId, resolutionId, module, status, durationMs, neevCalled (bool), rcaRan (bool)`. No headers, no body. Other services use level WARN. Debug is compiled out of the prod image (`//go:build !prod` for verbose helpers).

**Mesh.** Istio `Telemetry` access log filter:

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata: { name: cqrs-access-sample, namespace: cqrs }
spec:
  accessLogging:
    - providers: [{ name: envoy }]
      filter:
        expression: 'response.code >= 400 || random(100) < 1'
```

Health-check user agents and paths `/healthz`, `/readyz` are excluded again at the logging router so a misconfigured probe cannot create ingestion.

**Cloud Logging sinks (CQRS project).** `_Default` keeps a short retention only as a backstop and excludes the streams below. Dedicated buckets are the billed copies, one each.

| Sink | Destination | Include | Exclude | Retention |
|---|---|---|---|---|
| `cqrs-app` | Log bucket, standard | `resource.labels.namespace_name="cqrs"` AND severity ≥ INFO at gateway, ≥ WARNING elsewhere | health paths, `textPayload` debug, any `jsonPayload.prompt` or `jsonPayload.completion` | 7 days |
| `cqrs-admin-activity` | Log bucket, locked | `logName:"cloudaudit.googleapis.com/activity"` | — | 400 days |
| `cqrs-human-access` | Log bucket → GCS Coldline daily | `logName:"cloudaudit.googleapis.com/data_access"` AND principal is a human or the break-glass group | workload SAs `cqrs-*@*.iam.gserviceaccount.com` | 30 days hot, then archive |
| `_Default` | existing bucket | — | the inclusion of the three sinks above is matched by an exclusion so the event is not stored twice; also exclude health, debug, and all workload `data_access` | 3 days |

Exclusion filter (applied to `_Default` and as the inverse of `cqrs-human-access`):

```
logName:"cloudaudit.googleapis.com/data_access"
AND protoPayload.authenticationInfo.principalEmail=~"^cqrs-.*\\.iam\\.gserviceaccount\\.com$"
```

**Audit-log config (project), Data Access off for workloads.**

| Service | Log type enabled | Exempted members |
|---|---|---|
| `cloudsql.googleapis.com` | none | — |
| `bigquery.googleapis.com` | `DATA_READ`, `DATA_WRITE` for human principals only | `serviceAccount:cqrs-projection@…`, `serviceAccount:cqrs-learning@…` |
| `secretmanager.googleapis.com` | none for data read | accessor SA exempt if a folder policy forces it on |
| `cloudkms.googleapis.com` | none for data read | CMEK workload SA exempt |
| `storage.googleapis.com` | `DATA_WRITE` | workload SA exempt from `DATA_READ` |
| `pubsub.googleapis.com` | none | — |
| `aiplatform.googleapis.com` (if Neev is hosted on Vertex in the bank tenancy) | none | `serviceAccount:model-gateway@…` exempt from `DATA_READ` and `DATA_WRITE` so predict calls are not logged |

Admin Activity is not configurable and stays on. Break-glass is a time-boxed IAM condition on a group, ticketed, 4 hours, reverted by a scheduled pipeline that re-applies this table. Alert `cqrs_data_access_gb_ingested` > ceiling (default 2 GB/day) pages FinOps and re-runs the exclusion.

**Secret and KMS call rate.** CSI driver mounts secrets; the process does not call `AccessSecretVersion` per request. Envelope keys are cached in memory for their TTL. Both choices are cost controls as well as latency controls: a per-request access would be a `DATA_READ` event if anyone later enables that log type.

**Drishti.** RCA jobs already carry a reads-per-minute limiter and a TTL. CQRS records only `rca.ran` and bytes billed exported by Drishti (`cqrs_bq_bytes_billed_total{job="rca"}`). CQRS does not turn on data-access logs in the Drishti project.

### 10.9 Money-movement gate (DD-17)

Runs after intent classification and **before** the RCA gate, for modules in `PAYMENT_MODULES`.

```go
func MoneyGate(ctx context.Context, r Request, d IntentDecision) MoneyMovement {
    if !cfg.IsPayment(r.Module) { return NOT_A_PAYMENT }
    st, err := txnStatus.Get(ctx, r.TransactionID) // 400 ms, no retry; st.Code + st.Debited
    if err != nil { return PENDING_UNKNOWN }       // fail closed: do not advise a second payment
    switch st.Code {
    case "SUCCESS":
        return SUCCEEDED
    case "FAILED", "DECLINED":
        if st.Debited { return PENDING_UNKNOWN }
        return NOT_DEBITED
    case "REVERSED":
        return REVERSED
    default: // PENDING, DEEMED, TIMEOUT, UNKNOWN
        return PENDING_UNKNOWN
    }
}
```

`PENDING_UNKNOWN`, `SUCCEEDED` and `REVERSED` skip the RCA gate. `should_retry` is forced false and the composer selects `T-OK-01`, `T-REV-01` or `T-PEND-01`. The CHECK constraint on `resolution_result` rejects `should_retry=true` unless money movement is `NOT_DEBITED` or `NOT_A_PAYMENT` (login and other non-payment modules may still ask the customer to try again).

While a module banner is active, payment requests do not each call the status API; they receive the banner plus the pending sentence and a status deep link.

---

## 11. Reliability: timeouts, retries, circuit breakers, degraded modes

| Dependency | Timeout | Retry | Breaker | Fallback |
|---|---|---|---|---|
| JWKS / auth | 300 ms | 1 | yes | cached keys ≤ 1 h; else 503 |
| Redis | 20 ms | 0 | yes | local limiter; cache bypass |
| PostgreSQL | 200 ms read / 500 ms write | 1 (read) | yes | read models from Redis; writes to outbox retry |
| cqrs-rules / Common Services | 400 ms | 1 | yes | last snapshot; mark `degraded` |
| cqrs-knowledge | 150 ms | 0 | yes | skip personalisation |
| Transaction status | 400 ms | 0 | yes | `PENDING_UNKNOWN` (never a retry) |
| Drishti Safe API | 2.5 s sync | 1 (conn errors) | yes | async job; category fallback |
| model-gateway | 1.2 s | 0 | yes | template verbatim |
| CRM / SNOW | 5 s | 5 with backoff (async) | yes | provisional reference; DLQ + alert |

Degradation ladder: full → templates-only → no-RCA (category messages) → banner-only → kill switch (standard app error + complaint link). Every degraded response sets `decision_trace.degraded=true` and a metric.

Backpressure: Command-plane consumers use flow control (max outstanding messages); Query plane sheds load at the gateway with `429` before saturating downstream.

---

## 12. Security implementation

| Control | Implementation detail |
|---|---|
| JWT validation | `github.com/lestrrat-go/jwx` with JWKS cache; required claims `sub, aud, exp, iat, device_id, channel, session_id`; clock skew ≤ 30 s |
| mTLS | Istio `PeerAuthentication STRICT` in `cqrs` and `drishti` namespaces. `AuthorizationPolicy`: only `cqrs-agent` may call `cqrs-mcp`; only `cqrs-evidence` may call `drishti-safe-api`; only `cqrs-model-gateway` may call Neev |
| Workload identity | GKE Workload Identity for Cloud SQL, Pub/Sub, BigQuery, Secret Manager and the Neev credential; least-privilege service accounts per service. Only `model-gateway` can invoke Neev |
| Secrets | Secret Manager + CSI driver; rotation ≤ 90 d; no secrets in env dumps/logs |
| PII masking | `internal/gateway/masking` regex set + Luhn; unit-tested corpus; masked tokens preserved for template rendering only when needed |
| Encryption | CMEK on Cloud SQL, BigQuery, GCS, Pub/Sub; TLS 1.2+; `pgcrypto` for transaction identifiers at rest |
| RBAC (admin) | SSO (OIDC) groups → roles `viewer/operator/approver/admin`; approver cannot approve own change; all mutations audited |
| OPA policies | Tool access per plane; LLM cannot invoke `propose_*` directly without orchestrator policy pass; customer plane denies any tool with `raw=true` |
| Prompt-injection | Free text sanitised (length, control chars), wrapped as data not instructions; model output must match schema; injection canaries in eval set |
| Output validation | Forbidden-term validator on every customer message and ticket field; DLP API scan on ticket payloads (info types: PERSON_NAME, PHONE, PAN, CREDIT_CARD, IP_ADDRESS) |
| Audit | `audit_event` + `cqrs.audit.v1` → BigQuery (append-only) and GCS (object lock); contains versions of catalogue, template, prompt, model, sanitizer, rules snapshot |
| Network | Private GKE, `NetworkPolicy` default-deny, egress via Istio egress gateway allow-list (CRM, SNOW, Neev private API). No Cloud NAT route to Neev |
| Supply chain | Cosign-signed images, SBOM (Syft), Trivy scan gate, Binary Authorization |
| Webhooks | HMAC-SHA256 signature + timestamp window ± 5 min + replay cache |

---

## 13. Configuration, feature flags and kill switches

```yaml
# ConfigMap excerpt (cqrs-resolution)
CQRS_SYNC_BUDGET_MS: "6000"
CQRS_ASYNC_BUDGET_MS: "30000"
RCA_WINDOW_SECONDS_DEFAULT: "120"
RCA_THRESHOLD_DEFAULT: "5"
RCA_THRESHOLD_UPI: "8"
SAFE_API_TIMEOUT_MS: "2500"
RCA_CACHE_TTL_DEFAULT_S: "900"
HITL_CONFIDENCE_THRESHOLD: "0.7"
HITL_SLA_MINUTES: "15"
HITL_AUTO_APPROVE_AFTER_SLA: "true"
TICKET_DEDUP_WINDOW: "1h"
LLM_PARAPHRASE_ENABLED: "false"
NEEV_ADAPTER: "neev"                 # prod only; dev/sit/uat/preprod/k6 = stub
NEEV_ENDPOINT: "https://neev.internal/v1/infer"   # PSC / in-VPC
NEEV_CLASSIFY_MAX_INPUT_TOKENS: "256"
NEEV_CLASSIFY_MAX_OUTPUT_TOKENS: "32"
NEEV_PARAPHRASE_MAX_INPUT_TOKENS: "200"
NEEV_PARAPHRASE_MAX_OUTPUT_TOKENS: "120"
NEEV_TIMEOUT_MS: "1000"
NEEV_MAX_INFLIGHT: "32"
NEEV_DAILY_INR_GLOBAL: "0"           # set from the FinOps envelope before go-live; 0 sheds all calls
NEEV_DAILY_INR_MB: "0"
NEEV_DAILY_INR_NB: "0"
NEEV_CUSTOMER_CALLS_PER_DAY: "20"
NEEV_EMBED_DAILY_INR: "0"
NEEV_EXACT_CACHE_TTL_S: "86400"
NEEV_RECONCILE_DRIFT_RATIO: "0.05"
DATA_ACCESS_GB_DAILY_CEILING: "2"
BQ_MAX_BYTES_BILLED: "2147483648"
LOCALES: "en-IN,hi-IN"
FALLBACK_LOCALE: "en-IN"
PAYMENT_MODULES: "UPI,IMPS,NEFT,RTGS,FT,CARDS,BILLPAY"
GRIEVANCE_TAT: "720h"                # Compliance-owned; placeholder until they set it
TXN_STATUS_TIMEOUT_MS: "400"
```

Feature flags (per module × channel): `cqrs.enabled`, `rca.enabled`, `ticket.auto.enabled`, `llm.paraphrase`, `banner.auto`, `nli.enabled` (future). Kill switches: `global`, `module:<name>`, `rca`, `tickets`, `llm`. Flags are read from `cqrs-admin` through Redis (`flags` hash, 30 s) with in-memory fallback to last known.

---

## 14. Observability implementation

| Signal | Detail |
|---|---|
| Traces | OpenTelemetry SDK; root span at gateway; `correlation.id`, `resolution.id`, `module`, `category` attributes; Drishti span attributes limited to `rca.ran`, `rca.ref`, `sanitizer.version` |
| Metrics (Prometheus names) | `cqrs_requests_total{plane,module,status}`, `cqrs_latency_seconds{hop}`, `cqrs_cache_hit_ratio{cache}`, `cqrs_rca_trigger_total{condition}`, `cqrs_rca_suppressed_total{suppressor}`, `cqrs_rca_latency_seconds`, `cqrs_sanitizer_rejections_total`, `cqrs_forbidden_term_blocks_total{stage}`, `cqrs_tickets_total{system,status}`, `cqrs_ticket_dedup_total`, `cqrs_hitl_queue_depth`, `cqrs_degraded_total{reason}`, `cqrs_neev_calls_total{op,tier,result}`, `cqrs_neev_tokens_total{op,tier,kind}`, `cqrs_neev_budget_ratio{channel}`, `cqrs_neev_reconcile_drift_ratio`, `cqrs_neev_stub_calls_total`, `cqrs_bq_bytes_billed_total{job}`, `cqrs_bq_jobs_skipped_total`, `cqrs_log_gb_ingested{bucket}`, `cqrs_data_access_gb_ingested`, `cqrs_cost_per_resolution_inr`. Label allow-list in §10.7. `cqrs_llm_tokens_total` is the previous name of `cqrs_neev_tokens_total` and is not registered |
| Logs | JSON; gateway one INFO line per request with `ts, level, service, version, correlationId, resolutionId, module, status, durationMs, neevCalled, rcaRan`; other services WARN and above; no bodies, prompts or completions; PII masked; debug absent from the prod image |
| SLOs | Availability 99.95 % (Query); P95 budgets per HLD §17.2; leak incidents 0; ticket accuracy ≥ 95 %; HITL SLA ≤ 15 min |
| Alerts | multi-window burn rate (2 %/1 h, 5 %/6 h); `cqrs_sanitizer_rejections_total` rate > 1/min; any `cqrs_forbidden_term_blocks_total{stage="final"}` > 0; DLQ depth; HITL depth > 50; Neev budget 50/80/100 %; reconcile drift > 5 %; `cqrs_data_access_gb_ingested` above ceiling; BigQuery daily bytes above budget; log GB ingested above budget |
| Dashboards | Customer outcomes; RCA economics (trigger vs suppression, cost); Ticketing; HITL; Dependencies; Operations insights (failure trends, recurring issues, partner-bank performance, system health, proactive alerts) |

---

## 15. Deployment

### 15.1 Kubernetes manifests (excerpt, Helm-rendered)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: cqrs-resolution, namespace: cqrs, labels: { app: cqrs-resolution } }
spec:
  replicas: 8
  strategy: { type: RollingUpdate, rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 } }
  template:
    metadata:
      labels: { app: cqrs-resolution, version: v1 }
      annotations: { sidecar.istio.io/inject: "true" }
    spec:
      serviceAccountName: cqrs-resolution
      containers:
        - name: app
          image: asia-south1-docker.pkg.dev/<proj>/cqrs/resolution@sha256:<digest>
          ports: [{ containerPort: 8080 }, { containerPort: 9090, name: metrics }]
          resources:
            requests: { cpu: "500m", memory: "512Mi" }
            limits:   { cpu: "2",    memory: "1Gi" }
          readinessProbe: { httpGet: { path: /readyz, port: 8081 }, periodSeconds: 5 }
          livenessProbe:  { httpGet: { path: /livez,  port: 8081 }, periodSeconds: 10 }
          envFrom: [{ configMapRef: { name: cqrs-resolution-config } }]
      topologySpreadConstraints:
        - { maxSkew: 1, topologyKey: topology.kubernetes.io/zone, whenUnsatisfiable: ScheduleAnyway, labelSelector: { matchLabels: { app: cqrs-resolution } } }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: cqrs-resolution, namespace: cqrs }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: cqrs-resolution }
  minReplicas: 8
  maxReplicas: 150
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
    - type: Pods
      pods: { metric: { name: cqrs_inflight_requests }, target: { type: AverageValue, averageValue: "40" } }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: cqrs-resolution, namespace: cqrs }
spec: { minAvailable: 70%, selector: { matchLabels: { app: cqrs-resolution } } }
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: safe-api-allow-cqrs, namespace: drishti }
spec:
  selector: { matchLabels: { app: drishti-safe-api } }
  action: ALLOW
  rules:
    - from: [{ source: { principals: ["cluster.local/ns/cqrs/sa/cqrs-resolution"] } }]
      to: [{ operation: { methods: ["POST","GET"], paths: ["/api/drishti/safe-rules/resolve","/cqr/safe-rca*"] } }]
```

Also per service: `Service`, `ServiceAccount` (Workload Identity annotation), `NetworkPolicy` (default deny + explicit egress), `VirtualService` (`/v1/cqrs/q/*` → gateway with canary weights), `DestinationRule` (outlier detection, connection pools), `ServiceEntry` for CRM, SNOW and the Neev private host. Only `model-gateway` may select that `ServiceEntry`. GKE serial-port logging is disabled on the node pool. The prod overlay sets `NEEV_ADAPTER=neev`; every other overlay sets `stub` and does not mount the Neev secret.

### 15.2 Environments and pipeline

| Stage | Gate |
|---|---|
| Build | `go test ./...`, lint, SBOM, Trivy, cosign sign |
| Contract | Pact verification (CRM, SNOW, Drishti Safe API, rules) |
| Leak | forbidden-term suite over templates/fixtures (blocking) |
| Deploy dev/sit | Argo CD auto-sync |
| UAT | e2e scenarios Cases A–D, outage, async, HITL; CRM/SNOW sandboxes; Safe API stub with recorded fixtures |
| Pre-prod | shadow traffic from prod (responses not returned to customers; Neev stub; no tickets created); k6 at 1,000 requests/s through the resolution chain and 100,000 requests/s against the banner cache, with an assertion of zero dials to the Neev host |
| Prod | canary 1 % → 10 % → 50 % → 100 % by Istio weights; module-by-module flags; automatic rollback on SLO burn |

### 15.3 Database migrations

`atlas`/`goose` migrations applied by a pre-sync job; expand/contract pattern; partitions pre-created monthly by a cron job.

---

## 16. Testing strategy

| Level | Scope | Tooling / notes |
|---|---|---|
| Unit | domain logic: catalogue lookup, rules mapping, gate (table-driven over C1–C7/F1–F7 combinations), fingerprint, masking, validator, templates | Go `testing`, `testify`, golden files |
| Property | fingerprint stability under ID/timestamp noise; validator never passes known-bad corpus | `rapid` |
| Contract | consumer-driven Pacts for CRM, SNOW, Drishti Safe API, rules; schema tests for Pub/Sub events | Pact, JSON Schema |
| Leak tests | corpus of internal RCA strings (service names, pods, stack traces, SQL, cost lines) must never appear in any output; sanitizer fixtures (internal → safe) | `test/leak`, run in CI and nightly on sampled prod outputs |
| Integration | services with Postgres/Redis/Pub/Sub emulators; Safe API stub | Testcontainers |
| E2E scenarios | Case A (functional), B (known technical), C (unknown → RCA), D (severity HIGH → tickets), outage banner, async, HITL approve/reject, dedup, consent flow, feedback → promotion, payment succeeded-despite-error, payment pending, status API down, complaint clock not reset, template rollback leaves the stored sentence unchanged | `test/e2e` |
| Load | Resolution chain at 1,000 requests/s with 70 % functional/known mix; banner cache at 100,000 requests/s with zero agent and zero status calls; cache cold start. Neev adapter is the stub; the test fails if `cqrs_neev_stub_calls_total` is accompanied by any dial metric to the Neev host | k6 + Grafana |
| Chaos | Drishti down, CRM down, Redis down, Postgres failover; verify degraded modes and no leaks | LitmusChaos |
| Security | SAST/DAST, dependency scanning, prompt-injection suite, JWT/device-binding negative tests, RBAC tests | OWASP ZAP, gosec |
| LLM evaluation | classification accuracy ≥ 0.9 on golden set; paraphrase similarity ≥ 0.85; leak 0; latency; tokens/call within 15 % of the approved prompt version | offline harness against recorded Neev responses or the non-prod Neev project, gated release |
| DR | failover drill to asia-south2; RPO/RTO measured | semi-annual |

Acceptance criteria per FR are derived from HLD §7 and tracked in the test management tool with the FR IDs.

---

## 17. Operational runbooks (summary)

| Runbook | Trigger | Steps |
|---|---|---|
| RB-01 Activate outage banner | outage detector proposal / SRE request | confirm scope → `POST /admin/v1/banner` → verify `banner:*` → confirm parent SNOW incident → monitor dedup |
| RB-02 Kill switch | leak alert, severe misbehaviour | `POST /admin/v1/kill-switch {scope}` → verify gateway returns safe error → incident bridge → root cause → staged re-enable |
| RB-03 Sanitizer failure spike | `cqrs_sanitizer_rejections_total` alert | check Drishti safe-api logs (internal) → identify new internal pattern → add mapping/forbidden term → redeploy → replay async RCAs |
| RB-04 CRM/SNOW outage | DLQ depth / breaker open | confirm provisional refs issued → pause workers → on recovery replay DLQ in order → verify references back-filled and notifications sent |
| RB-05 Drishti unavailable | breaker open | confirm category fallbacks active (`degraded`) → inform SRE → disable `rca.enabled` if prolonged → re-enable and warm caches |
| RB-06 BigQuery budget exceeded | budget alert | pause projections → inspect job bytes → fix partition filters / lower `MAX_BYTES_BILLED` → resume |
| RB-07 Template rollback | wrong customer message reported | deactivate template version in admin → previous approved version active automatically → audit |
| RB-08 Leak detected in production sample | nightly leak job | kill switch for affected category → purge cached responses → fix sanitizer/validator → post-incident review |
| RB-09 Neev budget exhausted | `cqrs_neev_budget_ratio` = 1, or drift > 5 % | confirm shed is returning templates (`result=budget`) → check for a second client or prompt-logging → raise the ceiling only with FinOps approval → reconcile the Neev export the next day |
| RB-10 Data Access ingestion spike | `cqrs_data_access_gb_ingested` above ceiling | re-apply the workload exclusion → identify the service that was enabled → confirm break-glass window → revoke if expired → confirm `_Default` is not storing a second copy |
| RB-11 BigQuery job skipped | `cqrs_bq_jobs_skipped_total` climbing | read the dry-run bytes → add the missing partition predicate or lower the scanned columns → do not raise `maximum_bytes_billed` to make the job pass |
| RB-12 Transaction-status API down | breaker open on the status client | confirm payment responses are `PENDING_UNKNOWN` with `shouldRetry=false` → do not disable the gate to "restore retry" → restore the client → spot-check new rows |

---

## Appendix A — Error catalogue seed (excerpt)

| errorCode | module | issueType | safeReasonCode | template | userMistake |
|---|---|---|---|---|---|
| U30 / FT-001 | UPI / FT | FUNCTIONAL | INSUFFICIENT_BALANCE | T-BAL-01 | true |
| U17 | UPI | FUNCTIONAL | INVALID_UPI_HANDLE | T-UPI-02 | true |
| FT-004 | FT | FUNCTIONAL | DAILY_LIMIT | T-LIM-01 | true |
| FT-006 | FT | FUNCTIONAL | COOLING_PERIOD | T-COOL-01 | true |
| SI-003 | SI | FUNCTIONAL | STANDING_INSTRUCTION_LIMIT | T-SI-01 | true |
| KYC-001 | GENERAL | FUNCTIONAL | KYC_PENDING | T-KYC-01 | true |
| FT-009 | NEFT | TECHNICAL | — (fingerprint decides) | — | false |
| PB-504 | IMPS | TECHNICAL | PARTNER_BANK_SLOW | T-PB-01 | false |
| GEN-500 | ALL | UNKNOWN | — | — | false |
| LGN-503 | LOGIN | TECHNICAL | LOGIN_ISSUE | T-LGN-01 | false |

## Appendix B — Safe message templates (excerpt, en-IN)

| template | message | retry advice | steps |
|---|---|---|---|
| T-BAL-01 | Your payment could not be processed due to insufficient balance. | Please add funds and try again. | ["Add funds", "Retry the payment"] |
| T-UPI-02 | The UPI ID entered is invalid. | Please check the UPI ID and try again. | — |
| T-PB-01 | The partner bank is taking longer than expected to respond. | You may retry after {{.RetryAfterMin}} minutes. | — |
| T-SYS-01 | We are facing delays in processing transactions. | Try again after a few minutes. | — |
| T-SYS-02 | We're fixing an issue on our systems. | Please try again shortly. | — |
| T-TKT-01 | We're creating a support ticket for your issue. We'll notify you once resolved. | — | — |
| T-TKT-02 | We have created a ticket for your issue. Reference ID: {{.TicketRef}}. We will keep you updated. | — | — |
| T-BAN-01 | Incident ongoing — we are working on it. Please try after some time. | — | — |
| T-OK-01 | Your payment was successful. | — | ["View receipt"] |
| T-PEND-01 | We are still confirming this payment. Please do not pay again. | — | ["Check status"] |
| T-REV-01 | This payment was reversed. | — | — |

## Appendix C — Sample internal → safe sanitizer fixtures (for tests)

| Internal (never leaves Drishti) | Expected safe output |
|---|---|
| `Downstream dependency timeout due to LB backend throttling (svc payments-router-7f9c4, ns prod-pay)` | `KNOWN_TECHNICAL / PARTNER_BANK_SLOW` — "The partner bank is taking longer than expected to respond. You may retry after a few minutes." |
| `Pod CrashLoopBackOff due to missing ConfigMap neft-config in prod-ft` | `SYSTEM_UNAVAILABLE / INTERNAL_ISSUE` — "We're fixing an issue on our systems. Please try again shortly." (HIGH, ticket) |
| `Database connection refusal (max connections hit) on pg-core-01` | `SYSTEM_UNSTABLE / HEAVY_TRAFFIC` — "We're experiencing heavy traffic on our system. Please wait a moment and retry." |
| `HTTP 503 LB backend unhealthy` | `SYSTEM_UNSTABLE / PROCESSING_DELAY` |
| `Aerospike key expired for session cache` | `SYSTEM_UNAVAILABLE / LOGIN_ISSUE` |

## Appendix D — Confluence import notes

Paste or import each `##` section as a child page; keep code blocks as "Code" macros (language `json`, `sql`, `yaml`, `go`); render Mermaid with a Mermaid macro or attach exported SVGs; convert the tables as-is. Keep this repository as the source of truth and link the Confluence pages back to the commit SHA.
