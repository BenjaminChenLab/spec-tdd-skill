---
name: spec-2nd-opinion
description: Use when the user says "spec-2nd-opinion", or a plan/design/ordering has been settled by grill or discussion (pre-implementation) and the user wants an independent audit before committing to it. Dispatches ONE read-only auditor subagent to verify the plan's claims against the codebase; the final plan is presented only when orchestrator and auditor agree.
---

# spec-2nd-opinion

**REQUIRED BACKGROUND:** A plan exists and has been grilled/discussed to a settled state — the work items, their order, and the rationale are decided; anything still owned by the user is explicitly listed as a **pending user decision**. This skill does not grill and does not implement. It audits the plan, then presents the final plan — or the honest disagreement.

## Overview

Same-context blind spots are the failure mode this skill exists to catch: the session that designed the plan verified it with the same assumptions it was built on. **Independence is the one thing a diligent same-context agent cannot give itself.** You dispatch ONE read-only auditor with a falsifiable brief; the plan ships only when you and the auditor agree.

**Core principle: audit, then gate.** The auditor verifies *facts, interactions, and grill coverage* (claims vs the actual codebase, blueprint-vs-code drift, cross-item risks, ordering, dimensions the plan decides nothing about — the question nobody asked) — never re-litigates user-owned decisions (the WHAT, I12's territory): pending decisions ride the brief and the auditor may only flag their *consequences*; an **absent** decision is surfaced as a new pending one, never proposed-and-settled (flagging the gap is fact-hunting; filling it is the human's).

## When to Use
- User says `spec-2nd-opinion`.
- A settled plan (design doc / blueprint / agreed ordering of work items) is about to be committed to, and the user wants a second, independent set of eyes first.
- The plan rests on factual claims about the codebase ("X is not implemented", "Y already supports Z", "these two items don't interact") that are cheap to verify and expensive to be wrong about.

**When NOT to use** — route elsewhere:
- The plan still has ungrilled decision gaps → grill first (`grill-spec-tdd` family); auditing a fuzzy plan just certifies fuzz.
- Implementation is done and needs verification → the tier ladder (`spec-tdd` …), not this.
- The user wants a third adversarial opinion too → `spec-3rd-opinion` (this skill + a second, adversarial auditor).

## Pre-flight — orchestrator tier disclosure (I21)

Before any work, check the model THIS session runs as. A run's judgment — here: distilling the falsifiable brief, merging the verdicts, arbitrating the disagreements — executes entirely in the orchestrator's own context; I19 pins the auditor dispatch TOP, but nothing can upgrade the session itself. **The check never asks and never stops** (maintainer ruling 2026-11-25): **top tier — or any tier above it — in use, or no higher tier exists → silent, move on.** (Tier map, maintainer ruling 2026-10-13: TOP = the top workhorse tier — opus-class; the flagship-experimental tier above it, fable-class, is never required for a pin.) A non-top session → ONE announcement line — "non-top session — proceeding at this tier; disclosed in the final plan's disclosure" — then continue; the run never sits waiting on a tier answer (upgrading is the human's own `/model` decision).

## The flow

### Step 0 — Preconditions (stop if unmet)
1. The plan is settled: items + order + rationale written down (a blueprint doc, or a distilled summary if it lives only in conversation — persist it first, I17's spirit: a plan settled only in conversation is not auditable at distance).
2. Open **user-owned decisions** are enumerated as pending, not silently defaulted.
3. Nothing has been implemented yet (or the already-written piece is declared in the brief as an auditable work item — e.g. an uncommitted fix).

### Step 1 — Distill the audit brief
The brief is the auditor's entire world. It must contain, in order:

1. **Background** — repos/paths involved, established facts *each with its evidence* (log analysis, DB query, file:line — the auditor re-verifies what's cheap, takes the rest as given and says so).
2. **The plan under audit** — the work items, the proposed order, and the rationale — stated as-is, never pre-defended.
3. **Claims-to-verify** — the falsifiable factual assertions the plan rests on, each with a pointer (file/symbol/table) where checkable.
4. **Checklist** — at minimum: (a) per-claim verification, (b) blueprint-vs-code drift (docs older than recent changes to the same region — check dates/commits), (c) cross-item interaction risks, (d) ordering verdict with the strongest counter-argument, (e) one risk nobody listed, (f) **grill-coverage hunt** — a materially-relevant dimension the plan has NO decision on (the question nobody asked: rollout window, abuse/fraud, scale, state transitions — materiality, not exhaustion), surfaced as a **pending decision** with its consequence, never proposed-and-settled (absence is a fact to flag; the WHAT is the human's, I12).
   **Plus the mandatory security lens — five questions over the change's surface** (for a plan audit: the surface the plan creates or touches — read the code it will modify as it stands today; where an implementation already exists, the actual diff), each answered in the standard findings format (VERDICT + `file:line`); a "no such code" answer must name the search actually run (I16's rule — the attack attempted):
   1. **Credentials** — every credential/token/secret the change creates, moves, or returns: where does it live (server / cache / browser / logs), how long does it live, and what can its bearer do? A high-privilege credential leaving the server without a threat-model backing it = a finding.
   2. **Trust** — identity / authorization / money-relevant facts read from a token / JWT / request payload instead of the DB or a server-side computation (signature-verified ≠ content-true).
   3. **Exposure** — new endpoints, new response fields, new log lines: what do they leak (internal topology, credentials, PII), and what do they require (an authorization check or anonymous)?
   4. **Boundaries & failure direction** — attacker-controlled input feeding an unbounded cache/map; exception paths that fail open (swallow the error and proceed) where the surface must fail closed; new queries missing corporate/entity scoping.
   5. **Degradation** — every dependency (cache, pool, upstream service): does it fail open or fail closed when down, and is that consistent with the plan's (or the doc's) ruling?
5. **Output format demanded** — per item: VERDICT (confirmed / refuted / partially) + `file:line` evidence; final section "AUDITOR POSITION": agree / disagree with the plan + required amendments + missed risks. **Every "OK" must name the attack attempted** (I16's rule — no rubber-stamping).
6. **The standing file-tools rule, verbatim** — local files are read ONLY with Read/Glob/Grep (Bash cat as fallback); NEVER open file:// URLs with any browser tool (Playwright MCP, webReader, or similar); if native file tools seem missing or unloadable, STOP and report back 'missing file tools' — never improvise with a browser (global CLAUDE.md does not reach dispatched contexts — the brief is the carrier).

Never include expected verdicts or your confidence — that's contamination, not context.

### Step 2 — Dispatch ONE auditor, read-only
- Agent type: general-purpose (or equivalent). **Read-only**: the brief says so explicitly (no file modifications, no git writes).
- Model: **TOP tier** (I19(a) — this is a review dispatch).
- Background mode; announce to the user what is being audited, that results arrive by notification, and the coarse wall-clock estimate — the same minutes-to-tens bound that governs the death re-dispatch below (expectation management, not a promise). **You know nothing about its results until the completion notification arrives — never report, assume, or predict them.**
- **The notification never comes?** A background child can die silently (the family's twice-learned lesson) — a dispatch that shows failed, or sits silent past a coarse bound (read-only plan audits run minutes-to-tens), gets **ONE fresh re-dispatch** (nothing is inherited), disclosed; still nothing → report the stall to the user. A silently-dead audit is not an agreed one.
- **No dispatch tool available?** STOP and disclose: the plan may be presented only marked **UNAUDITED** — a silent self-audit is worthless by this skill's own thesis (adversarial-grill's rule); whether to proceed on an unaudited plan is the user's call (I12).

### Step 3 — Merge the verdicts (the gate)
- **Agree** (auditor's position endorses the plan, no critical claim refuted) → Step 4.
- **Disagree** → surface it per point: who claimed what, the auditor's evidence, your position. Then either (a) you side with the auditor with stated reasons and amend the plan, (b) you defend your position with evidence the auditor lacked, or (c) it's genuinely the user's call — ask. Amended points may get **ONE targeted re-audit** (fresh context, scoped to the amendments, the disagreement history written into the brief). The bound is I16's — audit plus one re-audit, never a loop — the auditor is deliberately FRESH, a stated deviation: I16 keeps the same auditor because adoption-check needs its memory, while an amended point is a new claim to verify and freshness serves that (adversarial-grill's contrast: attack wants freshness, adoption-check wants memory).
- **Grill-coverage finding** (a (f)-class gap — the plan decides nothing about a material dimension) → the audit caught the grill under-asking at the cheapest moment, pre-implementation. Route: surface the gap to the user — the dimension is theirs to decide (I12), never silently defaulted into the plan — settle it via the grill family (or inline if the user answers directly), fold the decision in as an attributed amendment, then the amended points get the same **ONE targeted re-audit** bound above. A gap surfaced and then absorbed with a silent default is the fuzz again, one layer deeper.

### Step 4 — Present the FINAL PLAN
Format: the items and order; the rationale; **audit amendments integrated and attributed** ("per audit: …" — never silently absorbed); pending user decisions restated; residual risks the audit surfaced but did not block on. **Write the final plan back to the persisted doc** — amendments folded in with their attribution, superseded text struck through, not deleted (task-loop's write-back shape): the handoff moves by doc path (I19(c)), and a doc still holding the pre-audit version is exactly the blueprint-vs-reality drift this skill audits in others. **Provisional tier tags on write-back (I23 Axis 4):** if the plan doc carries an explicit implementation-tier tag (e.g. "implement with `spec-tdd-lite`") and audit amendments altered scope, mark that tag provisional ("re-verify against actual start-time shape, I23") on write-back so an outdated draft label never rides unchallenged into implementation. Then STOP — this skill plans, it does not implement; hand off explicitly (e.g. to the implementation flow of the user's choosing).

## Common Mistakes
| Mistake | Fix |
|---|---|
| Auditing a plan with open decision gaps | Grill first. An audit certifies a settled plan, not a draft. |
| A grill-coverage finding answered by the orchestrator picking the answer | The gap goes to the user / grill family; the decision folds in attributed, then ONE targeted re-audit on the amended points. Absorbing it silently re-creates the fuzz. |
| Letting the auditor re-litigate user decisions | The brief scopes it: pending decisions' *consequences* only, the WHAT is the human's (I12). |
| Pre-digesting verdicts into the brief ("I'm confident X is fine, just check") | State the plan and claims; never expected verdicts. The auditor judges or the independence was theater. |
| Omitting the security lens from the Step 1 brief | It is a mandatory axis, not an optional extra: the five questions ride every brief this skill assembles; a "no such code" answer still names the search actually run. |
| Reporting/predicting audit results before the notification | You know nothing until the notification. Tell the user it's running and wait. |
| Watering down "partially confirmed" into "agreed" | The gate is the auditor's explicit position; partial = disagreement to resolve. |
| Absolving a disagreement by merging silently into the final plan | Disagreements are surfaced per point with your arbitration reasons — or escalated to the user. |
| Auditor edits files | The brief forbids it; this is a read-only audit. |
| Final plan presented in conversation while the doc still holds the pre-audit version | Write the amendments back (struck-through, not deleted). The next entry point receives the doc, not the chat. |
| No dispatch tool, so the session "audits" its own plan | STOP and disclose; present only marked UNAUDITED. A self-audit is worthless by this skill's own thesis. |
| Treating a silently-dead audit dispatch as "no findings" | One fresh re-dispatch, disclosed; then report the stall. Dead is not agreed. |
| Presenting the final plan and then starting implementation | This skill ends at the plan. Implementation routes elsewhere. |

## Red Flags — STOP
- About to write the final plan with no auditor notification on record.
- About to present the plan while the audit dispatch is dead or stalled — a dead audit is not an agreed one (fresh re-dispatch or report the stall).
- About to re-dispatch a second re-audit round on the same points (the bound is one).
- The auditor's report has verdicts without file:line evidence, or "OK"s that name no attempted attack — demand the evidence, don't proceed on vibes.
- About to treat a user-owned pending decision as settled because the audit didn't flag it — absence of an audit flag is not user consent.
- About to implement. Not this skill's job.
