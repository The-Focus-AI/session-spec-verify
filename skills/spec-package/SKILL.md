---
name: spec-package
description: "Package a project's validated tiered docs/ specifications, derived SPEC_BUNDLE.md, composition manifest (spec-package.json), and portable black-box/PBT oracles into a shareable spec package with zero source code or binaries."
---

# Package Validated Specifications for Reuse & Composition

Turns a finished, verified project's `docs/` specifications (and optional black-box / property-based oracle suites) into a portable, versioned **spec package** that can be stored in a shared catalog and composed into new projects with `spec-reify` — with **zero source code, zero compiled binaries, and zero host-specific paths**.

---

## Step 1: Validate & Generate `SPEC_BUNDLE.md`

Run this skill's bundled validator (`scripts/check-specs.ts` alongside this `SKILL.md`) against `"$PWD"`:

```bash
node --experimental-strip-types <this-skill-dir>/scripts/check-specs.ts validate --root "$PWD"
node --experimental-strip-types <this-skill-dir>/scripts/check-specs.ts bundle --root "$PWD" > SPEC_BUNDLE.md
```

Do not package a workspace that fails `check-specs.ts validate`. Fix schema, slug, or Tier-authority errors first with `spec-distill`.

---

## Step 2: Audit Portability & Open Decisions

Before exporting, inspect `docs/` and any oracle directory you plan to include:

1. **Tier 0 / Tier 1 packs are language-agnostic:** Confirm behavioral rules describe external contracts (CLI flags, entrypoints, HTTP/SSE routes, JSON/NDJSON schemas, exit codes, UI states, env vars) rather than private helper symbols or mandatory reference-language internals.
2. **Isolate Tier 2 packs:** Identify any reference-runtime/toolchain packs (e.g., `toolchain/blood-runtime`, `runtime/blood-toolchain-and-env`) and record them in `tier2Packs[]` so downstream reifiers know those assumptions are **swappable**.
3. **Zero host paths or secrets:** Scan for `/Users/...`, `/home/...`, API keys, tokens, or local-only absolute paths. Replace host paths with `<cwd>`, `<HOME>`, or relative paths.
4. **Surface `status: "open"` decisions:** List every unresolved decision ID from `docs/decisions.jsonl` (e.g., `["D-11", "D-12"]`) in `openDecisions[]` so consumers of the package see them explicitly before reifying.

---

## Step 3: Write `spec-package.json`

Create a concise composition manifest in the package root:

```json
{
  "name": "<package-slug>",
  "version": "<semver>",
  "summary": "<one-sentence observable contract summary>",
  "archetype": "http-api | data-pipeline | cli-tool | ui-app | library",
  "provides": [
    {
      "id": "<capability-id>",
      "kind": "cli | http | sse | ui | storage | library | skill",
      "description": "<what external contract this package supplies>"
    }
  ],
  "requires": [
    {
      "package": "<dependency-package-slug>",
      "contract": "<exact external interface required>",
      "description": "<why this dependency is needed>"
    }
  ],
  "tier2Packs": ["<domain>/<pack-id>"],
  "openDecisions": ["D-..."],
  "entrypoints": ["./<executable-or-module>"],
  "oracles": ["oracles/<test-file>"]
}
```

- `provides[]` and `requires[]` are the contract graph that `spec-reify` uses to wire multiple packages together and spot conflicts before writing code.
- `oracles[]` lists portable black-box and `fast-check` property test files that prove any fresh reification satisfies this package.

---

## Step 4: Export Clean Package Directory

Copy strictly the specification artifacts into `<out-dir>/<name>/`:

```text
<out-dir>/<name>/
├── spec-package.json
├── SPEC_BUNDLE.md
├── docs/                 # INDEX.md, decisions.jsonl, specs/, standards/, oracles/
└── oracles/              # optional portable black-box & PBT grading suites
```

**Verify exclusions:**
- Zero implementation source code (`.ts`/`.js`/`.py`/`.blood`/`.go`/`.rs` outside `oracles/`).
- Zero compiled binaries, build caches, `node_modules/`, `.git/`, or `.env*` files.
- Re-run `check-specs.ts validate --root "<out-dir>/<name>"` to confirm the exported package validates standalone.

Tell the user the exported path, `provides`/`requires` summary, `tier2Packs`, and any carried-in `openDecisions`.
