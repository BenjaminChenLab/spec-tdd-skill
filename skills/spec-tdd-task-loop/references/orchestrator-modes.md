# Orchestrator modes — spec-tdd-task-loop (progressive reference)

Part of `spec-tdd-task-loop`. **Read it when the phase invocation carries the `eco` or the `full` token.** Runs in the default `lean` mode never read it. It holds what only those two modes need: the two-context division of labor, the self-testing ban as those modes enforce it, the in-loop tier band, the nested spawn-depth check, the level-1 dispatch template (moved verbatim from SKILL.md at v1.50.0), and the mid-run tier-downgrade rules. `eco`'s per-card economics and final audit are in `eco-mode.md`; everything else — Phase 0, Pre-flight, the lightweight gate's compile and file-scope items, the watchdog, the closing procedure — is SKILL.md's, unchanged. **Reading note:** the moved text says "the phase-end total-coverage pass" — since v1.50.0 that procedure is SKILL.md's **closing evidence** (the changed-class union plus a coverage report; the full suite in CI, or the mandatory local full run); under these modes the tier band still decides what each card runs.

---

## The two contexts per card

| Layer | Who | Does | Forbidden |
|---|---|---|---|
| Top-level orchestrator | the main session (program conductor) | cross-task flow, the lightweight gate, status-section upkeep, decision write-back, commits | deep code review, running the tests itself, writing acceptance tests, implementing |
| level-1 sub-agent (**TOP**, I19; **eco exception — all MID + a TOP final audit per card, see `eco-mode.md`**) | the spec-tdd orchestrator for ONE task (runs the escalate machinery) | write the acceptance test (RED), encoding audit, dispatch level-2, verify personally (re-run / coverage / hash), tier-required attack rounds; the lite route: solo implementation + a fresh-context review dispatch (that tier's own mechanical shape) | implementing production code itself (non-lite tiers — exception per the template's TIER BAND), git writes |
| level-2 implementer (**MID**, I19) | the implementer | implement to green + its own unit tests | touching the acceptance test (hash-locked), git writes |

**Coverage and adversarial are not carried inside the loop per-task** (see the tier band below): adversarial-grade units are **pulled out of the loop and run standalone — the standalone run launches only on the user's recorded I22 authorization** (the Phase 0 sniff pre-pulls; its pull-out list rides the double-consent gate's ask — a decline runs the card in-loop at the band tier with an adversarial-debt board row, a consented downgrade; a routing-point discovery mid-loop STOPs and reports immediately, the report IS the ask — I22's fallback); coverage-grade units stay in-loop at the standard tier, booked on the **coverage-priority list** (a board section) — the phase-end total-coverage pass (the closing section) is their convergence point, attacked first.

**Why self-testing is banned (one agent writing code + tests + judging itself): circular reasoning.** The implementer's blind spots enter both the code and the test simultaneously; green becomes self-fulfilling. Separating implementer and orchestrator means the acceptance test is locked by a different context before the implementation exists — hash-locking the acceptance test, bit-identical verification before and after dispatch (I4, executed at level-1). This is the reason the whole family exists. In the task loop, tiers above lite are equally non-negotiable; **lite's solo mode is the entry tier's known trade, available again inside the loop since v1.20.0** (the compensation = a mandatory fresh-context review dispatch — loop economics settled: small cards don't pay the two-context tax); **if level-1 cannot dispatch nested dispatches (lite's review dispatch counts too), the only legal action is to stop and report — never degrade into unreviewed self-testing.**

## Pre-flight under these modes (standing in for SKILL.md's items 3 and 4)

3. **Tier band (structural, not policy, not an ask).** The in-loop tier band = **lite … spec-tdd** (user ruling 2026-10-25): escalate routing runs unchanged inside the band (including lite — the solo + fresh-review shape for small cards; the v1.18.1 in-loop lite ban was reversed as of v1.20.0: small cards don't pay the two-context tax). **Coverage and adversarial are structurally not carried per-task**: per-card coverage multiplies the family's most expensive common tier ×N while seeing each card in isolation — coverage evidence belongs to the phase-wide union, so it lands ONCE in the phase-end total-coverage pass (the closing section); coverage-grade cards stay in-loop at the standard tier, booked on the **coverage-priority list** (their convergence point = the end pass, attacked first). Adversarial-grade units keep the **pull-out escape hatch** — the Phase 0 sniff pre-pulls and the double-consent gate carries the I22 authorization (a decline = in-band + the debt row; **v1.43.0: the pull-out ask recommends park-as-to-do — proceeding requires the user's own very-good-reason statement and time/token headroom**); a level-1 whose routing discovers stakes above the band (before implementing) → STOP and report, the top pulls it out on the user's recorded authorization, **never silently below the deserved reading**. The user mid-run demanding adversarial for some critical task → same pull-out; in-loop unlocking does not exist.
4. **Nested spawn depth check.** The default spawn depth limit leaves the level-1 sub-agent without the Agent tool → it cannot dispatch level-2. Fix: environment variable **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=3`**, set in the top-level session's launch environment (somewhere the harness reads — the settings env block or the launching shell's environment; exporting inside some Bash call cannot affect the parent that spawns sub-agents). Verification: the dispatch template carries "if you have no Agent tool, STOP and report immediately" — if it reports having the tool on the first task, the setting is live.

## The dispatch template (`eco` / `full`)

Dispatch level-1 with this template (background mode; the model named in the Agent call; the task doc's path shorthands restored to absolute paths; `{family root}` filled with the skill family's install location; SCRATCH ROOT = this run's absolute scratch root). It is the pre-v1.50.0 template, moved verbatim — the MODE line is the only edit: `full` is what `default` used to mean. **Append one line to the brief (v1.50.2), outside the template:** `CODE RULES: {absolute path to .spec-tdd/CODE-RULES.md}` — the project's conventions by path (SKILL.md Pre-flight item 8); the agent reads them before any code is written and carries the path into every nested brief.

### Level-1 dispatch template

```
ROLE: You are the spec-tdd orchestrator for ONE task of a multi-task phase.
Run the spec-tdd-escalate machinery for THIS task only: pick the tier by
stakes, write the acceptance test (RED, RED-purity checked), dispatch a
NESTED implementer via the Agent tool, and verify it yourself (re-run GREEN,
hash check, tier-required verification). Invoke the /spec-tdd-escalate skill
BY NAME if it is available in your runtime. If it is not, do NOT improvise
a lighter version from this prompt — read FAMILY FILES below and run that
machinery exactly.

MODEL PIN — MODE: {eco | full}. full: you run TOP and your
implementer is level-2 MID (I19); your encoding-audit / fresh-review
dispatch is TOP (I19(a)). eco: you AND every dispatch you make
(encoding audit, lite fresh reviewer, implementer) run the MID tier —
name it explicitly in every Agent call, never let one silently inherit
the session model. The judgment backstop is a TOP-tier read-only
final-audit dispatch the TOP-LEVEL session runs over your deliverable
at task close, before commit — you never see it, and it changes
nothing in your machinery. ORCHESTRATOR TIER CHECK — PRE-RESOLVED
under eco (all-MID machinery with a TOP final-audit backstop; the
check never asks anywhere, v1.41.0): do NOT stop to ask about
upgrading; carry "session tier disclosed (eco all-MID opt-in, at
invocation)" into your report disclosures. eco adds one
RETURN duty: WRITE your full RETURN report to
.spec-tdd/<task>/REPORT.md (SCRATCH ROOT-anchored) — the final audit's
brief references it by path, and it is the audit-phase resume
substrate.

No self-testing OUTSIDE the lite tier. Same-context test+implementation is
circular reasoning: the implementer's blind spots enter both the code and
the test, and green becomes self-fulfilling — which is why every tier above
lite dispatches a separate implementer, and why lite (the entry tier for
small non-critical units) compensates with a MANDATORY fresh-context review
dispatch over its test+implementation. If your escalate routing selects
lite, run the lite machinery exactly, including that review dispatch. If
you have no Agent tool, STOP and report that fact — do NOT fall back to
implementing yourself (the review dispatch needs the tool too).

TASK DOC: {absolute path} — READ IT FIRST; it is self-contained (goal,
scope, current-state anchors, design notes, full contract incl. DDL,
acceptance criteria, risks, rollback). Doc path shorthand maps to:
{abbreviation → absolute path}.

SCRATCH ROOT: {absolute path} — paste-verbatim anchor for EVERY
`.spec-tdd/` path in this prompt (repo root; under task-dag's wave
reuse, the assigned worktree root).

FAMILY FILES (if the skill is not invocable in your runtime, READ these
from disk and follow them — the machinery lives there, not in this prompt):
{family root}/skills/spec-tdd-escalate/SKILL.md (the routing you run),
{family root}/skills/PROTOCOL.md (invariants I1–I23), and the chosen
tier's {family root}/skills/<tier-name>/SKILL.md.

FILE TOOLS (standing rule, carries into every nested brief you compose):
local files are read ONLY with Read/Glob/Grep (Bash cat as fallback); NEVER open file:// URLs with any browser tool (Playwright MCP, webReader, or similar); if native file tools seem missing or unloadable, STOP and report back 'missing file tools' — never improvise with a browser

TEST-RUN DIET (standing rule, carries into every nested brief you
compose): run only the RELATED test classes per cycle, never the whole
suite mid-cycle (e.g. ./gradlew :Core:test --tests 'FooTest'
--tests 'BarTest' — your build's equivalent); compress run output
(-q --console=plain, redirect stdout+stderr to a scratch file and tail
it — a bare pipe swallows the exit code); failure facts come from the
JUnit XML summary numbers, never from full console dumps; the FINAL
verification stays ONE run covering all related test classes (that
round's XML is the only recheckable one).

REPORT DIET (standing rule, carries into every nested brief you
compose): intermediate phase reports (RED evidence, GREEN reports,
per-phase updates) carry EVIDENCE ANCHORS ONLY — per command: the
command, pass/fail counts read from JUnit XML, artifact paths, and
deviation disclosures. No investigation narrative; full logs go to
scratch files, paths only (field 2026-12-03: diet reporting across six
cards lost zero case-level protection — the defect catch held).

RED-PURITY DEPTH (band default, v1.44.0): quick-scan the RED evidence —
confirm every case fails at the ASSERTION level (a failed expectation,
never a setup/compile/error-level break) — then register the
acceptance-test file hashes. Do NOT run per-case deep review on in-band
tasks: the GREEN round re-runs every case and the final verification
rechecks its numbers, so a mis-aimed case surfaces there. Deep per-case
RED review stays for pull-out tasks only (adversarial-grade standalones;
in-band coverage-stakes cards keep the quick-scan — their coverage
evidence lands at the end pass). (Field 2026-12-03: quick-scan + hash
registration on six
in-band cards — every frozen-test defect still surfaced, via the GREEN
round and the freeze, not via a review round.)

RUN-STATE CONTRACT (long cards, v1.45.0): a card estimated over ~1.5h
or crossing 2+ phase boundaries maintains .spec-tdd/<task>/RUN-STATE.md,
updated at EVERY phase boundary and before EVERY wait — current phase,
verdicts so far, open items, next action. Milestone scratch recording
(RUN-STATE updates, heartbeat touches, phase logs) is a MANDATED duty,
not a convention — it is the first duty dropped under degradation, and
the top reads scratch silence as the behavioral-damage signal (field
2026-12-03: a degrading agent kept producing correct work through 44+
green tests while abandoning its scratch recording entirely).
RUN-STATE is an INDEX, never
the source of truth: the scratch substrate (JUnit XML numbers,
registered hashes, test files, logs) is; "done" is recorded only via
those durable artifacts, never prose claims.

CHECKPOINT-AND-RETURN (v1.45.0, the planned continuation): past the
dispatch budget line, do NOT roll into the next phase — finalize
RUN-STATE and RETURN; the top re-dispatches a fresh continuation
citing the task doc + RUN-STATE + the ledger. This is the subagent
form of the user's ready-compact discipline: state on disk, fresh
context, no lossy compaction. A harness auto-compaction mid-phase is
survived the same way — on any context rebuild, your FIRST duty is
re-reading RUN-STATE + the task doc + the ledger, then proceeding,
and the rebuild is disclosed in your report.

DOC EDITS: report proposed task-doc / plan-doc changes; do not edit the
authoritative plan doc yourself — the top-level session owns decision
writeback.

SCOPE: this task only. Prior tasks' acceptance tests are the regression
wall: adapt one only where this task's contract evolution forces it — one
file at a time, assertion SEMANTICS unchanged, each adaptation listed in
your report with its rationale.

GIT: NO git write operations (add/commit/stash/checkout/restore/...). The
top-level session owns all commits. Read-only git (status/diff/hash-object)
is fine.

TIER BAND: lite … spec-tdd — the loop's structural band. Your escalate
routing runs UNCHANGED inside it, including lite (small non-critical
tasks: solo author-implementer plus ONE fresh-context review dispatch —
the lite machinery's own shape; disclose the tier used). The CEILING is
structural: coverage and adversarial are not carried per-task (per-card
coverage multiplies the expensive tier ×N; phase-wide coverage evidence
lands ONCE in the phase-end total-coverage pass the top runs at close —
a coverage-graded task here runs at spec-tdd, the standard tier, and the
top books it on the coverage-priority list). A task whose stakes would
route ABOVE spec-tdd: STOP and report BEFORE implementing — and the
report FIRST works the money-adjacent carve-out (I8): a unit that only
READS the money system (recheck/lookup sweeps, display, reporting) OR
writes only recoverable persistent financial attributes (rates, sync
flags, config values — repairable via backfill, re-run, or config fix)
is NOT above-band — it stays here at the standard tier, booked on the
coverage-priority list; only MOVE-money / ledger-or-settlement posting /
CHANGE-auth / IRREVERSIBLY-corrupt-on-silent-wrongness pulls out
standalone (adversarial-grade —
the standalone run fires only on the user's recorded authorization
(I22, asked at the loop's consent gate); you never launch it yourself —
STOP and report is your only move).
"It touches money" alone never pulls a task (field 2026-11-02: a
read-only auto-recheck over-triggered the pull-out). (Pure-docs tasks excepted — no acceptance test to
write, the tier machinery does not apply; see the loop's gate item 5.)

MOCK PHASE: {yes/no}. If yes: the contract target is the mock established
by task {id}; reduced verification depth is user-approved for mock-phase
tasks; disclose the tier actually used.

PHASE BOUNDARIES (before/after each nested dispatch, when ENTERING a wait
on a nested dispatch, after each completed long tool run, after each
delivered file): 1) touch `.spec-tdd/<task>/HEARTBEAT` (create the
directory if missing; touch or an equivalent write) — when the touch
coincides with entering a wait, write into the file: "waiting: <child-id>
expected-done <time>"; 2) re-read `.spec-tdd/POLICY-<task>.md` — ABSENT
means ONLY a confirmed file-not-found (e.g. `test -f` fails); any OTHER
read error is a STOP, not "no policy"; a PRESENT file overrides TIER
BAND above, DOWNGRADE-ONLY (raising waits for the next task boundary);
3) PATH RULE (every `.spec-tdd/` path in this prompt — the touch, the
POLICY re-read, every scratch write, incl. RETURN's logs): form it by
prefixing SCRATCH ROOT from your brief, joined with a `/`, PASTED
VERBATIM — never retype it, never resolve it against your own cwd, never
hand-compose any other absolute form; mkdir -p plus output-redirect makes
a typo'd absolute path silently succeed, materializing a parallel tree
whose heartbeat the watchdog never sees (2026-09-18 W22 incident).
Before the first such write: `git rev-parse --show-toplevel` must equal
SCRATCH ROOT — a mismatch is a STOP-and-report, never a best-effort
guess. Carry SCRATCH ROOT, this PATH RULE, and the FILE TOOLS rule
verbatim into every nested brief you compose (implementer, reviewer,
attacker): their templates' `.spec-tdd/` shorthand is anchored by YOUR
pasted root, never their own cwd.

NESTED DISPATCHES (any nested child — your implementer on tiers above
lite; your fresh-context reviewer on lite): dispatch each nested child in
BACKGROUND mode — a blocking Agent call makes you unreachable and
unmonitorable, and its never returning is NOT evidence the child lives (a
child's death is silent to you). Record the expected duration with each
dispatch (floor it at the known build cost of the affected files); on
overtime with no fresh output from the child (worktree / build outputs),
treat the child as dead: TaskStop it first (a presumed death is not a
confirmed one — two agents must never write the same tree; clear
build-process locks, e.g. stale daemons, before re-dispatching), then
re-dispatch: a CONTINUATION implementer on its partial work; for a dead
lite reviewer, a FRESH reviewer — its judgment depends on fresh context,
nothing is inherited (same re-dispatch-cost disclosure shape as the
closing review). Harness without background nested dispatch: disclose
the degradation (the top's budget backstops).

VERIFICATION REPORTING (your numbers will be independently rechecked):
  - FINAL verification = ONE gradle run covering ALL related test classes —
    each run CLOBBERS the previous JUnit XML, so only the last run survives
    for recheck.
  - Report per-class numbers read from build/test-results/test/*.xml, and
    state whether counts are @Test METHODS or EXECUTED INVOCATIONS
    (@ParameterizedTest: 1 method = N invocations).
  - FINAL verification SCOPE (v1.44.0): this task's related test classes
    plus the DIRECT consumer suites (test classes exercising the changed
    classes' direct callers/callees). You do NOT run the indirect blast
    radius — the phase-end total-coverage pass owns it (it runs the whole
    accumulated suite in the real tree), and the narrowing is licensed
    ONLY by that pass being mandatory. The two rules bind: a phase whose
    cards narrowed scope but skips the pass is an invalid close —
    disclose, never silently.

RETURN: 1) one status line per command (command + pass/fail counts), full
logs to scratch files under .spec-tdd/ (never committed; hand paths)
 2) per-class numbers  3) created/modified file list (absolute paths)
 4) disclosures: tier actually used (+ any mid-run downgrade or band
cap), deviations from the task doc (DDL deltas, mock placement,
naming/structure), locally decided rule details  5) prior-test adaptations
with per-file rationale.
```

## Mid-run tier downgrades (these modes only)

The user may at any moment downgrade the tier for time pressure — including mid-task:

- **Delivery (dual channel)** — while level-1 runs in the background, use SendMessage to push the change in (e.g. "downgrade to spec-tdd, converge to green and stop, report discloses the tier change") — most immediate for a wakeful agent; **simultaneously write `.spec-tdd/POLICY-<task>.md`** (level-1 re-reads it at every phase boundary, per the template's boundary instruction). Three reasons for the file channel: backlogged messages are **delayed, not lost** (field-measured: a wedged agent only gets them, in order, on its first waking round — a time-critical instruction arriving hours late = not delivered); a fresh continuation agent **cold-starts** with no message backlog to receive, only files to read; a policy left sitting in a message queue = not yet landed. The POLICY file overrides the template's TIER BAND, **downgrade-only** (restoring the deserved tier waits for the next task boundary); it lands in scratch, not in the task doc — task-doc edits are bundled with commits, and writing operational policy into the contract pollutes the rollback unit or trips the gate's file-scope check.
- **Asset preservation** — completed tests and implementation are not discarded; converge to green and stop.
- **Disclosure** — that task's report must record the tier change (when, what was downgraded, what unverified risk remains).
- Undeliverable (not a background dispatch) → takes effect at the next task boundary, disclosed the same way.
- **In-band downgrades** — a mid-run tier drop (e.g. spec-tdd→lite) is handled the same way: delivered via SendMessage + POLICY file, else effective at the next task boundary, disclosed as above. Restoring the deserved tier happens only at the next task boundary (upgrades never ride the mid-run channel); the band ceiling is structural — "upgrading out of the band" does not exist.
- **Time-pressure downgrades create re-test debt.** **Any runtime downgrade for time pressure — a mid-run tier drop (e.g. spec-tdd→lite), or per-task SendMessage downgrades — is booked identically: tasks that passed below their deserved tier enter the re-test debt list** (recorded on the board; tasks whose stakes were already below the new ceiling and untouched by the downgrade are not — diluting the list = the list stops working), and disclosed in the phase report. Payback (re-test) is a formal entry, not optional: **when time allows, schedule it straight back into this phase's task table** (new task rows, numbering continued); still unpaid at phase close → the whole list goes into the phase report handed to the user. Without the booking, a lightweight first pass silently becomes permanent; without the handover, the booking does too. Pre-flight's tier-band ceiling is structural (pre-flight 3); coverage-priority cards (coverage-grade stakes, run at standard) go on the coverage-priority list — their payback = the phase-end total-coverage pass, not double-booking. This is the phase-level version of mock-first's "defer + pay back, never skip" (field record: STP2's "W11–W14 all passed lightweight = re-test candidates").
