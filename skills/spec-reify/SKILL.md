---
name: spec-reify
description: "Think through, reconcile, and reify 1..N packaged specs into a clean-room implementation from scratch, then verify against every imported package's black-box/PBT oracle plus cross-package end-to-end flows."
---

# Reify & Compose Packaged Specifications

Takes **1..N packaged specs** (each containing `spec-package.json`, `docs/`, and `SPEC_BUNDLE.md`), runs a deliberate composition and conflict-resolution design phase **before writing code**, builds the combined system cleanly from scratch with zero access to original source code, and verifies every contract end-to-end.

---

## Phase 1 · Intake & Dependency Graph

Read every imported spec package completely (do **not** search outside the current workspace for reference implementations):

1. Inspect each package's `spec-package.json`, `docs/INDEX.md`, `SPEC_BUNDLE.md`, and `docs/decisions.jsonl`.
2. Build the **`provides` ↔ `requires` graph** across all imported packages:
   - Which package supplies each storage format, CLI, HTTP/SSE route, UI view, or embedded skill?
   - Which inter-package boundaries exist (e.g., subprocess bridge, shared file log, HTTP API, library import)?
3. Collect all **Tier 0 Invariants & Anti-Specs** (non-negotiable laws across the combined system) and all **Tier 2 World Assumptions** (swappable runtime/toolchain notes).

---

## Phase 2 · Composition & Conflict Analysis (`REIFICATION_PLAN.md`)

**Before writing any implementation file**, write `REIFICATION_PLAN.md` in the project root covering all four decisions:

1. **Topology Choice**
   - *Separate cooperating entrypoints* (e.g., `./agora` + `./agora-watch` preserving inter-package boundaries so each package's black-box oracle runs verbatim), **or**
   - *Unified single entrypoint* (collapsing inter-package hops where explicitly requested).
   - State exact entrypoint paths and executable contracts.

2. **Cross-Package Conflict Resolution**
   - Compare every shared concept across packages and reconcile mismatches explicitly:
     - **Identifier charsets & lengths** (e.g., package A accepts `.` up to 64 chars while package B rejects `.` up to 128 chars — document what each boundary validates and why).
     - **Flag strictness & error formats** (e.g., unknown short flags, `--json` stderr shape, HTTP status codes).
     - **Wire schemas & synthesized fields** (e.g., line-based `seq` vs. persisted `seq`, exact JSON key order, casing).

3. **Open Decisions Resolution**
   - List every `status: "open"` decision carried in from imported packages (`openDecisions[]`).
   - Frame each open decision as a short, binary distinguishing-input question to resolve at the Human Alignment Gate below before coding.
   - Only when the user's prompt **explicitly requests autonomous / non-interactive execution** may you pick the safest invariant-preserving choice without pausing — and record the choice, rationale, and any runtime/framework limitation in both `REIFICATION_PLAN.md` and `docs/decisions.jsonl`.

4. **Tier 2 Target Runtime Mapping**
   - **Default to preserving the imported packages' shared Tier 2 stack** and any `status: "decided"` runtime decisions (such as `D-1`) unless imported packages disagree on runtime or the human explicitly asks to port to a different runtime.
   - **Never silently switch runtimes.** Whenever a reification overrides or reconciles any imported `status: "decided"` decision, record a local `docs/decisions.jsonl` entry with `"supersedes": ["<pkg>:<D-id>"]` and the rationale.
   - Map every imported Tier 2 World Assumption to its target mechanism (e.g., file locking, OS-native watching or incremental polling, HTTP/SSE server, embedded static assets, atomic cursor writes) **without weakening any Tier 0 Invariant or Anti-Spec**.

---

## Human Alignment Gate (STOP before Phase 3)

After writing `REIFICATION_PLAN.md`, **STOP and do NOT write any implementation or build files yet**.

Present a concise, scannable summary to the human and ask them to confirm or answer:

1. **Topology**: separate cooperating entrypoints vs. unified single entrypoint/binary.
2. **Cross-package conflicts**: each discovered mismatch between the bundles and the proposed resolution.
3. **Open decisions**: each `status: "open"` decision (`openDecisions[]`) framed as a short binary distinguishing-input question.
4. **Target runtime**: confirm keeping the shared imported Tier 2 stack (or ask which runtime to target if packages disagree / if the human wants a port).

Wait for the human's reply. Once answered, update `REIFICATION_PLAN.md` and write `docs/decisions.jsonl` (recording all composition decisions and any `"supersedes": ["<pkg>:<D-id>"]` overrides) before starting Phase 3.

> Only bypass this pause when the user's prompt **explicitly requests autonomous / non-interactive execution** (e.g., `"do not wait for confirmation"` or `"autonomous"` for batch harnesses). Even in autonomous mode, keep the shared Tier 2 stack unless overridden and still write `docs/decisions.jsonl`.

---

## Phase 3 · Clean-Room Reification

Implement the combined project cleanly from scratch following `REIFICATION_PLAN.md` and the imported `docs/`/`SPEC_BUNDLE.md`:

- Honor every exact route, CLI flag, subcommand, JSON key order, status code, exit code, security header, error string, and UI contract.
- Make every executable entrypoint runnable (compiled binary or executable script with `chmod +x`) at the exact path(s) promised in `REIFICATION_PLAN.md` / `spec-package.json`.
- Keep all skills/assets project-local — **never** write into `~/.pi/`, `~/.claude/`, or any global user directory.
- Do not modify `specs/` or imported `docs/`.
- Write and run a focused self-test covering each package's core contract **and** the live cross-package handoff (e.g., browser/HTTP write → CLI wake-up → live SSE/stream back).

---

## Phase 4 · Joint Oracle & Cross-Package Verification

1. Verify every imported package's black-box + `fast-check` property oracle suite (when provided by the harness or user).
2. Verify live cross-package end-to-end integration flows (testing every `requires` ↔ `provides` edge simultaneously).
3. Summarize cleanly:
   - Topology & target runtime chosen
   - Conflicts & open decisions resolved
   - Files & executable entrypoints produced
   - Exact test & integration verification results (including any known gaps).
4. Offer to distill a single unified `docs/` + `SPEC_BUNDLE.md` for the composed system (or tell the user they can run `/skill:spec-distill` directly with no extra prompt; `spec-distill` auto-detects `REIFICATION_PLAN.md` and `specs/*/`).
