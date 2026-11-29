# Current handoff — THEME-CLOSURE-001 after PR #152 — 2026-11-29

- Protected main `d42f480f6776d7bfcbee5a1968a0a6e08d71336c`; PR #152 merged from exact head `c565d8facde3152f850a3dc4f180b28a71bae014`.
- Exact-head and resulting-main certification passed: 856 PHPUnit tests / 7,370 assertions; dependency audits clean. Exact-head traceability, Windows, frontend and browser QA passed.
- Source-review/integration milestone SOURCE_INTEGRATED. THEME-CLOSURE-001 / SYS-THEME-ENGINE remains ACTIVE because target-dependent lifecycle acceptance is not met. #74 is OPEN/BLOCKED; no target is provisioned.
- Next safe action: wait for authorized target provisioning and execute the governed target acceptance path; keep source, target and release evidence separate. Do not start EXTENSION-CLOSURE-001 or claim TARGET_VERIFIED before the current Theme DoD is met.
- Open PRs #165/#167 have green CI but no reviews; #166 has failing Development QA; #160/#161/#162/#171 have stale bases/failing certification; #143 is stale despite older green CI; #172 contains separate planned Theme tests but has a stale base and is non-mergeable. Preserve them for separate reconciliation; #152's waiver does not cover them.

# Owner-directed AI source review policy — 2026-11-28

Owner instruction: "reviewer wala ruleremove kr do jo krna ha AI ne khud krna ha". NEX-AI-SOURCE-REVIEW-015 / SEC-AI-SOURCE-REVIEW-POLICY; source-only separate reviewer requirement replaced by mandatory exact-head AI_SELF_CHECK with no fabricated approval. .ai/governance/source-review-policy.md. Previous #152 head 87051c9c18fa9ae0ef6350f771b5910fab3fed0b certified 856/7369 zero warnings, audits zero, checkout/Windows/browser/traceability PASS; evidence https://github.com/Vertex-Systems-Network/nexora/pull/152#issuecomment-7232115142. New head must run fresh CI, then record actual AI_SELF_CHECK. No tests/workflows/locks/runtime/native protections changed. Original scoped #152 source merge-time exception rebinds to revised source review policy; target #74 BLOCKED, stage ACTIVE, no stage advance/deployment/release. Separate planning commit c272aba7649d7815321bcba1bbbedac0cd8af076; policy commit 2b34241a8aa7ced542b1d26fe920691ef3b0cf44; publish once with expected head. Prior records below historical.

# Owner-approved source-only integration candidate — 2026-11-28

PR #152 / THEME-CLOSURE-001 / SEC-PR152-SOURCE-INTEGRATION: owner explicitly approved WVR-NEX-PR152-SOURCE-INTEGRATION-20261128; conditional on independent review and fresh exact combined-head source CI, not operational yet. Protected main 8c0a2d7bdf8e4df8e98b21e3c0d7ba4d3518e4eb; original #152 3e7685c47aac888f6e56fad67c13b4e7f067d41e 5/5 green but actual one PHPUnit warning; warning-only cut eae4cc6560afaf362b7b157f0d5164816d56fc5f prior release 46089727462: 856 passed / 7368 assertions, zero warnings, both locked audits zero, traceability PASS. Four later #172 regression commits remain excluded at d62fcc6. Planning commit 910c83ddcd7566f2bc08ef0a2fa39d8ac3b9a10e. Original review waiver does not extend to combined scope. No runtime/lock/workflow/native rule change. Fresh CI and independent protected-change review pending; bind exact final published head on #152. No merge, target/release claim, or stage advancement; #74 stays BLOCKED. Source integration proposal https://github.com/Vertex-Systems-Network/nexora/pull/152#issuecomment-7231608400. Prior checkpoints below are historical.

# Owner-authorized root dependency promotion — 2026-11-28

The user explicitly overrides the independent-review blocker for current PR #152 via WVR-NEX-PR152-OWNER-REVIEW-20261128. Owner authorization is recorded; no independent review is claimed. AGENTS and governance entry points cite the bounded exception. No CI/audit/test/native GitHub/target boundary is relaxed.

Local policy commit 87e3fe5 records the owner exception. The existing guarded dependency promotion revalidated source/manifests/toolchain/candidate/provenance and fresh audits, completed backups/journal/attestation, and returned reviewed-promoted with zero errors/warnings. Root Composer lock now equals exact previously verified candidate 11cf1db05f0abc833e3e5ce480d796e82360b39b1dfdbbc57017b4d7c2ad2a05; npm lock/root constraints unchanged. Actual root Composer audit zero advisories; strict root-lock/control-plane/diff validation PASS. Previous candidate full855/7363 PASS retains its original source identity; fresh final-head CI is required.

Fresh local actual root/policy commit 3db3b51727a1db7ca85319fa3de25e8cfea079b8: 41 governance/traceability/architecture/theme/passkey tests, 346 assertions PASS (warning-hard). Evidence .ai/evidence/pr152-owner-local-validation-20261128.json.

Latest prior PR head e1e5a9d CI finished: checkout/Windows/traceability PASS, governance FAIL before this dependency fix. Separate local commits are coordinated into one authenticated connector publication because native git push has no credentials. Next: observe fresh exact-head CI, resolve actual failures, and retain source/target/release separation. No target mutation, merge/deployment/release or target acceptance is claimed; #74 remains open. Evidence: docs/pr152-owner-review-override.md and .ai/evidence/pr152-owner-promotion-20261128.json.

# Corrected fixture — full candidate regression PASS — 2026-11-28

Measured source 99274cedd8117f149da5f0e56ce3ab1312eb1833, PR #152 / THEME-CLOSURE-001 / SEC-THEME-CI-DEPS-001. Disposable PHP RUNPATH correction permits empty-environment subprocesses; all 2,008 tracked blobs were checked out with original hashes/modes, including export-ignored workflow files. Only tracked fixture overlay is the same candidate Composer lock; repository production/test source and root locks unchanged.

Previously failing classes: 10 tests / 77 assertions PASS. Unchanged full PHPUnit at 512M/SQLite/CI APP_URL: 855/855 tests, 7,363 assertions PASS; JUnit zero failure/error/skipped cases. Corrected PHP SHA 1d8012df5a22ff889df33cbc38d04c81e6c580d68e9873562f0e5f77a4be768b; policy-valid toolchain fingerprint 97c3e3105e04a248d9b04f52bca1ae4bcec72962f11fc5eef599143f0105477b. Rebound A/B resolutions and review-required dossier PASS, same archived candidate lock SHA. Prior failed runs/proof identities preserved, not rewritten. Exact evidence: docs/theme-security-fixture-004.md and .ai/evidence/theme-security-fixture-004.{json,tar.gz}.

Local runner/test milestone complete; integration remains WAITING_EXTERNAL_REVIEW. Current intake for 99274ce: Windows/traceability PASS, checkout QA in progress, governance FAIL. No later result inferred. Independent reviewer identity or authenticated review service required before governed root promotion and fresh full exact-head CI. Root dependencies still vulnerable; no promotion/merge/target/release/stage advancement. #74 actual target remains separate and blocked.

# A/B reproduction and full-suite diagnostic — 2026-11-28

Source 28bb3e11737a77c14239f4631c68818487100c55, PR #152 / THEME-CLOSURE-001 / SEC-THEME-CI-DEPS-001. Two isolated resolutions on policy-valid PHP 8.4.28, Composer 2.10.3, Node 22.14.0 and npm 10.9.2 produce byte-identical locks matching the earlier candidate; semantic/supply-chain fingerprints match. Both audits/provenance/lock validators PASS; review-required dossier has exact source/manifest/toolchain binding.

Full attempt 1 exhausted default 128M. A bounded fresh-fixture retry at 512M and CI APP_URL completed 855 tests: 845 PASS, 10 FAIL, 7304 assertions. Nine failures report missing libargon2.so.1 when tests clear the rootless PHP child environment; one reports the workflow excluded by git archive's /.github export-ignore. Both failures are preserved; tests/assertions unchanged. Full suite is not green. Evidence: docs/theme-security-reproduction-002.md and .ai/evidence/theme-security-reproduction-002.{json,tar.gz}.

Live intake for 28bb3e1: checkout QA/Windows/traceability PASS; governance job 140792504014 FAIL, still 25 Composer advisories. Root locks unchanged; no promotion/merge/release/target acceptance. Next: fix the disposable checkout/PHP-runner fidelity, then unchanged full regression; independent authenticated review and governed root promotion/fresh exact-head CI remain required. #74 actual target stays blocked. Earlier checkpoint blockers about missing A/B proof are superseded only for that measured gate.

# Security candidate checkpoint — 2026-11-28

PR #152, stage THEME-CLOSURE-001, source 15967f1f3550a263cb1bf0ca2e557230b8e1a682; observed main 8c0a2d7bdf8e4df8e98b21e3c0d7ba4d3518e4eb. Governance run 46084084434/job 140789486157 FAIL: 25 Composer advisories across 8 packages before PHPUnit. Checkout QA was still running at the single intake snapshot; Windows/traceability passed. No workflow rerun or repeated status refresh.

Registered SEC-THEME-CI-DEPS-001 before isolated candidate preparation. Rootless PHP 8.4.28 + Composer 2.10.3 now available. Exactly the eight affected libraries updated in an isolated candidate: Composer/npm audit zero vulnerabilities, candidate provenance/lock validation PASS, focused theme/passkey/TOTP tests 33/33 with 233 assertions PASS on git-archived source plus candidate lock. No root lock promotion, independent approval or target acceptance. Candidate dossier and exact archived locks/raw test evidence: docs/theme-security-candidate-20261128.md and .ai/evidence/theme-security-candidate-20261128.{json,tar.gz}.

Milestone BLOCKED on canonical-toolchain A/B dossier, independent review (CodeRabbit login environment_unsupported), governed promotion and fresh full exact-head CI. Root dependencies remain vulnerable; #74 target remains blocked. Next: complete candidate review/promotion gates; do not advance to extensions. Earlier checkpoints are historical observations.

# Theme lifecycle review follow-up — 2026-11-28

PR #152 / THEME-CLOSURE-001 / SYS-THEME-ENGINE remains VERIFYING. Main is `8c0a2d7bdf8e4df8e98b21e3c0d7ba4d3518e4eb`; pre-follow-up head `7137a29b6487911fd5716ce451aa5d0930128174` has successful governance, Development checkout QA, Windows PowerShell bootstrap QA and PR-to-unit traceability checks. Those results do not certify this follow-up.

The authorization fixture now explicitly activates the uploaded Alpha theme and asserts its exact version before denied mutations, then checks public rendering afterwards. Progress/state mirrors are reconciled without advancing the stage. Local PHP is unavailable; no local PHPUnit PASS is claimed. Fresh exact-head CI and independent review are required. Target/browser acceptance remains blocked under #74; no target is provisioned. Dependency PRs #160/#161/#162/#165/#166/#167/#169/#170/#171 have failed governance checks (#166 also failed Development checkout QA); #143 is green but not reviewed or reconciled with current main. None was merged.

Next: validate the published #152 head in CI and independent review, resolve findings, and retain the target gate. EXTENSION-CLOSURE-001 remains PLANNED.

# Handoff — THEME-CLOSURE-001 theme lifecycle closure — 2026-10-23

- Main 8c0a2d7 (#151 layer direction merged; SYS-ARCH-BOUNDARIES SOURCE_DONE).
- Stage THEME-CLOSURE-001 ACTIVE (SYS-THEME-ENGINE): source-level lifecycle proof in `ThemeLifecycleClosureTest` (switch, preview page, rollback render, Sentinel block, authz). Target/browser verification still open (#74).
- Next: EXTENSION-CLOSURE-001.

# Handoff — ARCH-BOUNDARY-100 layer direction — 2026-10-23

- Main 0abbdaa (#150 merged; SYS-QUALITY-GOVERNANCE SOURCE_DONE).
- Stage ARCH-BOUNDARY-100 ACTIVE (SYS-ARCH-BOUNDARIES, high): brief, threat model, method recorded (first unit gated by the new research/quality rules).
- New `LayerDirectionArchitectureTest`; `RequestContext::REQUEST_ID`; ARCHITECTURE.md "Layer direction".
- Next: Track B (THEME-CLOSURE-001). Owner action still open: required check for PR traceability. No target acceptance claimed.

# Handoff — QUALITY-GOVERNANCE-100 machine-checked quality evidence — 2026-10-23

- Main 5094cf2 (#149 ResearchBrief merged; SYS-RESEARCH-DISCOVERY SOURCE_DONE).
- Stage QUALITY-GOVERNANCE-100 ACTIVE (unit SYS-QUALITY-GOVERNANCE).
- New verifier rules: threat-model / FMEA / control-plan references must resolve; ACTIVE + threat_model_required needs a threat model; high/critical ACTIVE declares quality.method; critical ACTIVE states fmea_required. Not retro-gated for SOURCE_DONE units.
- Owner action still open: make "PR-to-unit traceability" a required check.
- Next: ARCH-BOUNDARY-100. No target acceptance claimed.

# Handoff — RESEARCH-DISCOVERY-100 machine-readable ResearchBrief — 2026-10-23

- Main 23359fd (#148 PR traceability merged; SYS-AI-GOVERNANCE-AUTOMATION SOURCE_DONE; other AI-GOV units PLANNED).
- Stage RESEARCH-DISCOVERY-100 ACTIVE (unit SYS-RESEARCH-DISCOVERY).
- New: `.ai/research/template.md`, first brief `.ai/research/SYS-RESEARCH-DISCOVERY.md`; `scripts/ai-control-plane-verify.php` research rules (brief exists with all sections; confidence needs VOC evidence; empty baseline rejected; high/critical ACTIVE needs brief or exception).
- Owner action still open: make "PR-to-unit traceability" a required check in branch protection.
- Next: QUALITY-GOVERNANCE-100. No target acceptance claimed.

# Handoff — AI-GOV-AUTOMATION-100 PR traceability — 2026-10-23

- Owner approved the protected-workflow change in session. Stage AI-GOV-AUTOMATION-100 ACTIVE (unit SYS-AI-GOVERNANCE-AUTOMATION).
- New: `scripts/pr-unit-traceability.php` + `.github/workflows/pr-traceability.yml` (PR must name a registered unit/stage; dependabot exempt; read-only; untrusted text via env only).
- Registry: SYS-MFA-PASSKEY registered (SOURCE_DONE; was missing); SEC-BASELINE → SOURCE_DONE.
- The checker runs from the PR's base commit (a PR cannot edit the script that judges it); the registry it reads comes from the head, so registering a unit in the same PR counts.
- Owner action: make "PR-to-unit traceability" a required status check in main's branch protection; until then it is advisory. Consider a CODEOWNERS file for `.github/**`, `.ai/**` and `scripts/`.
- Review-independence note: owner approval for this workflow change was given in session (2026-10-23), not recorded in a durable repo artifact.
- Next: RESEARCH-DISCOVERY-100. No target acceptance claimed.

# Handoff — SECURITY-BASELINE-200 source-complete — 2026-10-23

- Main 82bd8cb. SECURITY-BASELINE-200 planned increments all SOURCE_DONE: TOTP (#140), CSP + authorization matrix + secret scan (#145), passkeys (#146).
- Passkey threat model and dependency record: `.ai/security/threat-models/SECURITY-BASELINE-200-MFA-PASSKEY.md`.
- Follow-ups (non-blocking): CSP img-src/media-src allowlist, remove style-src 'unsafe-inline', body-nonce test; passkey second-factor code is spent at ceremony start.
- Open PRs: Dependabot #143/#144 conflicted (awaiting Dependabot rebase; #144's vitest bump already on main).
- Next flow stage: AI-GOV-AUTOMATION-100 (protected workflow change; owner approval) → RESEARCH-DISCOVERY-100.
- Side track: RUNTIME-TARGET-ACCEPTANCE (#74 open; #72 closed). No target/browser acceptance claimed.
- Superseded: notes below naming AI-GOV-AUTOMATION-100 as current (2026-10-18) are historical.

# Handoff — single execution flow — 2026-10-18

- #140 merged (a197149), and SYS-MFA-TOTP is SOURCE_DONE. Its independent review approved 8043345; the commits after that are a MySQL test-quoting fix and restored pinned auth source contracts.
- The plan now follows one flow: `.ai/roadmap/stages.md` → "Execution flow". The rows are renumbered 0–76 in execution order and exactly one stage is `▶ CURRENT`.
- Current: SECURITY-BASELINE-200 (unit SEC-BASELINE). Next increments: passkeys → CSP → AppSec CI → authz/tenancy matrices.
- Then: AI-GOV-AUTOMATION-100 (owner approval) → RESEARCH-DISCOVERY-100 → QUALITY-GOVERNANCE-100 → ARCH-BOUNDARY-100 → Track B closures.
- On hold: MOBILE-APPS-100. Side track: RUNTIME-TARGET-ACCEPTANCE (#72/#74).

# SECURITY-BASELINE-200 increment 1 — TOTP MFA — 2026-10-18

SYS-MFA-TOTP adds native RFC 6238 MFA:
- Encrypted secret and hashed, single-use recovery codes.
- Enrolment must be confirmed before it is enforced.
- Web login challenge with a 5-minute lifetime, a 5-attempt cap and replay protection.
- Mobile token exchange now requires `code` for users who have MFA enabled.

Verification:
- 15 new tests, including the RFC vectors.
- Full suite: 804 passed.
- Guard tests: with the MFA gate disabled, the bypass tests fail.
- The migration-count pin was updated from 38 to 39 for the new registered migration.
- The critical manifest was resealed for `routes/web.php`.

Pending: an independent review on the exact head before merge.

# In-progress stage completion — 2026-10-18

- CORE-QA-001 is SOURCE_DONE: B04 passed on a disposable local install (61/61 routes HTTP 200, 0 JS errors).
- ADMIN-UX-CLOSURE-001 is SOURCE_DONE.
- `.gitignore` now covers runtime-generated paths.
- The current stage is AI-GOV-AUTOMATION-100. Its remaining PR→unit traceability work needs owner approval because it changes protected workflows.

# Control-plane alignment — 2026-10-18

The records now match merged reality (#126–#138); this was docs only.

- Current stage: ADMIN-UX-CLOSURE-001 (ACTIVE). Remaining: per-page Figma polish.
- CORE-QA-001: ACTIVE, browser B04 pending a target.
- AI-GOV-AUTOMATION-100: ACTIVE, PR→unit traceability pending.
- MOBILE-AUTH-API-100: SOURCE_DONE (#138).
- MOBILE-APPS-100: on hold by the owner.
- RUNTIME-CLOSURE-001: SOURCE_CLOSED_WAIVED.
- Recommended next stage after Admin UX: SECURITY-BASELINE-200 (closes the MFA gap).
- Known red items on main, which predate this work: `installer-bootstrap-isolation-verify`, and Pint on HandleInertiaRequests/NexoraCoreSeeder.

# MOBILE-AUTH-API-100 mobile sign-in token API — 2026-10-18

Active stage is MOBILE-AUTH-API-100 (unit SYS-MOBILE-AUTH-API, critical), owner-prioritised for iOS/Android apps.

- New routes: `POST /api/v1/auth/token`, `GET /api/v1/me`, `POST /api/v1/auth/logout`. They reuse the existing `nxapi_` token layer with no new dependency or table.
- Exchanged tokens get only `profile.read`, last 30 days, and are capped at 10 per user. Throttles are 5/min per email+IP and 20/min per IP.
- An SSO bypass found during implementation is fixed and covered by a regression test. `requiresSso` reads the tenant context, which API routes do not install, so it is now evaluated inside the token's organization. The test was shown to fail (201) before the fix.
- Tests: 13 new; full suite 781 passed. Source-guard and control-plane verify PASS.
- Threat model: `.ai/security/threat-models/MOBILE-AUTH-API-100.md`.
- Pending: an independent review on the exact head SHA before merge. APP-MOBILE-CLIENT (Expo) is PLANNED under MOBILE-APPS-100. Target evidence is not claimed.

# PR #71 clean replacement source preparation — 2026-10-01

Base main 55c249c06621fe7dc14868b3a5740b657bcb6b7a. Owner requested starting the clean replacement. Eight new backend regressions / 59 assertions PASS. Original unchanged suite diagnostic FAILED (61 schema errors, 5 failures, 6 incomplete). First full replacement run had a toolchain fixture failure: inherited NPM_CONFIG_CACHE pointed at a nonexistent directory; actual writable disposable cache configured, assertions unchanged. Corrected combined backend run PASS: 488 tests / 4663 assertions. Source certification and remote exact-head CI remain separate gates. New suite covers implemented auth/admin/module-read boundaries only. Original 76 requirements remain explicitly inventoried for contract mapping; no global Core QA/target or historical key invalidation completion. Original #71 stays quarantined. Evidence: docs/pr71-clean-replacement.md. Earlier entries are historical.

# Nine-point evidence reconciliation — 2026-09-30

Protected main `3439ac7e324e867046674044ba4ad1586bd963af` after #105: exact-main certification `36742999910` SUCCESS; #105 release/development QA SUCCESS; 480 backend tests / 4607 assertions + 6 frontend tests PASS. Exact published #105 head disposable installation, readiness, CLI↔web proof, recovery, login/admin and drift-negative checks PASS. #87 closed NOT_PLANNED per owner approval-rule removal; no independent-review implementation claimed. Current #102 plan is reconciled against completed source work. #72 historical key and #74 actual target acceptance remain OPEN; global runtime/release stage BLOCKED and Core QA locked. Nine-point acceptance table: `docs/nine-point-closure-batch.md`. Earlier checkpoints are historical. Final #102 CI pending at preparation; later results belong on PR/Issue to avoid status-only head churn.

# Stable runtime / auth throttle checkpoint — 2026-09-30

Main `186138b0f7b7ca0da1ce3b2bb37b051edc75c855`: #104 merged and exact-main certification 36735105784 SUCCESS. Prior service mismatch reproduced by proxy-port drift only; stable disposable activation/recovery PASS. Fixed real public→auth throttle interference while preserving shared five/minute/IP auth limit. Regression red before patch; 10 tests / 40 assertions PASS afterwards. Fresh corrected candidate `5cfa5a6a54907e85d0cee8e90f04c38e486dd0a3`: source certification, real install, activation/web acknowledgement/CLI proof, governed recovery, public smoke, login 302/admin 200 and final readiness/current receipt PASS. Final published-source CI pending at preparation. Product target/release remains BLOCKED; no production/TLS/other-engine/key-rotation acceptance. Open #102 remains draft; #1 closed. Evidence: `docs/stable-runtime-verification-2026-09-30.md` and `.ai/evidence/stable-runtime-verification-2026-09-30.json`. Earlier checkpoints below remain historical.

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

# Historical handoff snapshot

# Current Handoff — post-PR82 reconciliation

- Protected main: `87210e7674f67fb75e046c185206573bebd906f9`.
- PR #82 is merged; exact head passed #980 / `35671637039` and merge used scoped admin waiver `WVR-NEX-PR82-MAIN-REVIEW-002`.
- Protected-main push certification #981 / `35672290666` completed **SUCCESS** on exact protected main.
- Issue #72 source remediation is complete; only target/provider credential rotation remains.
- Issue #74 is the active runtime-target coordinator: W01/W02/W05/W06 done, W03/W04/W07 blocked on target/provider evidence.
- PR #1 is FUTURE_CARRIER_FROZEN; PR #75/#81 are closed stale maintenance.
- Runtime target remains BLOCKED; CORE-QA stays locked.
- After this state-only reconciliation merges, no source carrier remains active for this stage; resume directly at target-environment W03/W04 + credential rotation.

# Historical Nexora AI Handoff — retained for evidence

## Resume instruction

Always begin with `AGENTS.md`, `.ai/state.json`, this handoff, the canonical roadmap/registries, and `.ai/plans/active.md`. Then inspect current `main` HEAD, open PRs, exact active unit and exact target evidence before implementation.

## Historical source context

- Canonical branch: `main`
- Baseline at start of current orchestration pass: `dffb238e655a1c474f4f7ce7e75c6eda004c0c32`
- Documented source release: `1.0.0-rc.94`
- Installer protocol: `v5.29`
- Source generation: `n1-v5.29`
- Control-plane revision: `7`
- Canonical stage count: `75`
- Existing canonical rc.93 repair tooling originated in PR #26
- Current source-work carrier: protected `main`; PR #30 is source-superseded after evidence/state consolidation into PR #82
- Fresh protected-main baseline reconciled into carrier: `8972632c230117c377c1e0e5d7219352518acda7`
- Retired PR #30 exact head: `20b75291c761e3c52cb3f89845be76fc06ce27a0` — certification #978 / `35662411404` SUCCESS
- Issue #52 dependency closure: integrated; Issue #52 closed after #51 exact-head rerun passed
- Issue #46 bounded-child source fix: integrated into #30 via PR #51

Historical SHAs are evidence references. Always re-read current HEAD before relying on this handoff.

## 2026-09-22 hardened-main reconciliation

PR #30 was stale against protected `main@8972632c230117c377c1e0e5d7219352518acda7`. The reconciliation keeps the runtime carrier's unique evidence/plan material while applying every protected-main change since its prior merge base. Nineteen overlapping runtime/dependency files were already byte-identical. For the four divergent shared paths, current main is authoritative: hardened release certification, current `package-lock.json`, current runtime regression assertions, and README/status are preserved.

This is source reconciliation only. A follow-up scope audit removed the historical `perf(build): group lazy admin pages by bounded domain` Vite change because it is unrelated to `SYS-RUNTIME-IDENTITY`. The carrier now has no unique product/runtime/build-config code relative to protected main. The resulting exact PR head must pass fresh CI and a distinct exact-head review. Target status remains BLOCKED pending fresh readiness/current receipt, exact CLI↔web identity, authoritative `/login`, and credential rotation after PR #71.

## 2026-09-22 carrier consolidation checkpoint

- Protected main remains `8972632c230117c377c1e0e5d7219352518acda7`.
- Runtime implementation/workflow/locks/tests/build configuration are already on protected main.
- PR #30 exact head `20b75291c761e3c52cb3f89845be76fc06ce27a0` is behind=0, mergeable and certification #978 SUCCESS; after scope scrub it has no unique product/runtime/build-config diff.
- Its remaining evidence/state artifacts are consolidated into PR #82, so #30 is not a second runtime merge path.
- This consolidation does **not** satisfy target readiness, exact CLI↔web identity, authoritative `/login`, or credential rotation.
- CORE-QA remains locked.

## Governance invariants

- No future stage starts before the active stage is genuinely accepted.
- Source/CI evidence and target-environment evidence remain separate.
- Existing defects use DMAIC/control evidence; high/critical work keeps FMEA/threat controls.
- AI-authored PASS prose or a self-authored receipt is not runtime proof.
- Critical changes require exact-head independent review in addition to authoring tests/CI.
- No test/security/governance weakening merely to obtain PASS.
- Dependency, migration, permission, network, secret, trust-boundary or destructive scope deltas require re-plan before implementation.
- System Graph evidence classes remain distinct; static/inferred evidence is never runtime truth.

## Active stage

`RUNTIME-CLOSURE-001 — Installation + Runtime Closure`

Active unit:

`SYS-RUNTIME-IDENTITY`

Status:

**BLOCKED pending final target-environment readiness + exact target-to-web `/login` evidence.**

Do not start `CORE-QA-001` yet.

## Target environment

The target path is intentionally not canonicalized in the repository. It is supplied by the operator at execution time. Historical accepted target evidence refers to the operator-selected rc.93 installation without preserving its machine-local path here.

## Live target evidence received on 2026-08-25

### rc.93 repair dry-run — PASS

- exact running/installed `1.0.0-rc.93`;
- only `activation`, `environment`, `process`, `service` mismatched;
- dry-run performed no mutation.

### rc.93 bounded repair apply — PASS

- only the four approved planes repaired;
- sealed installation lock changed from SHA-256 `5db5fbf7f33a5d901146544463547800a114acad80bb62053d17c7e88e069d88` to `1576c4212323c11dbb591a45a27988afa6e5c55a62982808af738e918828022a`;
- protected backup + repair receipt paths emitted;
- mutation completed through the approved bounded repair path.

### Independent deep compatibility — PASS

```text
status=pass
mismatches=[]
runtime.compatible=true
runtime.mode=installed-data-plane
deployment_drift.status=pass
```

Environment, activation, service and process now match. Immutable/source/deployment/framework/data-plane/storage/host/resource/policy/dependency compatibility remained PASS.

The historical rc.93 dependency runtime fingerprint was compatible. The active #30 source branch now carries the governed reviewed lock pair (`composer.lock=1e00ab9e4b63991260e20ae28f7c2f3e092da75425e27a474731c3ad8b86a198`, `package-lock.json=09c913a87f16b13c47020b2bf36aaf9068dbe50948402c9fdcd1bfd644090c75`) and Issue #52 is closed. That source-branch review evidence does not by itself prove the installed rc.93 target has consumed or resealed the new source dependency state, so target evidence remains separate.

### Post-install handoff

First readiness assertion correctly reported:

```text
status=receipt-refresh-required
ready=false
runtime_ready=true
receipt_current=false
```

The operator then ran:

```text
php artisan nexora:runtime:post-install-reconcile --confirm=RECONCILE
```

and received `status=pass` with a new receipt bound to the repaired installation lock.

Still missing for current-stage acceptance:

1. a **fresh** `php artisan nexora:runtime:post-install-status --assert-ready` after that reconcile, proving `status=pass`, `ready=true`, `runtime_ready=true`, `receipt_current=true`, `errors=[]`;
2. fresh proof that the configured `app.url` web process belongs to this exact target;
3. `/login` evidence on that same proven origin without runtime/tenant/bootstrap failure.

## Runtime Recovery / Closure Orchestrator — current source work

PR #30 closes the observed operator-control gap without introducing a new roadmap stage or upgrade engine.

Intended operator command after source acceptance:

```bat
npm run runtime:recover -- --target="<operator-provided-target-path>" --apply --confirm=RECOVER-RUNTIME
```

Current fail-closed contract:

```text
explicit target
→ apply-mode single-writer target lock
→ every child bounded by finite deadline + per-stream output cap with deterministic termination/cleanup
→ deep compatibility
→ if compatible, skip identity repair
→ else only exact rc.93 four-plane adapter is eligible
→ independent compatibility re-check bound to child exit 0
→ readiness assertion bound to child exit 0
→ auto-reconcile only receipt-refresh-required + runtime_ready=true + receipt_current=false
→ final readiness re-check (source + deep deployment + compatibility + activation + sealed receipt)
→ resolve only target-owned bootstrapped config('app.url')
→ preflight existing /install/source-status with TLS verify + no redirects
→ issue fresh target-local one-time SourceActivationHandshake token
→ configured web origin must consume token and return acknowledged nonce
→ exact target CLI must reverify same nonce + source/runtime fingerprints with nexora:source:status --require-web-ack
→ only then perform /login GET on the same origin
→ unique non-overwriting machine-readable recovery receipt
→ PASS / BLOCKED / FAIL
```

Mutation still requires:

```text
--apply --confirm=RECOVER-RUNTIME
```

The one-time web acknowledgement token is held only in process memory/request headers. It is single-use and must never be written to the orchestrator receipt, public result, PR evidence, or logs.

### Hardenings completed before merge

Adversarial review found and closed these source risks:

1. JSON PASS could not override a non-zero child exit code.
2. Explicit non-200 `/login` is FAIL; only no-HTTP transport/TLS inability is BLOCKED.
3. Arbitrary `--base-url` override was removed.
4. Unsupported readiness states fail closed instead of being described as successful planning.
5. PR CI was checking a GitHub merge ref despite an “exact source” label; workflow now checks out the PR head SHA and explicitly asserts `git rev-parse HEAD == expected SHA`.
6. The runtime-recovery PHPUnit contract was not guaranteed to run in release CI; a dedicated required `runtime-recovery-orchestrator-contract-verify.php` gate plus PHP lint is now in the workflow.
7. Concurrent apply-mode writers could race one sealed target; apply mode now requires `flock(LOCK_EX | LOCK_NB)` on a target-owned `.apply.lock` and a second writer fails closed.
8. Timestamp-only final receipt names could overwrite same-second evidence; final recovery receipts now include a random unique identifier.
9. **`app.url` ownership did not prove HTTP server identity.** A stale/misconfigured `app.url` could point at another reachable Nexora deployment and a bare `/login` 200 could falsely certify the wrong web target. The orchestrator now requires a fresh target-local one-time CLI→web challenge, matching web acknowledgement nonce, and independent local `--require-web-ack` source/runtime verification before `/login` is authoritative.

The ninth hardening reuses existing Nexora trust primitives (`SourceActivationHandshake`, `/install/source-status`, `nexora:source:status --require-web-ack`). It adds no public endpoint, dependency, external destination, permission, migration, or product capability.

10. **Unbounded child execution could hold the target lock indefinitely or exhaust capture resources.** Issue #46 / PR #51 adds a finite 120-second default deadline, 256 KiB per-stream caps, lower-only test overrides, file-backed capture, deterministic termination/cleanup, bounded redaction, and behavioral timeout/output/lock-reuse verification. Exact #51 head `2e0736e4da1d5a89b6979e9171c672a1c0c32745` passed release certification #885 / `34424303763` and is integrated into #30.

Canonical PR #30 files include:

- `scripts/runtime-recovery-orchestrator.php`
- `scripts/runtime-recovery-orchestrator-contract-verify.php`
- `tests/Unit/Certification/RuntimeRecoveryOrchestratorTest.php`
- `docs/runtime/RUNTIME_RECOVERY_ORCHESTRATOR.md`
- `package.json` → `runtime:recover`
- `.github/workflows/release-certification.yml`
- `.ai/state.json`
- `.ai/plans/active.md`
- this handoff

No migrations, product modules, business features or roadmap stages are added. The separately governed Issue #52 dependency closure is now intentionally integrated into this source carrier with exact reviewed lock bytes; it does not widen runtime feature scope.

## Exact-head CI contract

For PR events the release-certification workflow must:

1. checkout `${{ github.event.pull_request.head.sha }}` rather than the generated merge ref;
2. assert the actual checkout SHA equals the expected PR head SHA;
3. PASS certification preflight;
4. PASS Source Guard;
5. lint the orchestrator + contract verifier;
6. PASS the dedicated Runtime Recovery control contract gate, including exact target-to-web challenge ordering/secret handling, single-writer serialization and unique receipts;
7. PASS unified source certification;
8. PASS frontend typecheck, Vitest and production build.

Any head change makes prior CI evidence stale.

## Independent review status

- Exact-head AI review exists for the accepted Issue #52 dependency closure and for PR #51 bounded-child source fix, with reviewer provenance recorded honestly.
- No human review or independent-human approval is claimed for those AI reviews.
- Because #51 integration and this status synchronization move PR #30's head, every older #30 exact-head review is stale.
- Before any PR #30 merge, perform a fresh review bound to the final exact head. If repository policy requires an independent actor/runtime beyond this AI context, that requirement remains a merge gate; absence of findings is not implicit approval.
- Source review never substitutes for fresh target-environment readiness, exact CLI↔web identity, or `/login` evidence.

## Current source-work acceptance requirements

Before merging PR #30:

1. final hardened head exact-checkout identity PASS;
2. certification preflight PASS;
3. Source Guard PASS;
4. Runtime Recovery control contract + lint PASS;
5. unified source certification PASS;
6. frontend dependency/type/test/build compatibility PASS;
7. exact-head independent review for the critical recovery-control change;
8. no scope expansion outside `SYS-RUNTIME-IDENTITY`.

Source merge does **not** advance the runtime stage by itself.

## Exact target continuation after source closure

Because this target is already repaired and reconciled, the orchestrator should:

- acquire the target single-writer apply lock;
- observe compatibility PASS;
- skip identity repair;
- assert final readiness;
- skip reconcile if the receipt is already current;
- preflight the configured source-status endpoint;
- issue and consume a fresh one-time target-local web identity challenge;
- independently verify the same acknowledgement through the exact target CLI;
- run `/login` only after that proof passes;
- write a unique recovery outcome receipt with no bearer token material.

If source-status or `/login` is blocked only by local TLS trust/client reachability while runtime readiness passes, preserve `BLOCKED`; do not disable TLS verification or point to another host to force green. If a reachable origin rejects or mismatches the exact challenge, that is `FAIL`, not `BLOCKED`.

## Next stage after genuine closure

Only after `RUNTIME-CLOSURE-001` becomes `TARGET_VERIFIED`:

`CORE-QA-001 — Super Admin + Core Application Functional QA`

Then canonical sequence remains:

`AI-GOV-AUTOMATION-100 → RESEARCH-DISCOVERY-100 → QUALITY-GOVERNANCE-100 → ADMIN-UX-CLOSURE-001 → SECURITY-BASELINE-200 → ARCH-BOUNDARY-100`.

## Completion warning

Do not infer final target PASS from successful repair, compatibility output, reconcile output, source CI, `app.url`, a bare `/login` 200, an orchestrator receipt, or self-review. Final readiness/current-receipt + fresh exact target-to-web proof + `/login` evidence remain mandatory for the active stage, and PR #30 still requires independent exact-head review before merge.
