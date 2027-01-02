---
name: spec-distill
description: "Capture, structure, and govern tiered specifications (docs/specs/), protected Tier 0 standards (docs/standards/), Golden Pin fixtures (docs/oracles/), and rationale decisions (docs/decisions.jsonl) from conversation traces and optional code diffs. Unifies spec extraction, pack refactoring, upstream VERSION_SKEW reconciliation, person-ratified overrides, OGIS distinguishing-input grilling, and CLS candidate staging."
---

# Distill, Structure & Govern Tiered Specifications

Turns engineering sessions, PR commentary, and optional `git diff` changes into **cold-rebuild-complete** `docs/` specifications — minimal on private implementation internals, exact and verbatim on externally observable contracts — organized around **three Mutation Tiers (`Tier 0 / 1 / 2`)** and validated by `scripts/check-specs.ts`.

Read [references/pack-format.md](references/pack-format.md) before modifying pack structure, frontmatter, or `docs/decisions.jsonl`.

---

## Ground-Truth Modes & Core Boundaries

Select the ground-truth mode that fits the workspace:

- **Brownfield Mode (`--from-diff`, default when source code is retained)**: the repository codebase and `git diff` = ground truth for *what* currently runs (including unchanged inherited public interfaces); session transcript & PR commentary = ground truth for *why* it looks that way.
- **Trace-First Mode (`--from-trace`, disposable-code / spike mode)**: distills directly from PR commentary, alignment spikes, and runtime 5% escalations with **no requirement to retain source code**. Never invent behavioral claims or wire formats beyond what traces or verified fixtures establish; record unresolved contract details as `open` decisions + `## Open Callouts`.
- **Composed Workspace Mode (auto-detected when `REIFICATION_PLAN.md` or `specs/*/` exists in `$PWD`)**: treats `specs/*/` as **read-only upstream inputs** (never edits them), and reads `REIFICATION_PLAN.md`, existing `docs/decisions.jsonl` (preserving `R-*` / `supersedes` records), build manifests, source code, and Pi sessions to synthesize **one unified `docs/` + `SPEC_BUNDLE.md`** preserving all upstream Tier 0/1 contracts and consolidating shared toolchain assumptions into one Tier 2 pack. Excludes runtime state/scratch files (e.g. `.agora`, `.pi/`, temp/log artifacts) and asks the human in one line if any unreferenced top-level directories outside the build manifests (such as demo output) should be excluded. During OGIS grilling, specifically asks whether to preserve per-entrypoint boundary quirks or normalize them into canonical rules, and whether to fold in operational lessons from the session logs.

Enforce these three Mutation Tier boundaries on every run:

1. **Tier 0 (`docs/standards/`, `docs/oracles/`, `## Invariants`, `## Anti-Specs`) — Slow Clock, Human-Ratified Only**:
   - Routine distillation **never** mutates existing `docs/standards/*.md` or existing frozen Golden Pin fixtures in `docs/oracles/`.
   - Overrides require `overrides:` (`target: standards/<id>#<slug>`, `decision: D-...`, `summary: ...`) citing a `"role": "person"` decision with `status` `"decided"` or `"accepted_risk"`.
   - If a session tries to weaken a Tier 0 invariant or alter an existing frozen Golden Pin without human sign-off, **block the edit** and open a `status: "open"` conflict fork in `docs/decisions.jsonl` + `## Open Callouts`.
2. **Tier 1 (`tier: 1` domain packs, `## Acceptance Criteria`, `## Glossary` `TERM`) — Medium Clock, CLS-Staged**:
   - Single-session inferred policy edits stage as `status: candidate` in pack frontmatter until a `person` ratifies `active` or cross-session signal recurs.
3. **Tier 2 (`tier: 2` adapter packs, `## World Assumptions`) — Fast Clock**:
   - Volatile external formats, vendor table layouts, and partner DTO quirks live explicitly in `## World Assumptions` (`assumption` kind) with concrete breakage symptoms so external format shifts repair cleanly without mutating Tier 0/1 rules.

---

## Step 1: Bootstrap & Inspect Effective Contract

Run this skill's bundled validator (`scripts/check-specs.ts` alongside this `SKILL.md`) against `"$PWD"`:

1. Initialize missing `docs/` scaffolding non-destructively if `docs/INDEX.md` or `docs/decisions.jsonl` is absent:
   ```bash
   node --experimental-strip-types <this-skill-dir>/scripts/check-specs.ts init --root "$PWD"
   ```
2. Read ground-truth inputs thoroughly:
   - In **Brownfield Mode**: if `.git` is present, inspect `git status` and `git diff`; if `.git` is absent (e.g., a standalone folder or temp scratch directory), inspect the project's source files, templates/assets, build manifests, and existing tests directly. In both cases, read the complete externally observable contract surface of impacted modules (not just changed lines):
     - Exported entrypoints, server/CLI factories, and runtime/environment configuration.
     - Route/command registrations, HTTP methods, path/query parameters, and header/auth/context extractors (including required vs. optional headers and default values).
     - Request parsers, schema validators, accepted enum/format/metric literals, and external input format parsers (e.g., CSV column headers, delimiters, timestamp/numeric formats).
     - Response serializers, exact JSON envelope shapes and key casing, HTTP/exit status code mappings (create vs. idempotent replay vs. validation/auth/not-found/conflict errors), and error payload formats.
     - Observable state/concurrency guarantees (e.g., idempotency keys, transactional/lock behavior under concurrent requests, temporal/versioning boundaries, isolation rules across all endpoints) and existing test suites/fixtures.
   - **Discover session transcripts automatically**: check `inputs/session.jsonl` first; if absent, look for Pi session logs for the current working directory under `~/.pi/agent/sessions/--<cwd-with-leading-slash-stripped-and-slashes-replaced-by-dashes>--/*.jsonl` (for example `/tmp/foo` → `~/.pi/agent/sessions/--tmp-foo--/`). Read them (when accessible inside the current sandbox) for design rationale, rejected alternatives (`Anti-Specs`), and settled decisions (`docs/decisions.jsonl`).
   - In **Trace-First Mode**: read PR commentary, alignment session transcripts, verified fixtures, and runtime escalation logs.
   - Read `docs/INDEX.md` (including `## Glossary`), impacted packs under `docs/specs/`, recent lines of `docs/decisions.jsonl`, and active rules:
     ```bash
     node --experimental-strip-types <this-skill-dir>/scripts/check-specs.ts effective --root "$PWD" --json
     ```

---

## Step 2: Distill Decisions (`docs/decisions.jsonl`)

Append concise single-line JSON records (`D-1..D-N`) using the simplified **4-status** schema:

- `decided` — settled choice, intentional quirk, or answered question.
- `accepted_risk` — known limitation shipped deliberately (earns zero acceptance criteria).
- `deferred` — explicitly pushed to follow-up scope (earns zero acceptance criteria).
- `open` — unresolved question or Tier 0 conflict fork (surfaces in `## Open Callouts`).

Attach optional high-signal fields whenever present:
- `"rejected": ["Option B: ... (reason rejected)"]` — promotes critical taboos to Tier 0 `## Anti-Specs`.
- `"pins": [{"input": "...", "expected": "..."}]` — captures concrete distinguishing examples settled during code verification or user review (including exact status codes, payload keys, or boundary outcomes).

---

## Step 3: Update Tiered Domain Packs & Shared Structure

Apply the **Observable Contract Principle** across every pack under `docs/specs/<domain>/<pack>.md`:
- **Omit private internals**: do not couple specs to private helper names, internal file layouts, or unexposed implementation details.
- **Keep behavioral contracts language-agnostic by default**: describe *what* the program does at its external boundaries (CLI flags, executable/entrypoint path, HTTP routes, SSE/polling behavior, JSON/NDJSON schemas, exit codes, UI views, env vars) so a cold rebuild can succeed in any language/runtime unless the user explicitly requires a specific implementation language. Isolate reference-implementation compiler/toolchain details (e.g., pinned compiler versions, stdlib effect APIs, build tool tasks) strictly in a Tier 2 `## World Assumptions` section, never as Tier 0/1 mandates that block polyglot rebuilds.
- **State observable contracts verbatim**: never paraphrase public interface identifiers into vague prose. Exact exported signatures, HTTP methods & paths, header names, query parameters, request/response JSON keys (explicitly noting casing such as `snake_case` vs. `camelCase` when they differ), enum/discriminator literals, required vs. optional fields and defaults, status codes for each outcome, response envelopes, units/precision, and external input schemas are part of the public contract and must be stated unambiguously.
- **Split packs rather than compressing away contracts**: keep each pack cohesive and focused (no numeric prefixes; state each fact once). When a subsystem spans multiple distinct endpoints or workflows, split into cohesive domain packs under `docs/specs/<domain>/` so every observable contract remains crisp and complete without bloating a single pack.

Follow the exact section structure defined in `references/pack-format.md`:

1. **`## Intent`**: 1–3 surface-vocabulary sentences echoing user intent (no private helper/module names).
2. **Typed `[kebab-slug]` Rules (5 Kinds)**:
   - `## Invariants` (`invariant`, Tier 0): `(*NEVER*)` / `(*EVENTUALLY*)` conservation, safety, isolation, consistency, or concurrency laws. Explicitly name the full set of observable operations/endpoints each invariant governs (e.g., reads, aggregates, search, derived endpoints, and concurrent read/write operations).
   - `## Anti-Specs` (`anti_spec`, Tier 0): explicit rejected approaches and forbidden failure modes (e.g., cross-boundary leakage, double-counting, ghost/stale references after retraction, silent fallback behavior) that cold rebuilds **NEVER** re-implement.
   - `## Acceptance Criteria` (`criterion`, Tier 1): cohesive, testable observable behaviors passing the **Three-Gate Sieve**: (a) code in this pack can break it, (b) a reviewer would flag its absence as a gap, and (c) no inherited `docs/standards/*.md` rule already covers it. Aim for **2–5** focused criteria per cohesive pack (split into additional packs rather than dropping contract details). Every criterion governing an external interface must specify exact routes/entrypoints, inputs/headers & defaults, exact field names/casing & enum literals, exact status codes (initial creation, idempotent replay, validation/auth/not-found/conflict errors), exact response envelope/fields, and boundary semantics (inclusive/exclusive bounds, ordering/tie-breaking, cycle handling, mutation/retraction visibility).
   - `## World Assumptions` (`assumption`, Tier 2): external `W` facts — including exact external input schemas (column headers, field names, delimiters, date/numeric formats, unit conventions) and partner DTO quirks — paired with concrete observable breakage symptoms.
   - `## Oracles` (`oracle`, Tier 0/1):
     - **Wire-Level Golden Pins**: concrete input → output contract pins covering every core entrypoint/endpoint and critical boundary or error path (exact headers/params/body → exact status code and response JSON shape/fields). Record new pins in `## Oracles` (or add new fixture files under `docs/oracles/` without mutating existing frozen fixtures).
     - **Property & Behavioral Oracles**: `fast-check` property laws (`invariant`, `anti_spec`, `metamorphic`, `roundtrip`, `state_machine`) stored in `docs/oracles/*.prop.ts` (or captured during sessions as `PROPERTY[slug|kind|tier]: forall <domain> => <predicate>`) and executable read-only verification checks.
     - **Reference Grounding**: whenever a reference implementation exists, verify Golden Pin expectations and candidate `.prop.ts` properties against running code or existing tests before finalizing so zero status codes, field names, or outputs are guessed.
3. **Coverage**: Every observable behavior the code establishes (status codes, formats and lengths, auth requirements, defaults) **MUST** appear as a rule in a pack, even when nobody discussed it. A decision records *why*; a rule records *what*. A behavior that lives only in `docs/decisions.jsonl` or `docs/oracles/` is lost on a cold rebuild.
4. **`## Open Callouts`**: KAOS Obstacles or unresolved Tier 0 conflict forks (`status: "open"` decisions). Never guess past them.
5. **`docs/INDEX.md` (Pack Map & Glossary)**: Keep all pack links accurately mapped and maintain shared surface nouns, units/precision, roles/privilege levels, and cross-pack wire conventions once in the top-level `## Glossary` table.

### Structural & Standards Governance Operations

Run these directly inside `spec-distill` without switching skills:
- **Split / Merge / Re-domain Packs**: Run `check-specs.ts effective --json` before and after moving `[kebab-slug]` rules across `docs/specs/<domain>/`, updating `docs/INDEX.md` links and `decisions.jsonl` `packs` refs, and confirming 100% rule conservation.
- **Sync Upstream Standards (`VERSION_SKEW`)**: Drop updated `docs/standards/<id>.md`, run `check-specs.ts validate` to expose all pinned consumers with `VERSION_SKEW`, summarize changed clauses, confirm adopt-vs-override with the user, bump `uses: [standards/<id>@<ver>]`, and trigger `spec-verify`.
- **Promote Local Rules to Standards**: Extract portable rules from `docs/specs/<domain>/<pack>.md` into `docs/standards/<id>.md` (`tier: 0`, `status: draft` until human ratifies `in_force`), add `uses:`, remove duplicates, and validate.

---

## Step 4: OGIS Clean-Room Ambiguity Audit & Interactive Grilling

### A. Mandatory Self-OGIS Clean-Room Audit (Run on Every Execution)

Before persisting edits (including when interactive prompts are pre-authorized/skipped), run a **Zero-Guesswork Clean-Room Check**: imagine two independent clean-room implementations `P1` and `P2` built strictly from `docs/` with zero access to source code. Verify that `P1` and `P2` could **not** both satisfy the spec yet disagree on any of the following:

1. **Entrypoints & Runtime Surface**: exported factory/CLI signatures, HTTP methods and exact URL paths, startup/config defaults.
2. **Exact Wire Identifiers**: header names, query parameter names, request/response JSON keys, exact casing (noting any request-vs-response casing differences), accepted enum/format/metric literals, required vs. optional parameters, and defaults when omitted.
3. **Status Codes & Error Contracts**: exact status codes and error envelope shapes for initial create, idempotent replay, malformed input, unauthorized/forbidden/isolation denial, not found, and conflict.
4. **Output Structure & Determinism**: exact response envelope wrappers, field types and units (e.g., integer minor units vs. decimals), sorting/tie-breaking rules, and provenance/citation fields.
5. **External Formats & Edge Semantics**: exact input column headers/schemas, inclusive vs. exclusive boundary conditions (`>` vs. `>=`, temporal cutoffs), graph/hierarchy cycles and deduplication, retraction/tombstone visibility, multi-tenant/privilege boundaries across every endpoint, and concurrent read/write safety.

Whenever an ambiguity is detected:
- In **Brownfield Mode** (or when verified fixtures exist): check the reference implementation/tests, tighten the rule verbatim, and add a concrete Golden Pin.
- If neither code nor traces resolve it: raise it in interactive grilling below, or record an `open` decision + `## Open Callouts`.

### B. Interactive OGIS Distinguishing-Input Grilling

When running interactively (skip only when the user pre-authorized immediate writes), replace generic *"Anything to add or tighten?"* prompts with **1–3 concrete distinguishing-input questions**:

1. Surface unresolved places where `P1` and `P2` could disagree on an edge input `x*` (e.g., `> 50` vs `>= 50`, fee-base inclusion, rounding ties, missing external column), or where a candidate `fast-check` property fails on the live repo and shrinks to a minimal counterexample `x*`.
2. Show impacted pack(s), proposed tier/status, and ask **1–3 sharp binary input→output questions**:
   > *"If an order has exactly 50 cases plus a $2 container deposit, should the discount be $0 or 10% of beverage net?"*
3. Turn each answered example directly into a Golden Pin under `## Oracles` (or a new fixture under `docs/oracles/*.json` / `docs/oracles/*.prop.ts`) and record `pins[]` on the settled `D-...` decision.

---

## Step 5: Persist & Validate

1. Update impacted `docs/specs/<domain>/<pack>.md` (increment integer `version`), update `docs/INDEX.md` links and `## Glossary`, and append to `docs/decisions.jsonl`.
2. Confirm that no existing `docs/standards/*.md` or existing frozen `docs/oracles/` fixtures were modified during routine distillation without explicit human-ratified Tier 0 governance.
3. Validate schema, Tier boundaries, `person` override authority, `VERSION_SKEW`, and slug uniqueness:
   ```bash
   node --experimental-strip-types <this-skill-dir>/scripts/check-specs.ts validate --root "$PWD"
   ```
4. Emit the single-file cold-rebuild bundle:
   ```bash
   node --experimental-strip-types <this-skill-dir>/scripts/check-specs.ts bundle --root "$PWD" > SPEC_BUNDLE.md
   ```
5. Inform the user that any modified rule text requires a fresh `spec-verify` pass (prior waivers expire on rule edits).
