# Feature Specification: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`  
**Created**: [DATE]  
**Status**: Draft  
**Input**: User description: "$ARGUMENTS"

## Gating Status *(mandatory — Constitution §V Gatekeeping Before Code)*

> Per Constitution P5, this spec MUST NOT advance to `/speckit-plan` until `/speckit-clarify`
> has resolved all clarifications, and MUST NOT advance to `/speckit-implement` until the
> constitution-grade checklist (`checklists/constitution.md`) shows zero `[Gap]` markers
> on blocking items.

| Gate | Required artifact | Status | Last passed (date · who · artifact version) |
|------|-------------------|--------|---------------------------------------------|
| `/speckit-clarify` before `/speckit-plan` | All `[NEEDS CLARIFICATION]` markers resolved | ☐ Not yet | — |
| `/speckit-checklist` (constitution) before `/speckit-implement` | `checklists/constitution.md` with zero `[Gap]` on blocking items | ☐ Not yet | — |

**Toolchain note (TODO upstream)**: `check-prerequisites.sh` currently requires `plan.md`
to exist before any post-spec command runs. This inverts the constitutional gate order.
Workaround: invoke with `--paths-only`. Permanent fix lives in the speckit script and is
out of scope for this template.

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.
  
  Assign priorities (P1, P2, P3, etc.) to each story, where P1 is the most critical.
  Think of each story as a standalone slice of functionality that can be:
  - Developed independently
  - Tested independently
  - Deployed independently
  - Demonstrated to users independently
-->

### User Story 1 - [Brief Title] (Priority: P1)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently - e.g., "Can be fully tested by [specific action] and delivers [specific value]"]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]
2. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

### User Story 2 - [Brief Title] (Priority: P2)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

### User Story 3 - [Brief Title] (Priority: P3)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

[Add more user stories as needed, each with an assigned priority]

### Edge Cases

<!--
  ACTION REQUIRED: list edge cases that arise from boundaries, invalid inputs, and
  system-error conditions. Each edge case MUST be reachable from at least one bucket
  declared in "Test Coverage Categories" below.
-->

- What happens when [boundary condition]?
- How does system handle [error scenario]?

## Test Coverage Categories *(mandatory — Constitution §II Zero Happy-Path-Only)*

> Per Constitution P2, every use case MUST cover the four categories below. Reject
> any spec where any category is empty. The four categories are exhaustive — anything
> outside them is, by definition, untested.

| Category | What it covers | Where covered (cross-reference) |
|----------|----------------|--------------------------------|
| **Valid-typical** | A representative success input that is neither boundary nor edge. | [User Story X · Acceptance Scenario Y] |
| **Boundary** | Inputs at `value-1 / value / value+1` for every constrained input. See "Boundary Values" section. | [Boundary Values + Edge Cases] |
| **Invalid** | Inputs that violate the equivalence-class rules. See "Equivalence Classes" section. | [Equivalence Classes (invalid column) + User Story for invalid input] |
| **System-error** | The system's response when a dependency fails (datastore down, timeout, throttle, partial-write). | [User Story for degradation + Edge Cases · service degradation] |

## Requirements *(mandatory)*

### Inputs *(mandatory — Constitution §"Workflow & Quality Gates")*

| Name | Type | Required | Validation rules | Canonicalization |
|------|------|----------|------------------|-------------------|
| [input_name] | [type] | yes/no | [length, format, domain rules] | [trim, casefold, normalize…] |

### Outputs *(mandatory)*

| Scenario | HTTP status | Body shape (high-level) |
|----------|-------------|--------------------------|
| [success scenario] | [code] | [shape] |

### Errors *(mandatory if feature can fail — Constitution §IV Error Leakage Forbidden)*

| Internal code | HTTP status | Client message (generic, non-leaky) | Internal log message (precise) | Notes on leakage budget |
|---------------|-------------|--------------------------------------|--------------------------------|--------------------------|
| [ERR_XXX] | [code] | [user-safe text] | [precise text for ops] | [timing class, what MUST NOT appear] |

**Leakage prohibitions**: client-visible error responses MUST NOT contain — (1) the
field name identifying which sensitive credential collided, (2) stack traces,
(3) internal identifiers, (4) query text, (5) infrastructure detail, (6) any signal
that distinguishes "exists vs not exists" through body shape, status code, or response
timing.

**Timing-stability requirement**: declare in Success Criteria a measurable threshold
(e.g., p95 delta < N ms over M paired requests). The threshold MUST be a number;
phrases like "stable" or "consistent" without a number are a Gap.

### Side Effects *(mandatory)*

- Persistence: [what is written to durable storage]
- Events: [what is published]
- External calls: [what other services are invoked]

### Business Rules *(mandatory)*

- [Invariant or rule the domain MUST maintain — e.g., "two accounts MUST NOT share a canonical email"]

<!--
  ACTION REQUIRED: The content in this section represents placeholders.
  Fill them out with the right functional requirements.
-->

### Functional Requirements

- **FR-001**: System MUST [specific capability, e.g., "allow users to create accounts"]
- **FR-002**: System MUST [specific capability, e.g., "validate email addresses"]  
- **FR-003**: Users MUST be able to [key interaction, e.g., "reset their password"]
- **FR-004**: System MUST [data requirement, e.g., "persist user preferences"]
- **FR-005**: System MUST [behavior, e.g., "log all security events"]

*Example of marking unclear requirements:*

- **FR-006**: System MUST authenticate users via [NEEDS CLARIFICATION: auth method not specified - email/password, SSO, OAuth?]
- **FR-007**: System MUST retain user data for [NEEDS CLARIFICATION: retention period not specified]

### Key Entities *(include if feature involves data)*

- **[Entity 1]**: [What it represents, key attributes without implementation]
- **[Entity 2]**: [What it represents, relationships to other entities]

## ISTQB Test Design Artifacts *(mandatory — Constitution §I ISTQB-First)*

> Per Constitution P1, every spec MUST apply the four ISTQB Ch.4 techniques as
> structured artifacts (not prose). Missing or prose-only sections fail the
> constitution-grade checklist regardless of how good the prose is.

### Equivalence Classes

| Input | Valid classes | Invalid classes |
|-------|---------------|-----------------|
| [input_name] | [class A: description, class B: description] | [class X: description, class Y: description] |

### Boundary Values

| Input | Lower boundary (`min-1 / min / min+1`) | Upper boundary (`max-1 / max / max+1`) | Sample values to test |
|-------|----------------------------------------|----------------------------------------|------------------------|
| [input_name] | [n-1 / n / n+1] | [m-1 / m / m+1] | [concrete values] |

### Decision Table

Conditions are dimensions of input validity or system state. Actions are the system's
deterministic response. The table MUST be exhaustive over the conditions that
materially affect the response.

| # | Condition 1 | Condition 2 | … | Action |
|---|-------------|-------------|---|--------|
| 1 | [T/F] | [T/F] | … | [accept / reject-as-invalid / reject-as-conflict / throttle / system-error] |

## State Machine *(mandatory if feature is stateful — Constitution §III States Must Be Explicit)*

> Per Constitution P3, declare states, allowed transitions, AND forbidden transitions.
> Anything not declared forbidden will be assumed permitted by AI implementers — and
> that is where the expensive bugs live.

### Allowed States (closed set)

- `state_a` — [meaning, when an account is in this state]
- `state_b` — [meaning]

### Allowed Transitions

| From | Event | To | Guards |
|------|-------|----|--------|
| (none) | [trigger] | `state_a` | [initial-creation conditions] |
| `state_a` | [trigger] | `state_b` | [conditions and side effects] |

### Forbidden Transitions

- `state_a` → `state_x` — Reason: [why this MUST NOT happen]
- `state_b` → `state_a` — Reason: [why this MUST NOT happen]

> **Exhaustiveness check**: for every pair `(from, to)` where `from ∈ AllowedStates`
> and `to ∈ AllowedStates ∪ {(none)}`, the pair MUST appear either in "Allowed
> Transitions" or in "Forbidden Transitions". Pairs not declared in either bucket are
> a Gap.

## Success Criteria *(mandatory)*

<!--
  ACTION REQUIRED: Define measurable success criteria.
  These must be technology-agnostic and measurable.

  Constitution coupling:
  - If the feature falls under P4 (any error response leaving the system), AT LEAST ONE
    SC MUST quantify the timing-leak budget as a number (e.g., "p95 timing delta between
    paired conflict / non-conflict requests is under 25 ms over 1000 paired samples").
    Phrases like "approximately stable" or "indistinguishable" without a number are a Gap.
-->

### Measurable Outcomes

- **SC-001**: [Measurable metric, e.g., "Users can complete account creation in under 2 minutes"]
- **SC-002**: [Measurable metric, e.g., "System handles 1000 concurrent users without degradation"]
- **SC-003**: [User satisfaction metric, e.g., "90% of users successfully complete primary task on first attempt"]
- **SC-004**: [Business metric, e.g., "Reduce support tickets related to [X] by 50%"]

## Assumptions

<!--
  ACTION REQUIRED: The content in this section represents placeholders.
  Fill them out with the right assumptions based on reasonable defaults
  chosen when the feature description did not specify certain details.
-->

- [Assumption about target users, e.g., "Users have stable internet connectivity"]
- [Assumption about scope boundaries, e.g., "Mobile support is out of scope for v1"]
- [Assumption about data/environment, e.g., "Existing authentication system will be reused"]
- [Dependency on existing system/service, e.g., "Requires access to the existing user profile API"]
