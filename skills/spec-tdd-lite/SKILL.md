---
name: spec-tdd-lite
description: Use when the user says "spec-tdd-lite", or wants test-first development WITHOUT delegating to a subagent — ONE localized non-critical unit meeting I23's four axes (1 behavioral slice, ≤2 behavior-bearing files, low branch & write risk, disposable context), where full spec-tdd is overkill but shallow same-context tests are still a risk. Triggers on in-session acceptance-test-first, "too small for spec-tdd", light tier, quick feature work with green-lie risk.
---

# spec-tdd-lite

**REQUIRED BACKGROUND:** Understand the `spec-tdd` family first — `spec-tdd` in particular (acceptance-test-first, must-be-RED, the green lie). This skill is the family's **in-session tier**: the same discipline with zero delegation, plus ONE fresh-context review dispatch.

## Overview

The acceptance test (the spec) is written **before any impl exists**, then implemented **in the same session**, then — after GREEN — **one subagent that never saw the implementation reviews the test**: could it stay green under a subtly-wrong impl, and does it assert the requirement?

**Core principle:** written-first blocks the test mirroring the impl; the fresh-context review blocks the shallow assertion. Those are the two green-lie vectors — covered at a fraction of full `spec-tdd`'s cost.

**What this gives up vs `spec-tdd` (honest):** no fresh implementer re-reading your spec (a misread requirement can sail green — the review's test-vs-requirement question is the mitigation), no SPEC-INTEGRITY hash (test immutability here is the solo re-RED discipline, not structure), and the inner loop stays in your main context — pollution is the price; budget a clear/compact after the session's work.

## The gap this closes

Observed baseline: a diligent plain-TDD agent, on a small coupon feature, shipped a 6/6-green suite in which (a) "written first, failed first" was an **unverifiable self-report**; (b) an ambiguous requirement line ("integer 0–100; outside that range → throw") was silently interpreted ("non-integers also throw — a reasonable strict reading") and **self-approved**, never surfaced; (c) a mutation check — deleting the never-below-0 guard — **kept the suite green**: the requirement's assertion had zero discriminating power; (d) nothing was shown to the human. Green, diligent — and still an unverifiable claim, a self-approved interpretation, and a vacuous assertion, with no human checkpoint. Lite exists for exactly this: one unit too small to delegate, too exposed for bare TDD.

## When to Use
- User says `spec-tdd-lite <feature>`.
- **ALL FOUR I23 lite eligibility checks hold** (measurable bounds, not vibes):
  1. **1 independently testable unit** — one behavioral slice (one feature plus its own cohesive private/local helper, or one pure behavior-preserving refactor), counted by behavior rather than ticket ID. `> 1` independent slice or an internal multi-step dependency chain → `spec-tdd` **multi-unit**.
  2. **≤ 2 behavior-bearing files** in one cohesive service/module, with a short in-session inner loop. Count ONLY files where this change introduces new behavior or alters existing behavior — or, for a pure behavior-preserving refactor, the **definition sites** where the restructuring itself happens (pure DTO/pass-through boilerplate, mechanical follow-on edits like rename/import propagation or dead-code deletion, and test-only edits do NOT count; logic-bearing SQL, mapper XML, and behavior-changing config DO count; DDL / schema migrations are never lite — they enter the IRREVERSIBLE-shape scan).
  3. **Low branch complexity & low write blast-radius** — non-critical (no I8 money movement / ledger-settlement posting / auth / irreversible data loss), no complex branch surface (multi-layer fallbacks, state machines, parsing, concurrency), and no recoverable persistent financial-attribute writes into shared pipelines (`spec-tdd-coverage`).
  4. **Disposable context** — a session you'll clear/compact after (the inner loop lives in the main context **by design**), OR a disposable level-1 subagent inside an outer driver. A SECOND unit in the same session → stop liting: switch to `spec-tdd` multi-unit.
- Routed here from `grill-spec-tdd` / `spec-tdd-escalate` / `spec-tdd-secretary`: same rules; you are the tier now.

**When NOT to use** — correctness-critical → `spec-tdd-adversarial` (I22); complex branching or recoverable persistent financial-attribute writes into shared pipelines → `spec-tdd-coverage`; multiple independent slices → `spec-tdd` multi-unit; 3+ behavior-bearing files or cross-service work → `spec-tdd`.

## Pre-flight — orchestrator tier disclosure (I21)

Before any work, check the model THIS session runs as. A run's judgment — the test/spec, the verification, the failure routing — executes entirely in the orchestrator's own context; I19 pins every dispatch tier, but nothing can upgrade the session itself — which is why the disclosure exists. **The check never asks and never stops** (maintainer ruling 2026-11-25): **top tier — or any tier above it — in use, or no higher tier exists → silent, move on.** (Tier map, maintainer ruling 2026-10-13: TOP = the top workhorse tier — opus-class; the flagship-experimental tier above it, fable-class, is never required for a pin.) A non-top session → ONE announcement line — "non-top session — proceeding at this tier; disclosed in the final report" — then continue; the run never sits waiting on a tier answer (upgrading is the human's own `/model` decision). A non-top session here is the designed case — this tier is deliberately cheap; the announcement line is the whole ceremony.

## Pre-flight — entry scope self-check (I23)

Before Phase 1, verify that the settled scope actually fits `spec-tdd-lite` rather than riding an outdated early-draft tag (field 2026-12-11: a unit tagged `lite` while questions were open grew to 5 slices across 4 files before start):

- **Fresh-check exemption:** arrived from `spec-tdd-escalate`, `spec-tdd-secretary`, or `grill-spec-tdd` with a freshly verified I23 four-axis check on the same settled scope → honor it and proceed (no redundant codebase grep unless scope changed since).
- **Outer-driver authorized lite carve-out:** executing an outer-driver-authorized lite shape — `task-loop`'s merged closing light row, an active mid-run `POLICY` downgrade, a `mock-first` phase drop, or `supervisor`'s mid-run downgrade channel → pass untouched, disclosed in one line.
- **Direct entry or doc/STATUS tag:** ignore any pre-written `lite` tag and check all four I23 axes against the actual settled shape (footprint-only `Grep`/`Read` if files are unlisted; greenfield fallback if no target tree exists):
  - **All four hold** → proceed silently to Phase 1.
  - **Any axis breached (interactive main session)** → STOP before Phase 1, name the exact breached axis, and refer up (`spec-tdd`, `spec-tdd` multi-unit, `spec-tdd-coverage`, or `spec-tdd-adversarial` via I22). For a **non-critical** unit (outside I8's predicate and no DDL), the user's explicit informed override ("run lite anyway") stands and MUST be **disclosed in the final report** (I12); a critical unit is NEVER overridable to lite. With no user reachable in a standalone context, run the measured tier — never lite on the machine's own say-so.
  - **Any axis breached (dispatched level-1 subagent — `task-loop` / `task-dag` / `supervisor`)** → if the measured tier is **in-band**, upgrade in place (in `task-loop` / `task-dag`, coverage-grade runs at `spec-tdd` with a coverage-priority note in the report); STOP-and-report-up ONLY for **out-of-band** shapes (`multi-unit` in `supervisor`; `adversarial` in all drivers).

## Phase 1 — Write the acceptance test
> **Arrived from `grill-spec-tdd`?** The acceptance test is already written and RED — skip this phase, start at Phase 2 (keep the grill's interpretation notes; Phase 3 re-examines them).

> **Spec not a doc — settled only in this conversation (and not a grill arrival)?** Persist one — no prompt (v1.41.0, as `spec-tdd` Phase 1): requirement verbatim + your interpretation decisions + acceptance-test path → `docs/specs/YYYY-MM-DD-<feature>.md` (project convention wins), announced in one line. This session will be cleared/compacted after — the doc is what survives. Only an explicit user "don't persist" skips it; silence is never a skip.

As `spec-tdd` Phase 1: ground it in the real architecture; behavioral black-box (WHAT, not HOW); run it — **MUST be RED** (a not-yet-existing module erroring is a valid first RED; GREEN — even intermittent, fails-then-passes on a re-run — is the only invalid state: pre-impl the flake is test-side; pin seed/clock before implementing). **RED-purity check:** scan the FULL error list, not just the tail — every error must point at symbols the feature will create; any error about EXISTING symbols (wrong constructor arity, ambiguous method overloads, unused imports) is a defect in YOUR test, not feature absence (unless the spec itself explicitly changes that symbol — then the RED is good). Fix the test before implementing — a defective RED masquerades as "feature missing" and you will bend the impl to accommodate it. Domain logic: add 1–3 property/invariant tests. **Write down every interpretation you make of ambiguous requirement wording** — Phase 3 re-examines them.

## Phase 2 — Implement in-session (inner loop)
Unit tests one at a time, red→green:
- **RED verified personally, failing for the right reason.** A RED round you did not watch fail is void — an unverified ordering *claim* is the baseline failure, not evidence.
- Minimal code to GREEN. Test fails → fix the code, not the test.
- **Test-defect exception (SPEC-DEFECT):** if the failure comes from a defect in the TEST itself — wrong constructor arity, ambiguous overload matchers, unused stubs under strict stubs, assertions contradicting the requirement — fix the TEST, never bend production to make a defective test compile or pass (no compat constructors, no renamed public methods, no logic beyond the spec). A signature change the requirement itself explicitly calls for is not a test defect. Bending production to a test defect = a failed run.
- Refactor only while green.
- **Test-run diet (the tiers' standing rule applies in-session too):** run only the related test classes per cycle (`--tests` filters, your build's equivalent), compress output (`-q --console=plain`, redirect to a scratch file and tail — pipes swallow exit codes), read failures from the JUnit XML summary numbers — never full console dumps.

## Phase 3 — Fresh-context test review (the one structural check)
Dispatch ONE subagent — TOP-TIER model (I19: review = top tier) — that has seen none of your reasoning:

```
REVIEW an acceptance test you did NOT write and must not trust.
Acceptance test: {file}
REQUIREMENT: {spec doc path — persisted at Phase 1 (A15); READ it, it holds the requirement
verbatim. Paste only when persistence was declined}
Impl (may read, to judge what's tested — the TEST is the subject): {paths}

FILE TOOLS (standing rule): local files are read ONLY with Read/Glob/Grep (Bash cat as fallback); NEVER open file:// URLs with any browser tool (Playwright MCP, webReader, or similar); if native file tools seem missing or unloadable, STOP and report back 'missing file tools' — never improvise with a browser

Answer four questions with concrete cases:
1. TEST vs IMPL — name a subtly-WRONG implementation that still passes every test,
   or show none exists. Probe untested dimensions: boundaries, error paths, input shapes,
   assertions with no discriminating power (would fail nothing if the requirement were violated).
2. TEST vs REQUIREMENT — does every requirement line have an assertion? List: vacuously-tested
   requirements, silent interpretations the author made that a human should confirm, missing lines.
3. SECURITY LENS (five questions, over the impl diff — each answered as a finding, VERDICT +
   file:line; a "no such code" answer must name the search actually run):
   (1) credentials — every credential/token/secret the change creates, moves, or returns: where
       it lives (server/cache/browser/logs), how long it lives, what its bearer can do; a
       high-privilege credential leaving the server without a threat-model backing it = a finding;
   (2) trust — identity/authorization/money facts read from token/JWT/payload instead of the DB
       or server-side computation (signature-verified ≠ content-true);
   (3) exposure — new endpoints/response fields/log lines: what they leak, what authorization
       they require;
   (4) boundaries & failure direction — attacker-controlled input into unbounded caches/maps,
       fail-open exception paths where fail-closed is required, missing corporate/entity scoping;
   (5) degradation — per dependency (cache/pool/upstream): fail open or fail closed, consistent
       with the documented ruling.
   Method rules (they ride the five questions — v1.48.0): full capability before any grade (an
       externally issued token's reach = the ISSUER's real permission surface, never the project's
       own notes); grade = the worst traced consequence, an untraced chain is PROVISIONAL; every
       lane per must-block control; a cited defense is verified, never assumed.
4. TWO MORE LENSES (v1.50.2) — DESIGN-EFFICIENCY: obviously wasteful designs only
   (a remote call to the same target inside a loop without caching, a database
   query per loop iteration, a whole set loaded then filtered row by row, a
   result re-fetched or re-computed in the same request, one-by-one sends where
   a batch call exists) — no measurement, no tuning; CLEAN-CODE: ordinary
   code-review bar (dead code and debug leftovers, misleading names, duplicated
   logic, deep nesting, missing or wrong documentation on business methods,
   breaches of the project's code rules). Project code rules: {absolute path to
   .spec-tdd/CODE-RULES.md — the orchestrator writes it once, conventions only
   (spec-2nd-opinion Step 1's CODE RULES block), or writes "none on file"}.
   Each finding VERDICT + file:line naming the pattern, LOW by default.

RETURN: findings list (missing case / vacuous assertion / silent interpretation / security finding / design-efficiency or clean-code finding / none).
Do NOT edit any file.
```

**No dispatch tool available** (you are running inside a subagent — lite normally runs in the main session)? Degraded mode, and it must be disclosed: run Q1 as concrete mutation checks (break the impl, re-run, expect RED), Q2 as a line-by-line audit against the requirement (spec doc or in-context — nothing is dispatched), Q3 as the same five-question security read of the diff in-context, and Q4 as the same two lens reads in-context — then state in the final report that the review was **same-context, not fresh-context**. A silent improvised review is worse than a disclosed degraded one.

Then, in session: **verify each finding yourself** (re-run; don't trust the report either) → strengthen the test → **re-confirm RED** — a strengthening that cannot go RED has no teeth; rewrite it → repair the impl → GREEN. A finding that is really a *requirement* question → ask the human (SPEC bucket); never resolve it alone.

## Exit rules
- **Solo re-RED.** ANY acceptance-test edit after impl exists must be re-confirmed RED before it counts. This replaces the hash — it is discipline, not structure. Honor it.
- **Stall breaker.** 3 failed repair attempts, OR the same root cause twice → stop in-session work and **promote to full `spec-tdd`** (delegation is the forced fresh context) or surface to the human.
- **SPEC-DEFECT sweep.** Before reporting done, diff your production changes against the spec — the subject is changes to code this unit did not create; the tell is a change no production behavior needs, existing only to satisfy the acceptance test (helper/compat constructors, renamed public methods, logic beyond what the spec asks for). Any accommodation → fix the test (solo re-RED applies), restore production to the spec'd shape.
- **Surface WHAT.** End by showing the user the acceptance test + the review findings summary. The human validates WHAT; you validated HOW.

## Common Mistakes
| Mistake | Fix |
|---|---|
| Skip Phase 3 — "tests are green, done" | Green proves nothing about test *strength*. The review is the only structural check lite has; the baseline's vacuous assertion was green too. |
| Hand the reviewer YOUR summary of the requirement | Hand the verbatim requirement — the persisted spec doc's path (I19), or a paste when persistence was declined. Your summary launders your interpretations — exactly what Q2 hunts. |
| Strengthen the test but skip re-RED | A strengthening that stays instantly green is vacuous — rewrite until it can fail for the right reason. |
| Edit the acceptance test to make it pass | Solo re-RED: every post-impl edit re-confirms RED or reverts. |
| Reads only the tail of the RED error list | Full-list RED-purity check: errors about EXISTING symbols (wrong ctor arity, ambiguous overloads, unused imports) = your test's defect — fix it before implementing (unless the spec itself explicitly changes that symbol). |
| Mid-loop failure turns out to be a test defect → bent the impl to make it compile/pass | That's SPEC-DEFECT: fix the TEST (no compat constructors, no renamed methods); the exit-rule sweep double-checks the diff before you report done. |
| Resolve an ambiguous requirement alone | Baseline failure #2. Ask the human — the reviewer surfaces it, the human decides it. |
| Grind a stuck repair loop | Stall breaker fires → promote to `spec-tdd` or ask. |
| Lite ×N in one session (a bug list, a batch of small items) | Pollution scales with N. The second unit belongs to a `spec-tdd` multi-unit run. |
| Blindly following a stale `spec-tdd-lite` tag from an earlier plan or STATUS doc | Run the I23 entry scope self-check against the ACTUAL settled shape: > 1 behavioral slice, 3+ behavior-bearing files, complex branching / persistent financial writes, or DDL → stop and refer up (unless an outer-driver carve-out or an informed non-critical user override applies, disclosed). |
| Lite on a money/auth/data-loss feature | Wrong tier — refer out to `spec-tdd-adversarial` (the referral surfaces the I22 authorization ask; lite never invokes it directly, and critical units are never user-overridable to lite). |

## Red Flags — STOP
- About to start Phase 1 on a direct entry without running the I23 entry scope self-check (or silently ignoring a breached axis with no outer-driver carve-out and no informed non-critical user override on record).
- About to report done with no Phase-3 review on record (dispatch, or a disclosed degraded mode).
- Reviewer returned "none" and you wrote the test yourself — re-read its four questions; "none" is earned by concrete probes, never assumed.
- You are silently interpreting an ambiguous requirement the review hasn't surfaced.
