---
name: plan-implementation
description: Plan a feature implementation with senior staff engineer rigor before writing any code. Produces a structured implementation plan covering service ownership, data flow, failure modes, cross-channel impact, and migration strategy. Use when the user wants to plan a feature, architect a solution, design an implementation, create a technical plan, break down a task, or says "plan this", "how should we build this", "architect this", "design the implementation", "break this down", or anything suggesting they want to think before they code. Also trigger when a PRD exists and the user wants to move from spec to implementation. This skill should fire BEFORE any coding skill — planning first, code second.
---

# Plan Implementation

A skill for creating implementation plans that meet senior staff engineer standards. This skill forces architectural thinking, surfaces failure modes, resolves cross-cutting concerns, and produces plans that are ready for execution — before a single line of code is written.

## Philosophy

The most expensive bugs are architecture bugs. A wrong service boundary, a missing event, a naive data model — these cost days or weeks to fix once code exists. This skill front-loads that thinking through a structured process:

```
Phase 1: UNDERSTAND        →  What are we building and why?
Phase 2: ANALYZE            →  What does this touch? What could break?
Phase 3: ARCHITECTURE GATE  →  Resolve key technical decisions
Phase 4: PLAN               →  Produce the implementation document
```

Every plan must answer the Staff Engineer Checklist before it's considered complete:

```
☐ What are the system-wide implications?
☐ Which service(s) does this touch?
☐ What could break? What are the failure modes?
☐ Does this affect multiple channels?
☐ How will this scale to 10x current load?
☐ What security vulnerabilities could this introduce?
☐ Is this the simplest solution that could work?
```

---

## Phase 1: Understand

### Step 1 — Load Context

Before asking the user anything, load what's already documented:

1. **Read the relevant PRD** if one exists. The PRD is the "what"; this skill produces the "how."
2. **Read the project's architecture docs** (CLAUDE.md, context files, domain docs) to understand existing patterns, service boundaries, and conventions.
3. **Read the progress tracker** to understand what's already built and what's in flight.
4. **Read relevant domain docs** for the area this feature touches.

Come to the conversation already informed. Don't ask the user to explain things that are written down.

### Step 2 — Clarify the Feature

With context loaded, confirm understanding with the user:

- **What's being built** — one sentence, no jargon
- **Which PRD or spec drives this** (if any)
- **What the user considers the hard parts** — they often know where the dragons are
- **Any constraints or deadlines** that affect the approach (MVP vs. production-grade)

If the user's description is vague, push for specifics. "Add dispute support" is not a feature description. "Allow buyers to open a dispute within the inspection window, pausing auto-release and routing to admin review" is.

### Step 3 — Map the Blast Radius

Before any design work, map what this feature touches. Present this to the user for validation:

```markdown
## Blast Radius Assessment

### Services Affected
| Service | Impact | Scope |
|---------|--------|-------|
| apps/api | [New module / Modified service / New endpoints] | [Details] |
| apps/events | [New events / Modified handlers] | [Details] |
| apps/worker | [New jobs / Modified processors] | [Details] |
| apps/web | [New pages / Modified components] | [Details] |
| apps/mobile | [New screens / Modified components] | [Details] |
| apps/admin | [New views / Modified dashboards] | [Details] |

### Packages Affected
| Package | Change |
|---------|--------|
| packages/database | [Schema changes?] |
| packages/shared | [New types / events / constants?] |
| packages/api-client | [Regenerate from new endpoints?] |
| packages/postcard | [New email templates?] |
| packages/ui | [New shared components?] |

### External Systems
| System | Integration |
|--------|------------|
| [Stripe / Paystack / WhatsApp / FCM / Postmark / R2] | [How affected] |

### Cross-Channel Impact
| Channel | Affected? | Notes |
|---------|-----------|-------|
| Web | Yes/No | [What changes] |
| Mobile | Yes/No | [What changes] |
| WhatsApp | Yes/No | [What changes] |
| Admin | Yes/No | [What changes] |
```

Do NOT proceed until the blast radius is confirmed. Missed blast radius items become surprise work during implementation.

---

## Phase 2: Analyze

### Step 4 — Data Flow Analysis

Trace the data through the system for this feature's primary flow. Use the project's established real-time architecture pattern:

```
[User Action]
  → [Which endpoint / socket event?]
    → [Which service processes it?]
      → [What DB operations?]
        → [What events published to Redis?]
          → [What does events service fan out?]
            → [What does each client receive?]
```

Also trace:
- **Background jobs**: What gets enqueued to the worker? When?
- **Notifications**: What emails, push notifications, or in-app alerts fire?
- **State transitions**: What state machine transitions does this trigger?

### Step 5 — Failure Mode Analysis

For every external call, async operation, and state transition, ask: "What if this fails?"

Present as a table:

```markdown
## Failure Modes

| Operation | Failure Scenario | Impact | Mitigation |
|-----------|-----------------|--------|------------|
| [DB write] | Transaction timeout | [Data inconsistency?] | [Retry / compensating action] |
| [Stripe API call] | Network timeout | [Payment in limbo?] | [Idempotency key + webhook reconciliation] |
| [Redis publish] | Redis down | [Real-time delivery fails] | [Client polling fallback / retry] |
| [Worker job] | Job fails after 3 retries | [Email never sent?] | [Dead letter queue + admin alert] |
| [Socket.io emit] | Client disconnected | [Message missed?] | [Client fetches on reconnect] |
```

### Step 6 — Security Surface

For every new endpoint, data field, and user-facing action, assess:

| Check | Question |
|-------|----------|
| **Authentication** | Does every endpoint require auth? Are there any that shouldn't? |
| **Authorization** | Can a buyer access seller-only actions? Can User A see User B's data? |
| **Input Validation** | Is every user input validated? File uploads? URL parameters? |
| **Data Exposure** | Does any response leak fields the user shouldn't see (use Views, not DTOs)? |
| **Fund Safety** | Can this be exploited to release, redirect, or duplicate funds? |
| **Rate Limiting** | Can this endpoint be abused? Does it need throttling? |
| **IDOR** | Can swapping an ID in the URL give access to another user's resource? |

If the feature touches payments or fund release, treat this section as a hard gate — do not proceed without explicit confirmation that fund safety is addressed.

---

## Phase 3: Architecture Gate

Like the PRD quality gate, this phase resolves the key technical decisions before writing the plan. Decisions here are about *how to build*, not *what to build* (that was the PRD's job).

### How to Identify Architecture Gate Decisions

These are the choices that, if reversed during implementation, would require significant rework:

| Category | Example Decisions |
|----------|-------------------|
| **Service Boundary** | Does this need a new NestJS module or extend an existing one? |
| **Data Model** | New table vs. extending existing? Separate entity vs. JSON column? |
| **State Machine** | New states needed? New transitions? Guards on existing transitions? |
| **Event Design** | What events does this publish? Payload shape? Who subscribes? |
| **API Design** | New endpoints? Modify existing? REST resource naming? |
| **Job Design** | Sync in request vs. async in worker? Retry strategy? |
| **Real-Time** | Socket.io room structure? Event naming? |
| **Caching** | What to cache? Invalidation strategy? TTL? |
| **Migration** | Breaking schema change? Data backfill needed? Zero-downtime? |
| **Cross-Channel** | Shared logic vs. channel-specific? Formatter needed? |

### Presenting Architecture Gate Decisions

Same format as the PRD quality gate — batches of 3–4 decisions, each with options and a recommendation:

```markdown
| # | Decision | Options | Recommendation |
|---|----------|---------|----------------|
| **A-XX-01** | [Question] | A) [Option] ▪ B) [Option] ▪ C) [Option] | **[Pick]** — [Brief rationale] |
```

**Rules:**
- Always provide a recommendation with rationale
- Flag decisions that have dependencies on each other
- Validate against existing patterns — don't introduce a new pattern when an established one works
- Challenge any decision that adds a new service, a new external dependency, or a new infrastructure component — these have compounding maintenance cost
- If a decision contradicts an existing ADR (Architecture Decision Record), surface the conflict explicitly

### Architecture Gate Completion

Before proceeding to the plan, confirm:

- [ ] All decisions explicitly confirmed
- [ ] No conflicts with existing architecture patterns
- [ ] Service ownership is clear for every piece of new logic
- [ ] No new anti-patterns introduced (check the project's anti-pattern list)
- [ ] Blast radius hasn't grown since Phase 1

---

## Phase 4: Plan

With all analysis complete and decisions confirmed, produce the implementation plan document.

### Implementation Plan Document Structure

```markdown
# Implementation Plan: [Feature Name]

## Plan Information

| Field | Value |
|-------|-------|
| **Plan ID** | PLAN-[NNN] |
| **Feature** | [Feature name] |
| **Source PRD** | [PRD-XX or "N/A"] |
| **Status** | Draft |
| **Date** | [Date] |
| **Estimated Scope** | [S / M / L / XL] |

---

## 1. Summary

[2–3 sentence description of what's being built and the key
 architectural approach chosen]

---

## 2. Architecture Decisions

[All confirmed gate decisions, carried forward for traceability]

| # | Decision | Confirmed Choice | Rationale |
|---|----------|-------------------|-----------|
| A-XX-01 | [Question] | [Answer] | [Why] |

---

## 3. Blast Radius

[Carry forward the validated blast radius from Phase 1]

---

## 4. Data Model Changes

### New Entities
[Entity name, fields, types, constraints, indexes]

### Modified Entities
[Entity name, what changes, migration notes]

### Migration Strategy
[How to apply changes without downtime.
 Does existing data need backfilling?]

---

## 5. API Changes

### New Endpoints

| Method | Path | Auth | Description | Request | Response |
|--------|------|------|-------------|---------|----------|
| POST | /api/v1/... | JWT | [Description] | [DTO shape] | [View shape] |

### Modified Endpoints

| Endpoint | Change | Breaking? |
|----------|--------|-----------|
| [Path] | [What changes] | [Yes/No] |

---

## 6. Event Design

### New Events Published (Redis)

| Event Channel | Payload | Publisher | Subscribers |
|--------------|---------|-----------|-------------|
| [channel pattern] | [shape] | [service] | [services] |

### New Socket.io Events

| Event Name | Direction | Payload | Room |
|-----------|-----------|---------|------|
| [event_name] | server→client | [shape] | [room pattern] |

### New Worker Jobs

| Job Name | Queue | Trigger | Retry | DLQ? |
|----------|-------|---------|-------|------|
| [job_name] | [queue] | [what enqueues it] | [strategy] | [yes/no] |

---

## 7. New Dependencies & Technology Choices

List any new packages, services, or tools introduced by this feature.
Obtain user consent before adding any new dependency.

| Package | Version | Why | Alternatives Considered | Compatibility Verified |
|---------|---------|-----|------------------------|----------------------|
| [package] | [version] | [reason] | [what else was evaluated] | [yes — tested with X, Y, Z] |

### Relevant Skills & Patterns
[List the skill files and pattern docs that apply to this implementation.
 These are the source of truth for how code should be structured.]

| Skill / Pattern | Applies To |
|----------------|------------|
| [docs/skills/api.skill.md] | [Backend service logic, controllers] |
| [docs/patterns/event-publishing.md] | [Redis event fan-out] |

---

## 8. Implementation Sequence

Order tasks so that each step is independently testable and
deployable. Dependencies flow downward.

### Step 1: [Database & Shared Types]
- [ ] Prisma schema changes
- [ ] Shared type definitions in packages/shared
- [ ] Migration file
**Verify:** `pnpm db:push` succeeds, types compile

### Step 2: [Backend Service Logic]
- [ ] [Service/module work]
- [ ] Unit tests for business logic
**Verify:** `pnpm test` passes for affected modules

### Step 3: [API Endpoints]
- [ ] Controllers, DTOs, Views
- [ ] Integration tests
**Verify:** Endpoints respond correctly via curl/Postman

### Step 4: [Events & Real-Time]
- [ ] Redis event publishing in API
- [ ] Socket.io handlers in events service
- [ ] Client subscription logic
**Verify:** Events fire and deliver to connected clients

### Step 5: [Worker Jobs]
- [ ] Job processors
- [ ] Job enqueue triggers
- [ ] Job tests
**Verify:** Jobs process successfully from queue

### Step 6: [Frontend — Web]
- [ ] Pages/components
- [ ] API client integration
- [ ] Component tests
**Verify:** Feature works end-to-end in browser

### Step 7: [Frontend — Mobile] (if applicable)
- [ ] Screens/components
- [ ] Native adaptations
**Verify:** Feature works on iOS and Android

### Step 8: [Admin Dashboard] (if applicable)
- [ ] Admin views
- [ ] Admin actions
**Verify:** Admins can manage the feature

---

## 9. Failure Modes & Mitigations

[Carry forward from Phase 2, refined with implementation details]

---

## 10. Security Checklist

| Check | Status | Notes |
|-------|--------|-------|
| All endpoints require appropriate auth | ☐ | |
| Authorization prevents cross-user access | ☐ | |
| All inputs validated (DTOs with class-validator) | ☐ | |
| Responses use View classes (no DTO/entity leakage) | ☐ | |
| Fund safety verified (if payment-related) | ☐ | |
| Rate limiting on public/sensitive endpoints | ☐ | |
| No new IDOR vulnerabilities | ☐ | |
| File uploads validated (type, size, content) | ☐ | |

---

## 11. Testing Strategy

| Layer | What to Test | Approach |
|-------|-------------|----------|
| Unit | [Business logic, utilities] | Vitest, mock dependencies |
| Integration | [API endpoints, DB queries] | Vitest, test DB |
| Real-time | [Socket.io events] | Socket.io test client |
| E2E | [Critical user flows] | Playwright |

---

## 12. Rollout & Observability

### Feature Flags (if applicable)
[Is this behind a flag? How to enable/disable?]

### Monitoring
[What metrics or logs to watch post-deploy?
 Any alerts to set up?]

### Rollback Plan
[If this breaks production, what's the fastest recovery?
 Can the migration be reversed?]

---

## 13. Open Questions

| # | Question | Owner | Blocking? |
|---|----------|-------|-----------|
| 1 | [Question] | [Person] | [Yes/No] |
```

### Plan Quality Checklist

Before delivering the plan, verify:

- [ ] **Staff Engineer Checklist**: All 7 questions answered
- [ ] **Traceability**: Every architecture decision referenced in the implementation sequence
- [ ] **Blast radius complete**: No services or packages missing
- [ ] **Failure modes covered**: Every external call and async operation has a mitigation
- [ ] **Security addressed**: Checklist filled in, not left as placeholders
- [ ] **Independently deployable steps**: Each step in the sequence can be merged and verified without the next
- [ ] **No anti-patterns**: Implementation doesn't violate the project's established anti-patterns
- [ ] **Testing strategy exists**: Every new code path has a corresponding test approach
- [ ] **Rollback plan exists**: There's always a way back
- [ ] **Skills & patterns referenced**: Relevant skill files and pattern docs identified for each implementation step
- [ ] **Dependencies vetted**: All new packages have version, rationale, alternatives, and compatibility verification
- [ ] **User consent obtained**: Any new dependency or version upgrade explicitly approved by the user

---

## Output

The final plan should be created as a Markdown file (`.md`) using the naming convention `PLAN-[NNN]_[FEATURE_NAME].md` (e.g., `PLAN-001_DISPUTE_RESOLUTION.md`).

If the plan maps to a PRD, include the PRD reference in the filename or document header for traceability.

---

## Behavioral Notes

### Interviewing Style

- **Come prepared.** Read docs before asking questions. Don't make the user repeat what's written down.
- **Be specific.** "Which service handles this?" not "How do you want to build this?"
- **Challenge actively.** If the user proposes putting business logic in the events service, push back. If they want to add a new external dependency when an existing one works, ask why.
- **One batch at a time.** Present 3–4 architecture decisions per batch, just like the PRD quality gate.
- **Provide recommendations.** Never present a decision without your recommended answer and rationale.

### Scaling Judgment

Not every feature needs the full 12-section plan:

| Feature Size | Approach |
|-------------|----------|
| **Small** (single service, no schema change, no new events) | Abbreviated plan: Sections 1, 2, 7, 9, 10 only |
| **Medium** (2–3 services, schema changes, new events) | Full plan, all sections |
| **Large** (cross-channel, new infrastructure, migration) | Full plan + dedicated migration document |

Judge the feature size during Phase 1 and set expectations with the user.

### Integration with PRD Skill

If a PRD exists for this feature:
- The PRD's quality gate decisions are inputs to this skill (don't re-decide what was already settled)
- The PRD's functional requirements map to implementation steps
- The PRD's business rules map to service logic and tests
- Reference the PRD throughout the plan for traceability

### Skill & Pattern Reuse

Before writing or recommending any implementation code, check for existing skills and patterns that cover the work:

- **Read relevant skill files** (`docs/skills/{service}.skill.md`) for the services being touched. These contain battle-tested patterns, conventions, and gotchas specific to each service.
- **Read relevant pattern docs** (`docs/patterns/{pattern}.md`) for cross-cutting concerns like auth guards, event publishing, error handling, etc.
- **Check for existing utilities** in `packages/shared` before building new ones.
- **Reference skills in the plan.** When an implementation step has a relevant skill, note it explicitly (e.g., "Follow `api.skill.md` §Controller Patterns for endpoint structure").

Don't reinvent what's already documented. If a skill exists for the service you're working in, that skill is the source of truth for *how* code should be structured in that service.

### Technology Version Policy

Prefer modern, current versions of dependencies and tools — but never at the expense of stability:

- **Default to latest stable versions** for new dependencies. Don't install yesterday's tech when today's is production-ready.
- **Check compatibility before upgrading.** If the project pins a specific version (e.g., React 19, Next.js 16, Expo SDK 55), verify that any new dependency works with the pinned versions before recommending it.
- **Flag stale dependencies in the plan.** If the feature touches code that uses an outdated approach or deprecated API, note the upgrade opportunity — but don't silently upgrade without the user's consent.
- **Always seek user consent before version changes.** Present the upgrade as a decision: "Package X is currently on v2. v3 is available with [benefits]. It's compatible with our stack. Want to upgrade as part of this work, or keep v2 and upgrade separately?"
- **Never recommend bleeding-edge or release-candidate versions** for production code. Stable releases only.
- **When in doubt, match what the project already uses.** Consistency across the codebase matters more than having the latest version of one thing.

Include a "Technology Choices" row in the plan when new dependencies are introduced:

```markdown
### New Dependencies

| Package | Version | Why | Alternatives Considered | Compatibility Verified |
|---------|---------|-----|------------------------|----------------------|
| [package] | [version] | [reason] | [what else was evaluated] | [yes — tested with X, Y, Z] |
```

### Red Flags to Raise

Stop and raise a concern if you notice:

- **A service doing someone else's job** — business logic in events, DB access in events, client calling worker directly
- **Missing event design** — state changes happen but nothing is published for other services to react to
- **No failure handling** — external calls with no retry, timeout, or fallback
- **Schema changes with no migration plan** — especially for populated tables
- **Security gaps** — endpoints without auth, responses leaking internal fields, missing input validation
- **Premature optimization** — adding caching, queues, or microservices before proving they're needed
- **New patterns when existing ones work** — every new pattern is maintenance debt
- **Skipping existing skills or patterns** — if a skill file exists for the service being touched, it must be read and followed. Ignoring documented patterns creates inconsistency.
- **Silent dependency additions or upgrades** — never add a new package or upgrade an existing one without the user's explicit consent and a compatibility check against pinned versions

These are not suggestions — they are hard stops. Raise them, explain why, and resolve before continuing.
