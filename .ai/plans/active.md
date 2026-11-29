# THEME-CLOSURE-001 / SYS-THEME-ENGINE / SEC-THEME-CI-DEPS-001 / SEC-REVIEW-OVERRIDE-PR152 / SEC-PR152-SOURCE-INTEGRATION / SEC-AI-SOURCE-REVIEW-POLICY — NEX-AI-SOURCE-REVIEW-015

# THEME-CLOSURE-001 / SYS-THEME-ENGINE / NEX-THEME-FALLBACK-008 — merged source test batch

- PR #174 exact head `6140d9ff24e4202cb74e29cdba53943bca109bd8` merged by squash to protected main as `d2da1058294390cc73a10ff23a16bd20c4e98b45`.
- Three lifecycle regression tests and this plan scope are SOURCE_INTEGRATED. Exact-head AI_SELF_CHECK, traceability, release certification, Development QA, Windows bootstrap QA, browser smokes, frontend tests and audits passed. PHPUnit 859 tests / 7,427 assertions; frontend 14/14.
- Resulting-main release certification run 46268748945 completed SUCCESS on merged main SHA `d2da1058294390cc73a10ff23a16bd20c4e98b45`.
- Scope remains test-only; no production/runtime code or target behavior changed. THEME-CLOSURE-001 remains ACTIVE pending target-dependent DoD; Issue #74 stays OPEN/BLOCKED. No target verification, release, deployment or stage advancement is claimed.
- Next: continue issue/PR intake in sequence. Await operator-provisioned target and use governed acceptance path.

## PR #175 progress mirror milestone — 2026-11-29

Documentation-only progress reconciliation merged to protected main as `67813bdac036d2ac05fad3d14b8a4862d477022b`; exact-head CI passed and resulting-main governance run 46269885396 completed SUCCESS. README, progress mirror, checkpoint, state, handoff, queue and this plan now record PR #174 integration and resulting-main release run 46268748945 success. THEME-CLOSURE-001 remains ACTIVE pending Issue #74 target evidence. Current open dependency PRs require individual refresh or closure before unrelated implementation continues.


# THEME-CLOSURE-001 / SYS-THEME-ENGINE / SEC-THEME-CI-DEPS-001 / SEC-REVIEW-OVERRIDE-PR152 — missing-file recovery regression batch

- NEX-THEME-FALLBACK-008, same existing unit and isolated carrier #172, no stage advancement. Baseline ThemeManager blob 2988d6c25f42607282d29a823132c54d88a5ebdd: activate checks required files before DB transaction; rollback invokes activate; active falls back to nexora.base on missing files. CTQs: missing stylesheet rejects activation, missing prior home template rejects rollback, both preserve active DB state; missing active home template triggers public fallback without silently changing persisted active identity. File presence is not cryptographic content verification.
- Test-only allowed writes: active plan and tests/Feature/Themes/ThemeLifecycleClosureTest.php. Local sparse commits 0798709 and c580ef8; lint/diff checks PASS; candidate blob fc463b386b96c99826c3ef9c6180e7d8452b5c7d. No production/contract/target/lock/governance policy change. Existing threat model applies; independent review required, no expansion of #152 waiver. Rollback: revert isolated commits.
- Runner RB-NEX-THEME-FALLBACK-008: same fresh exact-head release and traceability as preview batch, no full functional PASS until observed. Preserve source/target evidence separation; #74 blocked. Reconcile base and main-target QA after integration authorization.

# THEME-CLOSURE-001 / SYS-THEME-ENGINE / SEC-THEME-CI-DEPS-001 / SEC-REVIEW-OVERRIDE-PR152 — preview regression batch

- Work item NEX-THEME-PREVIEW-007; existing SYS-THEME-ENGINE, test-only maintenance. Stacked PR #172, base head eae4cc6560afaf362b7b157f0d5164816d56fc5f, parent #152 3e7685c47aac888f6e56fad67c13b4e7f067d41e. Prior warning-fix exact-head release run 46089727462 completed success: 856 passed / 7368 assertions / zero PHPUnit warnings; traceability 46089727450 PASS. Prior evidence stays bound to prior SHA.
- Existing lifecycle threat model applies. CTQs: owner-only token resolution, expiry, guest login redirect, permission-gated token issuance, noindex/private/no-store and unchanged active theme. No runtime, data, API, permissions, graph, performance, target or policy changes. Preserve all assertions. Allowed scope: active plan and tests/Feature/Themes/ThemeLifecycleClosureTest.php only. Independent review and full functional CI before integration, no expansion of #152 waiver. Rollback: revert isolated commits.
- Local sparse source baseline blob 1e3a43b9afe9c12f35f6cff7ff2b001382f779fd verified; locally committed plan 9d2d5c2 and test 220c15b; PHP lint and diff check pass, functional run unavailable. Published test blob must match local 9ba0aee2477221cf0d24935f8ae578de433b8e21. Runner RB-NEX-THEME-PREVIEW-007: fresh release/traceability after coordinated batch publication, no PASS inferred; main-target checkout/Windows verification remains separate.

- Owner explicitly directs "reviewer wala ruleremove kr do jo krna ha AI ne khud krna ha" on 2026-11-28. Scope: remove repository-only separate reviewer prerequisite for AI source-only development; mandatory exact-head AI_SELF_CHECK, not independent approval. Adopt in #152; no independent-review claim, native rule change, workflow/test/security audit/lock/runtime weakening, target/provider/release acceptance or new target exception. Original approved narrow #152 merge-time exception rebinds to changed policy scope only; target #74 remains BLOCKED and theme ACTIVE. Previous independent-review requirements are historical for source-only work under new policy.
- Outcome (2026-11-29): exact candidate `c565d8facde3152f850a3dc4f180b28a71bae014` passed exact-head AI_SELF_CHECK and all source gates, merged as main `d42f480f6776d7bfcbee5a1968a0a6e08d71336c`; post-merge certification run 46261307755 passed (856 tests / 7,370 assertions; both dependency audits clean). This milestone is SOURCE_INTEGRATED. THEME-CLOSURE-001 stays ACTIVE pending target-dependent acceptance under #74; no target/release claim or stage advancement.
- DMAIC baseline: #152 87051c9c18fa9ae0ef6350f771b5910fab3fed0b 856/7369, zero warnings, audit zero, all exact-head CI passed; reviewer intake no eligible independent reviewer. CTQ: explicit governance approval, registered scope, exact diff/negative-case review, unchanged machine controls, fresh CI, no source→target claim. Research/threat model registered. No FMEA for source-only policy; no product API/data/graph/performance/permission change.
- Allowed writes: AGENTS.md, .ai/governance/ai-development-orchestration.md, .ai/governance/engineering-supervisor.md, .ai/governance/development-intake.md, .ai/governance/automation-plan.md, .ai/quality/definition-of-done.md, .ai/state.json, .ai/registry/development-units.json, .ai/plans/active.md, .ai/waivers/WVR-NEX-PR152-SOURCE-INTEGRATION-20261128.json, .ai/resume/CURRENT-STATE.yaml, .ai/resume/EXECUTION-JOURNAL.md, .ai/handoff/current.md, .ai/coordination/QUEUE.yaml, .ai/runner/RUNNER-BENCHMARK.yaml, .ai/claims/DETERMINISTIC-CLAIMS.yaml, README.md, NEXORA_PROGRESS.md, .ai/governance/source-review-policy.md, .ai/research/SEC-AI-SOURCE-REVIEW-POLICY.md, .ai/security/threat-models/SEC-AI-SOURCE-REVIEW-POLICY.md. No other paths. Separate plan and policy commits; prior head CI is complete; one expected-head publication. No change to #172 later work. Rollback governed revert PR. Runner RB-NEX-AI-SOURCE-REVIEW-015 requires fresh exact-head CI, actual warning-hard zero, both audits zero, main-target checkout/Windows/traceability and exact-head AI_SELF_CHECK; all other conditions remain. No merge before all actual evidence. Existing #152 exception expires Dec 28 or merge/closure/drift/revocation; no general target waiver.

# THEME-CLOSURE-001 / SYS-THEME-ENGINE / SEC-THEME-CI-DEPS-001 / SEC-REVIEW-OVERRIDE-PR152 / SEC-PR152-SOURCE-INTEGRATION — NEX-PR152-SOURCE-INTEGRATION-013

- Owner explicitly approved WVR-NEX-PR152-SOURCE-INTEGRATION-20261128 on 2026-11-28: I approve WVR-NEX-PR152-SOURCE-INTEGRATION-20261128 for the narrowly scoped source-only integration of PR #152 and its warning correction. Proceed with implementation and all remaining review and CI gates. Keep target acceptance blocked. No deployment or release. Proposal https://github.com/Vertex-Systems-Network/nexora/pull/152#issuecomment-7231608400. Preparation/implementation authorized; merge conditional on exact-head AI_SELF_CHECK and full source gates under the owner-directed policy. Existing original review waiver does not extend to expanded combined scope. No self-authorization or fabricated independent review.
- Outcome (2026-11-29): one-use source-only integration completed by PR #152. Exact-head CI, self-check and resulting-main certification passed; the waiver is consumed by merge. It does not extend to stacked PR #172, target acceptance, deployment, release or stage advancement.
- DMAIC: original #152 3e7685c47aac888f6e56fad67c13b4e7f067d41e has 5/5 green checks but actual one PHPUnit warning; minimal warning-only cut eae4cc6560afaf362b7b157f0d5164816d56fc5f (tree 9470f191c24b480bbe5fa57c7d1da4d2b7ef782e, two commits) passed 856/7368 warning-hard, both locked audits zero, release 46089727462 and traceability 46089727450. Protected base 8c0a2d7bdf8e4df8e98b21e3c0d7ba4d3518e4eb; preserve four later #172 regressions at d62fcc6 unchanged. No source evidence transfer to a new SHA. CTQs: unchanged locks/manifests, exact-head AI_SELF_CHECK, fresh main-target CI and actual zero warnings, preserve native controls and live target gate.
- Allowed writes: existing warning cut (four paths) plus AGENTS.md, .ai/governance/engineering-supervisor.md, .ai/governance/ai-development-orchestration.md, .ai/waivers/WVR-NEX-PR152-SOURCE-INTEGRATION-20261128.json, .ai/registry/development-units.json, .ai/research/SEC-PR152-SOURCE-INTEGRATION.md, .ai/security/threat-models/SEC-PR152-SOURCE-INTEGRATION.md, .ai/plans/active.md, .ai/state.json, .ai/resume/CURRENT-STATE.yaml, .ai/resume/EXECUTION-JOURNAL.md, .ai/handoff/current.md, .ai/coordination/QUEUE.yaml, .ai/runner/RUNNER-BENCHMARK.yaml, .ai/claims/DETERMINISTIC-CLAIMS.yaml, README.md, NEXORA_PROGRESS.md. No other runtime, policy, workflow, lock, target, secret, migration, API, data, graph, performance or provider change. Research/threat model registered; high risk DMAIC, FMEA not applicable to this source-only governance change.
- Only proposed operational exception: the merge-time live-target prerequisite for one source merge of #152, effective only after an exact-head AI_SELF_CHECK of the combined final head and all required fresh CI/real test summaries PASS. Live target criteria, stage/target/release state, security controls and native protections remain unchanged. No target/provider mutation, deployment/release, stage advancement or auto-merge. Review and run binding on PR avoids self-reference. Expiry 2026-12-28 or merge/closure, revocation or drift, whichever first. Rollback: discard unmerged carrier or governed revert PR.
- Runner RB-NEX-PR152-SOURCE-INTEGRATION-013: fresh governance, strict actual PHPUnit summary, locked audits, development checkout PHP 8.3, Windows bootstrap, traceability; exact-head AI_SELF_CHECK required. Keep #74 BLOCKED and SYS-THEME-ENGINE ACTIVE. Publish coordinated commits once using expected-head lease. Then verify resulting protected main only after all gates and ordinary merge. Prior plan's #172 isolation was historical; current explicit approval permits minimal cut only, not later four commits.

# THEME-CLOSURE-001 / SYS-THEME-ENGINE / SEC-THEME-CI-DEPS-001 / SEC-REVIEW-OVERRIDE-PR152 — isolated CI warning remediation

- Work item `NEX-PR152-DOD-WARNING-006`, existing verifier owner `SYS-AI-GOVERNANCE-AUTOMATION` (maintenance only, no new capability or stage advancement). Base PR #152 exact head `3e7685c47aac888f6e56fad67c13b4e7f067d41e`, main `8c0a2d7bdf8e4df8e98b21e3c0d7ba4d3518e4eb`. Isolated branch `codex/pr152-dod-warning-fix`; do not mutate #152 or expand its scoped waiver. No merge authorization inferred.
- DMAIC baseline: release run 46088574435 job 140803850474 passed but logged one warning in the existing missing-DoD negative test (854 passed, 7364 assertions). The verifier attempts to read the missing file. CTQ: absent, unreadable, nonregular, empty or whitespace-only DoD remains rejected with the same diagnostic; valid content remains accepted; intentional missing/directory fixture emits no PHP warning. Preserve every existing assertion; add explicit empty/whitespace/directory regression coverage.
- Allowed writes: this isolated plan, `scripts/ai-control-plane-verify.php`, `tests/Architecture/AiControlPlaneConsistencyTest.php`, isolated evidence note only. No change to policies, waiver, workflows, tests' acceptance thresholds, dependency locks, runtime, target, or native settings. Protected verifier change must receive independent exact-head review before any integration; author validation is not that review. Risk: governance regression; fail-closed rejection preserved. No runtime/data/API/UI/graph/performance/provider/secret change; those profiles not applicable. Rollback: discard isolated branch or revert its implementation commit.
- Runner `RB-NEX-PR152-DOD-WARNING-006`: local isolated PHP warning-as-exception checks and syntax checks (not full repository tests if checkout unavailable); existing release and traceability workflows on stacked draft PR; development checkout/Windows jobs require a PR targeting main. Exact published source identity and CI observation recorded on draft PR; no green claim until observed. Review and full required CI after integration-base reconciliation remain mandatory. Target #74 unchanged.

# THEME-CLOSURE-001 / SYS-THEME-ENGINE / SEC-THEME-CI-DEPS-001 / SEC-REVIEW-OVERRIDE-PR152 — owner-directed continuation

- User explicitly overrode the independent-review blocker on 2026-11-28. Scoped owner waiver WVR-NEX-PR152-OWNER-REVIEW-20261128 binds PR #152, observed head e1e5a9d7d8464852c88b7d76dde9b0b26e1eb298 and Composer candidate 11cf1db05f0abc833e3e5ce480d796e82360b39b1dfdbbc57017b4d7c2ad2a05. No separate review is claimed. No CI/audit/test/native-protection/target boundary is waived.
- DMAIC: genuine external reviewer absence blocked an already tested source candidate; owner authorizes a bounded exception. Scope is policy annotation + explicit waiver, then existing guarded dependency promotion and exact-head validation. ResearchBrief/threat model below. No application contract, migration, target, secret, frontend, data/graph/performance change is introduced by the exception.
- Work profile: make separate meaningful local commits for owner exception and dependency fix; run available validation; previous CI has completed (checkout/Windows/traceability pass, governance audit fail); coordinate a single batch push. Continue only independently eligible active-scope tasks during running work; no polling loops or premature source-stage advancement.
- Promotion: stage unchanged A/B candidate pair and actual measured dossier, revalidate current source/manifest/toolchain identities (do not relabel old evidence), invoke existing dependency-lock-promote.php with explicit owner-waiver identity. Preserve before/after and revalidation evidence; restore on failure. No hand-copy to root, no invented independent reviewer.
- Required validation: policy/control-plane verifier, actual locked Composer/npm audits, package identity diff, full applicable exact-head CI. Previous local 855 tests/7363 assertions PASS remains scoped to candidate source; new root/source requires fresh checks. No merge or production release while required gates are missing.
- Rollback: revert these commits or existing promotion journal rollback. Expiry: 2026-12-28 or PR closure/candidate/scope change, whichever first. Source/target/release evidence remain separate; #74 stays open.

# THEME-CLOSURE-001 security dependency blocker — 2026-11-28

- Unit `SEC-THEME-CI-DEPS-001`, high risk, DMAIC; blocking dependency of SYS-THEME-ENGINE source verification, not a new product stage. Base `15967f1f3550a263cb1bf0ca2e557230b8e1a682`; main `8c0a2d7bdf8e4df8e98b21e3c0d7ba4d3518e4eb`.
- Runner correction increment COMPLETE locally on measured source 99274cedd8117f149da5f0e56ce3ab1312eb1833. Disposable-only PHP RUNPATH correction and faithful 2,008-blob checkout resolved previous fixture blockers without source/test changes. Previously failing classes 10/77 PASS; unchanged full suite 855/855 tests and 7,363 assertions PASS, JUnit zero failures/errors/skips. New runner/toolchain identity recorded; A/B resolution and review-required dossier rebound to it and same candidate lock hashes. Prior failures/proof retained immutable. See docs/theme-security-fixture-004.md. Next: independent review, source/toolchain revalidation and governed promotion, then fresh exact-head CI. Root locks unchanged; no author self-approval or target claim. Earlier increment results below are historical and superseded only for local fixture/full-suite evidence.
- Current increment result: A/B raw/semantic/supply-chain reproducibility PASS on policy-valid toolchain; exact review-required dossier prepared. Full suite remains FAIL: default 128M exhaustion, then fresh-fixture 512M retry completed 855 tests / 845 pass / 10 fail / 7304 assertions. Nine rootless PHP empty-environment loader failures and one git-archive export-ignore workflow omission are recorded, not waived. See docs/theme-security-reproduction-002.md. Next bounded increment corrects runner/checkout fidelity before unchanged full regression; no root promotion or independent approval. Prior A/B gap is superseded; review gate remains.
- Outcome: isolated candidate prepared; zero Composer/npm advisories, existing provenance/lock validators PASS, 33 focused tests / 233 assertions PASS. Root locks unchanged. Evidence and exact candidate archived in `.ai/evidence/theme-security-candidate-20261128.{json,tar.gz}`; `docs/theme-security-candidate-20261128.md` contains reproduction and remaining gates. Independent review authentication blocked; no promotion or stage advancement.
- Observed baseline: governance run 46084084434 / job 140789486157 fails `composer audit --locked` with 25 advisories across 8 packages. PHPUnit never starts in that job; absent diagnostic artifact is a downstream symptom. Development checkout QA was still running at the single intake observation; not accepted as PASS.
- Allowed delta: isolated Composer candidate resolution for Laravel 13, Symfony 7.4 patch releases, WebAuthn 5.3 patch releases and necessary transitives, within existing root constraints. No new direct dependency, major upgrade, npm/workflow/audit-policy weakening, application change, migration, target or secret access. Respect existing candidate intake/review/promotion contracts; do not hand-edit lock entries.
- Research exception: measured CI regression and upstream advisories, no new product research. Threat model `.ai/security/threat-models/THEME-CLOSURE-001-DEPENDENCIES.md`. FMEA not required for source-only candidate preparation; runtime activation/release remains gated.
- Candidate intake must record exact old/new package versions, source references, licenses, scripts/plugins, transitive changes, advisory/provenance/lock checks and compatibility. Prefer existing versions except affected packages and necessary constraints. Existing dependency PRs remain open; no blind merge, duplicated independent upgrade carrier or assumption that #170 (5.3.12) fixes advisories requiring >=5.3.13.
- Architecture/data/privacy/API/graph: NOT_APPLICABLE to source-only patch candidate; no changed application contracts or data flow intended. Runtime auth/package behavior must be verified by existing passkey/security/theme regressions before acceptance. Performance: no new bundle/assets; preserve dependency families and measure regressions through existing CI.
- Verification: Composer validate + locked audit, candidate provenance review, focused theme/passkey/auth regressions, then existing exact-head CI and distinct independent review. Any unavailable tool/network/evidence leaves BLOCKED, never waived. Independent review tool currently cannot authenticate (environment_unsupported); no review claim.
- Rollback: discard isolated candidate before promotion; after accepted promotion revert lock change. No deployed target is modified. Stage remains THEME-CLOSURE-001 ACTIVE; target #74 BLOCKED.

# THEME-CLOSURE-001 review follow-up — 2026-11-28

- Scope: existing PR #152; test fixture and evidence/state mirrors only, no production/policy/dependency changes. Base head `7137a29b6487911fd5716ce451aa5d0930128174`; main `8c0a2d7bdf8e4df8e98b21e3c0d7ba4d3518e4eb`.
- DMAIC: denied-action assertions previously used an implicitly seeded active theme; explicitly activate the uploaded theme, assert exact baseline version, and verify public rendering after denied actions.
- Data, architecture, runtime performance, graph, migration, network, package contracts: NOT_APPLICABLE; existing fixture behavior only. No checks weakened.
- Allowed writes: theme lifecycle test and existing plan/state/progress/resume/coordination/runner/registry mirrors. Single writer on existing PR branch; expected-head publication. No target access, secrets, workflow or security-policy changes.
- Verification: previous head CI successful; fresh CI required for this follow-up. PHP absent locally. Independent review must bind published head; author self-review is insufficient. Rollback: revert follow-up commit.
- Stage remains ACTIVE / unit ACTIVE; target BLOCKED; milestone VERIFYING. Do not advance to extensions or merge while applicable evidence is missing.

# THEME-CLOSURE-001 theme lifecycle closure — 2026-10-23

Stage THEME-CLOSURE-001 (ACTIVE, unit SYS-THEME-ENGINE, risk high). ARCH-BOUNDARY-100 is SOURCE_DONE (#151).

- **ResearchBrief:** `.ai/research/SYS-THEME-ENGINE.md`. **Threat model:** `.ai/security/threat-models/THEME-CLOSURE-001-LIFECYCLE.md`.
- **Method:** DMAIC (existing capability; close verification gaps). FMEA not required (no production change).
- **Design:** `tests/Feature/Themes/ThemeLifecycleClosureTest.php` — two-theme switch with rendered output and rollback render; preview page renders the candidate while the public site is unchanged; Sentinel blocks a theme carrying PHP and redirects to the scan report; non-privileged users get 403 on install/activate/rollback. Cleans installed theme files in tearDown.
- **Not claimed:** the registry acceptance criterion requires *target* verification; this increment is source-level only (RUNTIME-TARGET-ACCEPTANCE, #74).
- **Rollback:** revert the PR (tests and records only).

# ARCH-BOUNDARY-100 layer-direction boundaries — 2026-10-23

Stage ARCH-BOUNDARY-100 (ACTIVE, unit SYS-ARCH-BOUNDARIES, risk high). QUALITY-GOVERNANCE-100 is SOURCE_DONE (#150).

- **ResearchBrief:** `.ai/research/SYS-ARCH-BOUNDARIES.md` (baseline measured at `0abbdaa`).
- **Threat model:** `.ai/security/threat-models/ARCH-BOUNDARY-100-LAYER-DIRECTION.md`.
- **Method:** DMADV; FMEA not required (test-only change plus a constant move).
- **Design:** `tests/Architecture/LayerDirectionArchitectureTest.php` enforces: no `App\Http` in `app/Nexora` (one reasoned allowlist entry); contracts never import services/HTTP; models never import HTTP and only allowlisted services (`TenantContext`); allowlists cannot go stale. `App\Nexora\Http\RequestContext::REQUEST_ID` replaces three domain imports of the middleware; the middleware constant aliases it. `ARCHITECTURE.md` gains a "Layer direction" section.
- **Data / performance / graph:** `NOT_APPLICABLE` (same attribute value; no runtime change).
- **Rollback:** revert the PR.

# QUALITY-GOVERNANCE-100 machine-checked quality evidence — 2026-10-23

Stage QUALITY-GOVERNANCE-100 (ACTIVE, unit SYS-QUALITY-GOVERNANCE). RESEARCH-DISCOVERY-100 is SOURCE_DONE (#149).

- **Problem:** threat models, FMEAs, quality method and control plans are required by `.ai/quality/engineering-lifecycle.md` and `.ai/quality/lean-six-sigma.md`, but a unit can reference a threat model or FMEA that does not exist, or start high/critical work with no declared method, without any check failing.
- **Method:** DMADV, proportional (governance tooling, moderate risk).
- **Design:** new rules in `scripts/ai-control-plane-verify.php` (already enforced in CI through `tests/Architecture/AiControlPlaneConsistencyTest.php`):
  1. `security.threat_model`, when set, is an existing `.md` under `.ai/security/threat-models/`.
  2. `threat_model_required: true` + `ACTIVE` requires `security.threat_model`.
  3. `quality.method` ∈ {lightweight, DMADV, DMAIC}; high/critical `ACTIVE` units must declare it.
  4. `quality.fmea_required: true` requires `quality.fmea_ref`: an existing `.md` under `.ai/quality/fmea/` with the template's Context, Failure-mode table and Control evidence sections. Critical `ACTIVE` units must set `fmea_required` explicitly.
  5. `quality.control_plan`, when set, is an existing repository file.
  - Existing SOURCE_DONE units are not retro-gated (only reference validity applies to them).
- **Data / security / performance / graph:** `NOT_APPLICABLE` (repository governance tooling).
- **Tests:** fixture tests per rule; the live repository passes.
- **Rollback:** revert the PR.

# RESEARCH-DISCOVERY-100 machine-readable ResearchBrief — 2026-10-23

Stage RESEARCH-DISCOVERY-100 (ACTIVE, unit SYS-RESEARCH-DISCOVERY). AI-GOV-AUTOMATION-100's traceability unit SYS-AI-GOVERNANCE-AUTOMATION is SOURCE_DONE (#148); the stage's orchestration units remain PLANNED.

- **Problem:** ResearchBrief/VOC/baseline/CTQ requirements exist only as prose (`.ai/quality/engineering-lifecycle.md`, `.ai/governance/development-intake.md`). Nothing checks them, and nothing stops an AI from asserting confidence it has no evidence for.
- **Method:** DMADV, proportional (governance tooling, moderate risk).
- **Design:**
  - `.ai/research/template.md` with required sections: Problem, Users & VOC evidence, Baseline, Alternatives, CTQs, Confidence, Sources.
  - `scripts/ai-control-plane-verify.php` gains research rules (already enforced in CI via `tests/Architecture/AiControlPlaneConsistencyTest.php`):
    1. `research.brief` must point to an existing file under `.ai/research/` containing every required section.
    2. Anti-fabrication: `research.confidence` other than `unknown` requires non-empty `research.voc_evidence`; `research.baseline`, when present, must be non-empty (use `UNKNOWN`).
    3. A unit with `security.risk` high/critical cannot be `ACTIVE` without `research.brief` or a non-empty `research.exception`.
  - Dogfood: SYS-RESEARCH-DISCOVERY gets its own brief (VOC = internal governance records only; confidence `low`).
- **Data / security / performance / graph:** `NOT_APPLICABLE` (repository governance tooling; no runtime change).
- **Tests:** fixture-based tests for each rule, plus the live repository passing.
- **Rollback:** revert the PR.

# AI-GOV-AUTOMATION-100 PR-to-unit traceability — 2026-10-23

Stage AI-GOV-AUTOMATION-100 (ACTIVE, unit SYS-AI-GOVERNANCE-AUTOMATION). The owner approved the protected-workflow change in session on 2026-10-23. SECURITY-BASELINE-200 is SOURCE_DONE (#140, #145, #146); SYS-MFA-PASSKEY is now registered (it was missing from the registry).

- **Problem:** nothing machine-checks that a PR names the registered unit or stage it implements, so unregistered work can merge (the pre-planning rule is procedural only).
- **Method:** DMADV, proportional.
- **Design:** `scripts/pr-unit-traceability.php` requires the PR title or body to name at least one registered development unit or canonical stage ID (from `.ai/registry/*.json` and `.ai/roadmap/stages.md`). Bot dependency PRs (`dependabot[bot]`) are exempt. A new workflow `.github/workflows/pr-traceability.yml` runs it on `opened`, `synchronize`, `reopened` and `edited`, read-only permissions, with title/body passed via environment variables (no expression interpolation in shell, preventing script injection). The existing heavy `governance` job is unchanged.
- **Security:** the new job has `contents: read` only, no secrets, and executes only repository code from the PR head. It does not weaken any existing check.
- **Tests:** `tests/Architecture/PrUnitTraceabilityTest.php` covers known/unknown IDs, dependabot exemption, empty input and partial-token false matches.
- **Graph / performance / data:** `NOT_APPLICABLE`; CI-only, no runtime or data change.
- **Rollback:** delete the workflow file and script.

# Single execution flow alignment — SECURITY-BASELINE-200 — 2026-10-18 (docs only)

#140 merged (a197149): SYS-MFA-TOTP is SOURCE_DONE. Stage SECURITY-BASELINE-200 stays ACTIVE under the umbrella unit SEC-BASELINE until its remaining increments are done.

- `stages.md` rows are reordered and renumbered (0–76) into the real execution order, with one `▶ CURRENT` stage. A new "Execution flow" section is the single path.
- MOBILE-AUTH-API-100 now sits after CORE-QA-001. MOBILE-APPS-100 is ON_HOLD in the Pro track (plan only).
- Stale cursors repointed: master plan (was RUNTIME-CLOSURE-001), NEXORA_PROGRESS (was COLLAB-200/N1.13), state `next_stage` (was RUNTIME-TARGET-ACCEPTANCE, now a side track) and `post_core_qa_sequence` (replaced by `execution_sequence`). `canonical_stage_count` corrected to 77.
- Next increments, each needing a threat model and an exact-head independent review: passkeys → CSP/browser hardening → AppSec CI → authorization/tenancy matrices. AI-GOV-AUTOMATION-100 traceability awaits owner approval.

No code, schema, workflow or policy-rule changes. Rollback: revert this commit.

# SECURITY-BASELINE-200 increment 1 — TOTP MFA — 2026-10-18

Stage SECURITY-BASELINE-200 is ACTIVE (unit SYS-MFA-TOTP, risk critical). The owner prioritised it ahead of the AI-GOV-AUTOMATION-100 traceability work (still awaiting approval) and ahead of QUALITY-GOVERNANCE-100. This closes the MFA gap recorded as a residual risk in MOBILE-AUTH-API-100.

- **Threat model:** `.ai/security/threat-models/SECURITY-BASELINE-200-MFA-TOTP.md`.
- **Method:** DMADV.
- **Design:** native RFC 6238 TOTP with no new dependency.
  - Secret and recovery codes in encrypted columns.
  - Enrolment must be confirmed before it is enforced.
  - Pending web challenge with a 5-minute lifetime and a 5-attempt cap.
  - Replay protection through the last used time step.
  - Mobile token exchange requires `code` for users who have MFA.
- **Data:** adds four nullable columns to `users` (`two_factor_secret`, `two_factor_recovery_codes`, `two_factor_confirmed_at`, `two_factor_last_used_step`). No backfill; the default is off.
- **Graph:** two new edges, login → MFA challenge and token exchange → MFA check. Evidence is declared and tested only.
- **Performance:** one HMAC per verification.
- **Rollback:** revert the PR, or null the columns for a single user.
- **Critical manifest:** `routes/web.php` is hash-pinned, so the manifest will be resealed with the repository script.
- **Before merge:** independent review on the exact head.

# In-progress stage completion — 2026-10-18

- **CORE-QA-001 → SOURCE_DONE.** The B04 browser check passed on a disposable local install, covering 61 admin routes with HTTP 200 and 0 uncaught JS errors. Evidence: `.ai/evidence/core-qa-b04-local-browser-2026-10-18.json`. Live target acceptance stays in RUNTIME-TARGET-ACCEPTANCE (#72/#74).
- **ADMIN-UX-CLOSURE-001 → SOURCE_DONE.** #132–#137 merged, and the 61-page visual review shows a consistent design. Figma pixel parity is not certified.
- **Hygiene.** `.gitignore` now covers runtime-generated paths: `public/nexora-themes`, `storage/app/nexora/runtime`, `storage/app/nexora/certification` and `storage/nexora/quarantine`. `repository-hygiene-guard` passes.
- **Current stage: AI-GOV-AUTOMATION-100** (ACTIVE, unit SYS-AI-GOVERNANCE-AUTOMATION).
  - Remaining work is PR-to-unit traceability. It changes protected `.github/workflows`, so it needs explicit owner/governance approval and independent review before implementation.
  - If that approval is not given, the next stage is SECURITY-BASELINE-200, starting threat-model-first.

Rollback: revert this commit. It touches only docs, evidence and `.gitignore`.

# Control-plane alignment — 2026-10-18 (docs only)

This pass reconciles records with merged reality after #126–#138. It touches only `.ai`/markdown files; no code, schema, workflow or policy rule changes.

Current stage: ADMIN-UX-CLOSURE-001 (ACTIVE, unit SYS-ADMIN-DESIGN-SYSTEM). Remaining work there is per-page Figma polish (forms, cards, empty/error states), verified with local screenshots before each push.

Stage and unit statuses after alignment:

| Stage | Status |
|---|---|
| RUNTIME-CLOSURE-001 | SOURCE_CLOSED_WAIVED. Target acceptance moves to RUNTIME-TARGET-ACCEPTANCE (#72/#74). |
| CORE-QA-001 / SYS-CORE-ADMIN-QA | ACTIVE. Source QA done (#127–#129); browser B04 pending a target. |
| AI-GOV-AUTOMATION-100 / SYS-AI-GOVERNANCE-AUTOMATION | ACTIVE. Verifier merged (#130–#131); PR→unit traceability pending a protected-workflow review. |
| MOBILE-AUTH-API-100 / SYS-MOBILE-AUTH-API | SOURCE_DONE (#138). |
| MOBILE-APPS-100 / APP-MOBILE-CLIENT | PLANNED, ON HOLD by the owner (plan only, no code). |

The non-canonical `IN_PROGRESS` status was replaced with the lifecycle value `ACTIVE`.

Known out-of-order item: SECURITY-BASELINE-200 (MFA/passkeys) has not started, although MOBILE-AUTH-API-100 already ships password-only exchange. This is recorded as residual risk and is the recommended next stage after ADMIN-UX-CLOSURE-001.

Rollback: revert this docs commit.

# MOBILE-AUTH-API-100 mobile sign-in token API — 2026-10-18

Stage MOBILE-AUTH-API-100 (ACTIVE, unit SYS-MOBILE-AUTH-API, critical). The owner prioritised iOS/Android apps; the decision is to keep Laravel as the single backend and add native clients (APP-MOBILE-CLIENT, MOBILE-APPS-100, PLANNED). CORE-QA-001 source QA is delivered (#127–#129); browser item B04 remains pending under RUNTIME-TARGET-ACCEPTANCE. Threat model: `.ai/security/threat-models/MOBILE-AUTH-API-100.md`.

Method: proportional DMADV. The problem is that the existing `nxapi_` tokens can only be issued by an admin in the web UI, so native apps have no sign-in path. The design reuses `ApiTokenManager` and `AuthenticateApiToken` and adds no auth package, table or dependency. Routes:

- `POST /api/v1/auth/token`: email, password, device_name and optional organization. Returns a 30-day token with the single ability `profile.read`.
- `GET /api/v1/me`: allow-listed self profile.
- `POST /api/v1/auth/logout`: revokes only the presenting token.

CTQs:
- Exchange enforces the same active-status and SSO-required rules as web login, and refuses unverified email.
- The response gives no enumeration signal: one identical failure message.
- Throttle: 5/min per email+IP and 20/min per IP.
- The caller cannot choose abilities.
- At most 10 live mobile tokens per user; the oldest is revoked when over the cap.
- Audit records for issue, revoke and failure.

Data: user PII is returned only to its owner. The token hash is stored in the existing `nx_api_access_tokens` table. No new data store, no retention change.

Graph: the new edge is mobile client → `/api/v1/auth/token` → ApiTokenManager → existing token store. Evidence is declared and tested only, never observed in production.

Performance: one bcrypt verification per exchange, bounded by the throttle. `/me` costs one query beyond token resolution.

Reliability: exchange is idempotent per call; every call issues a new token and the cap revokes the oldest.

Tests are listed in the threat model's Verification section. Rollback is code-only: revert the PR and bulk-revoke tokens named `Mobile · *`. An independent review on the exact head SHA is required before merge. The unit cannot exceed SOURCE_DONE without target evidence.

# CORE-QA-001 source QA and AI-GOV-AUTOMATION-100 increments — 2026-10-17

Stage CORE-QA-001 (ACTIVE, unit SYS-CORE-ADMIN-QA) after RUNTIME-CLOSURE-001 was source-closed under WVR-NEX-PR122-PHASE1-SOURCE-CLOSE-001 (#126). TARGET_VERIFIED is not claimed; #72 and #74 remain open under RUNTIME-TARGET-ACCEPTANCE.

Source QA delivered: #127 profile/password/session revocation (8 tests); #128 user/role/media CRUD (10 tests) plus fix for the dropped `email_verified_at` flag in Admin user create/update; #129 site/SEO settings and login session hardening (8 tests). Remaining CORE-QA-001 item: browser verification (B04) on a disposable or provisioned target.

AI-GOV-AUTOMATION-100 (unit SYS-AI-GOVERNANCE-AUTOMATION, PLANNED; work started as owner-directed early increments): #130 added `scripts/ai-control-plane-verify.php` and its architecture test; this increment adds active-plan and DoD presence checks. Workflows and policies are not modified. Rollback: revert the verifier commits. Pending: PR-to-unit traceability (requires a protected workflow change and explicit governance review).


Owner explicitly requested starting a clean replacement after the quarantined-suite diagnostic. Base main: 55c249c06621fe7dc14868b3a5740b657bcb6b7a. Unit SYS-CORE-ADMIN-QA, source preparation only; CORE-QA-001 remains PLANNED and global target acceptance BLOCKED. No stage promotion or historical key invalidation is implied.

DMAIC: measured original 76 methods, 5 placeholders, 6 incomplete markers; actual unchanged-suite diagnostic failed with 61 schema errors and 5 assertion failures. Build fresh source regression coverage of implemented authentication/admin/module-read contracts rather than copying the compromised branch. Write scope: new test source, evidence and progress/state mirrors only. No runtime implementation, route, schema, authorization, dependency or test-oracle weakening.

Threat/CTQ: guest, unverified and suspended accounts cannot reach Admin; failed authentication stays guest; logout revokes current authentication; module payload binds registered manifests and reports hash mismatch. Assert actual HTTP/Inertia/database behavior, no placeholder PASS. Data: isolated SQLite in-memory synthetic users, no real-target secret or data mutation. Graph: existing auth→middleware→controller→module-registry edges, no new runtime graph node. Performance: no production impact; no browser/performance certification from backend assertions. Rollback: remove source preparation commit. Distinct source review plus exact-head local/remote validation before merge; draft may retain future-browser/target coverage as explicitly pending. Original #71 stays quarantined.

Acceptance for this preparation: new checks execute with no failures/incomplete tests; existing relevant regressions remain green; publish immutable clean source and honest coverage gaps. This is not completion of all 76 original requirements.

# Nine-point evidence reconciliation — 2026-09-30

Protected main `3439ac7e324e867046674044ba4ad1586bd963af` after #105: exact-main certification `36742999910` SUCCESS; #105 release/development QA SUCCESS; 480 backend tests / 4607 assertions + 6 frontend tests PASS. Exact published #105 head disposable installation, readiness, CLI↔web proof, recovery, login/admin and drift-negative checks PASS. #87 closed NOT_PLANNED per owner approval-rule removal; no independent-review implementation claimed. Current #102 plan is reconciled against completed source work. #72 historical key and #74 actual target acceptance remain OPEN; global runtime/release stage BLOCKED and Core QA locked. Nine-point acceptance table: `docs/nine-point-closure-batch.md`. Earlier checkpoints are historical. Final #102 CI pending at preparation; later results belong on PR/Issue to avoid status-only head churn.

# Stable runtime diagnosis and authentication throttle repair — 2026-09-30

Unit: SYS-RUNTIME-IDENTITY; stage RUNTIME-CLOSURE-001 remains BLOCKED. Base: main@186138b0f7b7ca0da1ce3b2bb37b051edc75c855. Method: DMAIC defect correction, not Core QA activation.

Measurement: changing only ephemeral workspace proxy ports exactly reproduces both prior sealed service fingerprints. Stable no-proxy loopback QA passes real installation, activation, one-time web acknowledgement, CLI re-verification, readiness and governed recovery. Subsequent actual login POST fails 429 after benign public/health requests because numeric Laravel throttles share the domain/IP key without prefixes.

Authorized repair: place existing four guest authentication mutation routes in one auth-prefixed bucket. Preserve combined five attempts per minute, IP keying, guest/auth, CSRF, validation and runtime identity controls. Public request counters cannot exhaust this authentication budget. No new route, dependency, permission, migration or secret scope. Threat: isolate unrelated traffic without increasing authentication attempts; test sixth request rejection and shared auth budget. Graph: existing public→throttle→auth edges only, no new product graph provider. Performance: constant prefix, existing cache operations; unchanged public 2000ms smoke ceiling. Data/privacy: no new persistence or identifiers; existing hashed IP signature. Rollback: revert route prefix; re-seal only fresh disposable source fixtures through installer, never modify existing locks to force PASS.

Verified: red public-health/login regression before repair; green 10 tests / 40 assertions plus fresh corrected install/activation/recovery/login/admin/current readiness. Critical route manifest and installer binding regenerated canonically. Final remote CI pending. Verification contract: demonstrate regression fails before repair; prove public traffic followed by valid login succeeds, sixth auth mutation remains 429, and auth endpoints retain shared budget. Re-run fresh installer, activation/recovery and real cookie/CSRF login/admin on corrected source. Remote exact-head CI and main CI are separate. No production/TLS/five-engine/key-rotation acceptance.

Earlier checkpoints below remain historical.

# Disposable runtime checkpoint — 2026-09-30

Fresh SQLite installer and real HTTP login/admin pass after separating runtime SQLite data from source attestation. Local regression/source certification pass. Post-source-activation service convergence has an observed unresolved mismatch. Remote CI pending; no full target/release promotion. See `docs/disposable-runtime-verification-2026-09-30.md`. Earlier entries below remain historical.

# Source reconciliation checkpoint — 2026-09-30

The current working branch reconciles protected main `9d1c89eed4fc67d4e1a3798992d36d5a056e3ca5` with draft #1 head `f6629d010626bb52be16fd9c3257f41b656be748`. All 38 conflict paths are resolved; local source tests pass. Remote exact-head CI and independent review remain pending. Target acceptance remains BLOCKED; no deployment, key invalidation, or formal Core QA promotion is claimed. See `docs/source-reconciliation-2026-09-30.md` for evidence and decisions. Earlier checkpoints below are historical.

# Source Batch Checkpoint — 2026-09-30

- Observed protected main after #100: `131addac09e888961989448e6415124dd3321215`.
- Last verified protected source baseline: `d8e83e87305bc8c11d8b073b42f13cb69414c550`; push certification #1125 / 36689146406 completed SUCCESS.
- Integrated source work: environment-neutral toolchain discovery (#97), generic drive-rooted build-path detection (#98), upload-artifact action update (#94), Vite/Vitest lock update (#95), icon library update (#96), and Pint patch update (#99).
- PR #100 merged after exact head `2a95badaacc254981e478ea682ff0f12feee5cfa` passed certification #1126 / 36689540542. Resulting main is `131addac09e888961989448e6415124dd3321215`; its push CI is a separate pending check at preparation.
- User scope: source development on GitHub; no current installation path or live URL has been provisioned. Historical rc.93 repair evidence is retained as historical, not current-target truth.
- Runtime target acceptance remains BLOCKED. No current target/provider/browser evidence or credential rotation is claimed.
- Issue #87 remains open for repository-enforced independent security review. Issues #72/#74 retain provider/target acceptance requirements. PR #1 remains draft and must be reconciled by registered unit before promotion.
- Next action: verify resulting main and source/governance checkpoint certification. Continue authorized source work without assuming an existing target. Provisioning and target certification remain separate.
- Module and overall numeric progress are unavailable; no percentage is inferred.

## Checkpoint scope and verification

This reconciliation updates observed source baselines and current-target availability only. No stage is certified, no enforcement is weakened, and no target/provider action is authorized by this record. Validate JSON/YAML, source hygiene, unchanged target/security gates and exact-head required CI. Rollback is a normal revert of this checkpoint. Historical plans below remain evidence snapshots, not current deployment instructions.

# Active Plan — post-PR82 runtime-target closure

## Current source/control-plane state

- Protected main: `87210e7674f67fb75e046c185206573bebd906f9`.
- Source implementation: SOURCE_DONE.
- Governance/evidence consolidation PR #82: MERGED after exact-head #980 SUCCESS.
- Protected-main push #981 / `35672290666`: **PASS** on exact protected main.

## Remaining active work after this reconciliation merges

1. Real target final readiness/current receipt.
2. Exact target-local CLI↔web one-time identity proof on configured app.url.
3. Authoritative /login on that same proven origin with TLS verification enabled and redirects disabled.
4. Real target/provider rotation of the credential exposed by PR #71 with non-secret evidence.
5. W07 state promotion only after all target gates pass.

## Frozen/deferred work

- PR #1: FUTURE_CARRIER_FROZEN until runtime target closure.
- Dependency maintenance #75/#81: closed stale; recreate after target closure.
- CORE-QA-001: locked until RUNTIME-CLOSURE-001 is TARGET_VERIFIED.

# Historical detailed plan snapshot — RUNTIME-CLOSURE-001

## Identity

- Parent stage: `RUNTIME-CLOSURE-001 — Installation + Runtime Closure`
- Registered development unit: `SYS-RUNTIME-IDENTITY`
- Release train: `builder-beta`
- Status: `BLOCKED` — source implementation integrated; pending target-environment readiness + exact target-to-web `/login` evidence + credential rotation
- Target environment: operator-provided; absolute target path is runtime input and is not stored as canonical repository state
- Installed target release: `1.0.0-rc.93`
- Fresh protected-main baseline reconciled for this pass: `main@8972632c230117c377c1e0e5d7219352518acda7`
- Source carrier: protected `main@8972632c230117c377c1e0e5d7219352518acda7`; PR #30 exact head `20b75291c761e3c52cb3f89845be76fc06ce27a0` is retired after evidence/state consolidation into PR #82
- Method: bounded existing-problem repair + DMAIC/control improvement; no roadmap expansion

## Hardened-main reconciliation checkpoint — 2026-09-22

- Protected main advanced to `8972632c230117c377c1e0e5d7219352518acda7` through audit/security remediation.
- PR #30 was 8 commits behind current main and non-mergeable before this reconciliation.
- All protected-main changes since the prior merge base are applied into the runtime carrier.
- Nineteen overlapping runtime/dependency paths were byte-identical before merge.
- Current main wins the four divergent shared paths: release-certification workflow, README/status, `package-lock.json`, and `RuntimeRecoveryOrchestratorTest.php`.
- Historical dependency-review evidence is retained as history; fresh exact-head CI must re-establish current source evidence after the protected-main lock representation is adopted.
- Scope audit removed the unrelated historical `vite.config.ts` admin code-splitting performance tweak from this runtime-closure carrier; current build config now matches protected main.
- After that scrub, PR #30 has no unique product/runtime/build-config code relative to main; remaining differences are evidence/state/control-plane history.
- No target, provider, deployment, release or CORE-QA authority is inferred from this merge.

## Carrier consolidation checkpoint — 2026-09-22

- PR #30 scope scrub proved no unique product/runtime/build-config bytes remain relative to protected main.
- Exact head `20b75291c761e3c52cb3f89845be76fc06ce27a0` passed release certification #978 / `35662411404`.
- Its remaining evidence/state artifacts are carried into PR #82; #30 is not required as a second merge carrier.
- Source status may be represented as SOURCE_DONE for runtime implementation already on main, while target status remains BLOCKED.
- PR #82 remains a protected control-plane change and requires fresh exact-head CI plus independent review before merge.
- No target or release readiness is inferred from carrier consolidation.

## Governance boundary

The Research/Quality/Data/Reliability/Payment/System-Graph/Flow/AI-development planning programs do **not** widen this active runtime closure. Do not start `CORE-QA-001` or later stages until this stage is `TARGET_VERIFIED`.

This pass remains inside `SYS-RUNTIME-IDENTITY`. The Runtime Recovery / Closure Orchestrator is a control improvement for the already-active recovery workflow, not a new product/domain capability. It may coordinate only already-authorized runtime identity repair/readiness primitives and the already-existing CLI↔web `SourceActivationHandshake` proof surface.

The exact target-to-web hardening does not add a public route, external network destination, dependency, permission, secret source, migration, tenant capability, payment surface, product API, or product-AI behavior. It reuses the existing target-owned `/install/source-status` route, existing `SourceActivationHandshake`, and existing `nexora:source:status --require-web-ack` verification contract.

System Graph/Flow product contribution remains `NOT_APPLICABLE`: no new product runtime/package/data/security relationship model is introduced.

## Objective

Close the installed rc.93 post-install runtime identity mismatch without disguising it as an rc.94 upgrade; prove compatibility/readiness on the real target; prove that the HTTP origin being certified is served by the exact target rather than merely trusting `app.url`; make the safe recovery sequence deterministic; then advance to `CORE-QA-001` only after final target evidence passes.

## Source integration checkpoint — 2026-09-10

- Issue #52 dependency determinism closure is integrated into PR #30; Issue #52 is CLOSED after fresh PR #51 rerun.
- Governed candidate v5 run `34420984941` and corrected promotion run `34421381192` are SUCCESS.
- Exact reviewed source locks are `composer.lock=1e00ab9e4b63991260e20ae28f7c2f3e092da75425e27a474731c3ad8b86a198` and `package-lock.json=09c913a87f16b13c47020b2bf36aaf9068dbe50948402c9fdcd1bfd644090c75`.
- PR #55 final certification #883 / `34423528195` passed before guarded integration.
- Protected main `e19d6fa818a7eebaf293d34bd87cff79ebc90ade` was reconciled into #30 while preserving its governance/README history and retaining the exact reviewed Vitest/lock intent.
- Issue #46 / PR #51 was synchronized to that current base with exactly three intended changed paths; exact-head release certification #885 / `34424303763` passed.
- PR #51 is integrated into #30 as `68d6aa5d8610e05acf7c51bed503ae09bd4311cd`.
- This checkpoint is source-work evidence only. Final post-sync #30 exact-head CI/review plus fresh target-environment readiness, target↔web identity and `/login` evidence remain mandatory.

## Target-environment evidence received — 2026-08-25

Operator-supplied command output from the configured target path establishes the following observed facts. This is target-environment evidence supplied in-session; it is not replaced by CI/source claims.

### Repair dry-run

`npm run repair:rc93 -- --target="<operator-provided-target-path>"`

Observed:

- `status=pass`
- `mode=dry-run`
- running + installed version `1.0.0-rc.93`
- only `activation`, `environment`, `process`, `service` mismatched
- `mutation_performed=false`

### Bounded repair apply

`npm run repair:rc93 -- --target="<operator-provided-target-path>" --apply --confirm=REPAIR-RC93`

Observed:

- `status=pass`
- `mode=applied`
- repaired only the four allowed mismatches
- pre-repair sealed-lock SHA-256 `5db5fbf7f33a5d901146544463547800a114acad80bb62053d17c7e88e069d88`
- post-repair sealed-lock SHA-256 `1576c4212323c11dbb591a45a27988afa6e5c55a62982808af738e918828022a`
- protected backup path emitted under `storage/app/nexora/repair-backups/`
- repair receipt path emitted under `storage/app/nexora/runtime/repair-receipts/`
- `mutation_performed=true`

### Independent deep compatibility

`php artisan nexora:runtime:compatibility-status --deep`

Observed:

- `status=pass`
- `mismatches=[]`
- `runtime.compatible=true`
- `runtime.mode=installed-data-plane`
- environment/activation/service/process now compatible
- source/deployment/framework/data-plane/storage/host/resource/policy/dependency compatibility remained PASS
- `deployment_drift.status=pass`
- historical target dependency runtime status PASS; active #30 source now carries governed reviewed locks (`composer.lock=1e00ab9e4b63991260e20ae28f7c2f3e092da75425e27a474731c3ad8b86a198`, `package-lock.json=09c913a87f16b13c47020b2bf36aaf9068dbe50948402c9fdcd1bfd644090c75`), while installed-target dependency sealing remains separate target evidence

### Post-install handoff

First readiness assertion observed:

- `status=receipt-refresh-required`
- `ready=false`
- `runtime_ready=true`
- `receipt_current=false`

This was expected after the sealed installation lock and activation fingerprint changed during the approved repair. The old handoff receipt still referenced the pre-repair identity.

`php artisan nexora:runtime:post-install-reconcile --confirm=RECONCILE` then returned `status=pass` and a new receipt bound to the repaired installation lock SHA-256.

**Still required before stage advancement:** a fresh `post-install-status --assert-ready` result proving `status=pass`, `ready=true`, `runtime_ready=true`, `receipt_current=true`, followed by exact target-to-web proof and real `/login` evidence.

## Root-cause / control findings

The underlying defect was stale post-install runtime identity sealing. The first source-side gap was that the referenced rc.93 repair pack was not committed/discoverable; PR #26 closed that gap.

A second operator-experience/control gap was then observed: after explicit mutation approval, the operator still had to manually chain compatibility, readiness, stale-receipt reconciliation, another readiness check and `/login` validation. The architecture correctly separated trust steps, but deterministic post-approval orchestration was missing.

A later adversarial pass found two additional reliability/evidence risks in the new orchestration layer: concurrent apply-mode writers could race the same sealed runtime target, and timestamp-only receipt names could overwrite prior evidence when multiple runs completed within the same second. Both are now part of the required control surface rather than accepted residual risk.

A further adversarial pass found a **wrong-host false-PASS** surface: bootstrapping the target and reading its own `config('app.url')` prevents arbitrary operator URL override, but it does not prove that the server currently answering that URL is the same target directory. A stale/misconfigured `app.url` could point to another reachable Nexora deployment whose `/login` returns HTTP 200. Therefore `app.url + /login 200` is no longer sufficient acceptance evidence.

The durable control improvement is a single Runtime Recovery / Closure Orchestrator that preserves explicit mutation authorization while automating deterministic verification/reconciliation, serializing apply-mode writers, bounding every child deadline/output capture, preserving unique evidence, and proving a fresh target-local CLI→web nonce/source/runtime handshake before `/login` can become authoritative.

## Runtime Recovery / Closure Orchestrator contract

Canonical implementation target: `scripts/runtime-recovery-orchestrator.php`, exposed as `npm run runtime:recover`.

Dry-run default:

```bat
npm run runtime:recover -- --target="<operator-provided-target-path>"
```

Apply requires explicit mutation authority:

```bat
npm run runtime:recover -- --target="<operator-provided-target-path>" --apply --confirm=RECOVER-RUNTIME
```

Required behavior:

1. in apply mode acquire a non-blocking exclusive lock bound to the explicit target before recovery/reconcile/evidence work; concurrent apply attempts fail closed;
2. inspect deep target compatibility first;
3. if already compatible, do not run identity repair;
4. if target is exactly rc.93 and mismatches are only the four approved planes, delegate to the version-pinned rc.93 adapter;
5. independently re-run deep compatibility after repair and require both child exit code `0` and the expected PASS payload;
6. assert post-install readiness and bind PASS to child exit code `0`; `RuntimePostInstallHandoff::verifyCurrent()` independently rechecks source integrity, deep deployment identity, compatibility and activation identity;
7. automatically reconcile **only** `receipt-refresh-required` with `runtime_ready=true` and `receipt_current=false`;
8. re-assert readiness after reconciliation;
9. resolve only the target application's own bootstrapped `config('app.url')` and reject credentials/query/fragment as an HTTP base;
10. preflight the existing target-owned `/install/source-status` route with TLS verification enabled and redirects disabled **before** issuing challenge state, so pure transport failure does not mutate the handshake;
11. issue a fresh target-local one-time challenge through the existing `SourceActivationHandshake` only after source integrity is PASS;
12. send the bearer token only in-process through `X-Nexora-Activation-Token`; never copy it to logs, receipts, steps or public output;
13. require HTTP 200 + `X-Nexora-Source-Ack: acknowledged` + matching acknowledgement nonce, then independently run local `nexora:source:status --require-web-ack` with exit code `0` and matching source/runtime fingerprints;
14. only after exact target-to-web proof passes, perform verified `GET /login` on the same target-owned origin without redirects or TLS bypass;
15. write a machine-readable apply-mode recovery outcome receipt under protected target runtime storage using a unique per-run identifier so rapid runs cannot overwrite historical evidence;
16. return PASS only when compatibility, final readiness/current receipt, exact target-to-web proof and `/login` HTTP 200 all pass.

If source-status or `/login` cannot be certified because of local TLS trust/web-server reachability, return `BLOCKED` where no explicit HTTP/configuration rejection exists, preserve successful runtime/readiness evidence, and do not mislabel target verification as complete. Explicit non-200/source-contract/nonce/fingerprint failures are `FAIL`, not `BLOCKED`.

## Guardrails

- Do not overwrite the live rc.93 installation with rc.94 merely to repair identity.
- Repair and upgrade remain separate operations.
- No `git pull`, source copy, Composer/npm install/update, migration or seed behavior inside recovery orchestration.
- The rc.93 adapter remains pinned to exactly `1.0.0-rc.93` and only the four allowed identity mismatches.
- Any unrelated/immutable mismatch fails closed.
- Apply mode requires an exact confirmation token.
- Apply mode is single-writer per target; lock contention is FAIL, never an invitation to delete/bypass the lock.
- A child JSON PASS is never accepted when that child exited non-zero.
- The rc.93 adapter preserves protected backup + rollback-on-non-convergence behavior.
- Receipt reconciliation is allowed only after runtime compatibility is PASS and the exact stale-receipt state is observed.
- Recovery outcome receipts use unique identifiers; prior evidence is never silently replaced by a same-second run.
- `app.url` is only the candidate target-owned origin, **not** sufficient proof of exact target web identity.
- `/login` is skipped as non-authoritative until the fresh target-local one-time web acknowledgement and local CLI re-verification both PASS.
- The one-time web acknowledgement token is secret, single-use and never persisted in the recovery receipt/log/public result.
- TLS peer/name verification remains enabled for both source-status and `/login`; redirects remain disabled.
- Explicit HTTP/source-contract/nonce/fingerprint mismatch is FAIL; only transport/TLS inability with no authoritative HTTP result is BLOCKED.
- Orchestrator receipts are evidence artifacts, not authority to edit canonical project state by themselves.
- Source/CI PASS never substitutes for real target/browser evidence.

## Research / quality method

This is an existing defect/control improvement, not a new product feature. Market/VOC research is `NOT_APPLICABLE`.

DMAIC/control intent:

- **Define:** excessive manual sequencing and weak HTTP target binding create operator error and false-certification risk.
- **Measure:** the observed repair required separate repair, compatibility, readiness, reconcile and follow-up readiness/browser actions; an `app.url`-only smoke could not distinguish a stale URL pointing at another deployment.
- **Analyze:** primitives were fail-closed but lacked a post-approval coordinator; later audits found concurrent-writer, evidence-collision and wrong-host HTTP identity risks.
- **Improve:** add one bounded orchestrator over existing trusted primitives with per-target apply serialization, unique evidence identities, and reuse of the existing one-time CLI↔web source acknowledgement trust contract.
- **Control:** regression contract, exact confirmation, mismatch/version gates, child-exit binding, single-writer lock, unique receipts, exact target-to-web challenge proof, TLS/redirect controls, independent local re-verification, machine-readable evidence and exact-head CI/review.

CTQs:

- dry-run before mutation;
- explicit mutation authorization;
- one apply writer per target;
- preserve immutable source/deployment/trust planes;
- no hidden upgrade/dependency/migration work;
- automatic reconcile only for the exact stale-receipt state;
- independent compatibility + readiness verification including process exit status;
- exact target-to-web identity proof before login smoke;
- one-time challenge secret never written to evidence;
- verified TLS and no redirects for HTTP proof;
- unique/non-overwriting evidence output;
- fail/blocked instead of false PASS.

## Architecture / data / authorization

- Architecture: no product redesign; orchestration remains an external/operator control over existing runtime commands and the existing source-activation handshake trust primitive.
- DataFlow: installation/runtime evidence, protected local recovery receipts, and a single-use local source-activation bearer token sent only to the target-owned origin; no customer/product data flow.
- Secret handling: acknowledgement token originates from existing `SourceActivationHandshake`, remains in process memory/request header, is consumed once by the web process, and is excluded from orchestrator evidence.
- Network: no new external destination; source-status and `/login` use the same bootstrapped `app.url` origin with TLS verification and redirects disabled.
- System Graph/Flow: `NOT_APPLICABLE` to this bounded control improvement.
- Migrations: none.
- Permissions/auth policy: unchanged.
- Packages/API/product-AI/payment: out of scope.
- Runtime mutation authority: existing target `InstallationState` bounded repair + existing post-install receipt reconciliation + existing protected `SourceActivationHandshake` evidence only.

## Security / FMEA

Risk remains `critical` because recovery may mutate sealed runtime identity/evidence and certify a live web origin.

Failure modes and controls:

- wrong target/version → explicit target + target file/version checks;
- source/deployment drift → deep compatibility/readiness fail closed;
- unrelated mismatch → no approved adapter, fail closed;
- accidental mutation → dry-run default + `RECOVER-RUNTIME` confirmation;
- concurrent apply writers race sealed state/receipts/handshake → non-blocking exclusive target lock; second writer fails closed;
- rapid sequential runs overwrite timestamp-only evidence → unique random receipt identifier in every final filename;
- shell injection → child commands are fixed argument arrays with shell bypass; target path/token are not interpolated into a shell command;
- child emits PASS JSON but exits non-zero → PASS predicates also require exit code `0`;
- hidden dependency/upgrade/migration → explicitly absent and regression-guarded;
- stale receipt reconciled when runtime unhealthy → forbidden; requires exact receipt-refresh state with runtime ready;
- repair claims its own success → independent deep compatibility runs after repair;
- stale receipt claims readiness → readiness re-runs after reconcile and itself verifies source/deployment/compatibility/activation;
- stale/misconfigured `app.url` points at another reachable Nexora deployment → `/login` cannot run authoritatively until that web process consumes a fresh target-local one-time token and the exact target CLI verifies the same nonce/source/runtime fingerprints;
- token leaks into evidence/logs → token is retained only in process memory/request header, removed before public step creation, and excluded from receipts/results;
- source-status transport unavailable → preflight returns BLOCKED before challenge issuance, avoiding unnecessary handshake mutation;
- wrong host exposes source-status but cannot consume target token → explicit acknowledgement rejection/mismatch is FAIL;
- insecure local HTTPS shortcut → TLS peer/name verification stays enabled;
- redirects mask a different destination → redirects disabled for both source-status and `/login`;
- exact-target `/login` explicit non-200 → FAIL, never downgraded to BLOCKED;
- transport/TLS unavailable after valid runtime readiness → BLOCKED without rolling back an independently compatible runtime solely for transport evidence;
- false canonical advancement → state remains BLOCKED until independent review and target-environment evidence satisfy DoD.

## Performance / reliability / cost

No product performance change is intended. Apply orchestration executes a bounded number of local subprocesses, one source-status preflight GET, one one-time source-status acknowledgement GET, one local source-status verification, and one `/login` GET only after exact web identity proof succeeds. No retry loop is introduced. Reliability is deterministic stop-on-failure, single-writer apply serialization, non-overwriting evidence, exact web-target challenge binding, and preservation of existing repair backup/rollback semantics.

## Execution chunks

### A0 — source repair-tooling closure

- [x] Missing/discoverability gap identified.
- [x] Version-pinned dry-run-first rc.93 repair executable + Windows wrapper added.
- [x] Regression/control coverage added.
- [x] Exact-head source certification PASS and canonical merge complete (PR #26).

### A1 — real rc.93 repair

- [x] Live target/version confirmed.
- [x] Dry-run PASS with only four allowed mismatches.
- [x] Apply PASS with protected backup + receipt.
- [x] Independent deep compatibility PASS with zero mismatches and installed-data-plane mode.

### A2 — deterministic recovery orchestration control

- [x] Manual post-approval orchestration gap identified.
- [x] Add `scripts/runtime-recovery-orchestrator.php`.
- [x] Add single `runtime:recover` npm operator entrypoint.
- [x] Add regression contract + operator documentation.
- [x] Self-audit closed child-exit/HTTP-status/arbitrary-host-override false-green loopholes.
- [x] Second adversarial pass closed concurrent apply-writer and same-second receipt-overwrite risks.
- [x] Third adversarial pass closed `app.url`-points-to-another-deployment false-PASS by requiring fresh target-local CLI→web challenge acknowledgement before `/login`.
- [ ] Exact-head source certification PASS on the final hardened head.
- [ ] Independent exact-head review for the critical recovery-control change.
- [ ] Merge canonical implementation.

### B — compatibility evidence

- [x] `status=pass`.
- [x] `mismatches=[]`.
- [x] `compatible=true`.
- [x] `mode=installed-data-plane`.

### C — readiness

- [x] Initial readiness correctly detected stale receipt with `runtime_ready=true`.
- [x] Guarded receipt reconciliation PASS.
- [ ] Fresh readiness assertion must prove `status=pass`, `ready=true`, `runtime_ready=true`, `receipt_current=true`, `errors=[]`.

### D — product handoff

- [ ] Fresh exact target-to-web one-time challenge acknowledgement PASS.
- [ ] `/login` HTTP/browser evidence PASS on that exact proven origin without runtime/tenant/bootstrap failure.
- [ ] Update `SYS-RUNTIME-IDENTITY` evidence/status.
- [ ] Update canonical state/handoff/ledger.
- [ ] Advance only when target evidence passes.

## Tests / control

- Existing compatibility/readiness contracts remain authoritative.
- `Rc93PostInstallIdentityRepairPackTest` remains source regression evidence for the bounded repair adapter.
- `RuntimeRecoveryOrchestratorTest` guards confirmation, sequencing, child-exit binding, per-target apply serialization, unique receipt identity, reconcile conditions, target-owned URL selection, one-time exact target-to-web challenge ordering/secret handling, TLS/redirect behavior, HTTP PASS/FAIL/BLOCKED semantics, forbidden upgrade/dependency/migration behavior and npm entrypoint.
- `runtime-recovery-orchestrator-contract-verify.php` is a required exact-head CI gate and independently checks the same fail-closed source invariants without relying on the PHPUnit suite being executed by release certification.
- Source CI/static tests are not target proof.
- High/critical change requires exact-head independent review in addition to authoring tests/CI.

## Rollback / recovery

The rc.93 adapter continues to preserve and restore the exact pre-repair sealed installation lock if its own post-write compatibility does not converge. The orchestrator does not roll back a runtime that is independently compatible merely because later receipt or HTTP evidence is incomplete; those cases remain recoverable/verifiable without reverting valid runtime identity.

A source-identity challenge is only issued after a reachable source-status preflight. A successfully issued challenge may remain pending if transport fails between issuance and acknowledgement; it is bounded by the existing handshake TTL and may be superseded by a later authorized challenge. It is evidence state, not domain/customer data. The one-time token is not placed in the orchestrator receipt.

Apply-mode process termination releases the OS file lock; the lock file itself is only a synchronization anchor and must not be interpreted as proof that a process remains active.

## Definition of Done

Advance only when:

1. bounded repair + orchestration source has exact-head certification and required independent review;
2. real rc.93 target repair evidence is accepted;
3. deep compatibility PASS, zero mismatches, installed-data-plane mode;
4. final readiness assertion PASS with current receipt;
5. fresh target-local CLI→web challenge proof binds the configured origin to the exact target;
6. `/login` returns HTTP 200 on that same exact proven origin without runtime/tenant/bootstrap blocker;
7. state/handoff/registry/ledger evidence is updated;
8. no immutable trust plane or validation/security rule was relaxed to force PASS.

## Next stage

`CORE-QA-001 — Super Admin + Core Application Functional QA`.

Do not begin it before the current Definition of Done is satisfied.

After Core QA, canonical sequence remains:

`AI-GOV-AUTOMATION-100 → RESEARCH-DISCOVERY-100 → QUALITY-GOVERNANCE-100 → ADMIN-UX-CLOSURE-001 → SECURITY-BASELINE-200 → ARCH-BOUNDARY-100`.
