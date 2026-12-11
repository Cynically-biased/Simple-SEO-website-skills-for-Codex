---
name: website-test-create
description: >-
  Create or update project-specific automated tests only, without repairing application code.
disable-model-invocation: true
---


## Mandatory no-duplicate-testing execution policy

Read and apply root `NO_DUPLICATE_TESTING_POLICY.md` before any tests or
verification that might execute tests. Share the same within-workflow evidence
ledger with other skills; **do not launch a test already run for an identical
verified code/config/environment state**. Reuse its actual PASS, FAIL or BLOCKED
outcome and identify it as REUSED. Failed/blocked tests are not retried
automatically. Rerun a focused affected test only after relevant changes, an
explicit fresh-rerun request or another documented reason required for
correctness/security. Do not duplicate AI source scans when valid findings are
already available. If no trustworthy evidence survives a new session, state
that clearly instead of inventing a cache hit. Read-only/report commands never
write project ledger files; do not auto-create infrastructure or install tools.

## Shared architecture consistency — mandatory

For PHP website projects, **read root `WEBSITE_ARCHITECTURE.md` before applying this skill** to site structure, PHP pages, partials, handlers, naming, Tailwind assets, routing, integrations or relevant tests. Use the original reference documents under `references/original-template/` as supporting details. **This contract overrides conflicting archived examples** (old PHP 7.4, custom CSS, `@apply`, old handler filenames, dynamic PHP sitemaps, generic page layouts). Preserve the current project's architecture for unrelated work; no automatic migrations. Check relevant generated or assessed results against this contract and disclose unresolved conflicts or unavailable verification. This requirement applies to audit/report skills too; report commands remain read-only and change no files.

# website-test-create

Read root `AGENTS.md` and `SECURITY_TESTING_POLICY.md` (applicable sections; read all needed criteria). Use native source tools or authorized read-only terminal commands; Graphify optional. Never bypass permissions, install dependencies without approval, or skip needed work solely to save tokens. Manual invocation only; no automatic independent audit. Distinguish executed tests from static review; use PASS, FAIL, BLOCKED, NOT TESTED, N/A as defined in policy. Continue safe checks if another check is blocked.

Discover or reuse a valid test plan, existing runner and conventions. Create missing meaningful tests, test fixtures and test-only configuration; preserve app source and existing user modifications. Prefer existing tooling; explain blocked categories and ask approval before new dependencies. Cover risk and requirement matrix; include regression, negative, boundary and failure cases. Use isolated/synthetic data and strong assertions. Verify new tests safely where practical, report executed outcomes separately; do not weaken tests or modify app code. List test files changed, gaps and next steps. If no runner, create suitable tests only when executable strategy is justified; never claim they ran without evidence.

## Architecture-specific responsibility

Create tests against actual behavior and canonical PHP skeleton/handlers without restructuring application sources; avoid hardcoding an unrelated framework.

**After writing tests:** Any changed test definition or fixture invalidates that test's cached result. Run new/affected tests once if needed, not once per intermediate implementation step. Never auto-retry failures.

## Claude Code invocation and shared policies

This is the Claude Code counterpart of Codex `$website-test-create`. In Claude Code, invoke `/website-test-create` (for example `/website-test-create --deep` when that mode is supported). The canonical architecture and guardrails live in the project root `AGENTS.md`, `WEBSITE_ARCHITECTURE.md`, `NO_DUPLICATE_TESTING_POLICY.md`, and `SECURITY_TESTING_POLICY.md`. Follow the same original reference files under `references/original-template/`. The `$website-*` references in shared documentation name skills, not shell commands; in Claude Code invoke the equivalent `/website-test-create` or read the appropriate sibling skill instructions directly. Do not separately re-execute any test performed by the Codex counterpart without a valid invalidation reason or explicit user request.
