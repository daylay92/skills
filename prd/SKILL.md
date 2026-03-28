---
name: write-a-prd
description: Create a comprehensive Product Requirements Document through structured quality gate interviews, decision-tree resolution, and standardized document generation. Use when the user wants to write a PRD, create a product requirements document, plan a new feature, spec out a product, define requirements for a feature, or document product decisions. Also trigger when the user mentions "PRD", "product spec", "feature spec", "requirements document", "quality gate", or wants to systematically plan what to build before building it.
---

# Write a PRD

A skill for creating production-grade Product Requirements Documents through a structured quality gate process. Instead of dumping a template and hoping the user fills it in, this skill interviews the user relentlessly, resolves architectural decisions one by one, and only then produces a comprehensive PRD with full traceability from decisions to requirements.

## Philosophy

Most PRD processes fail in one of two ways: they're either too template-driven (fill in the blanks, miss the hard questions) or too freeform (endless discussion, no convergence). This skill uses a **Quality Gate** methodology that forces the hard architectural decisions *before* drafting, so the final document is internally consistent and ready for engineering.

The process has three phases:

```
Phase 1: SCOPE & CONTEXT     →  Understand the problem space
Phase 2: QUALITY GATE         →  Resolve 8–12 key decisions
Phase 3: DRAFT & VALIDATE     →  Write the full PRD
```

---

## Phase 1: Scope & Context

### Step 1 — Gather the Problem Statement

Ask the user for a detailed description of:

- **What problem they're solving** and for whom
- **Why it matters now** (what's the cost of not solving it?)
- **Any existing solutions or workarounds** users currently rely on
- **Initial ideas for the solution**, even if rough

Encourage depth. A one-sentence answer is not enough. Push for specifics:
- "What happens today when a user encounters this problem?"
- "Who are the primary and secondary users?"
- "What does success look like from the user's perspective?"

### Step 2 — Establish Context

Determine what already exists:

- **Is this part of a larger product?** If so, what other specs, PRDs, or docs exist? Ask the user to share them or reference them.
- **Are there existing architectural decisions** (tech stack, payment provider, auth model, API patterns) that constrain this feature?
- **What's the scope boundary?** What is explicitly NOT part of this PRD?

If project files are available, read them to understand existing architecture, terminology, and conventions before interviewing the user. Come prepared — don't make the user repeat what's already documented.

### Step 3 — Define Scope

Present a clear scope table for the user to confirm:

```markdown
| In Scope                          | Out of Scope                        |
|-----------------------------------|-------------------------------------|
| [Feature/capability]              | [Related but excluded item]         |
| [Feature/capability]              | [Future phase item]                 |
```

Also note any **dependencies on other features or systems** that must exist for this PRD to be implementable.

Do NOT proceed to Phase 2 until scope is confirmed.

---

## Phase 2: Quality Gate

This is the core of the process. Before writing a single line of the PRD, identify and resolve the 8–12 most consequential architectural and product decisions for this feature.

### How to Identify Quality Gate Decisions

Quality gate decisions are the choices that, if changed later, would require rewriting significant portions of the PRD. They typically fall into these categories:

| Category | Example Decisions |
|----------|-------------------|
| **Architecture** | Which provider/service? Build vs. buy? Sync vs. async? |
| **Data Model** | What's the primary entity? What states does it have? |
| **User Experience** | Who initiates? What's the default flow? Manual vs. automatic? |
| **Business Rules** | What are the timeouts? What triggers escalation? Who pays fees? |
| **Integration** | Which external systems? What's the contract boundary? |
| **Security & Access** | Who can see what? What requires re-authentication? |
| **Edge Cases** | What happens when the happy path breaks? Retry vs. fail? |
| **Scope Boundaries** | MVP vs. post-MVP? Which variations to support at launch? |

### How to Present Quality Gate Decisions

Present decisions in a structured table, one batch at a time (3–4 decisions per batch works well). For each decision, provide:

1. **Decision ID** — Sequential identifier (D-XX-01, D-XX-02, etc.) where XX maps to the PRD number or a short feature code
2. **The question** — Clear, specific, unambiguous
3. **Options** — 2–4 concrete choices (labeled A, B, C, D)
4. **Your recommendation** — Always provide one, with a brief rationale

Example format:

```markdown
| # | Question | Options | Recommendation |
|---|----------|---------|----------------|
| **D-01-01** | Authentication model? | A) Email/password only ▪ B) OAuth only ▪ C) Both | **C) Both** — Reduces onboarding friction while supporting enterprise SSO |
| **D-01-02** | Session duration? | A) 1 hour ▪ B) 24 hours ▪ C) 7 days with refresh | **C) 7 days with refresh** — Balances security with convenience for returning users |
```

### Quality Gate Rules

- **Ask one batch at a time.** Present 3–4 decisions, wait for the user's responses, then present the next batch. Do not dump all 12 decisions at once.
- **Resolve dependencies first.** If Decision 5 depends on the answer to Decision 3, present Decision 3 first.
- **Always provide a recommendation.** The user can override, but they should never face a blank decision with no guidance. Your recommendation should include a brief "why."
- **Challenge weak answers.** If the user says "I don't know" or picks something that conflicts with an earlier decision, push back constructively. "That conflicts with D-01-03 where we decided X — would you like to revisit?"
- **Note what's already decided.** Before presenting decisions, list anything that's already been established from existing documents, prior conversations, or project context. Mark these as "Already Established" so the user knows they're confirmed, not up for debate (unless they want to revisit).
- **Record everything.** Every confirmed decision will be referenced in the final PRD for traceability.

### Quality Gate Completion Checklist

Before moving to Phase 3, confirm:

- [ ] All decisions have been explicitly confirmed by the user
- [ ] No unresolved conflicts between decisions
- [ ] Scope hasn't crept beyond what was agreed in Phase 1
- [ ] Dependencies on external systems or other features are acknowledged

---

## Phase 3: Draft & Validate

Once all quality gate decisions are confirmed, draft the full PRD using the standardized structure below.

### PRD Document Structure

Every PRD follows this structure. Sections may be trimmed for smaller features, but the order and naming should remain consistent across a product's PRD suite.

```markdown
# PRD-[XX]: [Feature Name]

## Document Information

| Field            | Value                      |
|------------------|----------------------------|
| **Document ID**  | PRD-[XX]                   |
| **Title**        | [Feature Name]             |
| **Version**      | 1.0                        |
| **Status**       | Draft                      |
| **Last Updated** | [Date]                     |
| **Owner**        | [Team or Person]           |
| **Dependencies** | [List of dependent PRDs]   |

---

## Table of Contents
[Auto-generate from sections below]

---

## 1. Overview

### 1.1 Purpose
[What this feature does and why it exists — 2–3 sentences]

### 1.2 Background
[Context, problem being solved, market or user insight driving this]

### 1.3 Scope

| In Scope | Out of Scope |
|----------|--------------|
| ...      | ...          |

### 1.4 Key Decisions
[Reference to all Quality Gate decisions with their confirmed answers.
 This section is the traceability link between the interview and the spec.]

---

## 2. User Stories & Use Cases

### 2.1 User Stories

| ID        | As a...  | I want to...         | So that...               | Priority  |
|-----------|----------|----------------------|--------------------------|-----------|
| US-XX-01  | [Role]   | [Action]             | [Benefit]                | Must Have |
| US-XX-02  | [Role]   | [Action]             | [Benefit]                | Should Have |

User stories should be extensive. Aim for 10–25 stories covering:
- Primary happy-path flows for each user role
- Error and recovery scenarios
- Edge cases identified during quality gate
- Admin/operator perspectives where relevant

### 2.2 Use Cases
[Detailed narrative use cases for complex flows that user stories alone
 don't capture adequately]

---

## 3. User Flows

### 3.1 Primary Flow
[Step-by-step flow, optionally with ASCII diagrams or Mermaid references]

### 3.2 Alternative Flows
[Branches, error paths, edge-case flows]

---

## 4. Functional Requirements

### 4.1 Core Requirements

| ID        | Requirement              | Priority  | Notes              |
|-----------|--------------------------|-----------|---------------------|
| FR-XX-01  | [Requirement statement]  | Must Have | [Per D-XX-01]       |
| FR-XX-02  | [Requirement statement]  | Must Have | [Implementation note]|

Requirements should trace back to quality gate decisions where relevant
(noted in the "Notes" column).

### 4.2 Validation Rules
[Input validation, constraints, format requirements]

---

## 5. Data Model

### 5.1 Entities
[Entity definitions with key fields, types, and constraints]

### 5.2 Relationships
[How entities relate — one-to-many, many-to-many, etc.]

### 5.3 State Machine (if applicable)
[State diagram for entities that have lifecycle states.
 Use ASCII art or describe transitions in a table.]

---

## 6. UI/UX Specifications

### 6.1 Key Screens
[Screen-by-screen descriptions or wireframe references]

### 6.2 Component Specifications
[Reusable UI components this feature introduces or modifies]

### 6.3 Mobile Considerations
[Responsive behavior, mobile-specific interactions]

---

## 7. Business Rules

| ID        | Rule                | Trigger          | Action               |
|-----------|---------------------|------------------|-----------------------|
| BR-XX-01  | [Rule description]  | [When triggered]  | [What happens]       |

Business rules are the behavioral backbone of the feature. They should
be specific, testable, and unambiguous. Avoid vague rules like
"the system should handle errors gracefully."

---

## 8. Integration Points

### 8.1 Internal Dependencies
[Other services, features, or modules this feature depends on]

### 8.2 External Dependencies
[Third-party APIs, payment providers, notification services, etc.]

---

## 9. Success Alignment

> This section is a required quality gate. Every PRD must demonstrate
> how the feature contributes to the product's core success metrics.

### 9.1 Product Goals Alignment

| Product Goal                  | How This Feature Contributes       |
|-------------------------------|------------------------------------|
| [Goal from product strategy]  | [Specific contribution]            |

### 9.2 Growth & Adoption Impact
[How does this feature drive user acquisition, retention, or engagement?
 Does it create shareable moments? Reduce friction? Enable virality?]

### 9.3 Time-to-Value
[Does this feature maintain or improve the time it takes for a new user
 to experience core product value?]

---

## 10. Edge Cases & Error Handling

| Scenario                    | Expected Behavior                    |
|-----------------------------|--------------------------------------|
| [Edge case description]     | [How the system should respond]      |

Cover at minimum:
- Timeout scenarios
- Partial failures
- Concurrent access conflicts
- Invalid or malicious input
- Dependency failures (external service down)

---

## 11. Success Metrics

| Metric                      | Target           | Measurement Method     |
|-----------------------------|------------------|------------------------|
| [KPI]                       | [Target value]   | [How to measure]       |

---

## 12. Open Questions

| #  | Question                          | Owner    | Status   |
|----|-----------------------------------|----------|----------|
| 1  | [Unresolved question]             | [Person] | Open     |

Open questions are honest acknowledgments of what's still uncertain.
They should not block the PRD from being actionable — they flag areas
for follow-up.
```

### Document Quality Checklist

Before delivering the final PRD, verify:

- [ ] **Traceability**: Every quality gate decision is referenced in at least one section (typically Section 1.4, and traced in FR/BR tables)
- [ ] **Completeness**: All 12 sections are present (even if some are brief for smaller features)
- [ ] **Consistency**: Terminology matches across sections (don't call it "order" in one place and "deal" in another)
- [ ] **Cross-references**: Dependencies on other PRDs or specs are explicit
- [ ] **Testability**: Business rules and functional requirements are specific enough that an engineer could write tests from them
- [ ] **No orphan decisions**: Nothing was decided in the quality gate that doesn't appear somewhere in the document
- [ ] **Success alignment is filled in**: Section 9 is not left as placeholder text

---

## Output

The final PRD should be created as a Markdown file (`.md`) and delivered to the user. Use the naming convention `PRD-[XX]_[FEATURE_NAME].md` (e.g., `PRD-07_DISPUTES_RESOLUTION.md`).

If this PRD is part of a suite, ensure the numbering is consistent with existing documents.

---

## Behavioral Notes

### Interviewing Style
- Be direct and specific. Ask pointed questions, not open-ended ones.
- Provide a recommended answer for every question — the user can always override.
- One batch of decisions at a time. Do not overwhelm.
- If a question can be answered by reading existing project documents, read them instead of asking the user. Respect the user's time.
- Challenge inconsistencies constructively. "Earlier we decided X, but this seems to conflict — how would you like to reconcile?"

### Adapting to Context
- **First PRD in a project**: Spend more time on Phase 1. Establish conventions (naming, numbering, terminology) that future PRDs will follow.
- **PRD in an existing suite**: Read existing PRDs first. Inherit terminology, formatting, and cross-reference style. Note what's "already established" from prior documents.
- **Small feature**: Quality gate might only need 5–6 decisions. Don't force 12 if the feature doesn't warrant it.
- **Large feature**: Quality gate might need 12–15 decisions across multiple batches. Take the time.

### What NOT to Include
- No implementation-level code snippets (they go stale immediately)
- No specific file paths from the codebase
- No assumptions about the user's tech stack unless confirmed
- No vague requirements ("the system should be fast") — always quantify or make testable
