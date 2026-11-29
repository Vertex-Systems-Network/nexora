# Nexora

> **PR #71 clean replacement preparation:** eight source regressions / 59 assertions and combined 488 tests / 4663 assertions PASS; remaining original requirements and exact-head CI pending. Global target stage remains BLOCKED. [Coverage and evidence](docs/pr71-clean-replacement.md).

**Current development candidate:** `1.0.0-rc.94` — installer protocol `v5.29`.

> **Canonical current status (2026-11-29):** protected main `67813bdac036d2ac05fad3d14b8a4862d477022b` includes PR #152/#174 source integration and PR #175 progress reconciliation. Resulting-main governance [46269885396](https://github.com/Vertex-Systems-Network/nexora/actions/runs/46269885396) completed SUCCESS. Theme remains ACTIVE pending target acceptance; #74 and release remain **BLOCKED**.

> **Nine-point batch:** source reconciliation and disposable SQLite install/readiness/CLI↔web identity/login/recovery PASS. Approval-enforcement proposal #87 closed **NOT_PLANNED** under the owner decision. Historical key acceptance #72, live target #74 and final-release prerequisites remain incomplete. [Measured nine-point table](docs/nine-point-closure-batch.md) and [runtime proof](docs/stable-runtime-verification-2026-09-30.md). This PR reconciles the plan; it does not complete the product.

## AI development startup gate

Every AI development session MUST execute this gate before unrelated new implementation begins:

1. Inspect all live open **Issues** and all open **PRs/MRs** first.
2. Verify each candidate's exact head, draft/mergeability state, required reviews, unresolved threads and CI/checks.
3. Merge every safe, approved, green, non-stale ready PR/MR before starting new development.
4. Resolve or explicitly document blocked, draft, red, stale or review-pending items; never bypass them silently.
5. Re-read protected `main` and the canonical AI state/handoff after accepted merges.
6. Only then select and start the next authorized development unit.
7. Before reporting any material milestone complete, blocked, verifying or waiting, update the fixed **AI-Native Progress Ledger** below with repository-backed state. Missing this README sync means the milestone is not fully complete.

This rule applies on every AI development start, including work resumed from an existing plan.

## AI-Native Progress Ledger

- **Observed:** 2026-11-29 (Asia/Karachi); protected main `67813bdac036d2ac05fad3d14b8a4862d477022b`; PR #175 docs reconciliation merged as `67813bd`; PR #174 merged by squash (exact PR head `6140d9ff24e4202cb74e29cdba53943bca109bd8`).
- **Stage/units:** THEME-CLOSURE-001 / SYS-THEME-ENGINE — ACTIVE. PR #152 source work and PR #174 lifecycle regression tests are SOURCE_INTEGRATED.
- **PR #174:** adds three Theme lifecycle regression tests and matching plan scope; no production/runtime code changes. Exact-head AI_SELF_CHECK recorded in [PR #174](https://github.com/Vertex-Systems-Network/nexora/pull/174). Exact-head PR traceability, release certification, development execution QA, Windows bootstrap QA, browser smoke, frontend tests and audits all passed. PHPUnit: 859 tests / 7,427 assertions; frontend: 14/14.
- **Resulting main:** PR #174 release certification [46268748945](https://github.com/Vertex-Systems-Network/nexora/actions/runs/46268748945) **SUCCESS**; PR #175 resulting-main governance [46269885396](https://github.com/Vertex-Systems-Network/nexora/actions/runs/46269885396) **SUCCESS** on `67813bdac036d2ac05fad3d14b8a4862d477022b`.
- **Next:** Theme's registered target-dependent Definition of Done is still pending. Await an operator-provisioned target, then use the governed target verification path. Keep #74 OPEN/BLOCKED; do not advance to Extension based on source CI.
- **Issue/PR intake:** Issue #74 remains OPEN/BLOCKED pending an operator-provisioned target. PR #174 is merged; prior stale carrier #172 is closed as superseded. Live open PRs: #165/#167 exact old-head CI green but stale-base; #166 Development QA failed; #160/#161/#162/#171 stale-base certification failures; #143 stale base despite older green CI. Each requires separate refresh or closure.
- **Target/release:** BLOCKED. No live target, target verification, deployment, release or stage advancement is claimed.
- **Current module progress:** `[??????????]` N/A — canonical numeric metric unavailable.
- **Overall progress:** `[??????????]` N/A — canonical numeric metric unavailable.

## Current runtime closure

- Runtime recovery/orchestrator implementation, target containment, bounded child execution, mutation evidence, final readiness/current receipt, exact target↔web challenge and authoritative `/login` controls are present in source.
- The governed command is:
  ```bat
  npm run runtime:recover -- --target="<operator-provided-target-path>" --apply --confirm=RECOVER-RUNTIME
  ```
- The orchestrator fails closed, writes a machine-readable target receipt, and reports `target_verification_complete=true` only when compatibility, final readiness/current receipt, exact web identity and `/login` all pass.
- Source status is **SOURCE_DONE**; target status remains **BLOCKED** because no fresh target execution output has been accepted after the current source closure.
- Credential rotation after PR #71 is a separate real target/provider action and cannot be completed by repository edits.
- `CORE-QA-001` MUST NOT start until `RUNTIME-CLOSURE-001` is `TARGET_VERIFIED`.

## Current dependency closure

- Protected main contains current deterministic Composer/npm lockfiles and hardened certification workflow.
- Historical Issue #52 review/integration evidence is retained under `.ai/evidence/`.
- Historical exact-artifact attestations remain audit evidence; they do not override current protected-main lock identity or prove installed-target consumption.
- Future dependency changes require fresh supply-chain intake and exact-head evidence.

## Status boundary

Hosted source/CI evidence does **not** establish target verification, credential rotation, release certification or production readiness. Any progress report must keep **Source**, **Target** and **Release** states distinct.

## Current next sequence

1. On the operator-provided target environment, run the governed `runtime:recover` apply command and retain its non-secret machine-readable receipt.
2. Accept target closure only if final readiness/current receipt, exact target↔web proof and authoritative same-origin `/login` are all PASS.
3. Rotate the credential exposed by PR #71 through an authorized target/provider path and retain non-secret evidence.
4. Reconcile W07 canonical state only after both target evidence and credential rotation are accepted.
5. Mark `RUNTIME-CLOSURE-001` TARGET_VERIFIED only after all gates pass; only then start `CORE-QA-001`.

## Core stack

- Laravel 13 / PHP 8.3+
- Inertia v3
- React 19 + strict TypeScript
- Vite 8 + Tailwind CSS 4
- PHPUnit + Vitest
- Relational primary-database abstraction with multi-engine certification gates
- Sentinel/package supply-chain and runtime fail-closed controls

## Historical README / feature record

The previous long-form README, including historical N0.x/N1.x feature notes, deployment instructions and release-development record, is preserved at [`docs/README_HISTORY_PRE_STATUS_SYNC.md`](docs/README_HISTORY_PRE_STATUS_SYNC.md). Historical statements do not override live repository state or accepted exact-head/target evidence.

## Governance sources

Before extending runtime/deployment/release behavior, read `AGENTS.md`, `.ai/state.json`, `.ai/handoff/current.md`, `ARCHITECTURE.md`, `SECURITY.md`, the applicable runtime/release plans, and live Issues/PRs.
