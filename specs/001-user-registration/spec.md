# Feature Specification: User Registration Endpoint

**Feature Branch**: `001-user-registration`
**Created**: 2026-04-30
**Status**: Draft
**Input**: User description: "Endpoint de registro de usuario para una plataforma de e-learning. POST /api/users/register. Inputs: email, username, password, age. Reglas de negocio detalladas: las daremos cuando el skill las pida."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Student creates account with valid data (Priority: P1)

A prospective e-learning student visits the platform, provides their email, a chosen
username, a password, and their age. The system creates an account in the
`pending_verification` state, dispatches a verification message to the supplied email,
and returns a confirmation that the account exists but is not yet usable until the
student completes the email-verification step (handled by a separate, out-of-scope
endpoint).

**Why this priority**: Without this flow, the platform has no users. It is the
single most valuable journey and the MVP-defining slice.

**Independent Test**: Submit a single registration request with valid, non-conflicting
data and observe (a) a success response with the public-safe identification of the
created account, (b) the account is durably persisted, (c) the account password is
not stored in plain text.

**Acceptance Scenarios**:

1. **Given** the platform has no account using `student@uni.edu` and no account using
   `student01`, **When** a registration request arrives with email `student@uni.edu`,
   username `student01`, a strong password, and an age that meets the minimum age
   policy, **Then** the system creates the account, returns a success response, and
   stores the password using a one-way hash.
2. **Given** the account was just created in `pending_verification`, **When** the
   student attempts to sign in before completing email verification, **Then** sign-in
   MUST be refused with the same generic response shape used for any other
   non-actionable failure — the response MUST NOT reveal that the account exists in a
   pending state.
3. **Given** the account is in `pending_verification` and the student completes the
   email-verification step within the verification window, **When** they attempt to
   sign in, **Then** sign-in succeeds because the account is now in `active`.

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

1. **Given** an invalid email format such as `not-an-email`, **When** the registration
   is submitted, **Then** the response indicates an invalid email without revealing
   any database state.
2. **Given** a password that does not meet the strength rule, **When** the
   registration is submitted, **Then** the response indicates the password did not
   meet the policy without echoing the password back nor describing the exact rule
   that failed beyond user-actionable categories (length, complexity).
3. **Given** an age below the minimum age policy, **When** the registration is
   submitted, **Then** the response indicates the age does not meet the platform
   policy.

---

### User Story 3 - Conflicting identifier is rejected without information leakage (Priority: P2)

A student attempts to register using an email or username that is already in use by
an existing account. The system rejects the registration without revealing which
specific identifier collided and without measurable timing differences between the
"collides" and "does not collide" cases.

**Why this priority**: This is the highest-risk leakage path for the endpoint. A
"this email already exists" message is the canonical mistake of registration
endpoints and converts the platform into an account enumeration tool.

**Independent Test**: Pre-seed an account. Send two registration attempts: one whose
email collides, one whose email does not. Verify the responses (status, body shape,
and elapsed time) are statistically indistinguishable.

**Acceptance Scenarios**:

1. **Given** an existing account already uses `student@uni.edu`, **When** a new
   registration is submitted with that same email, **Then** the response is the same
   shape, status code, and approximate timing as a registration that fails for an
   unrelated reason — the response MUST NOT identify which field caused the conflict.
2. **Given** an existing account already uses the username `student01`, **When** a
   new registration is submitted with that same username, **Then** the response
   behaves as in scenario 1.

---

### User Story 4 - Excessive registration attempts are throttled (Priority: P3)

An automated client attempts a high rate of registration requests from the same
origin (IP, network, or correlated identity). The platform throttles the requests
beyond a defined limit per time window and returns a generic rate-limit response.

**Why this priority**: The endpoint is a primary target for abuse (spam accounts,
enumeration, credential stuffing reconnaissance). Rate limiting is the floor, not the
ceiling, of defense.

**Independent Test**: Submit registration requests faster than the configured rate.
Verify the platform begins responding with the throttle response after the limit is
reached, and that the throttle response is itself non-leaky (no detail about
remaining allowance beyond what is necessary for legitimate clients).

**Acceptance Scenarios**:

1. **Given** the rate limit is N requests per W minutes from the same origin,
   **When** the (N+1)-th request arrives within W minutes, **Then** the platform
   responds with a throttle response and does not process the registration.

---

### Edge Cases

- **Boundary age** (per FR-006, minimum 16): registration with age `15` is rejected,
  age `16` is accepted, age `17` is accepted. The system MUST also reject impossible
  ages (`0`, negative, non-integer); upper-bound rejection above a sanity ceiling
  (e.g. `120`) is treated as invalid input under the same generic rejection shape.
- **Empty / missing fields**: any of email, username, password, age is missing, null,
  empty string, or whitespace-only. Each must be rejected with the same shape of
  error response.
- **Email format edges**: addresses with `+` aliasing, multiple subdomains, IDN
  characters, leading/trailing whitespace, and uppercase variants. The system must
  define a single canonical form before storage to avoid duplicate accounts that
  differ only by case or whitespace.
- **Username shape edges**: leading/trailing whitespace, mixed casing, reserved
  names (e.g., `admin`, `root`, system-reserved values), Unicode confusables.
- **Password edges**: minimum-length, maximum-length, only-whitespace, only-numeric,
  contains the username as a substring, contains the email as a substring.
- **Concurrent duplicate registration**: two registrations submitted at the same
  time with the same email or username arrive almost simultaneously. Exactly one
  must succeed; the other must fail with the same generic conflict response defined
  in User Story 3.
- **Service degradation**: the underlying datastore is unavailable or timing out.
  The platform must respond within a bounded time with a generic failure response
  that does not reveal the nature of the dependency.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST accept a registration request that carries the four
  inputs: email, username, password, and age.
- **FR-002**: The system MUST validate each input against an explicit policy
  (format for email, shape for username, strength for password, minimum age) before
  any persistence operation.
- **FR-003**: The system MUST store passwords using a one-way, salted, computationally
  expensive hash; clear-text storage is prohibited.
- **FR-004**: The system MUST treat email comparison as case-insensitive and store
  email in a canonical form so two accounts cannot exist that differ only by case
  or surrounding whitespace.
- **FR-005**: The system MUST enforce that **both** the canonical email and the
  canonical username are globally unique across all accounts in any state
  (`pending_verification`, `active`, `expired`). Username comparison MUST be
  case-insensitive and use the canonical form defined in FR-004 (extended to
  username: trimmed of surrounding whitespace, normalized to a single case for
  comparison purposes).
- **FR-006**: The system MUST reject any registration whose age is strictly below
  **16 years** (GDPR-style digital-consent threshold). The minimum age policy is a
  hard floor; ages of exactly 16 or above are accepted, ages of 15 or below are
  rejected with the generic invalid-input response defined in FR-007.
- **FR-007**: The system MUST return the same shape of error response (status code,
  body structure, and approximate timing) for "input is invalid" and "input collides
  with an existing account", except where local input shape (e.g., malformed email
  syntax) is itself the failure mode and reveals no database state.
- **FR-008**: The system MUST NOT include in any client-visible error response: a
  field name identifying which sensitive credential collided, a stack trace, an
  internal identifier of the failing record, query text, or infrastructure detail.
- **FR-009**: The system MUST log internally — for diagnostic and audit purposes —
  the precise failure reason and the offending input shape (without logging the raw
  password value), even though that detail is not exposed to the client.
- **FR-010**: The system MUST throttle the rate of registration attempts per
  identifiable origin and respond with a generic rate-limit response when the
  threshold is exceeded.
- **FR-011**: The system MUST process two near-simultaneous registrations that share
  the same email or username such that exactly one of them succeeds; the other MUST
  fail with the generic conflict response defined in FR-007.
- **FR-012**: The system MUST respond with a bounded latency even when the
  underlying datastore degrades; the response in that case MUST NOT disclose the
  nature of the degradation.

### Key Entities *(include if feature involves data)*

- **User Account**: represents a person registered on the platform.
  - Identifying attributes: a stable internal identifier, a canonical email
    (case-insensitive, whitespace-trimmed), a canonical username (case-insensitive,
    whitespace-trimmed), an age that satisfies the minimum-age policy from FR-006,
    and a creation timestamp.
  - Security attribute: a one-way hash of the password, plus the salt and cost
    parameters required by the chosen hash function.
  - Lifecycle attribute: a status drawn from the closed set declared in
    "Account State Machine" below.

### Account State Machine

The account lifecycle is a closed state machine. **Allowed states**, **allowed
transitions**, and **forbidden transitions** are declared explicitly here so the
implementation cannot silently introduce undeclared transitions.

**Allowed states**:

- `pending_verification` — the account exists but the student has not completed
  email verification. Sign-in MUST be refused.
- `active` — the account is verified and usable.
- `expired` — the verification window elapsed without the student completing the
  verification step. Sign-in MUST be refused.

**Allowed transitions** (and their triggering events):

| From | Event | To | Guards |
|------|-------|----|--------|
| (none) | successful POST `/api/users/register` | `pending_verification` | Initial state for every newly created account. |
| `pending_verification` | verification step completed within the verification window | `active` | The verification step happens via a separate endpoint that is out of scope for this spec. |
| `pending_verification` | verification window elapses without completion | `expired` | The verification window length is a configuration decision; this spec only requires that it exist and be enforced. |

**Forbidden transitions** (MUST NOT be reachable by any code path):

- `active` → `pending_verification` (cannot regress an already-verified account).
- `active` → `expired` (verified accounts do not expire by this lifecycle; account
  deletion or suspension is a separate concern handled by a different feature).
- `expired` → `active` directly (an expired account MUST go through a fresh
  registration or a re-verification flow that is out of scope for this spec; this
  spec MUST NOT silently re-activate `expired` accounts).
- `expired` → `pending_verification` directly (same reason).
- `pending_verification` → `pending_verification` via a duplicate POST
  `/api/users/register` against the same email or username (MUST be rejected per
  FR-007 as a generic conflict; MUST NOT silently re-issue verification).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A student with valid, non-conflicting input can complete the
  registration interaction in under 3 seconds end-to-end at p95 over the first 1000
  registrations.
- **SC-002**: For at least 99.5% of paired requests (one colliding, one not) the
  difference in elapsed response time is under a measurable threshold defined by
  the platform's timing-leak budget.
- **SC-003**: Zero client-visible error responses across the first 1000 registration
  attempts contain a field name, message, or trace that identifies whether a specific
  email or username already exists.
- **SC-004**: The endpoint sustains the registration rate the platform expects at
  steady state without exceeding the configured rate-limit response threshold for
  legitimate clients (i.e. fewer than 0.1% of legitimate registrations are rate-limited).
- **SC-005**: A student who provides invalid input receives a response they can act on
  to correct the input within their next attempt at least 95% of the time, measured
  via post-registration funnel analysis.

## Assumptions

- The platform is a web-accessible service exposing the registration as an HTTP
  request/response interaction; the spec is intentionally HTTP-aware because the
  feature description explicitly named the path and method.
- A persistent datastore is available for storing user accounts and their security
  attributes.
- A mechanism for delivering verification messages (e.g., email) is available if the
  chosen verification model requires it.
- Origin attribution (for rate-limit purposes) is sufficient to identify a single
  client across multiple registration attempts within the rate-limit window.
- The platform already has, or will have, a separate sign-in flow that consumes the
  identity created by this endpoint; sign-in is out of scope for this spec.
- The email-verification endpoint (the URL the student visits via the verification
  email to transition the account from `pending_verification` to `active`) is out of
  scope for this spec; this spec is responsible only for creating the account in
  `pending_verification` and for declaring the state machine the verification
  endpoint MUST honor.
- The exact length of the verification window (after which `pending_verification`
  transitions to `expired`) is a configuration decision pending; the spec only
  requires that the window exists and is enforced.
- Profile data beyond the four inputs (display name, avatar, course preferences,
  etc.) is out of scope for this spec and will be addressed by a separate "complete
  profile" feature.
- Recovery flows (forgot password, change email) are out of scope for this spec.

