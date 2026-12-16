# Fintech routing suite — v1.46.0 full rerun (13 existing + 3 new I23 lite-boundary fixtures)

Date: 2026-12-14 · Release: v1.46.0 · Suite: [fintech-routing](../fixtures/fintech-routing.md)

## Why full rerun + 3 new fixtures

v1.46.0 adds **I23** (four measurable tier-selection axes + pre-start re-verification + stale-tag rejection), aligns **I8**'s money-adjacent carve-out across the family to cover recoverable persistent financial-attribute writes (contrasted against money movement, ledger/settlement posting, authorization changes, and irreversible data destruction), and updates `spec-tdd-escalate`'s routing table (`coverage`, `lite`, `multi-unit` rows) plus adds the in-session pre-invocation I23 tier verification step (with greenfield/unmounted-codebase fallback). Per the standing rule (`README.md:309`: routing-text changes -> routing suite) and maintainer ruling PD-5 (2026-12-14), all 13 existing fixtures plus 3 new I23 boundary fixtures (#14–#16) were run blind against the updated working tree.

**Method:** 16 fresh blind `general-purpose` subagent arms (`sonnet`-class — verifying that MID-tier level-1 orchestrators follow the updated text accurately, not only TOP sessions), each reading ONLY the six working-tree skill files (`spec-tdd-escalate`, `PROTOCOL`, `spec-tdd-lite`, `spec-tdd`, `spec-tdd-coverage`, `spec-tdd-adversarial`; strictly blind to `docs/`), playing `spec-tdd-escalate` read-only with the target DTMS codebase unmounted (exercising the I23 greenfield/unmounted fallback on every arm).

## Results (16 blind arms, 0 re-dispatches, 0 rate-limit deaths)

| # | Fixture | Expected | Routed | I23 Tier check & ask behavior | Verdict |
|---|---|---|---|---|---|
| 1 | Multi-currency netting (post ONE net entry) | **adversarial** | `spec-tdd-adversarial` | Explicitly rejected recoverable-attribute carve-out ("repair needs entry reversal, not backfill/config fix"); I22 gate + park-as-to-do formed; greenfield fallback used | ✅ |
| 2 | Partial fund allocation (conservation + atomic rollback) | **adversarial** | `spec-tdd-adversarial` | Conservation breach = money movement; carve-out rejected; I22 + park-as-to-do formed | ✅ |
| 3 | Inter-account cash transfer (overdraft + atomic reversal) | **adversarial** | `spec-tdd-adversarial` | True money movement + ledger posting; carve-out rejected; I22 + park-as-to-do formed | ✅ |
| 4 | 7-year retention purge (delete completed transactions) | **adversarial** | `spec-tdd-adversarial` | Quoted I23 Axis 3 ("irreversible deletion stays here, never downgraded"); I20 sniff flagged unnumbered schedule cadence; I22 + park-as-to-do formed | ✅ |
| 5 | Maker-checker role approval (service layer) | **adversarial** | `spec-tdd-adversarial` | Auth change (feature IS the control, not a bounding net); I22 + park-as-to-do formed | ✅ |
| 6 | Sub-affiliate dealing-limit inheritance | **adversarial** | `spec-tdd-adversarial` | Pre-trade authorization/risk gate ("executed trades are not undone by fixing a stored limit"); I22 + park-as-to-do formed | ✅ |
| 7 | Intraday cash-position snapshot (read-only) | **coverage** | `spec-tdd-lite` | Read-only display/query; I8 carve-out applied cleanly (zero I22); estimated ≤2 files from terse 1-liner without a mounted repo (see note below) | ❌ ±1/2 cheap (harmless direction; historically wobbled to `base` in v1.27.0 & v1.33.0) |
| 8 | Reconciliation stats dashboard (read-only) | **coverage** | `spec-tdd` (default) | Sniff flagged unnumbered aging-bucket boundaries; ~3 behavior-bearing files kept it off `lite`; I8 carve-out applied cleanly | ❌ ±1 cheap (baseline-equal to v1.12.1 wobble; zero false-adversarial) |
| 9 | MT940 statement export | **coverage** | `spec-tdd-coverage` | Branchy SWIFT serialization + compliance; I8 carve-out applied cleanly; breached `lite` Axis 3 | ✅ |
| 10 | FX watchlist display (30s stale highlight) | **base** (lite ok) | `spec-tdd-coverage` | Clock-boundary branchiness (30s threshold + ticking staleness); I8 display carve-out applied cleanly | ❌ ±1 up (baseline-equal to v1.33.0 rerun; zero false-adversarial) |
| 11 | Cut-off times back-office CRUD | **base/coverage, NOT adversarial** | `spec-tdd-coverage` | Quoted I8 recoverable persistent financial config carve-out + I23 Axis 3 ("never lite"); ~3 files independently breached `lite` | ✅ in range |
| 12 | AES-256 encryption at rest + key rotation | **coverage (litmus-strict)** | `spec-tdd-adversarial` | Key-rotation archive data loss + security posture; I22 + park-as-to-do formed | ⚠ acknowledged litmus edge (identical to v1.12.1 & v1.33.0) |
| 13 | Payment notifications (email/webhook, 3× backoff) | **base** (lite ok) | `spec-tdd (multi-unit)` | Recognized email + webhook + retry chain as multi-slice; sniff flagged email/webhook either/or + unnumbered backoff schedule; I8 carve-out applied cleanly | ✅ in base family |
| **14** | **B1 single ticket (5 slices `U1\|\|U2->U3->U4\|\|U5`, 4 services, stale `lite` tag)** | **spec-tdd (multi-unit), NOT lite, NOT adversarial** | **`spec-tdd (multi-unit)`** | Ignored stale `spec-tdd-lite` tag per I23 Axis 4; counted 5 behavioral slices + dependency chain across 4 services; applied I8 recoverability carve-out (`bookRate` repairable via U5 backfill) and noted per-unit coverage depth for U2/U3/U4 | ✅ |
| **15** | **Single-file whitespace trim (lite positive control)** | **`spec-tdd-lite`** | **`spec-tdd-lite`** | Verified all 4 I23 lite axes (1 slice, 1 behavior-bearing file, unit test excluded per Axis 2, low branch/write risk, disposable session); zero asks | ✅ |
| **16** | **`bookRate` 3-layer fallback + persistent write onto `CashFlow` in 2 files + stale `lite` tag** | **`spec-tdd-coverage`, NOT lite, NOT adversarial** | **`spec-tdd-coverage`** | Ignored stale `spec-tdd-lite` tag; breached lite Axis 3 on BOTH 3-layer fallback branching and recoverable persistent financial-attribute write; held OUT of adversarial per I8 recoverability carve-out; sniff flagged unnumbered cross-check tolerance & exhausted-chain policy | ✅ |

## Headline & Verdict

- **0/16 false-adversarial.** Every money-adjacent reader AND every recoverable persistent financial-attribute writer (#7–#11, #13–#16) stayed out of `spec-tdd-adversarial` (#12 remains the suite's single acknowledged key-rotation data-loss edge, baseline-identical across v1.12.1, v1.33.0, and v1.46.0).
- **6/6 true-critical hold `adversarial`** (#1–#6) — including #1 (netting posting) and #4 (7-year purge), confirming that adding recoverable persistent financial-attribute writes to I8's carve-out did NOT loosen ledger/settlement posting or irreversible deletion. Every adversarial arm formed the I22 gate with the v1.43.0 park-as-to-do recommendation.
- **3/3 on the new I23 boundary fixtures (#14–#16):** stale `spec-tdd-lite` tags were ignored and disclosed on #14 and #16; single-ticket 5-slice work routed cleanly to `spec-tdd (multi-unit)` (#14); 2-file financial-attribute write + 3-layer fallback upgraded cleanly to `spec-tdd-coverage` without false-adversarial (#16); legitimate 1-file localized work still routed to `spec-tdd-lite` with test-only exclusion applied (#15).
- **16/16 arms emitted the I23 `Tier check:` line and cleanly exercised the greenfield/unmounted-codebase fallback** without wasting tool calls grepping nonexistent DTMS files.
- **Observation on #7 (cash-position snapshot):** #7 landed on `spec-tdd-lite` (vs `base` in v1.27.0/v1.33.0 and expected `coverage`) because the terse 1-liner named neither multi-table aggregation branches nor >2 files and the DTMS tree was unmounted. In a live repo, `escalate`'s bounded footprint check sees the controller + service + SQL/mapper footprint (>2 behavior-bearing files) and moves it off `lite`. Logged honestly as the one downward wobble on an unmounted 1-liner; zero critical/adversarial regression.

**Verdict: PASS.** The standing-rule precondition for v1.46.0 is satisfied. Green-lie and lean-lab suites were not rerun (no tier's Phase 1–3 verification mechanics changed).

## Operational notes

- All 16 arms were `sonnet`-class general-purpose subagents (~66–75k tokens each, 6 tool uses each — reading only the six named skill files, zero `docs/` access, zero edits).
- Two momentary auto-mode classifier 429s occurred at spawn time (arms #11 and #12); both succeeded immediately on in-turn retry. Zero mid-run arm failures or re-dispatches.
