---
name: spec-tdd-escalate
description: Use when the user says "spec-tdd-escalate", or has a SETTLED requirement (plan/spec/design doc already locked — no grilling wanted) and wants the spec-tdd tier picked for them automatically. Triggers on requirement-already-decided, auto-pick tier, skip grilling, route to spec-tdd-lite / spec-tdd / spec-tdd-coverage / spec-tdd-adversarial.
---

# spec-tdd-escalate

**REQUIRED BACKGROUND:** You MUST understand the `spec-tdd` family first — `spec-tdd` (general), `spec-tdd-coverage` (branch-coverage evidence), `spec-tdd-adversarial` (correctness-critical: money/auth/data-loss, independent attacker), and `spec-tdd-lite` (in-session: one localized non-critical unit per I23, no delegation). This skill is the **no-grill front-end**: it only routes.

## Overview

The requirement is already settled (a locked plan, spec, or doc). Your ENTIRE job is to **run the I21 tier disclosure (below), read it, run the fuzziness sniff, pick the tier that fits the stakes and size, run the in-session I23 four-axis tier verification, and invoke that tier by name.** Then stop.

**Core principle: route-only.** You do NOT grill, do NOT write the acceptance test, do NOT delegate, do NOT gate. The tier you invoke runs its own Phase 1 (it writes the test) and executes from there — the delegated tiers dispatch an implementer; `spec-tdd-lite` implements in-session. Escalate adds exactly five things over calling a tier directly: **the machine picks the tier on measurable I23 axes, the I21 disclosure names a non-top-tier orchestrator instead of running it unheard (an announcement, never a stop), the fuzziness sniff refuses to silently route a doc that only looks settled, the in-session I23 tier verification challenges the tentative pick against actual settled scope (ignoring stale draft tier tags) before invoking, and the top tier costs an authorization — a computed `spec-tdd-adversarial` route stops for ONE ask before invoking** (I22 — the family's most expensive run never launches on a machine's say-so alone) — a clean doc never triggers the sniff's question.

> Sibling front-end: `grill-spec-tdd` = requirement FUZZY → grill + gate the spec + write the test from the final spec + route. **escalate = requirement SETTLED → route only.** If you'd need to interrogate, you're in grill-spec-tdd territory, not here. (The sniff's single grill-or-route ask excepted; the tier check only announces.)

## When to Use
- User says `spec-tdd-escalate <feature>`.
- Requirement is already locked (plan / design doc / crisp ticket) and the user wants it routed automatically.
- User explicitly does NOT want to pick the tier or be asked ("just pick the right one and go").

**When NOT to use** — route elsewhere:
- Requirement is fuzzy / ambiguous / missing dimensions → `grill-spec-tdd` (grill first); fuzzy AND blast-radius-critical (the adversarial tier's predicate) → `adversarial-grill-spec-tdd` (grill + independent audits: decisions pre-gate, test pre-dispatch) — entering it is adversarial spend too: the route-out carries the I22 authorization ask (confirm the audited grill, or run the plain grill + the debt line). A user who answers the sniff's ask with "settled, route" wins — route per their call (I12), passing the flagged gaps along.
- You (or the user) already know which tier → invoke that tier directly. Escalate exists for "you decide for me"; if the decision is made, escalate adds nothing.

## Pre-flight — orchestrator tier disclosure (I21)

Before any work, check the model THIS session runs as. A run's judgment — the test/spec, the verification, the failure routing — executes entirely in the orchestrator's own context; I19 pins every dispatch tier, but nothing can upgrade the session itself — which is why the disclosure exists. **The check never asks and never stops** (maintainer ruling 2026-11-25): **top tier — or any tier above it — in use, or no higher tier exists → silent, move on.** (Tier map, maintainer ruling 2026-10-13: TOP = the top workhorse tier — opus-class; the flagship-experimental tier above it, fable-class, is never required for a pin.) A non-top session → ONE announcement line — "non-top session — proceeding at this tier; disclosed in the final report" — then continue; the run never sits waiting on a tier answer (upgrading is the human's own `/model` decision).

## Before routing — the fuzziness sniff (one read, zero dispatches)
**"Settled" must mean decided.** Before invoking the tier, scan the requirement/doc for decision-shaped gaps it never closed:
- **Unbound quantities** — a limit/threshold/timeout/retry-count/batch-size named but never numbered ("a reasonable timeout", "retry a few times").
- **Unchosen options** — an either/or named with no pick ("email or SMS", "queue or direct write", "truncate or reject").
- **Escape-hatch wording** — "as appropriate" / "if needed" / "properly" / "handle gracefully" sitting over behavior this feature owns.
- **TODO / TBD / placeholder markers** anywhere in scope.

**Clean → route silently** (the sniff is not a gate — a clean doc draws no ask at all below the top tier; the tier check only announces, v1.41.0). **Gaps found → ONE ask:** "these look undecided — `grill-spec-tdd` first, or treat as settled and route?" The user's "settled, route" wins (their call, I12); pass the flagged gaps along so the tier's Phase 1 sees them. A doc that can't survive the sniff isn't settled — routing it anyway just moves the grilling downstream to where it costs dispatches.

## The route (pick by stakes and measurable I23 axes, verify, then invoke by name)

| Signal in the requirement | Invoke |
|---|---|
| Blast-radius-CRITICAL (I8): a silent wrong result MOVES money, posts/settles ledger entries, CHANGES authorization, or IRREVERSIBLY corrupts/destroys data (equivalently, the unit's decisions carry an IRREVERSIBLE blast-radius tag) | `spec-tdd-adversarial` (authorization ask first, I22 — the ask below; park-as-to-do recommended, v1.43.0) |
| Needs branch-coverage EVIDENCE: concurrency, parsing, state machines, multi-layer fallback chains, large/subtle branch surface, weak-unit-test risk, compliance proof — **OR recoverable persistent financial-attribute writes into shared pipelines** (e.g. rates, sync flags, config values — repairable via backfill, re-run, or config fix, so below adversarial per I8, yet never `lite`) | `spec-tdd-coverage` |
| **ALL FOUR I23 lite eligibility checks hold**: (1) **1 independently testable behavioral slice** (incl. a single pure behavior-preserving refactor); (2) **≤ 2 behavior-bearing files** in one cohesive service/module — counting behavior-introducing/altering files, or for a pure refactor the **definition sites** where restructuring itself happens (pure DTO/pass-through, mechanical follow-on edits like rename/import propagation or dead-code deletion, and test-only edits excluded; logic-bearing SQL/mapper XML/behavior-changing config included; DDL excluded); (3) **low branch complexity & low write-risk** (non-critical, no cross-pipeline persistent financial writes); (4) **disposable context** (a session you'll clear/compact after, or a disposable level-1 subagent) | `spec-tdd-lite` |
| **Multiple units (`> 1` independently testable behavioral slice)** — a bug list, separate fixes, or a single-ticket feature decomposing into multiple distinct behaviors or an internal dependency chain (count behavioral slices, NEVER ticket IDs) | `spec-tdd` (**multi-unit run**) |
| Anything else (single non-critical unit with 3+ behavior-bearing files, cross-service wiring, long inner loop, or larger refactor / no behavior change) | `spec-tdd` (default) |

**Computed `spec-tdd-adversarial` → STOP and ask first — the I22 authorization gate: a cost gate, not a stake re-litigation.** Adversarial is the family's most expensive run (independent attack rounds, hours-level depth), and its predicate has a known over-trigger (money-adjacent misread as money-movement). Escalate is the family's only launcher with no built-in human moment — the grill front-ends surface the routing choice at their spec gates, and a direct tier invocation is the user's own pick; that is why the ask lives here. Before invoking it, surface ONE ask carrying the stakes basis in one line — and that stakes line already carries the money-adjacent carve-out VERDICT: a unit that only READS the money system (recheck/lookup sweeps, display, reporting, reference data) OR writes only **recoverable persistent financial attributes** (repairable via backfill, re-run, or config fix — unlike money movement, ledger/settlement posting, auth changes, or irreversible deletion) makes the ask state that the carve-out applies and name the downgrade (`spec-tdd-coverage` or `spec-tdd`) as the recommendation; "it touches money" alone never justifies the authorize option (field 2026-11-02: a read-only auto-recheck feature computed adversarial on the money tag and needed a manual downgrade to escape). **Park-as-to-do is the recommended option (maintainer ruling 2026-11-29, v1.43.0 — the tier is in-principle banned from every driver, escalate included): present the adversarial-debt record + a later catch-up order as the default; proceeding requires the user's own very-good-reason statement and time/token headroom.** **Authorize** → invoke `spec-tdd-adversarial`; **Decline** → the named alternative is `spec-tdd-coverage` (the band directly below — branch evidence, no attacker), and the decline persists the **adversarial-debt record** (I22 — unit, one-line stakes basis, what ran instead, date; the spec doc), surfaced in the final report's residuals so the pass can be ordered later as a catch-up; any other call the user makes wins (I12). This is the only ask a clean critical doc draws. A dispatched context with no user reach never invokes adversarial from here: the task-loop/dag tier band (the `full` per-card mode — the `lean` default runs no per-card escalate) caps in-loop routing at standard (above-band adversarial stakes hit the routing-point STOP long before invocation), and any other dispatched escalate that cannot ask stops and reports up — the report IS the ask, relayed by the top.

A blast-radius-critical feature that is ALSO branchy (e.g. money math with concurrency) goes to `spec-tdd-adversarial` — it's the top tier and subsumes coverage. **Money-adjacent is NOT money-movement** (the over-routing trap — observed: a fintech codebase routed nearly everything here): display / reporting / reference data / internal tooling that READ the money system, AND recoverable persistent financial-attribute writes (rates, sync flags, config values — repairable via backfill/re-run/config fix, contrasted against money movement, ledger/settlement posting, auth changes, and irreversible data loss) → `spec-tdd-coverage` (branchy / recoverable persistent financial writes / compliance) or `spec-tdd`. A pre-settlement safety net (reconciliation, monitoring, dual-control) bounds the blast radius → one tier down. Multi-unit batches route PER UNIT — the payments batch's movement units adversarial, its statement/display units coverage.

## Before invoking — Tier verification (I23, in-session, zero extra dispatch)

Do NOT invoke mechanically after a single table glance. Before calling the Skill tool, challenge the tentative tier against the ACTUAL settled scope right now:

1. **Ignore stale tier tags.** Any tier label written into an earlier plan, blueprint, STATUS ledger, or memory note (especially while questions or audits were still open) is PROVISIONAL — never inherit it on faith. Recompute from the settled scope today.
2. **Bounded footprint check (read-only, only if files are unlisted).** When the requirement/doc does not name the concrete touched files or callers, run a quick read-only footprint lookup (`Grep` file lists / signatures — zero subagent dispatch) to count behavior-bearing files, cross-service callers, and write surfaces. **Guardrail (route-only boundary):** inspect ONLY footprint facts — NEVER read full production bodies to plan HOW, and NEVER pass implementation hints into the tier handoff. **Greenfield / unmounted-codebase fallback:** when target modules do not yet exist on disk or the target repo is not mounted, derive the four axes from the stated scope and mark `codebase check: N/A — derived from stated scope`.
3. **Verify all four I23 axes against the tentative tier's ceiling:**
   - Axis 1 (units): exact count of independently testable behavioral slices + any internal dependency chain (`> 1` → `spec-tdd` multi-unit).
   - Axis 2 (behavior-bearing files): exact count of behavior-introducing/altering files — or, for a pure behavior-preserving refactor, the definition sites where restructuring itself happens (excluding pure DTO/pass-through boilerplate, mechanical follow-on edits like rename/import propagation or dead-code deletion, and test-only edits; including logic-bearing SQL/mapper XML/behavior-changing config; DDL/migrations are never `lite` and enter the IRREVERSIBLE-shape check).
   - Axis 3 (branch & write-risk): check I8 critical predicate vs `coverage` (complex branches OR recoverable persistent financial-attribute writes into shared pipelines) vs `lite` (low branch, no cross-pipeline persistent financial writes, disposable context).
   - Axis 4 (stale-tag diff): compare freshly verified tier against any older doc/conversation label.
4. **Upgrade on breach + outer-driver band precedence:** if ANY axis breaches the tentative tier's ceiling, upgrade automatically (computed `adversarial` still hits the I22 authorization gate above). When running inside an outer driver's level-1 subagent, that driver's band rules remain authoritative: inside `spec-tdd-task-loop` / `spec-tdd-task-dag` under the `full` per-card mode, the structural `lite … spec-tdd` band holds (coverage-grade cards stay at `spec-tdd` and are flagged for the phase's `coverage-priority` list; authorized lite shapes such as merged closing light rows or active `POLICY` / `mock-first` downgrades stand untouched); inside `spec-tdd-supervisor`, the `lite … coverage` band, active `POLICY` downgrades, and `multi-unit` STOP-and-report hold.
5. **Print ONE compact four-axis line** alongside the routing announcement before invoking:
   `Tier check: <N> unit(s) | <M> behavior-bearing file(s) | <branch & write-risk summary> | <stale-tag / codebase-check note> → <final tier>`

**Invoke the chosen tier via the Skill tool, BY NAME.** Do NOT search the filesystem for `SKILL.md`, do NOT wonder how the skills are organized — skills load by name. Pass the raw requirement (plus the compact `Tier check:` line so `spec-tdd-lite` sees the fresh verification) — never HOW notes.

## Common Mistakes
| Mistake | Fix |
|---|---|
| Writes the acceptance test itself | Route-only — the invoked tier writes it in its own Phase 1. Writing it yourself collapses the agent boundary and duplicates grill-spec-tdd. |
| Grills a settled requirement ("I need to confirm X first") | Route up instead. The requirement is settled; an unconfirmed-but-risky dimension is a **routing signal, not a grill trigger** (adversarial for security/auth, coverage for branchy logic). |
| Asks "should I proceed?" / gates before invoking | Full-auto below the top tier — the user chose auto-routing so they don't decide. Announce the tier + a ONE-line stakes reason, then invoke. Not a briefing. (Two carved-out asks, both routing hygiene: the sniff's "grill or route?" on an undecided doc, and the top-tier authorization when the machine computes adversarial — I22's cost gate on the family's most expensive run, never a stake re-litigation. The tier check is not an ask — it announces, v1.41.0.) |
| Over-thinks and exits the family ("just a refactor, I'll just do it") | Always pick one of the four. Small refactor → `spec-tdd-lite`; larger refactor / no behavior change → `spec-tdd` (base). Don't invent a fifth path. |
| Starts planning the implementation / writing characterization tests | Job ends the instant you invoke the tier. |
| Briefs the tier on HOW — test ideas, attacker seeds, property invariants | Pass the RAW requirement; let the tier form its own Phase-1 plan. Pre-digesting contaminates the tier's independent judgment (the agent-boundary principle). |
| Routes a money/auth/data-loss feature to base `spec-tdd` | That's correctness-critical → `spec-tdd-adversarial`. |
| Routes a bug list to `spec-tdd-lite` ×N — or one mega-dispatch of every unit | Multiple units (`> 1` independently testable behavioral slice, even under ONE ticket ID) = `spec-tdd` **multi-unit run** — the boundary is per behavioral slice, never per ticket. |
| Inherits an outdated `spec-tdd-lite` label from a plan, blueprint, or STATUS doc without re-checking | I23 Tier verification: ignore stale pre-written tier tags and recompute all four axes from the ACTUAL settled scope; disclose any upgrade over the old tag. |
| Turns the bounded footprint grep into implementation planning or leaks HOW notes into the tier handoff | Footprint discovery checks file/symbol/write-surface counts ONLY (greenfield/unmounted fallback when no target tree exists); pass the raw requirement + the one-line `Tier check:` summary, never HOW hints. |
| Hunts the disk for a tier's `SKILL.md` | Invoke by name via the Skill tool. |
| Routed a "settled" doc carrying open decision gaps (unnumbered limits, unchosen options, TODO markers) | The fuzziness sniff catches them pre-route: surface the gaps in ONE ask (grill or route); the user's "settled" wins and the flags ride the handoff. Absorbing the gaps silently is the failure. |

## Red Flags — STOP
- You're about to write an acceptance test, grill the user, or ask "proceed?" — none of these are escalate's job. (Two exceptions, both routing hygiene, never a grill question: the sniff's ONE "grill or route?" ask, and the adversarial authorization, I22. The tier check only announces.)
- About to invoke a tier without running the I23 four-axis tier verification and printing the `Tier check:` line — or blindly obeying an old tier label written before scope deepened.
- About to invoke a tier with sniff findings unresolved and no user "settled" on record.
- You invoked `spec-tdd-adversarial` with no user authorization on record — the one tier that never launches on the machine's say-so alone (I22).
- You're planning the implementation, writing scaffolding tests, OR briefing the tier on how to test (seeding attacker strategies, suggesting property invariants) — you've gone past routing. Pass the raw requirement and stop.
- You picked a tier other than the four, or "none, I'll just do it."
- You can't even tell the stakes because the requirement is too vague — that means the user should have used `grill-spec-tdd`; say so and stop, don't guess-route.
