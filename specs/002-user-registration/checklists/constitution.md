# Constitution Compliance Checklist: User Registration Endpoint (template-aligned)

**Purpose**: Validate the requirements quality of `spec.md` against the project
Constitution principles **P1–P5**. This checklist reuses the EXACT 36 items defined
in `specs/001-user-registration/checklists/constitution.md` (same IDs, same
questions, same dimensions) so the comparison between the two specs measures only
the effect of the realigned template — input, decisions, and criteria are all held
constant.
**Created**: 2026-04-30
**Feature**: [spec.md](../spec.md) — feature `002-user-registration`
**Constitution**: `.specify/memory/constitution.md` v1.0.0
**Comparison baseline**: [`specs/001-user-registration/checklists/constitution.md`](../../001-user-registration/checklists/constitution.md)

## Gating Semantics (per Constitution P5)

This checklist is **normative** for advancing the SDD pipeline. Same gating rules
as 001:

| Gate | Blocks if any item is unchecked or marked `[Gap]` |
|------|---------------------------------------------------|
| `/speckit-plan` | Categories **P1, P2, P3** |
| `/speckit-implement` | Categories **P1, P2, P3, P4, P5** |

- **Pass criterion**: every blocking item is checked AND its traceability reference
  resolves to a section in `spec.md` (no `[Gap]` markers on checked items).
- **Pre-marked status convention**: `[x]` = the spec satisfies the item as of this
  generation; `[ ]` = the spec does not satisfy it (annotation explains whether it
  is `Gap`, `Partial`, or `Ambiguous`).

## P1 — ISTQB-First (Constitution §I)

### Equivalence Partitioning

- [x] CHK001 Are equivalence classes for `email` documented as a tabulated set of valid and invalid classes (well-formed, malformed, IDN, alias-with-`+`, leading/trailing whitespace, mixed case)? [Completeness, Spec §"Equivalence Classes" → `email` row · EC-E1..EC-E10 — Satisfied]
- [x] CHK002 Are equivalence classes for `username` documented as a tabulated set (valid shape, leading/trailing whitespace, mixed casing, reserved names, Unicode confusables)? [Completeness, Spec §"Equivalence Classes" → `username` row · EC-U1..EC-U8 — Satisfied]
- [x] CHK003 Are equivalence classes for `password` documented as a tabulated set (meets policy, below-min length, above-max length, only-whitespace, only-numeric, contains username/email)? [Completeness, Spec §"Equivalence Classes" → `password` row · EC-P1..EC-P7 — Satisfied]
- [x] CHK004 Are equivalence classes for `age` documented as a tabulated set (`< 16`, `= 16`, `> 16`, `0`, negative, non-integer, above sanity ceiling)? [Completeness, Spec §"Equivalence Classes" → `age` row · EC-A1..EC-A5 — Satisfied]

### Boundary Value Analysis (`value-1 / value / value+1`)

- [x] CHK005 For `age`, are boundary values explicitly stated as `value-1 / value / value+1` (i.e., `15 / 16 / 17`)? [Clarity, Spec §"Boundary Values" → `age` row + §"Edge Cases" — Satisfied]
- [x] CHK006 Are boundary values for `password` length stated as `min-1 / min / min+1` and `max-1 / max / max+1`? [Clarity, Spec §"Boundary Values" → `password` row · `11/12/13` and `127/128/129` — Satisfied]
- [x] CHK007 Are boundary values for `username` length stated as `min-1 / min / min+1` and `max-1 / max / max+1`? [Clarity, Spec §"Boundary Values" → `username` row · `2/3/4` and `31/32/33` — Satisfied]
- [x] CHK008 Are boundary values for `email` length / local-part / domain-part stated explicitly? [Clarity, Spec §"Boundary Values" → `email` row · `253/254/255` total length, with notes on local-part — Satisfied]

### Decision Table

- [x] CHK009 Does the spec include a decision table covering combinations of input-validity dimensions and the resulting system action? [Completeness, Spec §"Decision Table" · 7 rows covering throttle, dependency, input-malformed, email-conflict, username-conflict, concurrent-conflict, success — Satisfied]
- [x] CHK010 Does the decision table distinguish "any-input-malformed" from "all-inputs-well-formed-but-conflict"? [Consistency, Spec §"Decision Table" · row 3 (input fail) vs rows 4–5 (conflict) — Satisfied]

### State Transition (full coverage under P3)

- [x] CHK011 Is a state-transition analysis present in the spec covering allowed states, allowed transitions with triggers/guards, and explicitly forbidden transitions? [Completeness, Spec §"State Machine" — Satisfied]

## P2 — Zero Happy-Path-Only (Constitution §II)

- [x] CHK012 Does the spec explicitly enumerate the four input categories (`valid-typical / boundary / invalid / system-error`) for each use case as a labeled list? [Completeness, Spec §"Test Coverage Categories" · four-row table with cross-references — Satisfied]
- [x] CHK013 Does the spec cover `valid-typical` input as a distinct category with a concrete acceptance scenario carrying real sample values? [Completeness, Spec §"Test Coverage Categories" → row `Valid-typical` cross-references US1 AS#1 (email `student@uni.edu`, username `student01`, age `21`) — Satisfied]
- [x] CHK014 Does the spec cover `boundary` input as a distinct category, not folded into general "edge cases" prose? [Completeness, Spec §"Test Coverage Categories" → row `Boundary` cross-references the Boundary Values table + Edge Cases — Satisfied]
- [x] CHK015 Does the spec cover `invalid` input as a distinct category with structured enumeration of failure modes? [Completeness, Spec §"Test Coverage Categories" → row `Invalid` + Equivalence Classes invalid columns + US2 — Satisfied]
- [x] CHK016 Does the spec cover `system-error` / dependency-failure scenarios as a distinct category? [Completeness, Spec §"Test Coverage Categories" → row `System-error` + US4 + Edge Cases · Service degradation + FR-012 — Satisfied]
- [x] CHK017 Does the spec frame conflict (collision with existing account) as its own scenario class distinct from "invalid input"? [Coverage, Spec §"User Story 3" + §"Decision Table" rows 4–6 + Errors catalog `ERR_CONFLICT_*` — Satisfied]

## P3 — States Must Be Explicit (Constitution §III)

- [x] CHK018 Is the closed set of account states declared (no implicit "other" state allowed)? [Completeness, Spec §"Allowed States" · `pending_verification`, `active`, `expired` — Satisfied]
- [x] CHK019 For every allowed transition, is the triggering event explicitly named and the guard documented? [Clarity, Spec §"Allowed Transitions" table — Satisfied]
- [x] CHK020 Is the list of forbidden transitions exhaustive against pairs of states? [Completeness, Spec §"Forbidden Transitions" · 7 entries covering all `(from, to)` pairs not in Allowed Transitions, plus the explicit Exhaustiveness check note declaring self-loops out of scope — Satisfied (improved from Partial in 001)]
- [x] CHK021 Are forbidden transitions accompanied by a rationale? [Clarity, Spec §"Forbidden Transitions" · "Reason: …" per entry — Satisfied]
- [x] CHK022 Is the "duplicate POST against `pending_verification`" case classified explicitly as a forbidden transition? [Completeness, Spec §"Forbidden Transitions" · entry "`pending_verification` → `pending_verification` via duplicate POST" + Decision Table rows 4–5 — Satisfied]
- [x] CHK023 Is the verification-window length declared as a measurable requirement, even if its value is set later? [Measurability, Spec §"Business Rules" · BR-4 ("the verification window is `24 hours`") + §"Allowed Transitions" guard ("`>= 24h` since creation") — Satisfied (improved from Partial in 001 — promoted from Assumption to BR)]

## P4 — Error Leakage Forbidden (Constitution §IV)

- [x] CHK024 Is the error catalog enumerated as a structured table with columns `{internal code, HTTP status, client message, log message}` for every distinct error path? [Completeness, Spec §"Errors" · 10-row catalog with all four columns plus a "Notes on leakage budget" column — Satisfied (improved from Gap in 001)]
- [x] CHK025 Is the requirement that all client-visible error responses share the same body shape stated as a normative MUST? [Clarity, Spec §FR-007 + §"Outputs" · uniform `{ "error_code": "REGISTRATION_REJECTED" }` shape across 400/429/503 — Satisfied]
- [x] CHK026 Is the timing-stability requirement quantified with a measurable threshold? [Measurability, Spec §SC-002 ("p95 delta < 25 ms over 1000 paired samples per release") + §"Errors" → "Timing-stability requirement" — Satisfied (improved from Partial in 001 — threshold is now a number)]
- [x] CHK027 Is the list of fields/contents that MUST NOT appear in client-visible responses enumerated explicitly? [Completeness, Spec §"Errors" → "Leakage prohibitions" (6 enumerated items) + FR-008 — Satisfied]
- [x] CHK028 Is the requirement that internal logs MAY/MUST contain the precise failure detail stated, distinguishing log-side detail from client-side opacity? [Completeness, Spec §FR-009 + Errors catalog "Internal log message" column — Satisfied]
- [x] CHK029 Is the rate-limit response classified as non-leaky? [Consistency, Spec §"Errors" → `ERR_RATE_LIMIT_EXCEEDED` row note "Body shape MUST equal 400 path" + §"Outputs" 429 row note "same shape as 400 to prevent the throttle-vs-reject distinction from leaking" + §"Decision Table" "Note on row #1 ordering" — Satisfied (improved from Partial in 001 — explicit and stated as MUST)]
- [x] CHK030 Is the password-strength rejection explicitly required NOT to echo the password back nor to enumerate the specific failed rule beyond user-actionable categories? [Clarity, Spec §"Errors" → `ERR_INPUT_PASSWORD_WEAK` row "Password value MUST NEVER appear in the log" + FR-009 ("without ever logging the raw password value") + FR-007 (uniform body shape, no field names) + BR-6 — Satisfied (improved from Partial in 001 — lifted from acceptance scenario into normative FRs and BR)]

## P5 — Gatekeeping (Constitution §V)

- [x] CHK031 Does this checklist artifact itself declare which items are blocking for `/speckit-plan` vs `/speckit-implement`? [Completeness, this file → "Gating Semantics" — Satisfied]
- [x] CHK032 Does this checklist declare a pass criterion? [Clarity, this file → "Gating Semantics" — Satisfied]
- [x] CHK033 Does the spec or workflow documentation cross-reference `/speckit-clarify` as the mandatory gate before `/speckit-plan`? [Completeness, Spec §"Gating Status" → row 1 of the gates table — Satisfied (improved from Gap in 001 — new template adds Gating Status section)]
- [x] CHK034 Does the spec or workflow documentation cross-reference the constitution-grade checklist as the mandatory gate before `/speckit-implement`? [Completeness, Spec §"Gating Status" → row 2 of the gates table — Satisfied (improved from Gap in 001)]
- [x] CHK035 Is the audit trail of gate passage (who passed it, when, against which artifact version) defined? [Completeness, Spec §"Gating Status" → "Last passed (date · who · artifact version)" column · clarify pre-marked passed `2026-04-30 · adriana.troche · spec.md@002`, checklist gate pending — Satisfied (improved from Gap in 001 — new template adds the audit-trail column)]
- [ ] CHK036 Does the toolchain prevent `/speckit-plan` from running while this checklist has unchecked blocking items? [Consistency, **Gap** at toolchain: `check-prerequisites.sh` requires `plan.md` to exist before checklist commands run, which inverts the constitution's gate order. The new template documents the gap explicitly in §"Gating Status" → "Toolchain note (TODO upstream)", but the script itself is unchanged. Per the user's decision, the script fix is out of scope for this experiment]

## Score (informational, not normative)

| Category | Items | Satisfied | Partial | Gap |
|----------|-------|-----------|---------|-----|
| P1 — ISTQB-First | 11 (CHK001–CHK011) | 11 | 0 | 0 |
| P2 — Zero Happy-Path-Only | 6 (CHK012–CHK017) | 6 | 0 | 0 |
| P3 — States Must Be Explicit | 6 (CHK018–CHK023) | 6 | 0 | 0 |
| P4 — Error Leakage Forbidden | 7 (CHK024–CHK030) | 7 | 0 | 0 |
| P5 — Gatekeeping | 6 (CHK031–CHK036) | 5 | 0 | 1 |
| **Total** | **36** | **35** | **0** | **1** |

## Comparison vs 001 baseline

| Category | 001 (old template) | 002 (aligned template) | Δ Satisfied |
|----------|--------------------|--------------------------|-------------|
| P1 | 2 / 0 / 9 | 11 / 0 / 0 | +9 |
| P2 | 4 / 2 / 0 | 6 / 0 / 0 | +2 |
| P3 | 4 / 2 / 0 | 6 / 0 / 0 | +2 |
| P4 | 3 / 3 / 1 | 7 / 0 / 0 | +4 |
| P5 | 2 / 0 / 4 | 5 / 0 / 1 | +3 |
| **Total** | **15 / 7 / 14** | **35 / 0 / 1** | **+20** |
| **Conformance** | **42%** | **97%** | **+55 pts** |

The single remaining `[Gap]` (CHK036) is a script-level desalignment that the user
chose not to fix in this experiment.

## Gate status

- ✅ **`/speckit-plan` gate**: P1, P2, P3 each at 100%. **Plan is unblocked.**
- ⚠ **`/speckit-implement` gate**: P1–P4 at 100%, P5 at 5/6. CHK036 remains `[Gap]`
  but is a known toolchain issue, not a spec defect. Strict reading of the gating
  rule blocks `/speckit-implement`; pragmatic reading (with a documented exception
  recorded in Assumptions) allows it. Decision is for the user.

## Notes

- Item set is identical to `specs/001-user-registration/checklists/constitution.md`
  (same IDs, same questions, same dimensions) per the user's "misma vara" requirement.
- Re-evaluation was done by reading the new spec section-by-section and matching
  each item's traceability claim against the spec content.
- The single remaining `Gap` is the same one flagged in 001 — a tool-level issue
  in `check-prerequisites.sh` that requires `plan.md` before running checklist
  commands, inverting the constitutional gate order. Scope-deferred by user choice.
