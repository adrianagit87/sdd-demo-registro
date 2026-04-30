# Feature Specification: User Registration Endpoint (template-aligned)

**Feature Branch**: `002-user-registration`
**Created**: 2026-04-30
**Status**: Draft
**Input**: User description: "Endpoint de registro de usuario para una plataforma de e-learning. POST /api/users/register. Inputs: email, username, password, age. Reglas de negocio detalladas: las daremos cuando el skill las pida."

## Gating Status *(mandatory — Constitution §V Gatekeeping Before Code)*

> Per Constitution P5, this spec MUST NOT advance to `/speckit-plan` until `/speckit-clarify`
> has resolved all clarifications, and MUST NOT advance to `/speckit-implement` until the
> constitution-grade checklist (`checklists/constitution.md`) shows zero `[Gap]` markers
> on blocking items.

| Gate | Required artifact | Status | Last passed (date · who · artifact version) |
|------|-------------------|--------|---------------------------------------------|
| `/speckit-clarify` before `/speckit-plan` | All `[NEEDS CLARIFICATION]` markers resolved | ☑ Pre-resolved | 2026-04-30 · adriana.troche · spec.md@002 — Q1=B / Q2=C / Q3=B answered ahead of generation |
| `/speckit-checklist` (constitution) before `/speckit-implement` | `checklists/constitution.md` with zero `[Gap]` on blocking items | ☐ Pending | — |

**Toolchain note (TODO upstream)**: `check-prerequisites.sh` currently requires `plan.md`
to exist before any post-spec command runs. This inverts the constitutional gate order.
Workaround: invoke with `--paths-only`. Permanent fix lives in the speckit script and is
out of scope for this template.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Student creates account with valid data (Priority: P1)

A prospective e-learning student visits the platform, provides their email, a chosen
username, a password, and their age (≥ 16). The system creates an account in the
`pending_verification` state, dispatches a verification message to the supplied email,
and returns a confirmation that the account exists but is not yet usable until the
student completes the email-verification step (handled by a separate, out-of-scope
endpoint).

**Why this priority**: Without this flow, the platform has no users. It is the
single most valuable journey and the MVP-defining slice.

**Independent Test**: Submit a single registration request with valid, non-conflicting
data and observe (a) a success response with the public-safe identification of the
created account, (b) the account is durably persisted in `pending_verification`,
(c) the password is stored as a one-way hash, never in plain text.

**Acceptance Scenarios**:

1. **Given** the platform has no account using the canonical email of `student@uni.edu` and no account using the canonical username `student01`, **When** a registration request arrives with `email=student@uni.edu`, `username=student01`, a 12-char-or-longer password, and `age=21`, **Then** the system creates the account in `pending_verification`, returns a success response, dispatches a verification message, and stores the password using a one-way hash with a salt.
2. **Given** the account was just created in `pending_verification`, **When** the student attempts to sign in before completing email verification, **Then** sign-in MUST be refused with the same generic response shape used for any other non-actionable failure — the response MUST NOT reveal that the account exists in a pending state.
3. **Given** the account is in `pending_verification` and the student completes the email-verification step within the verification window, **When** they attempt to sign in, **Then** sign-in succeeds because the account has transitioned to `active`.

---

### User Story 2 - Registration fails on invalid input without leaking sensitive detail (Priority: P2)

A student submits a registration with one or more invalid values: malformed email,
username outside the allowed shape, password below the strength bar, or age below the
minimum policy. The system rejects the request and returns guidance that lets the
student correct legitimately invalid input — but never exposes which already-existing
account would have collided, never reveals internal infrastructure detail, and keeps
response time stable regardless of whether a colliding account exists.

**Why this priority**: Validation feedback is essential for the user to recover, but
"helpful" must not become "leaky". The platform's reputation depends on not behaving
as an enumeration oracle.

**Independent Test**: Send a sequence of registration requests with each input type
invalid in isolation. Verify (a) each invalid input is reported in a way the user can
act on, (b) error responses do not differ in shape, status code, or timing between
"this email already exists" and "this email is well-formed but unused", (c) no stack
trace, internal identifier, or infrastructure detail appears in any response body.

**Acceptance Scenarios**:

1. **Given** an invalid email format such as `not-an-email`, **When** the registration is submitted, **Then** the response indicates the registration was rejected without revealing any database state.
2. **Given** a password shorter than 12 characters, **When** the registration is submitted, **Then** the response indicates the password did not meet policy without echoing the password back.
3. **Given** an age of `15`, **When** the registration is submitted, **Then** the response rejects the registration as not meeting the platform's minimum age policy.

---

### User Story 3 - Conflicting identifier is rejected without information leakage (Priority: P2)

A student attempts to register using an email or username that is already in use by
an existing account in any state (`pending_verification`, `active`, or `expired`).
The system rejects the registration without revealing which specific identifier
collided and without measurable timing differences between the "collides" and "does
not collide" cases.

**Why this priority**: This is the highest-risk leakage path. A "this email already
exists" message is the canonical mistake of registration endpoints and converts the
platform into an account enumeration tool.

**Independent Test**: Pre-seed an account in each of the three states. Send paired
registration attempts: one whose email collides, one whose email does not. Verify the
responses (status, body shape, and elapsed time delta) are statistically
indistinguishable per the timing budget.

**Acceptance Scenarios**:

1. **Given** an existing account already uses the canonical email `student@uni.edu` (in any state), **When** a new registration is submitted with that same email (any case, any leading/trailing whitespace), **Then** the response is the same shape, status code, and approximate timing as a registration that fails for an unrelated reason — the response MUST NOT identify which field caused the conflict.
2. **Given** an existing account already uses the canonical username `student01`, **When** a new registration is submitted with that same username (any case, any whitespace), **Then** the response behaves as in scenario 1.

---

### User Story 4 - Excessive registration attempts are throttled (Priority: P3)

An automated client attempts a high rate of registration requests from the same
origin (IP, network, or correlated identity). The platform throttles requests beyond
a defined limit per time window and returns a generic rate-limit response that
itself follows the same response shape as the other generic rejections (FR-007).

**Why this priority**: The endpoint is a primary target for abuse (spam accounts,
enumeration, credential stuffing reconnaissance). Rate limiting is the floor of
defense.

**Independent Test**: Submit registration requests faster than the configured rate.
Verify the platform begins responding with the throttle response after the limit is
reached, and that the throttle response itself does not leak (no detail about
remaining allowance beyond what is necessary for legitimate clients).

**Acceptance Scenarios**:

1. **Given** the rate limit is `5 requests per 15 minutes per origin`, **When** the 6th request arrives within 15 minutes, **Then** the platform responds with a throttle response (HTTP 429) and does not process the registration.

---

### Edge Cases

- **Boundary age** (per FR-006, minimum 16): registration with age `15` is rejected, age `16` is accepted, age `17` is accepted. Ages of `0`, negative, non-integer, or above the sanity ceiling `120` are rejected as invalid input under the same generic shape.
- **Boundary password length**: shorter than `12` rejected, exactly `12` accepted, longer than `128` rejected (DoS protection against very long bcrypt inputs).
- **Boundary username length**: shorter than `3` rejected, exactly `3` accepted, longer than `32` rejected.
- **Boundary email length**: addresses longer than `254` characters (RFC 5321 envelope limit) are rejected.
- **Empty / missing fields**: any of `email`, `username`, `password`, `age` missing, null, empty string, or whitespace-only is rejected with the same generic invalid-input response.
- **Email format edges**: `+`-aliasing, multiple subdomains, IDN characters, leading/trailing whitespace, mixed case. The system canonicalizes (trim + casefold) before comparison and storage; two accounts cannot exist that differ only by case or whitespace.
- **Username shape edges**: leading/trailing whitespace, mixed casing, reserved names (`admin`, `root`, `system`, `support`), Unicode confusables (rejected via NFKC normalization + reserved-name check).
- **Password edges**: contains the username as substring, contains the local-part of the email as substring (rejected); contains only whitespace; contains only digits.
- **Concurrent duplicate registration**: two registrations submitted simultaneously with the same email or username. Exactly one succeeds; the other fails with the FR-007 generic conflict response.
- **Service degradation**: the underlying datastore is unavailable or timing out. The platform responds within bounded time with a generic system-error response that does not reveal the nature of the dependency.

## Test Coverage Categories *(mandatory — Constitution §II Zero Happy-Path-Only)*

> Per Constitution P2, every use case MUST cover the four categories below. Reject
> any spec where any category is empty. The four categories are exhaustive — anything
> outside them is, by definition, untested.

| Category | What it covers | Where covered (cross-reference) |
|----------|----------------|--------------------------------|
| **Valid-typical** | A representative success input that is neither boundary nor edge. | User Story 1 · Acceptance Scenario 1 (email `student@uni.edu`, username `student01`, password 12+ chars, age 21). |
| **Boundary** | Inputs at `value-1 / value / value+1` for every constrained input. See Boundary Values section. | Boundary Values table + Edge Cases bullets · age `15/16/17`, password `11/12/13` and `127/128/129`, username `2/3/4` and `31/32/33`, email at `254/255` chars. |
| **Invalid** | Inputs that violate the equivalence-class rules. See Equivalence Classes section. | User Story 2 + Equivalence Classes "invalid" column · malformed email, weak password, non-integer age, reserved username. |
| **System-error** | The system's response when a dependency fails (datastore down, timeout, throttle, partial-write). | User Story 4 (throttle) + Edge Cases · Service degradation + FR-012 (bounded latency under degradation). |

## Requirements *(mandatory)*

### Inputs *(mandatory — Constitution §"Workflow & Quality Gates")*

| Name | Type | Required | Validation rules | Canonicalization |
|------|------|----------|------------------|-------------------|
| `email` | string | yes | RFC 5322 well-formed; total length 1–254 chars; local-part 1–64 chars. | Trim surrounding whitespace; casefold the domain part; preserve local-part case but compare uniqueness case-insensitively. |
| `username` | string | yes | NFKC-normalized; length 3–32; allowed character set `[A-Za-z0-9_-]`; not a reserved name (`admin`, `root`, `system`, `support`). | Trim surrounding whitespace; NFKC-normalize; uniqueness comparison is case-insensitive. |
| `password` | string | yes | Length 12–128 chars; MUST NOT equal username; MUST NOT contain the email local-part as a substring; MUST contain at least one of: lowercase, uppercase, digit, symbol (≥ 3 of 4 categories). | None visible to the system; password is hashed (bcrypt cost ≥ 12) and never stored or logged in plain text. |
| `age` | integer | yes | Integer; range `[16, 120]`. | None. |

### Outputs *(mandatory)*

| Scenario | HTTP status | Body shape (high-level) |
|----------|-------------|--------------------------|
| Account created in `pending_verification` | `201 Created` | `{ "account_id": "<opaque, non-sequential id>", "status": "pending_verification" }` — no email, no username echoed back, no internal fields. |
| Generic rejection (invalid input, conflict, business-rule fail) | `400 Bad Request` | `{ "error_code": "REGISTRATION_REJECTED" }` — uniform shape regardless of cause. See Errors catalog for log-side detail. |
| Throttled | `429 Too Many Requests` | `{ "error_code": "REGISTRATION_REJECTED" }` — same shape as `400` to prevent the throttle-vs-reject distinction from leaking. `Retry-After` header is allowed at a coarse granularity (e.g., minutes). |
| System error / dependency failure | `503 Service Unavailable` | `{ "error_code": "REGISTRATION_REJECTED" }` — same shape; no detail about which dependency failed. |

### Errors *(mandatory if feature can fail — Constitution §IV Error Leakage Forbidden)*

| Internal code | HTTP status | Client message (generic, non-leaky) | Internal log message (precise) | Notes on leakage budget |
|---------------|-------------|--------------------------------------|--------------------------------|--------------------------|
| `ERR_INPUT_MALFORMED_EMAIL` | 400 | `REGISTRATION_REJECTED` | `email failed RFC 5322 validation: <length>, <reason>` | Public path indistinguishable from `ERR_CONFLICT_EMAIL`. |
| `ERR_INPUT_MALFORMED_USERNAME` | 400 | `REGISTRATION_REJECTED` | `username failed shape validation: <length>, <reason>` | Public path indistinguishable from `ERR_CONFLICT_USERNAME`. |
| `ERR_INPUT_PASSWORD_WEAK` | 400 | `REGISTRATION_REJECTED` | `password failed strength validation: <reason category, never the value>` | Password value MUST NEVER appear in the log. |
| `ERR_INPUT_AGE_BELOW_MIN` | 400 | `REGISTRATION_REJECTED` | `age below minimum: provided=<n>, minimum=16` | — |
| `ERR_INPUT_AGE_INVALID` | 400 | `REGISTRATION_REJECTED` | `age invalid: <reason>` (non-integer, negative, above sanity) | — |
| `ERR_INPUT_FIELD_MISSING` | 400 | `REGISTRATION_REJECTED` | `field missing or empty: <field-name>` | — |
| `ERR_CONFLICT_EMAIL` | 400 | `REGISTRATION_REJECTED` | `email collides with existing account in state=<state>` | Timing path MUST match the malformed-email path within p95 budget. |
| `ERR_CONFLICT_USERNAME` | 400 | `REGISTRATION_REJECTED` | `username collides with existing account in state=<state>` | Timing path MUST match the malformed-username path. |
| `ERR_RATE_LIMIT_EXCEEDED` | 429 | `REGISTRATION_REJECTED` | `rate limit exceeded for origin=<hashed origin>, window=15m` | Body shape MUST equal 400 path; `Retry-After` is coarse. |
| `ERR_DEPENDENCY_FAILURE` | 503 | `REGISTRATION_REJECTED` | `<dependency name> unavailable: <internal trace id>` | Body shape MUST equal 400 path; bounded response time per FR-012. |

**Leakage prohibitions**: client-visible error responses MUST NOT contain — (1) the
field name identifying which sensitive credential collided, (2) stack traces,
(3) internal identifiers, (4) query text, (5) infrastructure detail, (6) any signal
that distinguishes "exists vs not exists" through body shape, status code, or
response timing.

**Timing-stability requirement**: at p95, the elapsed-response-time delta between
paired requests (one colliding email, one fresh email) MUST be `< 25 ms` measured
over `1000` paired samples per release, on the canonical performance environment.
Higher delta is a P4 violation and blocks release.

### Side Effects *(mandatory)*

- **Persistence**: a new row is durably written to the user-account store with `status = pending_verification`, the canonical email and username, the bcrypt password hash (with cost ≥ 12 and per-record salt), the age, the creation timestamp, and an opaque non-sequential account id.
- **Events**: a `UserRegisteredPending` domain event is published containing the account id, the canonical email, and the timestamp — for the verification-email service to consume. The event MUST NOT carry the password hash or any other secret material.
- **External calls**: a verification message is dispatched via the platform email service (out-of-scope endpoint owns the verification token issuance).

### Business Rules *(mandatory)*

- **BR-1**: two accounts MUST NOT exist with the same canonical email at any time, regardless of state.
- **BR-2**: two accounts MUST NOT exist with the same canonical username at any time, regardless of state.
- **BR-3**: an account begins life in `pending_verification`; sign-in MUST be refused while in this state.
- **BR-4**: the verification window is `24 hours`; an account that does not transition to `active` within this window MUST transition to `expired`.
- **BR-5**: an `expired` account does NOT free its email or username — those identifiers remain reserved (BR-1 and BR-2 still hold). Re-registration with the same identifiers from an expired account requires an out-of-scope account-recovery flow.
- **BR-6**: passwords are stored only as bcrypt hashes (cost ≥ 12) with per-record salt; the plain-text password is held in memory only for the duration of the registration request and MUST NEVER be logged.

<!--
  ACTION REQUIRED: The content in this section represents placeholders.
  Fill them out with the right functional requirements.
-->

### Functional Requirements

- **FR-001**: The system MUST accept a registration request that carries the four inputs `email`, `username`, `password`, `age`.
- **FR-002**: The system MUST validate each input against the policy declared in the Inputs table before any persistence operation.
- **FR-003**: The system MUST store passwords as bcrypt hashes with cost factor ≥ 12 and per-record salt; clear-text storage is prohibited (see BR-6).
- **FR-004**: The system MUST canonicalize email (trim + casefold-domain) and username (NFKC + trim + casefold-compare) before uniqueness comparison and storage.
- **FR-005**: The system MUST enforce that the canonical email and the canonical username are EACH globally unique across all accounts in any state (`pending_verification`, `active`, `expired`).
- **FR-006**: The system MUST reject any registration whose age is strictly below 16 with `ERR_INPUT_AGE_BELOW_MIN`. Ages of exactly 16 or above (and ≤ 120) are accepted.
- **FR-007**: The system MUST return the same body shape (`{ "error_code": "REGISTRATION_REJECTED" }`) for ALL non-success cases (invalid input, conflict, rate-limit, dependency failure). The HTTP status differs only between `400` (input/conflict), `429` (rate-limit), `503` (dependency), and the response time delta MUST satisfy the timing-stability requirement.
- **FR-008**: The system MUST NOT include in any client-visible error response: the field name identifying which credential collided, stack traces, internal identifiers, query text, or infrastructure detail.
- **FR-009**: The system MUST log internally — for diagnostic and audit purposes — the precise failure reason and offending input shape (per the Errors table), without ever logging the raw password value.
- **FR-010**: The system MUST throttle registration attempts at `5 per origin per 15 minutes` and respond with `ERR_RATE_LIMIT_EXCEEDED` when the threshold is exceeded.
- **FR-011**: The system MUST process two near-simultaneous registrations sharing the same email or username such that exactly one succeeds; the other MUST fail with the FR-007 generic shape.
- **FR-012**: The system MUST respond within a bounded latency (p95 < 2 seconds, p99 < 5 seconds) even when the underlying datastore degrades; the response in that case MUST NOT disclose the nature of the degradation.
- **FR-013**: The system MUST publish the `UserRegisteredPending` event on every successful registration (and only on successful registration), per the Side Effects section.
- **FR-014**: The system MUST emit the verification dispatch ASYNCHRONOUSLY relative to the HTTP response — a slow email service MUST NOT slow the registration response, and a failed verification dispatch MUST NOT cause the registration to fail (it transitions to `expired` via the verification window if not completed).

### Key Entities *(include if feature involves data)*

- **User Account**: represents a person registered on the platform.
  - **Identifying attributes**: opaque non-sequential `account_id`, canonical `email` (case-insensitive, whitespace-trimmed), canonical `username` (NFKC-normalized, whitespace-trimmed), `age` (integer in `[16, 120]`), `created_at` timestamp.
  - **Security attributes**: `password_hash` (bcrypt), `password_salt`, `bcrypt_cost`.
  - **Lifecycle attribute**: `status` drawn from the closed set `{pending_verification, active, expired}` (see State Machine).

## ISTQB Test Design Artifacts *(mandatory — Constitution §I ISTQB-First)*

> Per Constitution P1, every spec MUST apply the four ISTQB Ch.4 techniques as
> structured artifacts (not prose). Missing or prose-only sections fail the
> constitution-grade checklist regardless of how good the prose is.

### Equivalence Classes

| Input | Valid classes | Invalid classes |
|-------|---------------|-----------------|
| `email` | EC-E1: well-formed RFC 5322 with single domain. EC-E2: well-formed with `+`-aliasing. EC-E3: well-formed with multi-level subdomain. EC-E4: well-formed with mixed-case domain (canonicalized). | EC-E5: missing `@`. EC-E6: empty local-part. EC-E7: empty domain. EC-E8: length > 254. EC-E9: contains forbidden control characters. EC-E10: collides with existing canonical email (in any state). |
| `username` | EC-U1: alphanumeric only, length 3–32. EC-U2: contains `_` or `-`. EC-U3: mixed case (canonicalized). | EC-U4: length < 3. EC-U5: length > 32. EC-U6: contains forbidden character (space, punctuation, emoji, Unicode confusable resolving to ASCII). EC-U7: reserved name (`admin`, `root`, `system`, `support`). EC-U8: collides with existing canonical username. |
| `password` | EC-P1: length 12–128, contains 3-of-4 character categories, does not contain username or email local-part. | EC-P2: length < 12. EC-P3: length > 128. EC-P4: contains < 3 character categories. EC-P5: equals username (case-insensitive). EC-P6: contains email local-part as substring. EC-P7: only whitespace or only digits. |
| `age` | EC-A1: integer in `[16, 120]`. | EC-A2: integer in `[0, 15]`. EC-A3: integer < 0. EC-A4: integer > 120. EC-A5: non-integer (float, string, null). |

### Boundary Values

| Input | Lower boundary (`min-1 / min / min+1`) | Upper boundary (`max-1 / max / max+1`) | Sample values to test |
|-------|----------------------------------------|----------------------------------------|------------------------|
| `email` length | `0 / 1 / 2` (empty rejected; 1 char is RFC-questionable but accepted by validation; 2 chars accepted if shape OK) | `253 / 254 / 255` (254 accepted; 255 rejected) | `""`, `"a@b"` (3 chars, the minimum well-formed), construct strings of exact lengths 253 and 255 |
| `username` length | `2 / 3 / 4` | `31 / 32 / 33` | `"ab"`, `"abc"`, `"abcd"`, `"a"*31`, `"a"*32`, `"a"*33` |
| `password` length | `11 / 12 / 13` | `127 / 128 / 129` | `"P@ssword11x"` (11), `"P@ssword12xx"` (12), `"P@ssword13xxx"` (13), `"a"*127`-with-categories, etc. |
| `age` value | `15 / 16 / 17` | `119 / 120 / 121` | `15` (rejected), `16` (accepted), `17` (accepted), `119` (accepted), `120` (accepted), `121` (rejected) |

### Decision Table

Conditions are dimensions of input validity / system state. Actions are the system's
deterministic response. Conditions are evaluated short-circuit in the order shown:
the first failing condition determines the action. The table is exhaustive over the
combinations that materially affect the response.

| # | Origin under throttle? | Datastore healthy? | All inputs pass shape validation? | Email collides? | Username collides? | Concurrent duplicate? | Action |
|---|------------------------|---------------------|-----------------------------------|-----------------|---------------------|------------------------|--------|
| 1 | Yes | (any) | (any) | (any) | (any) | (any) | `ERR_RATE_LIMIT_EXCEEDED` (429) |
| 2 | No | No | (any) | (any) | (any) | (any) | `ERR_DEPENDENCY_FAILURE` (503) |
| 3 | No | Yes | No | (any) | (any) | (any) | One of `ERR_INPUT_*` per the failed input (400) |
| 4 | No | Yes | Yes | Yes | (any) | (any) | `ERR_CONFLICT_EMAIL` (400) |
| 5 | No | Yes | Yes | No | Yes | (any) | `ERR_CONFLICT_USERNAME` (400) |
| 6 | No | Yes | Yes | No | No | Yes (other request wins) | `ERR_CONFLICT_EMAIL` or `ERR_CONFLICT_USERNAME` (whichever pair the winner claimed) |
| 7 | No | Yes | Yes | No | No | No | `201 Created`, account in `pending_verification`, event published, verification dispatched |

> **Note on row #1 ordering**: throttle is checked FIRST so that the throttle response
> does not leak the validity of the inputs. Reversing the order would create an
> oracle: an attacker could distinguish "throttled because invalid" from "throttled
> because rate exceeded" by varying the input.

## State Machine *(mandatory if feature is stateful — Constitution §III States Must Be Explicit)*

> Per Constitution P3, declare states, allowed transitions, AND forbidden transitions.
> Anything not declared forbidden will be assumed permitted by AI implementers — and
> that is where the expensive bugs live.

### Allowed States (closed set)

- `pending_verification` — the account exists; the student has not completed the email-verification step. Sign-in MUST be refused.
- `active` — the account is verified and usable for sign-in and platform features.
- `expired` — the verification window elapsed without completion. Sign-in MUST be refused. Email and username remain reserved (BR-5).

### Allowed Transitions

| From | Event | To | Guards |
|------|-------|----|--------|
| (none) | Successful POST `/api/users/register` (decision-table row 7) | `pending_verification` | Initial state for every newly created account. |
| `pending_verification` | Email-verification step completed within the verification window (`< 24h`) | `active` | The verification endpoint that performs this transition is out of scope for this spec; this spec only declares the contract it MUST honor. |
| `pending_verification` | Verification window elapses (`>= 24h` since creation) | `expired` | Triggered by a scheduled job, not by user action. |

### Forbidden Transitions

- `active` → `pending_verification` — Reason: an already-verified account MUST NOT regress; "re-verify email" is a different feature with its own flow and security implications.
- `active` → `expired` (via this lifecycle) — Reason: verified accounts do not expire by the registration-verification lifecycle. Account suspension or deletion is a separate concern.
- `expired` → `active` directly — Reason: an expired account MUST go through a fresh registration or a recovery flow (out of scope). This spec MUST NOT silently re-activate `expired` accounts.
- `expired` → `pending_verification` directly — Reason: same as above; recovery is a separate feature.
- `pending_verification` → `pending_verification` via duplicate POST `/api/users/register` against the same email or username — Reason: this MUST be rejected per FR-007 as a generic conflict (rows 4–5 of the decision table); this spec MUST NOT silently re-issue verification.
- `(none)` → `active` directly — Reason: no account skips `pending_verification`. The verification step is non-bypassable.
- `(none)` → `expired` directly — Reason: an account that never existed cannot be created already expired.

> **Exhaustiveness check**: for every pair `(from, to)` where `from ∈ {pending_verification, active, expired, (none)}` and `to ∈ {pending_verification, active, expired}`, the pair appears either in "Allowed Transitions" or in "Forbidden Transitions". Self-loops (`active → active`, `expired → expired`) are intentionally outside the model: state cannot self-transition without an event, and no allowed event leaves the state unchanged.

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

- **SC-001**: A student with valid, non-conflicting input completes the registration interaction in under `3 seconds` end-to-end at p95 over the first 1000 registrations.
- **SC-002**: At p95, the elapsed-response-time delta between paired requests (one colliding email, one fresh email) is `< 25 ms` measured over 1000 paired samples per release on the canonical performance environment. (Constitution §IV timing-leak budget — quantified.)
- **SC-003**: Across the first 1000 registration attempts in production, ZERO client-visible error responses contain a field name, message, or trace that identifies whether a specific email or username already exists.
- **SC-004**: The endpoint sustains the platform's expected steady-state registration rate without exceeding the rate-limit response threshold for legitimate clients (fewer than 0.1% of legitimate registrations are rate-limited over a 7-day window).
- **SC-005**: A student who provides invalid input receives a response they can act on to correct the input within their next attempt at least 95% of the time, measured via post-registration funnel analysis over a 30-day window.
- **SC-006**: At p95, the total response latency under datastore degradation remains `< 2 seconds`; at p99, `< 5 seconds`. No degraded response reveals the nature of the degradation.

## Assumptions

- The platform exposes the registration as an HTTP request/response interaction at `POST /api/users/register`; this is HTTP-aware because the feature description explicitly named the path and method.
- A persistent datastore is available for storing user accounts and their security attributes.
- An email-delivery mechanism is available; the verification-email service consumes the `UserRegisteredPending` event.
- Origin attribution (for rate-limit purposes) is available with sufficient fidelity to identify a single client across multiple registration attempts within the rate-limit window. The exact origin signal (IP, IP+UA, etc.) is a plan-level decision.
- The platform already has, or will have, a separate sign-in flow that consumes the identity created by this endpoint; sign-in is out of scope for this spec.
- The email-verification endpoint (the URL the student visits via the verification email to transition the account from `pending_verification` to `active`) is out of scope for this spec; this spec is responsible for creating the account in `pending_verification` and for declaring the state machine the verification endpoint MUST honor.
- The verification window is `24 hours` (BR-4); altering this value requires updating BR-4, the State Machine timeout transition, and the assumption.
- Profile data beyond the four inputs (display name, avatar, course preferences) is out of scope; will be addressed by a separate "complete profile" feature.
- Recovery flows (forgot password, change email, reactivate expired account) are out of scope for this spec.
- The password strength rule (12–128 chars, 3-of-4 categories) is an industry-defensible default; tightening or loosening requires updating the Inputs table, FR-003, and EC-P1/EC-P4.
- The rate limit (5 per origin per 15 minutes) is a starting floor; tightening based on observed abuse is a plan-level decision.
- The bcrypt cost factor is `12` minimum; this floor satisfies Constitution §"Technology & Security Constraints" and may rise as compute hardens.
