---
name: website-cleanup-report
description: >-
  Manual, strictly read-only PHP/Tailwind website cleanup and necessity audit.
  Default mode efficiently detects unused and clearly redundant code; --deep
  traces referenced-but-unnecessary functionality, overengineering and
  opportunities to simplify. Never delete or modify files.
disable-model-invocation: true
---


## Shared architecture consistency — mandatory

For PHP website projects, **read root `WEBSITE_ARCHITECTURE.md` before applying this skill** to site structure, PHP pages, partials, handlers, naming, Tailwind assets, routing, integrations or relevant tests. Use the original reference documents under `references/original-template/` as supporting details. **This contract overrides conflicting archived examples** (old PHP 7.4, custom CSS, `@apply`, old handler filenames, dynamic PHP sitemaps, generic page layouts). Preserve the current project's architecture for unrelated work; no automatic migrations. Check relevant generated or assessed results against this contract and disclose unresolved conflicts or unavailable verification. This requirement applies to audit/report skills too; report commands remain read-only and change no files.

# Website cleanup report V2 (manual, read-only)

Invoke **only** when requested:

- `$website-cleanup-report` — efficient standard audit, covering all ten
  categories at lightweight depth and deeply inspecting only clear candidates.
- `$website-cleanup-report --deep` — broad necessity and simplification review,
  including referenced code paths, side effects, runtime/deployment contracts,
  and more complete dependency tracing when evidence is accessible.

Both modes are **strictly read-only**. Never remove, rename, reformat, edit,
install/uninstall, regenerate, or modify source, generated assets, Git state,
indices, caches or configuration. No automatic fixes. Do not start this audit
from `$website-workflow` or any other skill. An explicit separate user request
is required for changes.

## Required detection categories (both modes)

1. Unreferenced files, code, assets, directories and dependencies.
2. Referenced-but-unnecessary files/functions (trace callers and actual effects).
3. Duplicate or functionally redundant implementations.
4. Unnecessary components, wrappers and abstractions.
5. Overengineered architecture and avoidable layers.
6. Unnecessary third-party dependencies, considering build/runtime/scripts.
7. JavaScript that is redundant or safely replaceable with native behavior.
8. Legacy features still wired into the application but no longer serving a
   confirmed requirement (do not presume old means obsolete).
9. Pointless variables, transforms, no-op helpers and avoidable indirection.
10. Excessive file splitting that complicates maintenance without clear benefit.

## Evidence and safeguards

- Start from a lightweight inventory, relevant entry points and Git metadata.
  Prefer scoped searches and reuse valid existing Graphify data only when useful.
  Do not build/update a graph for this read-only audit.
- Do **not** equate "referenced" with "needed" or "unreferenced" with "safe
  to delete". Trace behavior, consumers, dynamic entry points and potential
  side effects before recommending removal.
- Respect project rules: `_`-prefixed PHP implementation files, one enum per
  choice category, form handlers, components, modular PHP arrays, Tailwind
  build assets, sitemap/robots and security/accessibility/SEO features are not
  redundant merely because they are small or not visibly rendered.
- Never assume an external integration, background task or legacy capability
  is unnecessary without evidence of its intended use.
- Every finding needs file:line evidence where available, known consumers,
  observed behavior, rationale, risk/impact, confidence (high/medium/low),
  proposed simplification, and a manual verification plan.
- Clearly label unverified conclusions and coverage exclusions. A limited
  audit cannot justify a claim that the entire project is clean.
- Standard mode: stop after useful targeted inspection; don't recursively read
  everything. Deep mode: inspect more broadly, but avoid unnecessary repeated
  reads, vendor trees and media binaries.
- Follow `references/cleanup-checklist.md` for detailed operating procedure,
  finding standards and report structure; consult it only when invoked.

The command remains separate from `$website-structure-report`,
`$website-test-report`, `$website-seo-report`, and `$website-format-code`.
Root `AGENTS.md` remains authoritative.

## Quality-first precedence

Quality-first policy: efficiency is a preference, never a quality or scope cap. Expand source inspection, load additional applicable references, revisit earlier decisions, rewrite necessary code, and choose batch sizes as needed for correctness, completeness and maintainability. Perform relevant authorized, non-destructive verification; separate report commands remain manual-only. Creative design has no artificial exploration, variant, complexity, batch or token budget. Preserve user scope, branding requirements, strict Tailwind-only styling, PHP conventions, security, accessibility and permissions. Do not bypass platform limits or require external tools. Explicit standard/deep/full/visibility audit modes remain distinct; disclose incomplete coverage and never treat unverified checks as passing.

## Adaptive security integration
Flag exposed backups, obsolete dependencies and debug artifacts as security risks; never delete. Consult root SECURITY_TESTING_POLICY.md as relevant; preserve command boundaries.

## Architecture-specific responsibility

Do not label canonical shared partials, `public/js/main.js`, approved template files or optional-but-used helpers unnecessary solely due to the new contract.

## Claude Code invocation and shared policies

This is the Claude Code counterpart of Codex `$website-cleanup-report`. In Claude Code, invoke `/website-cleanup-report` (for example `/website-cleanup-report --deep` when that mode is supported). The canonical architecture and guardrails live in the project root `AGENTS.md`, `WEBSITE_ARCHITECTURE.md`, `NO_DUPLICATE_TESTING_POLICY.md`, and `SECURITY_TESTING_POLICY.md`. Follow the same original reference files under `references/original-template/`. The `$website-*` references in shared documentation name skills, not shell commands; in Claude Code invoke the equivalent `/website-cleanup-report` or read the appropriate sibling skill instructions directly. Do not separately re-execute any test performed by the Codex counterpart without a valid invalidation reason or explicit user request.
