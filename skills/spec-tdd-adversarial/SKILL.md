---
name: spec-tdd-adversarial
description: Use when implementing a BLAST-RADIUS-CRITICAL unit — a silent wrong result MOVES money, posts/settles ledger entries, CHANGES authorization, or IRREVERSIBLY corrupts/destroys data (money movement, auth/permissions, data-loss/data-integrity logic itself), where a subtle bug means real loss and maximum rigor is worth the token cost. Money-adjacent is NOT money-movement — display/reporting/reference-data/internal tooling that READS the money system, AND recoverable persistent financial-attribute writes (rates, sync flags, config values — repairable via backfill/re-run/config fix), route to spec-tdd-coverage or spec-tdd instead; a pre-settlement safety net (reconciliation/monitoring/dual-control) bounds the blast radius → one tier down. The highest tier above spec-tdd and spec-tdd-coverage. Requirement still FUZZY/un-grilled? Run adversarial-grill-spec-tdd first (the grill front-end: auditor on decisions pre-gate, on the final-spec test pre-dispatch); this tier starts once the requirement is grilled/settled. Triggers on critical-path, no-cost-for-correctness, hardening acceptance tests against independent attack, "this cannot be wrong".
---

# spec-tdd-adversarial

**REQUIRED BACKGROUND:** Understand `spec-tdd` and `spec-tdd-coverage` first. This is spec-tdd-coverage with a mandatory independent ATTACKER layered on — it inherits the two-tier agent-boundary split, "must be RED first," the case-list, per-class branch coverage, and Phase-3 don't-trust-self-report.

## Overview

spec-tdd-coverage, plus: an **independent adversarial subagent** — a *third* context, not the orchestrator, not the implementer — tries to (a) write a subtly-WRONG impl that still passes the acceptance test, and (b) independently gap-check every branch of the real impl. Property/invariant tests become **mandatory**.

**Core principle: independence is the one thing a diligent same-context agent cannot give itself.** A baseline agent told "maximum rigor, spare no cost" wrote 30 scenario tests, a differential-oracle fuzz harness that caught a real bug, and an "adversarial self-review" — all excellent, all in ONE context. It never dispatched an independent attacker; that move is non-obvious. spec-tdd-coverage's Phase-3 checks run in the orchestrator's context (biased to rubber-stamp its own test), and the implementer's unit tests share context with the impl. An independent attacker removes both biases.

**The acceptance test is done when the attacker can no longer construct a wrong-but-green impl** — bounded by the **attack-loop circuit breaker** (3 rounds, or the same hole twice): a critical surface is rich enough that "no wrong-but-green impl exists" may never hold, so past the breaker you surface the residual risk to the human instead of looping. Until then, it isn't "clean done" — but it can be "done enough to ship, pending human accept".

**Attack economy — the loop's verdicts come from build runs, and the build run is the cost.** Measured on a real critical fix (~340 lines, 3 attack + 3 repair rounds): one mutant per full-suite run ≈ **27 min per file per round**; the same work batched (cross-file mutants applied together, one run, attribution by which test goes RED) closed **9 mutants in 16.5 min**; batched strengthen verification closed **20 holes at 1–2 runs per repair round**. Phase 3 steps 3–4 make batching the default — without weakening one verdict: every strengthening still proves teeth by going RED, every restoration still proves byte-exactness by hash, every re-run stays the orchestrator's own (I5).

## When to Use
- Blast-radius-critical units ONLY: a SILENT wrong result here moves money, posts/settles ledger entries, changes authorization, or irreversibly destroys/corrupts data — money movement, auth/permissions, data-loss/data-integrity logic itself. Equivalently: the unit's spec carries an IRREVERSIBLE blast-radius tag from the grill gate (I12).
- **Money-adjacent is NOT money-movement** — the over-routing trap (observed: a fintech codebase routed nearly everything here): display / reporting / reference data / internal tooling that READ the money system, AND **recoverable persistent financial-attribute writes** (e.g. rates, sync flags, config values — repairable via backfill, re-run, or config fix, contrasted against money movement, ledger/settlement posting, auth changes, and irreversible data destruction) → `spec-tdd-coverage` (branchy / recoverable persistent financial writes / compliance) or `spec-tdd`. A pre-settlement safety net (reconciliation, monitoring, dual-control) catches wrongness before it settles → one tier down. Multi-unit batches route PER UNIT: the payments batch's movement units here, its statement/display/attribute units coverage.
- The user says `spec-tdd-adversarial`, "no cost for correctness," or "this cannot be wrong."
- Otherwise use `spec-tdd` (general) or `spec-tdd-coverage` (coverage matters). This tier dispatches multiple agents per unit — don't burn it on glue/CRUD.
- Requirement still fuzzy/un-grilled on this blast-radius-critical surface? `adversarial-grill-spec-tdd` (the front-end) grills + audits it first, then arrives here as a grill arrival.
- **What this tier costs (measured — state it when the user is deciding):** ≈ **1 h per 60 lines** of production change; each attack-repair cycle **45–60 min**; a real ~340-line critical fix ran **6+ h across 2 contexts** (21 → 195 tests). "No cost for correctness" holds — the bet is worth it exactly when the blast radius is real, which is why the litmus above routes only true money-movement/auth/data-loss here.
- **`dryout` flag** (`/spec-tdd-adversarial dryout <feature>`): args containing the token `dryout` raise the Phase-3 dry-loop cap from 2 to 5 rounds — the ONLY difference; every other rule identical. Strip the token from the feature description.
- **`timebox` flag** (`/spec-tdd-adversarial timebox <feature>`): args containing the token `timebox` mark a time-constrained run and adopt the **degradation ladder** — (a) attack Parts A and B dispatch CONCURRENTLY (step 3), (b) the terminal dry-loop runs as ONE merged round (step 5), (c) the attack-loop cap drops 3 → 2, (d) Part A scopes to the change surface — the delta's entry points + the acceptance tests covering them, handed by NAME (never the diff text itself: Part A stays impl-blind), not the whole hardened suite (a multi-unit batch's own delta is its change surface; verification-net GREEN still guards the old surface — CI's full suite the last net). Each rung is disclosed in the final report; every verdict rule (RED/GREEN, hash, breaker semantics) is untouched. Strip the token from the feature description.

## Pre-flight — orchestrator tier disclosure (I21)

Before any work, check the model THIS session runs as. A run's judgment — the test/spec, the verification, the failure routing — executes entirely in the orchestrator's own context; I19 pins every dispatch tier, but nothing can upgrade the session itself — which is why the disclosure exists. **The check never asks and never stops** (maintainer ruling 2026-11-25): **top tier — or any tier above it — in use, or no higher tier exists → silent, move on.** (Tier map, maintainer ruling 2026-10-13: TOP = the top workhorse tier — opus-class; the flagship-experimental tier above it, fable-class, is never required for a pin.) A non-top session → ONE announcement line — "non-top session — proceeding at this tier; disclosed in the final report" — then continue; the run never sits waiting on a tier answer (upgrading is the human's own `/model` decision).

## Pre-flight — adversarial authorization check (I22)

The tier runs on recorded user authorization only (I22): **direct user invocation (`/spec-tdd-adversarial`) = the authorization**; arrived from a front-end (escalate's confirm ask, grill/adversarial-grill's gate line, supervisor's exit ask, a loop's pull-out ask) with the consent recorded on the handoff → proceed. **No consent on record and no direct invocation → STOP and ask** — the backstop against an upstream text that forgot to ask; the tier never launches on the machine's say-so alone. In a dispatched context with no user reach: STOP and report — the report IS the ask, relayed up.

**In-principle ban inside the five drivers (maintainer ruling 2026-11-29):** arrivals routed by manager, task-dag, task-loop, supervisor, or escalate are in-principle banned — those drivers' computed/sniffed adversarial routes first suggest park-as-to-do (the adversarial-debt record + a later catch-up order), and a proceed needs the user's own very-good-reason statement plus time and token headroom, recorded on the handoff. An in-pipeline arrival WITHOUT that reason on record → the tier asks park-vs-proceed before Phase 1 (park = the debt record; the user's later order is the catch-up authorization). A direct standalone invocation stays the authorization (above) and carries the same bar — state the reason and check time + tokens before Phase 1.

## The 3 Phases (delta vs spec-tdd-coverage in **bold**)

### Phase 1 — Orchestrator writes the acceptance test
> **Arrived from `grill-spec-tdd` / `adversarial-grill-spec-tdd`?** The acceptance test is already written, RED, and encoding-audited — skip to Phase 2, but ENSURE the mandatory property/differential tests below exist (add them if the front-end didn't). Direct arrival (no front-end): run spec-tdd's Phase-1 **encoding audit** before dispatch (the Phase-3 attacker is post-GREEN and asks a different question — wrong-but-green impl — it does not replace the pre-dispatch encoding check).

As spec-tdd-coverage: ground it, behavioral black-box, MUST be RED (incl. the RED-purity check — scan the FULL error list; errors about EXISTING symbols are a defect in YOUR test), note the branch/exception surface — and spec-tdd's **spec-doc persistence** applies (no spec/plan/blueprint doc → persist one automatically, no prompt — v1.41.0; adversarial-grill arrivals already persisted the final decision spec at the gate). PLUS:
- **Property/invariant tests are MANDATORY** (money conservation, net-zero, monotonicity, no-silent-loss). Where an unbiased oracle exists (e.g. `BigInteger` for integer money), write a **differential property test**: random inputs, assert your result equals the oracle's. Oracles catch bugs hand-written cases miss.
- **Hole-class self-check (pre-dispatch)** — scan the acceptance test + its fixtures against the seven hole classes below before dispatch. Measured: on the run that produced this checklist, **13 of 20 attack-round holes were these classes** — each one costs an attack round (45–60 min) to discover late. (Rules stated tool-agnostically; examples are the Java/Mockito shapes they were measured in — instantiate for your stack.)
  1. **Mutable-state assertion** — asserting on a live object inspected AFTER the call cannot distinguish pre-call from post-call processing (an argument-captor's live reference mutates). Snapshot AT call time: deep-copy inside the stub's answer (`doAnswer`), assert on the snapshot.
  2. **Mocked-out funnel** — wrongness inside a mocked funnel passes green. Every production funnel the spec cares about gets ≥1 **wiring test** driving the REAL method (e.g. assert the state actually saved).
  3. **Entry wiring untested** — a public entry that silently drops its internal call stays green when only the package-private seam is tested. Drive the PUBLIC entry.
  4. **Fixture-shape gating** — a bare fixture lets production gates (`if (type != null)`, `if (missionId == null)`) bypass the branch under test. Fixtures are **production-shaped**: every production-required field set. The cheapest fix, the highest kill rate.
  5. **Structural equality erases identity** — `deepCopy` + `equals` cannot see aliasing. Where identity matters: `identityHashCode` / `assertNotSame`, pairwise on nested subtrees.
  6. **Property alphabet too narrow** — a generator over synthetic keys never exercises the production key names. Generators must include the real keys.
  7. **Copy depth** — a two-layer copy passes a literal deep-copy test when the spec means deeper. Recursive no-alias oracle + depth ≥3 generators.
- **Seed the attacker**: list the wrong-but-plausible impls you most fear ("silently wraps on overflow," "skips nulls and nets the rest," "accepts mixed currency"). The seven hole classes above ride as default seeds too — round 1 should try the highest-yield classes first, not rediscover them.

### Phase 2 — Delegate implementation to a subagent
Unchanged from spec-tdd-coverage: case-list BEFORE impl, acceptance test GREEN, unit tests red→green, per-class branch coverage with uncovered-line justifications — handoff carries the SPEC-DEFECT STOP clause (a defect in the TEST itself → the implementer reports SPEC-DEFECT — the correct outcome, not a failure to implement; production changes that exist solely to accommodate a test defect = a FAILED run; an arity/signature error on a symbol the requirement itself explicitly changes is NOT a test defect) and the SCRATCH ROOT path rule rides it unchanged. The attacker is a THIRD party — not involved here. **Context guard (v1.45.2):** spec-tdd's Phase-2 context guard applies to EVERY dispatch of this tier — the implementer AND both attacker parts are the family's longest-running dispatches (attack depth is hours-level). The RUN-STATE checkpoint block in the handoff, checkpoint-and-return past the budget line, and the session-side transcript tripwire (35–40% band) apply unchanged; the attacker's checkpoint artifact is its findings-so-far file, same duties, same inventory-first reconciliation on any continuation or rebuild.

### Phase 3 — Orchestrator verifies + dispatches the attacker
spec-tdd-coverage's checks (so SPEC-INTEGRITY holds: re-hash A2 == A4 BEFORE dispatching the attacker; the implementer must NOT edit the acceptance test, and the attacker writes a separate wrong-impl and must not edit it either; only YOU may strengthen it — always through the batch verification below), but REPLACE the orchestrator's self gap-check with an independent attacker:
1. Run the acceptance test + property tests yourself. Must be GREEN. (Property tests must have been RED before impl — else tautologies.)
2. **SPEC-DEFECT sweep** (from spec-tdd Phase 3): diff the returned production changes against the spec/plan — the subject is changes to code this dispatch did not create; the tell is a change no production behavior needs, existing only to satisfy the acceptance test (helper/compat constructors, renamed public methods, logic beyond what the spec asks for). Any accommodation → fix the acceptance test (your artifact: correct it, re-hash, note the correction) and restore production to the spec'd shape. Do this BEFORE dispatching the attacker — Part A attacks test strength and Part B hunts branches; neither diffs production against the spec.
3. **DISPATCH THE ADVERSARIAL SUBAGENT — TOP-TIER model** (independent context; review at attack grade — I19 names the top tier for every review/attack dispatch), from this template (fill its SCRATCH ROOT with the absolute repo-root path — the attacker works the real git tree, so its check is `git rev-parse --show-toplevel` equality):

   ```
   TASK: Attack an acceptance suite. You are an INDEPENDENT attacker — you did not write
   the test or the impl; independence is your entire value. TWO PARTS, in order:

   FILE TOOLS (standing rule): local files are read ONLY with Read/Glob/Grep (Bash cat as fallback); NEVER open file:// URLs with any browser tool (Playwright MCP, webReader, or similar); if native file tools seem missing or unloadable, STOP and report back 'missing file tools' — never improvise with a browser

   PART A — TEST-ATTACK. Input: the acceptance suite + each unit's INTENT. NOT the real impl.
     Write subtly-WRONG impls that still pass the test. CONSTRUCT AND RUN each one — an
     opinion is a rubber-stamp. If one passes, report EXACTLY which missing case let it
     through (one line, the acceptance case that would kill it).

   PART B — BRANCH-HUNT. Input: the suite + the real impl.
     List every branch (if/loop/null-guard/early-return/catch/boundary); mark each
     Covered/Uncovered with its case. Report any branch with no case — and any case that
     maps to no branch (filler).

   RUN ECONOMY — the build run is the unit of cost; batch it:
     - Mutants batch ACROSS independent files/units: apply the batch, ONE build run,
       attribute by WHICH test goes RED (each mutant is paired to the one test that
       closes it — design them so). NEVER batch two mutants in the same file: they mask
       each other (a false CAUGHT or a false HOLE). Same-file mutants run sequentially.
     - Screening runs only the related 2–3 test classes (e.g. gradle --tests filters or
       your build's equivalent); a mutant that survives its screen is confirmed on the
       VERIFICATION NET — related classes + DIRECT consumer suites — never the full
       suite (2026-12-30 ruling: the full suite is CI's; a distant test outside the
       net that already kills the mutant is a false hole, costing one bounded
       strengthening round — the breaker absorbs it).
     - Compress run output (gradle form: -q --console=plain | tail -5; use your build's
       equivalents); full output goes to your scratch log, status lines only in the report.

   HYGIENE — this tree carries uncommitted work:
     - Byte-exact restore: file-copy backup BEFORE mutating; restore by copying back.
       NEVER git write operations (stash/checkout can destroy never-committed units —
       read-only git like `git hash-object` is fine).
     - `git hash-object` after EVERY restore — it must equal the pre-mutation hash.
     - Preserve every wrong-impl + its backup under .spec-tdd/attack/round-N/ — the
       orchestrator re-applies them for batch verification.
     - Progress log: APPEND one line per experiment/unit (never rewrite the file).
     - The BUILD is the only oracle — IDE diagnostics (e.g. Lombok false positives) are
       noise, never evidence.

   SCRATCH ROOT: {absolute repo-root path} — every `.spec-tdd/` path you
   write (backups under .spec-tdd/attack/round-N/, the hole report, your
   progress log) is this prefix joined with a `/`, PASTED VERBATIM — never
   retype it, never resolve it against your own cwd, never hand-compose
   any other absolute form; mkdir -p plus output-redirect makes a typo'd
   path silently succeed, materializing a parallel tree no one sees
   (2026-09-18 W22 incident). Before the first such write: `git
   rev-parse --show-toplevel` must equal SCRATCH ROOT — a mismatch is a
   STOP-and-report, never a best-effort guess.

   RETURN: a HOLE REPORT file (.spec-tdd/attack/round-N-holes.md), one row per hole:
     id | unit/file | mutant (path + one-line description) | missing acceptance case (one
     line) | severity (critical / moderate / weak) | evidence log path
     + Part B's branch table + one status line per build run. Never pasted logs.
   ```

   - **Part ordering:** one dispatch, Part A then Part B (one grounding pass serves both). **`timebox`:** dispatch A and B as TWO CONCURRENT dispatches — A's impl-blindness is guaranteed by its INPUT (suite + intent only), not by the sequencing; the cost is one extra grounding pass, the saving is half the wall-clock — and **scope A to the change surface**: hand it the delta's entry points + the tests covering them BY NAME (never the diff text itself — A's impl-blindness is input-guaranteed and stays so), not the whole hardened suite. Post-batching the attacker's wall-clock is reasoning-dominated, and the run's change IS the delta; wrongness in old-surface behavior the delta never touches is pre-existing, not this run's product. The verification-net GREEN runs still guard the old surface, and CI's full suite remains the last net. The residual trade — a cross-cutting wrongness entering through old surface the delta only implicitly touches — is disclosed in the final report.
   - **Long-dispatch visibility (I19(e)):** the attacker is the run's longest dispatch (measured round-1: ~31 min on one unit; the consolidated multi-unit attack longer). Narrate ONE line to the user AT DISPATCH — what is attacked, which round of the cap, the expected duration. Where the harness supports background dispatches, run it backgrounded and instruct it to APPEND one progress line per unit to its evidence log as it completes each unit; poll every few minutes and relay a line per unit (no background support → the narration alone stands, degradation disclosed in the final report — never a silent multi-hour block). The per-unit progress lines are also your pipelining signal — step 4.
4. **Act, then loop — bounded by an attack-loop circuit breaker (mirrors the implementer's repair cap):**
   - **Severity floor (mirrors the dry-loop's):** only a **critical/moderate** hole opens the next re-attack round. Weak / contract-nitpick / spec-letter holes ride the residual list — they never buy a round (every round is a fresh TOP dispatch; a weak hole spending 45–60 min is the measured waste). Batched holes from one round count once — the round is one unit of investment.
   - **Draft while the attack runs (pipelining):** where the attacker is backgrounded, begin DRAFTING strengthenings for units whose holes have already reported — in scratch. NEVER edit the real tree's test files while an attack dispatch is live: the attacker's screening needs a stable GREEN baseline, and a half-written test under its hands reads as a false verdict. Apply the drafts when the dispatch returns.
   - **Strengthen:** the strengthenings are yours to write — or, at **≥5 holes in a round**, dispatch a MID-tier drafting subagent (input: the hole report + the acceptance test + intent; **BLACK-BOX — never the impl**; the brief carries the standing file-tools rule verbatim — local files are read ONLY with Read/Glob/Grep (Bash cat as fallback); NEVER open file:// URLs with any browser tool (Playwright MCP, webReader, or similar); if native file tools seem missing or unloadable, STOP and report back 'missing file tools' — never improvise with a browser) and review every assertion before adoption. The verdict gate never leaves you: review + the batch verification below are what keep the teeth (I4's escape hatch is the re-RED'd step, not literally your keystrokes).
   - **One-shot batch verification (replaces per-hole RED→GREEN, same guarantee):** apply the round's N preserved wrong-impls TOGETHER → ONE run → expect **EXACTLY the N new/strengthened tests RED** (each mutant ↔ its closing test; that is the attribution proof). Same-file mutants apply sequentially even here — the no-same-file-batch rule is absolute (masking). A count mismatch or an unexpected cross-RED = attribution failed → fall back per-mutant for the affected file only. Then restore byte-exact (file-copy), `git hash-object` verify, and run the verification net GREEN (related classes + direct consumers — never the full suite; 2026-12-30 ruling: CI owns it). A strengthened test that goes RED against the REAL impl was never a test hole — it caught an impl bug: route IMPL (I10), re-delegate (batched where several). Measured: 20 holes across 3 repair rounds at 1–2 build runs each.
   - **Each re-attack is a FRESH dispatch — never a continued conversation with the previous attacker:** it has now seen your strengthenings, its context is contaminated, and round 2 of the same context goes soft with ownership bias ("they fixed my findings"). The breaker's objective standard (below) already judges "same hole" across contexts.
   - **STOP when EITHER fires:** (i) **3 attacker rounds** run (`timebox`: 2), OR (ii) **the same hole on any two rounds** — judge "same hole" objectively: the same missing acceptance-test case re-failing (the case you wrote to close it is bypassed again), NOT a rephrased wrong-impl description. Mirrors the implementer breaker's objectivity (file:line + assertion, not free text).
   - **A user-lifted cap ≠ silent unbounded grinding:** when the human lifts the round cap, every round STILL reports its trail (round #, holes found/closed, residuals, elapsed time), and a NEW critical finding mid-loop returns to the human to confirm the investment before the next round dispatches. Lifting the cap licenses more rounds, not less reporting.
   - **Done clean** = the attacker cannot construct a wrong-but-green impl (the bar) — AND the terminal dry-loop (step 5) has dried. **Done enough** = the breaker fires with a residual hole → STOP and surface to the human: test hardened across N rounds + property/differential tests + the attacker's final report + the **residual risk** (remaining hole(s) + the weak-hole residual list); the human decides accept vs. further harden. Never loop past the breaker — a correctness-critical surface always has one more boundary.
5. **Terminal dry-loop audit (fresh contexts, rotating lenses, TOP-TIER model — I19).** The attacker loop passing is NOT done: one lens misses things another lens sees (observed: a passed attack loop, then a post-run fresh audit landed two deployment-lens BLOCKERs and two test-strength MAJORs). Dispatch independent read-only auditors, ONE lens per round, rotating. Hand each auditor FILES, not pastes (I19) — with the standing file-tools rule verbatim in every auditor brief (local files are read ONLY with Read/Glob/Grep (Bash cat as fallback); NEVER open file:// URLs with any browser tool (Playwright MCP, webReader, or similar); if native file tools seem missing or unloadable, STOP and report back 'missing file tools' — never improvise with a browser): the spec doc path (A15 — the fidelity lens's plan of record) + the diff/scope under audit (a declined or never-written spec doc falls back to paste — I19(c)):
   - **test-strength** — wrong-but-green impls the attacker didn't construct; deleting error handlers must break something.
   - **spec/plan fidelity** — impl vs the locked plan, clause by clause; intermediate-failure and recovery promises included.
   - **deployment/ops** — migration windows (old code × new schema; new code × old schema), environment-gated components, and for EVERY runtime object: how does it come to exist in EACH target environment? Ops docs/runbook claims true?
   - **production quality** — error handling, lifecycle convergence (does every state settle or does anything poll forever?), dead code, unused mocks.
   **Dry-loop breaker:** every round is a **FRESH subagent** (one lens per round, rotating). A round with ZERO BLOCKER/MAJOR findings (deduped re-finds don't count) is **CLEAN → stop there — both modes**. Otherwise dispatch the next round, up to the cap: **2 rounds** default, **5 with the `dryout` flag** (the flag's only difference). MINORs ride the report; they never extend the loop. Every adopted finding → fix → re-run the relevant verification (strengthened test → RED→GREEN or the step-4 batch form; impl fix → repair path) → next round. A finding whose fix requires deciding something the plan doesn't decide → the human (I12), never silently. **Cap hit and not yet clean → STOP and ASK the human (both modes):** "N rounds run, findings still emerging — continue hunting or stop here?" A yes grants exactly ONE more round — if it still finds, ask again; a clean round or a decline ends it. Frame the non-convergence as a signal, never a grind: (a) fixes are superficial — each round's fix is manufacturing new issues; (b) one lens category keeps producing findings — the lens list may be missing one; (c) the unit is too big and should be split. "No auditor can find anything" is prove-a-negative and is NEVER the bar — one clean round is. Dry-loop rounds are long dispatches too — same I19(e) visibility: narrate at dispatch, background + relay where supported.
   **`timebox` merged mode:** instead of the rotation, ONE round with ONE auditor covering **deployment/ops + spec/plan fidelity** over the full diff (the two lenses the attack loop does NOT already do — test-strength is the attack loop's own job; production-quality rides as MINORs unless a critical surfaces). Same severity floor, same clean-round rule, same disclose-the-degradation.
6. Surface to the user: acceptance test + property/differential tests + the attacker's final report + the dry-loop rounds' findings and residuals (not the impl) — plus a **novel-hole-shapes block**: every closed hole whose shape matches none of the Phase-1 seven classes (B1–B7) gets one structured line (shape / severity / which layer caught it / which layers missed it). Holes outside the known alphabet are the taxonomy's growth stock — fold one into the Phase-1 self-check and a whole class of future attack rounds retires (each late-found hole cost a round to discover).

## Run ledger (A16) — compaction-proof state

A full attack loop outlives one orchestrator context — measured: the 6 h run survived across TWO contexts, and what survived was the ledger, not memory. Keep the batch ledger (A16) as a **run ledger**: an append-only scratch file (e.g. `.spec-tdd/run-ledger.md`), one row appended at every phase/round boundary — phase, verdict, hash, holes opened/closed, residuals, elapsed — plus the loop's standing **iron rules** verbatim (byte-exact restore, no git writes, severity floor, breaker counts, timebox rungs). Written-ahead continuously, never reconstructed at handoff: a fresh context reads it and RESUMES (a row with no verdict = in flight — re-verify, don't blindly redo). Cross-context survival is by design, not luck.

## Multi-unit batches — consolidated attack

A batch of critical units (spec-tdd's Multi-unit loop routes each unit here, per unit) → **read `references/multi-unit-batches.md` NOW and follow it**: per-unit Phase-3 steps 1–2 stay per unit (a unit merges back only on its own green evidence); the ATTACKER and the terminal dry-loop CONSOLIDATE over the whole batch — dispatched as the FINAL WAVE dispatches, never after it merges (a unit reached not yet landed is skipped and revisited, never attacked half-landed); the circuit breaker judged PER HOLE; the accepted wall-clock-over-earliness trade; the consolidated `timebox` mode. Never a full attack loop + dry-loop per unit — that is the measured 5–8 h trap.

## Risk-tier
This IS the top tier: blast-radius-critical units get full phases + mandatory property/differential tests + the attacker loop until unbroken OR the attack-loop circuit breaker fires (3 rounds / same hole twice; severity-floored) — then surface residual risk. Below critical → use `spec-tdd-coverage` or `spec-tdd`; not this skill.

## Common Mistakes
| Mistake | Fix |
|---|---|
| Orchestrator or implementer does the adversarial review itself | Independence is the entire point. It MUST be a separate agent that never saw the test or impl being written. |
| Attacker sees the real impl before test-attacking | Give ONLY test + intent for Part A; impl only for Part B. |
| Attacker opines "test looks fine" without attempting a wrong impl | Require it to construct (and run) a wrong impl, or enumerate concrete codeable wrong-impl strategies. An opinion is a rubber-stamp. |
| Property test is a tautology ("result not null") | Require a real invariant or a differential oracle. Tautologies are green lies. |
| Strengthened test not re-run RED | After any strengthening, prove teeth via the step-4 batch verification: N mutants applied → exactly N RED → restore → hash → GREEN. No run on record = not strengthened. |
| Two mutants in the same file batched together | They mask each other — one short-circuits the other (false CAUGHT / false HOLE). Batch across files/units only; same-file mutants run sequentially. |
| Mutant "survived" its focused screen and was reported as a hole | Confirm on the verification net (related classes + direct consumers) — never the full suite (CI owns it, 2026-12-30). A distant test your screen skipped may still kill it — a false hole costs one bounded strengthening round, never a 30-min run. |
| Restore "looks right", no hash on record | `git hash-object` after EVERY restore, matching the pre-mutation hash — a mutant left behind contaminates every later verdict. |
| One-shot RED count mismatch waved through | EXACTLY N tests RED is the attribution proof. A mismatch (or a cross-RED) = fall back per-mutant for the affected file. |
| Attacker restored via git stash/checkout | The tree carries uncommitted units — git write operations can destroy them. File-copy backup → copy back → hash-verify. |
| A weak / contract / spec-letter hole opens a re-attack round | Severity floor: only critical/moderate buys a round. Weak holes ride the residual list; they cost 45–60 min each as rounds (measured waste). |
| The user lifted the cap → grinding rounds silently | Every lifted-cap round reports its trail (holes/closed/residuals/elapsed); a new CRITICAL asks the human before the next dispatch. |
| Orchestrator edits the real tree's test files while the attack dispatch is live | The attacker's screening needs a stable GREEN baseline. Draft in scratch; apply when the dispatch returns. |
| Hole report arrives as pasted prose | Structured file, fixed schema (id / unit / mutant / missing case / severity / evidence) — the orchestrator reads the table. Prose reports are how a run drowns its second context. |
| Drafting dispatch handed the impl, or its output adopted unreviewed | Black-box in (hole report + test + intent); orchestrator review + one-shot batch RED out. Otherwise it's a fourth author with no gate. |
| Progressive consolidated attack reaches a half-landed unit | Skip and revisit — a unit is attacked only when landed + real-tree GREEN. |
| `timebox` rungs applied silently | Each degradation (concurrent A/B, merged dry-loop, cap 2, diff-scoped Part A) is disclosed in the final report. |
| IDE diagnostics treated as test evidence | The BUILD is the only oracle — an IDE's Lombok false positives flooded a real run's context with hundreds of phantom errors. |
| Attacker loop runs past 3 rounds, or re-finds the same hole | The attack-loop circuit breaker (mirrors the implementer's) caps it: 3 rounds OR same hole twice → STOP and surface residual risk + the attacker's report to the human. Don't chase a moving target on a rich surface. |
| Re-attacks by continuing the same attacker conversation | Each round is a FRESH dispatch — the previous attacker has seen your strengthenings; its independence decays and it rubber-stamps its own fixed findings. |
| "The attack loop passed — done" | Step 5's terminal dry-loop exists because one lens misses another's findings (deployment/ops BLOCKERs survived a passed attack loop). Rotate lenses; stop at one clean round (capped at 2; 5 with `dryout`). |
| Dry-loop extended by MINOR findings | Severity floor: only BLOCKER/MAJOR (not deduped re-finds) opens the next round. MINORs ride the report — otherwise you audit the auditor's taste forever. |
| Dry-loop runs unbounded "until nobody finds anything" | Prove-a-negative; that is why ONE clean round stops the loop (capped at 2; 5 with `dryout`). Bounded dry, not exhaustion. |
| Cap hit with fresh findings still coming → residuals surfaced, called "done" | STOP and ASK the human whether to continue (both modes). Non-convergence is a signal — superficial fixes / a missing lens / an oversized unit — never something to grind through or wave off. |
| Used on non-critical work — or on everything money-ADJACENT | Blast-radius-critical units only (When to Use): an always-on top tier is pure token waste AND deafens the human to its residuals (I12 — signal fatigue is how gates die). |
| Skips the SPEC-DEFECT sweep — "the attacker will catch it" | The attacker attacks the TEST (Part A) and hunts branches (Part B); neither diffs the real production changes against the spec. Sweep first — a compat ctor passing green is a bent production, not a passing spec. |
| Attacker or dry-loop auditor dispatched MID-tier "to save tokens" | I19: every review/attack dispatch is TOP-tier — the economy levers are the implementer dispatch, file-based evidence, and batched runs (I19(f)), never the verifier's tier. |
| Full attack loop + dry-loop per unit on a multi-unit batch | Consolidate: per-unit Phase-3 steps 1–2 only; the attacker + dry-loop run ONCE (dispatched as the final wave dispatches; breaker per hole). Per-unit full cycles are the measured 5–8 h trap. |
| Consolidated breaker treats the batch as one hole-space | Judge per hole: the same unit's missing case re-failing parks THAT unit's residual; other units' holes don't burn its rounds. |
| Multi-hour silent attack block — the user can't tell work from a hang (observed: 3 h read as stuck, output trickling every ~10 min) | I19(e): narrate what/round/duration at dispatch; background the attacker where supported and relay per-unit progress from its incremental log. |

## Red Flags — STOP
- Adversarial step done by the orchestrator or the implementer.
- Attacker returns a verdict with no attempted wrong-impl and no branch list.
- Property/differential tests absent or trivially tautological.
- A hole was found but the test was not strengthened and re-attacked.
- Mutants batched within one file; or a restore with no matching `git hash-object` on record.
- A strengthening adopted with no batch-verification run on record (N applied → exactly N RED → restore → hash → GREEN).
- A weak hole opened a new attack round — or a lifted cap is grinding rounds with no per-round trail.
- The attacker loop is still running past 3 rounds, or the same missing case re-failed after you closed it. (STOP — attack-loop circuit breaker; surface residual risk to the human.)
- Real-tree test files changed while an attack dispatch is still running.
- About to declare done with no terminal dry-loop on record — or the dry-loop is being extended by MINORs, or re-finding a deduped known residual — or the cap was hit with live findings and the human was never asked.
- A multi-unit batch is running (or about to run) a full attack loop + dry-loop per unit — consolidate (dispatch as the final wave dispatches) instead.
- Used on non-critical code — or on the whole fintech codebase because everything touches money.
- Entered with no user authorization on record and no direct invocation — the I22 backstop: STOP and ask.
