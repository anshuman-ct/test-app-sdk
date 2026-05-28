# Product Backlog — Intelligent User Failure Capture SDK

## Backlog Summary
- Source: `artifacts/brd.md`
- Goal: Convert BRD requirements into sprint-ready user stories with Given/When/Then acceptance criteria.
- Scope emphasis: MVP delivery in <3 months, under $100k, webhook-only integration, single-tenant SaaS option.

## Epic 1 — SDK Instrumentation & Event Capture (MVP)
### Story PB-001 (P1)
**Title:** SDK async initialization and capture start

**User Story:** As a frontend engineer, I want the SDK to initialize asynchronously with an API key so capture starts quickly without blocking app load.

**Acceptance Criteria (Given/When/Then):**
1. Given a valid API key and app-ready state in an SPA, when the SDK initializes, then event capture starts within 2 seconds.
2. Given an invalid API key, when initialization runs, then capture is disabled and a non-blocking error is logged.
3. Given network unavailable at initialization, when local buffering is enabled, then events are queued locally and uploaded after reconnect.

**Linked FRs:** FR-001

### Story PB-002 (P1)
**Title:** Core interaction event recording for replay

**User Story:** As a frontend engineer, I want click/input/scroll/navigation events recorded with context so replay can reconstruct user behavior.

**Acceptance Criteria (Given/When/Then):**
1. Given a user click/input/scroll/navigation event, when it occurs, then the system records timestamp and route context.
2. Given a route change in an SPA, when the route transition completes, then subsequent events are associated to the new route context.
3. Given a session upload succeeds, when replay is opened, then recorded events appear in chronological order.

**Linked FRs:** FR-002

## Epic 2 — Failure Detection & Incident Enrichment (MVP)
### Story PB-003 (P1)
**Title:** Runtime error and console capture

**User Story:** As a frontend engineer, I want runtime errors captured with technical metadata so I can diagnose root causes faster.

**Acceptance Criteria (Given/When/Then):**
1. Given an unhandled exception or rejected promise, when it occurs, then stack trace, route, and release version are attached to incident context.
2. Given source maps are unavailable, when a minified stack is captured, then raw trace is stored and symbolication status is marked unavailable.
3. Given a console error is emitted, when captured, then it is linked to the relevant session timeline.

**Linked FRs:** FR-003

### Story PB-004 (P1)
**Title:** Rage click and dead click detection

**User Story:** As a frontend engineer, I want rage/dead click heuristics so impactful UX failures are detected automatically.

**Acceptance Criteria (Given/When/Then):**
1. Given 3 or more clicks occur within 1.5 seconds inside a 24px radius and no DOM state change follows in 800ms, when evaluated, then an incident is classified as rage click.
2. Given a click event causes no visual state change, navigation, or network call within 1 second, when evaluated, then an incident is classified as dead click.
3. Given heuristic conditions are not met, when evaluation completes, then no rage/dead click incident is created.

**Linked FRs:** FR-004, FR-005

### Story PB-005 (P1)
**Title:** Failure screenshot capture around incident

**User Story:** As a frontend engineer, I want before/after screenshots around failure moments so I can understand UI state quickly.

**Acceptance Criteria (Given/When/Then):**
1. Given a P1 failure is detected, when capture triggers, then screenshots are taken within 1 second before and after the event and attached to the incident payload.
2. Given screenshot capture is blocked by browser policy, when incident is generated, then the payload marks `screenshot_unavailable=true` and preserves the incident.
3. Given screenshot processing fails transiently, when retry policy executes, then capture retries without blocking incident creation.

**Linked FRs:** FR-007

### Story PB-006 (P2)
**Title:** Form frustration detection

**User Story:** As a QA lead, I want repeated failed form submissions detected so we can prioritize problematic form experiences.

**Acceptance Criteria (Given/When/Then):**
1. Given a form is submitted at least twice with validation errors inside 3 minutes, when threshold is exceeded, then an incident is classified as form frustration.
2. Given a user corrects inputs and succeeds on second attempt, when submission succeeds within threshold, then no form frustration incident is created.
3. Given the same form keeps failing after threshold, when additional failures occur, then they are counted under the same incident pattern for trend analysis.

**Linked FRs:** FR-006

## Epic 3 — Replay Investigation Experience (MVP)
### Story PB-007 (P1)
**Title:** Synchronized replay timeline with console/network panes

**User Story:** As a frontend engineer, I want synchronized replay, console, and network views so I can diagnose incidents in one place.

**Acceptance Criteria (Given/When/Then):**
1. Given replay is loaded, when the timeline scrubber is moved, then UI state, console pane, and network pane synchronize to the selected timestamp.
2. Given missing network packets at a time segment, when scrubber enters that segment, then viewer shows a gap indicator and playback continuity is preserved.
3. Given session data is complete, when replay reaches incident timestamp, then linked failure markers are visible on the timeline.

**Linked FRs:** FR-008

## Epic 4 — Incident Delivery & Integrations (MVP)
### Story PB-008 (P1)
**Title:** Webhook incident delivery with retries

**User Story:** As a support engineer, I want incident webhooks delivered quickly so incidents flow into our existing workflows.

**Acceptance Criteria (Given/When/Then):**
1. Given an incident is created and webhook endpoint is healthy, when dispatch occurs, then payload is delivered within 10 seconds p95.
2. Given endpoint returns 5xx or times out, when retry policy runs, then delivery retries with exponential backoff and logs outcomes.
3. Given payload contract version is configured, when webhook is sent, then payload includes incident id, failure type, replay URL, and metadata summary.

**Linked FRs:** FR-010

## Epic 5 — Tenant Isolation & Privacy Controls (MVP)
### Story PB-009 (P1)
**Title:** Tenant-scoped data isolation

**User Story:** As a customer admin, I want strict tenant isolation so my organization’s incident and replay data remains segregated.

**Acceptance Criteria (Given/When/Then):**
1. Given a user authenticated for tenant A, when querying incidents/replays, then only tenant A records are returned.
2. Given a cross-tenant identifier injection attempt, when request is processed, then access is denied and logged as a security event.
3. Given single-tenant deployment mode, when environment is provisioned, then storage and access controls are isolated per tenant.

**Linked FRs:** FR-011

### Story PB-010 (P1)
**Title:** Configurable masking and redaction before transmission

**User Story:** As a security reviewer, I want configurable DOM masking/redaction so sensitive data is not captured or transmitted.

**Acceptance Criteria (Given/When/Then):**
1. Given configured masking selectors, when capture occurs, then matched fields are redacted before transmission.
2. Given selector misconfiguration, when config validation runs, then warning is surfaced and high-risk default masks remain active.
3. Given redaction rules change, when update is saved, then changes are audit-logged.

**Linked FRs:** FR-012

## Epic 6 — Failure Insights Dashboard (Post-MVP / Stretch)
### Story PB-011 (P2)
**Title:** Failure trend dashboard by type and time range

**User Story:** As an engineering manager, I want failure trends by type and period so I can track reliability progress.

**Acceptance Criteria (Given/When/Then):**
1. Given a selected time range (24h/7d/30d), when dashboard loads, then incident counts by failure type and trendline are displayed.
2. Given no incidents in selected range, when dashboard renders, then empty-state messaging and zero baseline are shown.
3. Given filters are changed, when dashboard refreshes, then displayed totals and trendline reflect new filter conditions.

**Linked FRs:** FR-009

## Milestone Plan
- **Milestone M1 (Weeks 1–2):** PB-001, PB-002, PB-003
- **Milestone M2 (Weeks 3–4):** PB-004, PB-005, PB-008
- **Milestone M3 (Weeks 5–6):** PB-007, PB-009, PB-010
- **Milestone M4 (Weeks 7–8 / Stretch):** PB-006, PB-011 + hardening/UAT

## Notes on Prioritization
- P1 stories map directly to MVP commitments and launch constraints.
- P2 stories are valuable but can be sequenced after core failure-capture loop is stable.
