---
name: website-security-test
description: >-
  Execute applicable authorized security tests in isolated environments; no application fixes.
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

# website-security-test

Read root `AGENTS.md` and `SECURITY_TESTING_POLICY.md` (applicable sections; read all needed criteria). Use native source tools or authorized read-only terminal commands; Graphify optional. Never bypass permissions, install dependencies without approval, or skip needed work solely to save tokens. Manual invocation only; no automatic independent audit. Distinguish executed tests from static review; use PASS, FAIL, BLOCKED, NOT TESTED, N/A as defined in policy. Continue safe checks if another check is blocked.

Discover threat model and security test inventory; select SAST, DAST, SCA, secrets, authorization, business logic, privacy, configuration, client-side and supply-chain verification where relevant. Use actual existing tests or safe bounded isolated probes, synthetic data, test doubles and sandbox adapters; do not create persistent tests unless separately requested via test-create/suite. Never send real mail, initiate payments, modify production or scan external targets without explicit scope. Check actual advisory sources if accessible and report date/version. Redact all secret values, do not upload sensitive code. Record expected vs observed results, command evidence, risk, blocked tests and recommendations. Continue non-mutating checks if dynamic environment unavailable.

## Architecture-specific responsibility

Use actual PHP routing/handler contract when devising isolated safe tests; avoid scanning production or changing real data.

## Claude Code invocation and shared policies

This is the Claude Code counterpart of Codex `$website-security-test`. In Claude Code, invoke `/website-security-test` (for example `/website-security-test --deep` when that mode is supported). The canonical architecture and guardrails live in the project root `AGENTS.md`, `WEBSITE_ARCHITECTURE.md`, `NO_DUPLICATE_TESTING_POLICY.md`, and `SECURITY_TESTING_POLICY.md`. Follow the same original reference files under `references/original-template/`. The `$website-*` references in shared documentation name skills, not shell commands; in Claude Code invoke the equivalent `/website-security-test` or read the appropriate sibling skill instructions directly. Do not separately re-execute any test performed by the Codex counterpart without a valid invalidation reason or explicit user request.
