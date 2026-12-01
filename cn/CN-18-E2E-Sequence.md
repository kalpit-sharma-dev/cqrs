# End-to-end sequence

One customer case, from the tap through the ticket and the root cause that arrives later. The case is a logged-in transfer that failed with a code the catalogue, the live rule, and the known patterns do not explain. The session cannot resolve it, so the customer gets a holding sentence and one reference, and the investigation ticket receives a sanitised cause afterwards.

This is the case that walks the longest path in the design. A cooling-rule answer, a known defect, and a "do not pay again" answer stop earlier, on purpose. Two components stay quiet on this particular case, and the diagram says so instead of inventing a call:

- `cqrs-notify` has nothing to send. There is no "cooling has ended" and no "fix is live".
- The JIRA poll does not run because this customer tapped help. It runs on its own schedule. The arrow is on the diagram so the component is visible, and it is labeled as that schedule.

The first four tool calls inside the episode run together and count as one iteration. They are drawn one after another so the picture can be read.

## The sequence

```mermaid
sequenceDiagram
    autonumber
    actor Cust as Customer
    participant App as Mobile Banking
    participant Edge as Bank edge
    participant API as cqrs-api
    participant AS as Aerospike
    participant PG as PostgreSQL
    participant ORCH as cqrs-orchestrator
    participant AG as cqrs-agent
    participant MCP as cqrs-mcp
    participant INT as cqrs-intent
    participant GW as cqrs-model-gateway
    participant Neev as Neev
    participant CTX as cqrs-context
    participant Bank as Bank APIs
    participant KNOW as cqrs-knowledge
    participant HLTH as cqrs-health
    participant DEC as cqrs-decision
    participant EV as cqrs-evidence
    participant DRI as Drishti
    participant G as cqrs-guidance
    participant TIX as cqrs-tickets
    participant PS as Pub/Sub
    participant CRM as CRM
    participant SNOW as ServiceNow
    participant LRN as cqrs-learning
    participant PRJ as cqrs-projections
    participant BQ as BigQuery
    participant IDX as cqrs-indexer
    participant ADM as cqrs-admin
    participant NTF as cqrs-notify
    participant JIRA as JIRA

    Note over ADM,JIRA: Already true before this customer. None of this is on the wait.

    ADM->>PG: Approver publishes the module, the holding template, and the route list
    ADM->>AS: Write the new generation
    ADM->>PS: config.published
    IDX->>GW: Embed approved chunks whose text changed
    GW->>Neev: neev.embed, batch
    Neev-->>GW: vectors
    IDX->>PG: Store chunk id, model id, hash, and vector
    PRJ->>BQ: Read summary tables, with a partition filter and a byte cap
    BQ-->>PRJ: Counts only, no raw logs
    PRJ->>AS: Health snapshot for transfer is HEALTHY
    LRN->>JIRA: Scheduled poll of the named projects
    JIRA-->>LRN: A proposal row, waiting for a person

    Note over Cust,API: The customer wait starts.

    Cust->>App: The transfer failed. The customer asks for help.
    App->>Edge: Channel session, reason JOURNEY_ERROR, correlation id, FPN MBR
    Edge->>API: POST /v1/cqrs/q/resolve
    API->>AS: Kill switch and the rate counter
    AS-->>API: Not killed. Under the limit.
    API->>API: Mask the body. No paste on this case.
    API->>ORCH: Masked event. Customer id comes from the token.

    ORCH->>AS: Module on, cohort, dedup, nudge-once
    AS-->>ORCH: Module is on. This correlation id is new.
    ORCH->>PG: Insert the case
    ORCH->>AG: Start one episode, with the deadline

    Note over AG,HLTH: Iteration 1 of 3. These four tools run together.

    AG->>MCP: classify_issue
    MCP->>INT: Case handle, FPN, audience
    INT->>AS: Catalogue, then rule, then fingerprint
    AS-->>INT: All three miss
    INT->>GW: neev.chat, one call
    GW->>Neev: Masked fields only. Private endpoint.
    Neev-->>GW: Structured JSON. Prompt is not stored.
    GW-->>INT: Source NEEV. Still unexplained.
    INT-->>MCP: Module transfer, owner hint none
    MCP-->>AG: Classification

    AG->>MCP: get_context
    MCP->>CTX: Case handle
    CTX->>Bank: Payment status, once, no retry
    Bank-->>CTX: A technical failure. Not pending, not unknown, not reversed.
    CTX-->>MCP: The facts the template is allowed to use
    MCP-->>AG: Context

    AG->>MCP: search_known_pattern
    MCP->>KNOW: Module transfer, approved only, at most five
    KNOW->>PG: pgvector, approved chunks
    PG-->>KNOW: No match
    KNOW-->>MCP: Empty
    MCP-->>AG: No known pattern

    AG->>MCP: get_service_health
    MCP->>HLTH: Module transfer
    HLTH->>AS: Read the snapshot projections wrote
    AS-->>HLTH: HEALTHY
    HLTH-->>MCP: HEALTHY and the snapshot time
    MCP-->>AG: Health

    Note over AG,DEC: Iteration 2 of 3.

    AG->>MCP: decide
    MCP->>DEC: Classification, context, pattern, health
    DEC->>AS: Live rule
    DEC-->>MCP: TICKET. rca.run is true. should_retry is false.
    MCP-->>AG: Decision

    Note over AG,TIX: Iteration 3 of 3. The loop stops here.

    AG->>MCP: get_safe_rca
    MCP->>EV: Allowed only because the gate said run
    EV->>DRI: Correlation id and FPN. One call.
    DRI-->>EV: Safe object, or a rejection
    EV->>EV: Drop any field that is not on the safe list
    EV-->>MCP: category, module, code, safe message, fingerprint
    MCP-->>AG: Safe RCA

    AG->>MCP: render_guidance
    MCP->>G: Template for this outcome and locale
    G->>AS: Approved holding template
    G-->>MCP: Sentence, template id, version
    MCP-->>AG: Frozen sentence. A second render would be refused.

    AG->>MCP: propose_ticket
    MCP->>TIX: Case id and idempotency key
    TIX->>AS: Reserve the key in the strong set
    TIX->>PG: Outbox row, same transaction as the decision to ticket
    TIX->>PS: ticket.requested and rca.attach
    TIX-->>MCP: proposed
    MCP-->>AG: proposed

    AG-->>ORCH: Outcome TICKET and the sentence handle
    ORCH->>PG: Insert the frozen sentence with the outcome
    ORCH->>PS: case.completed, case id and outcome, no sentence
    ORCH-->>API: Holding sentence, case id, reference once the outbox has accepted
    API-->>Edge: JSON. No staff trace.
    Edge-->>App: The same JSON
    App-->>Cust: The holding sentence and one reference

    Note over PS,LRN: The customer already has the reference. This part takes minutes.

    PS->>TIX: ticket.requested
    TIX->>CRM: Frozen sentence, correlation id, safe summary
    TIX->>SNOW: Incident, same key, parent fingerprint if one is already open
    PS->>LRN: rca.attach
    LRN->>EV: The stored safe object. Drishti is not called a second time.
    EV-->>LRN: Safe object
    LRN->>SNOW: Sanitised RCA fields, or "RCA unavailable"
    LRN->>CRM: A short paragraph in the same language as the customer sentence
    PS->>LRN: case.completed
    LRN->>PG: Add the case to the day's containment count

    Note over NTF: cqrs-notify is not called. This case has no cooling notice and no fix-is-live notice.
```

## Where each component is

| Component | Where it appears |
|---|---|
| Customer, Mobile Banking, bank edge | The tap and the session. The edge already authenticated the customer. |
| `cqrs-api` | Checks the kill switch, the rate limit, and the reason, then forwards a masked event. |
| `cqrs-orchestrator` | Opens the case, refuses a duplicate, and freezes the sentence with the outcome. |
| `cqrs-agent` | Three iterations. No database and no Neev credential. |
| `cqrs-mcp` | Every tool call. It would refuse `get_safe_rca` if the gate had not said run. |
| `cqrs-intent` | Catalogue, rule, and fingerprint miss, so one Neev chat. |
| `cqrs-model-gateway` | The only caller of Neev. Embeddings earlier in the night, chat once on this case. |
| Neev | Batch embed, then one chat. The prompt is not stored. |
| `cqrs-context` | One payment-status read. No retry. |
| Bank APIs | That status read. Profile and name enquiry are the same service when a template needs them. This case needs the status. |
| `cqrs-knowledge` | Approved chunks only. None match. |
| `cqrs-health` | Reads the snapshot. It does not discover health itself. |
| `cqrs-decision` | `TICKET`, root-cause allowed, no retry. |
| `cqrs-evidence` | The only caller of Drishti. One call. |
| Drishti | Returns the safe object. Raw logs stay there. |
| `cqrs-guidance` | Fills the approved holding template. |
| `cqrs-tickets` | Reserves the idempotency key and writes the outbox. Later it creates the CRM case and the ServiceNow incident. |
| PostgreSQL | The case, the frozen sentence, the outbox, the vectors, the containment count. |
| Aerospike | Generation, dedup, rate limit, health, template, idempotency key. |
| Pub/Sub | `config.published`, `ticket.requested`, `rca.attach`, `case.completed`. |
| CRM and ServiceNow | One reference. The cause arrives on the ticket after the customer has it. |
| `cqrs-learning` | Attaches the RCA and counts the case. The JIRA poll is its other job, on a schedule. |
| `cqrs-projections` | Filled the health snapshot from BigQuery before this tap. |
| BigQuery | Summary counts only. |
| `cqrs-indexer` | Embedded the approved chunks the search could have hit. |
| `cqrs-admin` | A person published the module and the template this case read. |
| JIRA | The scheduled poll. Not this customer's request. |
| `cqrs-notify` | Present, and idle. It sends only "cooling has ended", "the fix is live", or a watch result. |

Internet Banking uses this same sequence behind its own panel. AI Banking enters at `cqrs-orchestrator` with the same body and does not add a service. The ops console's only door is `cqrs-admin`, which is the publish at the start of the picture.
