---
name: website-test-run
description: >-
  Execute applicable existing tests, optionally selecting a category; no source changes.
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

# website-test-run

Read root `AGENTS.md` and `SECURITY_TESTING_POLICY.md` (applicable sections; read all needed criteria). Use native source tools or authorized read-only terminal commands; Graphify optional. Never bypass permissions, install dependencies without approval, or skip needed work solely to save tokens. Manual invocation only; no automatic independent audit. Distinguish executed tests from static review; use PASS, FAIL, BLOCKED, NOT TESTED, N/A as defined in policy. Continue safe checks if another check is blocked.

Discover existing test commands and check safety/isolation before execution. Default and --all run all relevant available tests within requested scope; optional selectors --unit, --feature, --integration, --e2e, --security, --regression, --performance, --accessibility, --smoke, --boundary, --negative, --responsive, --api, --database, --compatibility, --syntax, --configuration, --data-integrity, --load, --recovery, --mutation, --property-based, --fuzz, --contract, --concurrency, --fault-injection, --privacy, --dependency, --deployment, --backup-restore, --test-quality, --flaky. These are natural-language skill arguments, not independent executables. Map selector to actual available tests; report missing tests rather than create them. Run actual commands, use temp outputs outside project, no app or persistent project edits. Report test matrix and invocation evidence, failures, missing tests and prerequisites.

## Architecture-specific responsibility

Recognize project-specific PHP routes, handlers and available runtime; do not confuse source filenames with clean URLs, and avoid real external side effects.

## Claude Code invocation and shared policies

This is the Claude Code counterpart of Codex `$website-test-run`. In Claude Code, invoke `/website-test-run` (for example `/website-test-run --deep` when that mode is supported). The canonical architecture and guardrails live in the project root `AGENTS.md`, `WEBSITE_ARCHITECTURE.md`, `NO_DUPLICATE_TESTING_POLICY.md`, and `SECURITY_TESTING_POLICY.md`. Follow the same original reference files under `references/original-template/`. The `$website-*` references in shared documentation name skills, not shell commands; in Claude Code invoke the equivalent `/website-test-run` or read the appropriate sibling skill instructions directly. Do not separately re-execute any test performed by the Codex counterpart without a valid invalidation reason or explicit user request.
