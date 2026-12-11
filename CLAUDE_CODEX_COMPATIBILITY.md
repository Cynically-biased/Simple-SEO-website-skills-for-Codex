# Claude Code + Codex Compatibility (V5)

## What is installed

- Codex: `.agents/skills/<skill-name>/SKILL.md` — type `$website-workflow` etc.
- Claude Code: `.claude/skills/<skill-name>/SKILL.md` — type `/website-workflow` etc.
- `AGENTS.md`: shared policy authority (Codex uses directly; Claude Code is told to read it by `CLAUDE.md`).
- `CLAUDE.md`: Claude Code's short entry point; no second, divergent set of architecture rules.
- Root policy files are shared: `WEBSITE_ARCHITECTURE.md`, `NO_DUPLICATE_TESTING_POLICY.md`, `SECURITY_TESTING_POLICY.md` and the existing Quality-First/SEO/naming rules.
- `references/original-template/CLAUDE.md` remains the user's **original reference template**, not the active Claude Code entry point.

## Manual-only checks

Claude skill frontmatter uses `disable-model-invocation: true` for test, audit, formatter and release commands so they are user-triggered. This does not forbid ordinary scoped verification requested by a development task. Never execute one full audit just because another skill mentions it.

## Testing once, across platforms

Codex and Claude must not both run the same tests as independent passes when evidence is valid for the same source, test, config and environment state. A previous report is reusable only when the evidence is verifiable and fresh; without trustworthy evidence, state that it cannot be reused. A session switch by itself is not proof of test reuse. Keep read-only reports read-only.

## Installing

Extract **the entire ZIP** into the website repository root, preserving `.agents/` and `.claude/` and root policy files. Merge existing user-specific `AGENTS.md` and `CLAUDE.md` rather than overwriting them. Do not overwrite preexisting unrelated custom skills. Start each CLI inside the actual repository root. See INSTALL.md.

## Verification

The package validation checks that 19 Codex and 19 Claude skills have matching names and equivalent underlying instructions, their local reference trees exist, and no policy files were dropped. This is file-structure validation, **not** a live end-to-end execution test in either CLI.
