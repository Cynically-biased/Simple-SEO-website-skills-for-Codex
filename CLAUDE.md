# Claude Code — website project instructions

This project uses **the same website development policies in Claude Code and Codex**. The project root `AGENTS.md` is the authoritative shared policy. **Read and follow `AGENTS.md`** for development standards, security, testing, quality, permissions and allowed modifications. Do not interpret that filename as Codex-only.

## Before working on PHP websites

1. Read `WEBSITE_ARCHITECTURE.md` before creating, changing, testing or reviewing PHP pages, folders, routes, partials, handlers, Tailwind assets or PHP naming.
2. Read relevant original template documents under `references/original-template/` where required; `WEBSITE_ARCHITECTURE.md` resolves conflicts with older examples.
3. For testing or verification, read `NO_DUPLICATE_TESTING_POLICY.md`; reuse trustworthy prior evidence rather than repeating identical tests or AI scans. Failure and blocked outcomes are never silently retried.
4. For security and test workflows, read `SECURITY_TESTING_POLICY.md`; apply project-specific protections without unnecessary tools or dependencies.
5. For other tasks, consult only the relevant policy and skill references. Preserve the user's approved Tailwind-only rules, PHP architecture, SEO, creative freedom and Quality-First Efficiency.

## Skills in Claude Code

Project skills are available as `/website-workflow`, `/website-test-suite`, `/website-security-report`, etc. from `.claude/skills/`. To check a specific skill, type `/` and locate its name. Full testing, audits and report skills run **only when explicitly requested**, not automatically during normal development. Normal task-focused verification is permitted, while redundant testing is not.

Codex uses the corresponding `$website-workflow`, `$website-test-suite`, etc. from `.agents/skills/`. Both point at the same root policy documents. **Never invoke both counterparts as separate testing passes for one unchanged state.**

## Usage boundaries

Never claim that a check passed if it was not run or supported by verifiable evidence. Do not use production customer data for test fixtures; do not silently install dependencies or perform destructive tests. Graphify is optional on either platform; test and development commands must work without it.
