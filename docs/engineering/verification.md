# Verification and handoff

## Current checks
- npm run check: syntax check plus Node test suite.
- npm test: HTTP integration tests using ephemeral loopback ports.
- `npm run spec:check`: invokes pinned OpenSpec 2.2.0 strict validation; `npm run verify`: runtime check plus strict validation, the same entry point used by CI.
- `npm run spec:init`: project-scoped official core integrations for Codex and Claude Code; generated files are versioned, not hand-maintained.

| Requirement | Test |
| --- | --- |
| BASE-001 | test/server.test.mjs — home renders placeholder HTML |
| BASE-002 | test/server.test.mjs — health returns machine-readable status |
| BASE-003 | test/server.test.mjs — unknown routes and unsupported methods are rejected |

Future changes MUST provide requirement IDs mapped to tests or explicit manual verification. Add actual negative cases and browser tests where the behavior needs them. Structural OpenSpec validation alone is not implementation verification.

## Handoff format (per PR / change)
- Change ID, branch, base SHA and approved spec revision.
- Completed tasks and outstanding blockers.
- Requirement-to-test mapping, actual command output summaries and execution commit.
- Independent review result, unresolved risks and preview instructions.
- Next eligible action; do not claim a gate ran if it did not.

The initial scaffold is not production-ready. No product, security or deployment acceptance is implied.

## Initial verification record — 2026-11-25
- Tested source revision: 62afc5f8ec1ee879827b2e9453a42f15c9cb2971.
- Node v22.16.0: `node --check src/server.mjs && node --test` passed (3 tests, 0 failures). Both local file blob hashes matched the published GitHub files.
- OpenSpec strict validation: BLOCKED — npm registry DNS unavailable in the execution environment, so the CLI and generated skills could not be installed. Run the README setup steps locally; do not mark this gate passed until it runs.
- Hosted CI: unconfirmed; no combined statuses returned at inspection time.
- Independent review: not performed; no product behavior or deployment approved.

## v0.12 reconciliation handoff (2026-11-28)
Base `59b17335ad2004eb8bffb80fea1f9b92e93f4418`; founder approval scope in docs/product/owner-answers-v0.12.md, PR #3. Only specification/CI configuration changed, no product implementation. OpenSpec pin 2.2.0 verified against official release https://github.com/Fission-AI/OpenSpec/releases/tag/v2.2.0 and package.json at tag v2.2.0 (Node >=22.20.0). npm registry and GitHub clone DNS failed in local environment; local CLI installation, agent integration generation, git status, runtime and strict validation BLOCKED locally. Hosted CI must establish install/check/strict validation; no assumption of success. Independent review, external gates, application acceptance tests and launch approval pending. Next: inspect actual CI and fix within approved scope; review revision; generate official agent integration in a working development environment; authorise bounded nonfinancial increments only after applicable gates. No tests checked off without evidence.

Hosted PR CI at f3ca140967f63180b1e11fba9b184304712e42ba: https://github.com/kingyx3/getviame/actions/runs/46151983533 — Node 22.23.5, npm run check 3 passed/0 failed; pinned OpenSpec 2.2.0 installed and ran, 7/8 items passed, strict failed on two >500-character warnings in PAY-015/016. Remediation: shorten SHALL statements and retain policy/edge cases in explicit scenarios. Rerun required on new head; do not mark pass until observed. Connector self-check of 22 proposed capability files at f3ca140: 85 distinct requirement IDs and 214 scenario headings, all requirement sections include SHALL/WHEN/THEN; not official validation or independent review.

## 2026-12-21 — verified reconciliation and tooling cleanup
- Reviewed PR #3 head `153b4ab925656803ab431bb9710517ee6f387488` and unchanged base `59b17335ad2004eb8bffb80fea1f9b92e93f4418`. [Hosted CI on 3 Dec](https://github.com/kingyx3/getviame/actions/runs/47067133777): Node 22.23.5; 3 runtime tests passed, 0 failed; strict OpenSpec 2.2.0: 8 passed, 0 failed. Earlier warning is resolved, not outstanding.
- HTTPS clone certificate validation failed in this execution environment; did not bypass TLS. Materialised the complete PR-head tree through the authenticated GitHub connector instead and verified each fetched file against its Git blob SHA. The snapshot is not a Git checkout; local branch status is not claimed. Node v24.24.0 and pinned CLI 2.2.0 ran successfully: 3 baseline runtime tests; 8/8 OpenSpec items.
- Generated official project-scoped core skills using `openspec init --tools codex,claude --profile core --scope project` with CLI 2.2.0. Core is sufficient for proposal/apply/sync/archive workflows; AGENTS.md still requires an independent evidence review rather than adding redundant workflow skills. Shared `.agents/skills` and generated Claude links avoid duplicated content.
- Scope: lean documentation, reproducible tooling and local-first roadmap sequencing only. No proposed requirement or scenario was removed, no approval boundary weakened, no product implementation or cloud spend. The release gates, owner history and mandatory payment criteria remain unchanged.
- Review remaining branch-head CI and independent review evidence in PR #3; do not equate scaffolding/structural checks with product acceptance. R-003A needs separate bounded approval; provider/counsel, payment and launch gates still open.
- Independent fresh-agent review (2026-12-21, lean cleanup scope): compared local Git blob hashes against PR-head tree. All capability requirement files, baseline spec, mandatory payment matrix, decision/policy/history and runtime/test sources unchanged; no files removed. Verified generated Claude links. Review flagged R-004 predecessor wording and FX terminology; both corrected and verified. PASS for documentation/tooling only; no product/runtime acceptance beyond scaffold or external clearance. The reviewed parent/diff will be pinned in PR #3.
