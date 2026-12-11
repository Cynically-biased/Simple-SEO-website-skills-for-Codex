---
name: website-security-report
description: >-
  Read-only project-specific security assessment; --deep adds wider data-flow and trust-boundary analysis.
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

# website-security-report

Read root `AGENTS.md` and `SECURITY_TESTING_POLICY.md` (applicable sections; read all needed criteria). Use native source tools or authorized read-only terminal commands; Graphify optional. Never bypass permissions, install dependencies without approval, or skip needed work solely to save tokens. Manual invocation only; no automatic independent audit. Distinguish executed tests from static review; use PASS, FAIL, BLOCKED, NOT TESTED, N/A as defined in policy. Continue safe checks if another check is blocked.

Inventory exposed routes, assets, identities, data, secrets, trust boundaries, dependencies and deployment. Evaluate relevant policy controls and threat models. Default: comprehensive applicable categories through source/config/dependency evidence, follow suspicious paths. --deep: trace end-to-end inputs, sinks, roles, object ownership, integrations, deployment and abuse/failure paths; expand to all eligible relevant sources and disclose gaps. Verify with safe isolated checks when authorized; no aggressive live tests, code changes or secret disclosure. Report severity, evidence, reachability, impact, confidence, remediation, test recommendations and unverified controls. Distinguish suspected from confirmed vulnerability, and static review from actual execution. Never claim certification or absence of vulnerabilities.

## Architecture-specific responsibility

Audit public/private PHP file exposure, actual server routing and handler entry points, not only underscore names; flag exposed template docs and Graphify output, with source evidence.

## Claude Code invocation and shared policies

This is the Claude Code counterpart of Codex `$website-security-report`. In Claude Code, invoke `/website-security-report` (for example `/website-security-report --deep` when that mode is supported). The canonical architecture and guardrails live in the project root `AGENTS.md`, `WEBSITE_ARCHITECTURE.md`, `NO_DUPLICATE_TESTING_POLICY.md`, and `SECURITY_TESTING_POLICY.md`. Follow the same original reference files under `references/original-template/`. The `$website-*` references in shared documentation name skills, not shell commands; in Claude Code invoke the equivalent `/website-security-report` or read the appropriate sibling skill instructions directly. Do not separately re-execute any test performed by the Codex counterpart without a valid invalidation reason or explicit user request.
