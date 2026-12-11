---
name: website-test-suite
description: >-
  Orchestrate project-aware planning, test creation, execution and quality reporting.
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

# website-test-suite

Read root `AGENTS.md` and `SECURITY_TESTING_POLICY.md` (applicable sections; read all needed criteria). Use native source tools or authorized read-only terminal commands; Graphify optional. Never bypass permissions, install dependencies without approval, or skip needed work solely to save tokens. Manual invocation only; no automatic independent audit. Distinguish executed tests from static review; use PASS, FAIL, BLOCKED, NOT TESTED, N/A as defined in policy. Continue safe checks if another check is blocked.

Perform stages of website-test-plan, website-test-create, website-test-run and website-test-report using their instructions and shared policy. Reuse current evidence; no repeated independent scans. Discover applicable categories and requirements, inspect test quality, create missing test files/fixtures/test-only config, execute safe available tests, evaluate assertions and coverage, summarize remaining risks. This explicitly authorizes test-only changes, not application fixes, dependency installs or production effects. Preserve failed tests and report them; do not repair app or manipulate tests to pass. Mark blocked tests, continue others. Consider mutation/flaky/fuzz/contract tests only as applicable and safe. Output consolidated requirement matrix, actual counts, test files changed, issues, evidence and next actions.

## Architecture-specific responsibility

Plan/create/run/report against actual architecture and relevant template conventions; no application-source edits or automatic structure migration.

**Orchestration rule:** Plan, create, run and report share one execution ledger. The report stage never re-executes tests just run by the run stage. Test creation invalidates only relevant prior results. A full requested suite runs each selected test once in its resulting state; it is not automatically repeated at completion.

## Claude Code invocation and shared policies

This is the Claude Code counterpart of Codex `$website-test-suite`. In Claude Code, invoke `/website-test-suite` (for example `/website-test-suite --deep` when that mode is supported). The canonical architecture and guardrails live in the project root `AGENTS.md`, `WEBSITE_ARCHITECTURE.md`, `NO_DUPLICATE_TESTING_POLICY.md`, and `SECURITY_TESTING_POLICY.md`. Follow the same original reference files under `references/original-template/`. The `$website-*` references in shared documentation name skills, not shell commands; in Claude Code invoke the equivalent `/website-test-suite` or read the appropriate sibling skill instructions directly. Do not separately re-execute any test performed by the Codex counterpart without a valid invalidation reason or explicit user request.
