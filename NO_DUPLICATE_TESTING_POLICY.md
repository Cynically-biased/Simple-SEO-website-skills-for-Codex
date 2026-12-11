# No Duplicate Testing Policy — V4

**Mandatory across the Codex website skills.** Read this policy before any
project test execution, security test, development verification or release check.
It supplements `SECURITY_TESTING_POLICY.md`, not the original application
architecture, and does not change manual-only audit boundaries.

## Single execution per unchanged evidence state

- Within one requested workflow, each *equivalent test invocation* must run **at
  most once** for the same relevant code, test definitions, dependencies,
  configuration and test environment. Never let multiple invoked skills launch
  the same test independently. Maintain a shared execution ledger for the entire
  workflow; planning and reports read results rather than rerunning tests.
- Equivalent means the same resolved runner command, test selection, arguments,
  relevant source/test files, configuration, dependency lockfiles, runtime/tool
  versions, environment and fixtures. A `--all` run can satisfy an individual
  test only if the result establishes that exact test executed and its outcome.
  A previously partial/skipped run cannot satisfy a broader test request.
- The first eligible invocation runs the test; all later matching requests must
  reuse its **verified** PASS, FAIL or BLOCKED outcome and label it `REUSED`.
  Reuse failures and blockers as failures/blockers, **never** as a pass.
- After a failed or blocked test: **no automatic retries** (including a retry
  through a different skill, broad suite, report or release-check). Report the
  failure/blocker and cause. An explicit user request to rerun, a meaningful
  change to affected code/tests/environment, or a separately justified
  verification after a relevant repair permits another execution; explain why.
- Test creation changes tests and potentially fixtures; invalidate results for
  affected tests. A targeted fix may rerun the previously failed tests and
  affected regressions **once for the new state**, not loop until green.
- Never suppress essential verification when source, tests, configs, dependencies,
  permissions or environment have materially changed, scope is broader, an
  explicit full fresh run is requested, or evidence is unreliable. Do not equate
  Git HEAD alone with code state: detect dirty/untracked relevant files. For
  external services or time-sensitive vulnerability feeds, validate evidence
  freshness and current target state rather than relying on cached passes.

## Execution ledger and cross-command use

At the start of a workflow inspect any usable existing evidence and create a
**session-level in-memory ledger**. For each test record at least:

- stable test identifier and exact resolved command/selection;
- scope, relevant source and test fingerprints (hashes or verified immutable
  revision + dirty-file state), applicable configs and dependency fingerprints;
- runtime/tool versions and the meaningful environment/fixture identity;
- time of execution, actual exit code and PASS/FAIL/BLOCKED/NOT TESTED result;
- test count, skipped tests, safe short failure summary and output reference;
- original executor/skill and evidence source, plus cache decision/reason.

Do **not** include credentials, user data or large raw logs in this ledger.
Prefer prior output/JUnit reports and run metadata when their identity can be
verified. Do not trust a stale, untrusted or merely claimed PASS.

Persistence is **optional**, never a required tool or automatic modification:
- In-memory/session evidence can be reused during one agent workflow.
- Across independent Codex sessions, reuse only when a reliable existing
  test report and its identity can be verified; otherwise say evidence is
  unavailable and run the test if authorized. No guaranteed cross-session
  deduplication without a shared durable store.
- Read-only report skills **must not create or update** ledger files, cache,
  test snapshots or test config inside the repository. They may inspect existing
  evidence and use disposable outputs outside the repository if authorized.
- Test-writing workflows may maintain test-only metadata only when explicitly
  permitted by their file-change scope; don't add or commit a cache by default.
  If durable results are desired, get user approval for a private, ignored
  artifact location and record how to invalidate it.

## Avoid duplicate AI analysis too

- Read and summarize a relevant code region once per unchanged state within the
  same workflow when feasible; pass the findings to downstream stages.
- Use Git diff and optional Graphify to identify affected regions; don't launch
  independent identical code reviews just because another skill was referenced.
- Keep full project reviews manual. Preserve necessary security-critical review
  when new findings or changes justify expanding scope.

## Reporting

Every test-running skill states `EXECUTED`, `REUSED`, `NOT TESTED` or `BLOCKED`
per relevant test/group, with the original PASS/FAIL outcome, source of evidence,
and any invalidation/re-execution reason. Count actual executions separately
from reused outcomes. A report-only audit is not proof of test execution.

## Priority

This policy overrides any older instruction that implies automatic repeated
execution, blanket reruns or independent full-suite runs by every skill.
Explicit user-requested fresh testing and essential changed-state security
verification take precedence; document the reason and do not silently repeat.
