# Constitution Compliance Checklist: User Registration Endpoint

**Purpose**: Validate the requirements quality of `spec.md` against the project
constitution principles **P1–P5**. Each item is a "unit test for English" — it
checks whether the requirements *as written* satisfy the principle, not whether
the (yet-to-be-built) implementation does.
**Created**: 2026-04-30
**Feature**: [spec.md](../spec.md) — feature `001-user-registration`
**Constitution**: `.specify/memory/constitution.md` v1.0.0

## Gating Semantics (per Constitution P5)

This checklist is **normative**. It overrides the speckit-default `requirements.md`
checklist for the purpose of advancing the SDD pipeline.

| Gate | Blocks if any item is unchecked or marked `[Gap]` |
|------|---------------------------------------------------|
| `/speckit-plan` | Categories **P1, P2, P3** |
| `/speckit-implement` | Categories **P1, P2, P3, P4, P5** |

- **Pass criterion**: every blocking item is checked AND its traceability
  reference resolves to a section, FR, or SC in `spec.md` (no `[Gap]` markers
  on checked items).
- **Gap recovery**: items marked `[Gap]` MUST be resolved by amending `spec.md`
  (or by an explicit, justified Constitution exception recorded in the spec's
  Assumptions section, per Constitution Governance).
- **Pre-marked status convention**: `[x]` = the spec satisfies the item as of
  this generation; `[ ]` = the spec does not satisfy it (annotation explains
  whether it is `Gap`, `Partial`, or `Ambiguous`). The user re-validates
  before each gate.

## P1 — ISTQB-First (Constitution §I)

> Every spec MUST apply the four ISTQB Ch.4 techniques: equivalence
> partitioning, boundary value analysis, decision table, state transition.

### Equivalence Partitioning

- [ ] CHK001 Are equivalence classes for `email` documented as a tabulated set of valid and invalid classes (well-formed, malformed, IDN, alias-with-`+`, leading/trailing whitespace, mixed case)? [Completeness, Spec §"Edge Cases" → Email format edges — **Gap**: present as prose, not as a structured equivalence-class table]
- [ ] CHK002 Are equivalence classes for `username` documented as a tabulated set (valid shape, leading/trailing whitespace, mixed casing, reserved names, Unicode confusables)? [Completeness, Spec §"Edge Cases" → Username shape edges — **Gap**: prose only]
- [ ] CHK003 Are equivalence classes for `password` documented as a tabulated set (meets policy, below-min length, above-max length, only-whitespace, only-numeric, contains username/email)? [Completeness, Spec §"Edge Cases" → Password edges — **Gap**: prose only]
- [ ] CHK004 Are equivalence classes for `age` documented as a tabulated set (`< 16`, `= 16`, `> 16`, `0`, negative, non-integer, above sanity ceiling)? [Completeness, Spec §FR-006 + §"Edge Cases" → Boundary age — **Gap**: enumerated as boundary values, not as classes]

### Boundary Value Analysis (`value-1 / value / value+1`)

- [x] CHK005 For `age`, are boundary values explicitly stated as `value-1 / value / value+1` (i.e., `15 / 16 / 17`)? [Clarity, Spec §"Edge Cases" → Boundary age — Satisfied]
- [ ] CHK006 Are boundary values for `password` length stated as `min-1 / min / min+1` and `max-1 / max / max+1`? [Clarity, **Gap**: the password strength policy itself is not quantified in the spec — neither minimum length nor maximum length appears as a number]
- [ ] CHK007 Are boundary values for `username` length stated as `min-1 / min / min+1` and `max-1 / max / max+1`? [Clarity, **Gap**: username length policy is not quantified]
- [ ] CHK008 Are boundary values for `email` length / local-part / domain-part stated explicitly? [Clarity, **Gap**: spec relies on RFC compliance via prose without enumerating boundary lengths]

### Decision Table

- [ ] CHK009 Does the spec include a decision table covering combinations of input-validity dimensions (e.g., `email valid × username valid × password valid × age valid`) and the resulting system action (accept / reject-as-invalid / reject-as-conflict / throttle)? [Completeness, **Gap**: no decision table exists; system actions are implied across FR-001…FR-012 but not crossed against input-combination conditions]
- [ ] CHK010 Does the decision table distinguish "any-input-malformed" from "all-inputs-well-formed-but-conflict"? Constitution P4 requires same response shape; the decision table is the artifact that proves the distinction was considered. [Consistency, **Gap**: no decision table]

### State Transition (referenced under P3 below for full coverage)

- [x] CHK011 Is a state-transition analysis present in the spec covering allowed states, allowed transitions with triggers/guards, and explicitly forbidden transitions? [Completeness, Spec §"Account State Machine" — Satisfied (full P3 coverage in CHK018–CHK022)]

## P2 — Zero Happy-Path-Only (Constitution §II)

> Each use case MUST cover the four input categories: valid-typical, boundary,
> invalid, system-error.

- [ ] CHK012 Does the spec explicitly enumerate the four input categories (`valid-typical / boundary / invalid / system-error`) for each use case as a labeled list, rather than scattering them across separate User Stories? [Completeness, Spec §US1–§US4 cover each category once across the four stories — **Partial**: coverage exists, explicit "four-category" enumeration per use case does NOT]
- [x] CHK013 Does the spec cover `valid-typical` input as a distinct category with a concrete acceptance scenario carrying real sample values? [Completeness, Spec §"User Story 1" → Acceptance Scenarios — Satisfied]
- [ ] CHK014 Does the spec cover `boundary` input as a distinct category, not folded into general "edge cases" prose? [Completeness, Spec §"Edge Cases" → Boundary age + Username/Password edges — **Partial**: present as Edge Cases section but not labeled as the boundary category from the four-category split]
- [x] CHK015 Does the spec cover `invalid` input as a distinct category with structured enumeration of failure modes? [Completeness, Spec §"User Story 2" + §FR-002 + §FR-007 — Satisfied]
- [x] CHK016 Does the spec cover `system-error` / dependency-failure scenarios as a distinct category? [Completeness, Spec §"User Story 4" (throttle) + §"Edge Cases" → Service degradation + §FR-012 — Satisfied]
- [x] CHK017 Does the spec frame conflict (collision with existing account) as its own scenario class distinct from "invalid input"? [Coverage, Spec §"User Story 3" + §FR-007 — Satisfied — note: not part of the four ISTQB categories but mandatory for this feature per P4]

## P3 — States Must Be Explicit (Constitution §III)

> Stateful features MUST declare allowed states, allowed transitions, and
> explicitly forbidden transitions.

- [x] CHK018 Is the closed set of account states declared (no implicit "other" state allowed)? [Completeness, Spec §"Account State Machine" → Allowed states — Satisfied: `pending_verification`, `active`, `expired`]
- [x] CHK019 For every allowed transition, is the triggering event explicitly named and the guard documented? [Clarity, Spec §"Account State Machine" → transitions table — Satisfied]
- [ ] CHK020 Is the list of forbidden transitions exhaustive against pairs of states (every `(from, to)` pair the spec does not allow appears either as an allowed transition or as an explicit forbidden entry)? [Completeness, Spec §"Account State Machine" — **Partial**: covers the highest-risk pairs (`active → pending`, `expired → active`/`pending` direct, `active → expired` via lifecycle, duplicate POST collapse). Pairs `pending_verification → expired` (allowed via timeout) and `active → expired` (forbidden via lifecycle) are clear; verify also `(active, active)` and `(expired, expired)` self-loops are intentionally outside the model]
- [x] CHK021 Are forbidden transitions accompanied by a rationale that explains *why* they are forbidden? [Clarity, Spec §"Account State Machine" → forbidden list contains rationale per entry — Satisfied]
- [x] CHK022 Is the "duplicate POST against `pending_verification`" case classified explicitly as a forbidden transition rather than a valid re-issuance? [Completeness, Spec §"Account State Machine" → last forbidden bullet — Satisfied]
- [ ] CHK023 Is the verification-window length (the configuration that drives the `pending_verification → expired` transition) declared as a measurable requirement, even if its value is set later? [Measurability, Spec §"Assumptions" — **Partial**: spec assumes "the window exists and is enforced" but does NOT mark it as an FR or SC the plan/implement phase MUST honor]

## P4 — Error Leakage Forbidden (Constitution §IV)

> Client-facing errors MUST NOT reveal user/email existence, sensitive failed
> field, internal infrastructure detail, or timing differences.

- [ ] CHK024 Is the error catalog enumerated as a structured table with columns `{internal code, HTTP status, client message, log message}` for every distinct error path? [Completeness, Spec §FR-007/FR-008/FR-009 — **Gap**: described as policy in prose, not enumerated as a per-error catalog]
- [x] CHK025 Is the requirement that all client-visible error responses share the same body shape stated as a normative MUST? [Clarity, Spec §FR-007 — Satisfied]
- [ ] CHK026 Is the timing-stability requirement quantified with a measurable threshold (delta in milliseconds, percentile, sample size)? [Measurability, Spec §SC-002 — **Partial**: requires "under a measurable threshold defined by the platform's timing-leak budget" but the budget itself is NOT a number; reviewer cannot verify pass/fail without it]
- [x] CHK027 Is the list of fields/contents that MUST NOT appear in client-visible responses enumerated explicitly? [Completeness, Spec §FR-008 — Satisfied: field name on collision, stack trace, internal id, query text, infra detail]
- [x] CHK028 Is the requirement that internal logs MAY/MUST contain the precise failure detail stated, distinguishing log-side detail from client-side opacity? [Completeness, Spec §FR-009 — Satisfied]
- [ ] CHK029 Is the rate-limit response classified as non-leaky (i.e., does the spec explicitly require that the rate-limit response also follow the generic-error shape required by FR-007)? [Consistency, Spec §"User Story 4" + §FR-010 — **Partial**: implied via "generic rate-limit response" but not stated as a normative consistency requirement linking FR-010 to FR-007]
- [ ] CHK030 Is the password-strength rejection explicitly required NOT to echo the password back nor to enumerate the specific failed rule beyond user-actionable categories? [Clarity, Spec §"User Story 2" → AS#2 — **Partial**: stated in the acceptance scenario but not lifted into an FR. Acceptance scenarios are non-normative if the FR layer does not back them]

## P5 — Gatekeeping (Constitution §V)

> `/speckit-clarify` MUST run before `/speckit-plan`; this checklist (or an
> equivalent constitution-grade artifact) MUST run before `/speckit-implement`.

- [x] CHK031 Does this checklist artifact itself declare which items are blocking for `/speckit-plan` vs `/speckit-implement`? [Completeness, this file → "Gating Semantics" — Satisfied]
- [x] CHK032 Does this checklist declare a pass criterion (every blocking item checked, no `[Gap]` on checked items)? [Clarity, this file → "Gating Semantics" — Satisfied]
- [ ] CHK033 Does the spec or workflow documentation cross-reference `/speckit-clarify` as the mandatory gate before `/speckit-plan`? [Completeness, Constitution §V declares it — **Gap** at spec/workflow level: no cross-reference in `spec.md` itself]
- [ ] CHK034 Does the spec or workflow documentation cross-reference the constitution-grade checklist as the mandatory gate before `/speckit-implement`? [Completeness, Constitution §V declares it — **Gap** at spec/workflow level: no cross-reference in `spec.md` itself]
- [ ] CHK035 Is the audit trail of gate passage (who passed it, when, against which artifact version) defined? [Completeness, **Gap**: no audit-trail mechanism declared]
- [ ] CHK036 Does the toolchain prevent `/speckit-plan` from running while this checklist has unchecked blocking items? [Consistency, **Gap** at toolchain: `check-prerequisites.sh` requires `plan.md` to exist before checklist commands run, which inverts the constitution's gate order — script-level desalignment]

## Score (informational, not normative)

| Category | Items | Satisfied | Partial | Gap |
|----------|-------|-----------|---------|-----|
| P1 — ISTQB-First | 11 (CHK001–CHK011) | 2 | 0 | 9 |
| P2 — Zero Happy-Path-Only | 6 (CHK012–CHK017) | 4 | 2 | 0 |
| P3 — States Must Be Explicit | 6 (CHK018–CHK023) | 4 | 2 | 0 |
| P4 — Error Leakage Forbidden | 7 (CHK024–CHK030) | 3 | 3 | 1 |
| P5 — Gatekeeping | 6 (CHK031–CHK036) | 2 | 0 | 4 |
| **Total** | **36** | **15** | **7** | **14** |

**Gate status**:

- 🛑 **`/speckit-plan` is blocked**: P1 has 9 Gaps + 0 Partials, P2 has 2 Partials, P3 has 2 Partials. Resolve Gaps and re-evaluate Partials before advancing.
- 🛑 **`/speckit-implement` is blocked**: in addition to the above, P4 has 3 Partials + 1 Gap and P5 has 4 Gaps.

## Notes

- This checklist is generated by `/speckit-checklist` per Constitution P5. The
  separate `requirements.md` checklist remains in this directory but is
  subordinate to this one for gating purposes.
- The `[Gap]` markers under P1 are the most actionable: nine of them collapse
  to two underlying root causes — (a) no structured equivalence-partition
  tables, (b) no decision table. Both are sections that the speckit
  `spec-template.md` does not prompt for; aligning the template with the
  Constitution would convert these Gaps into template-enforced sections.
- The `[Gap]` under CHK036 is a tool-level desalignment, not a spec defect:
  `check-prerequisites.sh` enforces `plan.md` before any post-spec command. To
  honor Constitution P5 strictly, the script (or its callers) need an
  override path for pre-plan checklist generation. Resolved here by invoking
  with `--paths-only`.
