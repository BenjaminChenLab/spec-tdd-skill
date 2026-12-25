---
name: spec-2nd-opinion
description: Use when the user says "spec-2nd-opinion", or a plan/design/ordering has been settled by grill or discussion (pre-implementation) and the user wants an independent audit before committing to it, or an ALREADY-IMPLEMENTED change (a finished branch, a commit range, an unmerged diff) needs that same independent audit. Dispatches ONE read-only auditor subagent to verify the plan's claims against the codebase; the final plan is presented only when orchestrator and auditor agree.
---

# spec-2nd-opinion

**REQUIRED BACKGROUND:** A plan exists and has been grilled/discussed to a settled state — the work items, their order, and the rationale are decided; anything still owned by the user is explicitly listed as a **pending user decision**. (Or, in the implemented-change lane: a finished change set exists, with its spec docs — the lane section below.) This skill does not grill and does not implement. It audits the plan — or the implemented change — then presents the final plan, or the findings report — or the honest disagreement.

## Overview

Same-context blind spots are the failure mode this skill exists to catch: the session that designed the plan verified it with the same assumptions it was built on. **Independence is the one thing a diligent same-context agent cannot give itself.** You dispatch ONE read-only auditor with a falsifiable brief; the plan ships only when you and the auditor agree.

**Core principle: audit, then gate.** The auditor verifies *facts, interactions, and grill coverage* (claims vs the actual codebase, blueprint-vs-code drift, cross-item risks, ordering, dimensions the plan decides nothing about — the question nobody asked) — never re-litigates user-owned decisions (the WHAT, I12's territory): pending decisions ride the brief and the auditor may only flag their *consequences*; an **absent** decision is surfaced as a new pending one, never proposed-and-settled (flagging the gap is fact-hunting; filling it is the human's).

## When to Use
- User says `spec-2nd-opinion`.
- A settled plan (design doc / blueprint / agreed ordering of work items) is about to be committed to, and the user wants a second, independent set of eyes first.
- The plan rests on factual claims about the codebase ("X is not implemented", "Y already supports Z", "these two items don't interact") that are cheap to verify and expensive to be wrong about.
- An **implemented change** — a finished branch, a commit range, an unmerged diff — needs the same independent audit (before it is kept, merged, or used as a base): the **implemented-change lane** below (v1.48.0).

**When NOT to use** — route elsewhere:
- The plan still has ungrilled decision gaps → grill first (`grill-spec-tdd` family); auditing a fuzzy plan just certifies fuzz.
- Implementation is done and needs **its acceptance tests run** → the tier ladder (`spec-tdd` …), not this. A finished change that needs an **independent audit** → the implemented-change lane here, announced — never the plan flow silently reused.
- A run still inside a driver (`spec-tdd-supervisor`, task-loop / task-dag) → that driver's own final review; the lane is for a change set with no driver in flight.
- The user wants a third adversarial opinion too → `spec-3rd-opinion` (this skill + a second, adversarial auditor).

## Pre-flight — orchestrator tier disclosure (I21)

Before any work, check the model THIS session runs as. A run's judgment — here: distilling the falsifiable brief, merging the verdicts, arbitrating the disagreements — executes entirely in the orchestrator's own context; I19 pins the auditor dispatch TOP, but nothing can upgrade the session itself. **The check never asks and never stops** (maintainer ruling 2026-11-25): **top tier — or any tier above it — in use, or no higher tier exists → silent, move on.** (Tier map, maintainer ruling 2026-10-13: TOP = the top workhorse tier — opus-class; the flagship-experimental tier above it, fable-class, is never required for a pin.) A non-top session → ONE announcement line — "non-top session — proceeding at this tier; disclosed in the final plan's disclosure" — then continue; the run never sits waiting on a tier answer (upgrading is the human's own `/model` decision).

## The flow

### Step 0 — Preconditions (stop if unmet)
1. The plan is settled: items + order + rationale written down (a blueprint doc, or a distilled summary if it lives only in conversation — persist it first, I17's spirit: a plan settled only in conversation is not auditable at distance). In the implemented-change lane the counterpart is: the change set is identified and its spec docs are on disk (none exists → the lane's item 1 persists a statement of intent first).
2. Open **user-owned decisions** are enumerated as pending, not silently defaulted.
3. Nothing has been implemented yet — or the entry is the **implemented-change lane**, declared at entry and announced in one line (the lane section below). In between — a plan plus an already-written piece (e.g. an uncommitted fix) — that piece is declared in the brief as an auditable work item.

### Step 1 — Distill the audit brief
The brief is the auditor's entire world. It must contain, in order:

1. **Background** — repos/paths involved, established facts *each with its evidence* (log analysis, DB query, file:line — the auditor re-verifies what's cheap, takes the rest as given and says so).
2. **The plan under audit** — the work items, the proposed order, and the rationale — stated as-is, never pre-defended — **carrying the scope ruling** (v1.48.0; field origin 2026-12-17: a brief silent on scope left the auditor to draw its own boundary, and it excluded a HIGH item as "not written by this change"). Three lines the orchestrator writes BEFORE dispatch — silence hands the auditor the pen:
   - **The exact surface** — for a plan, the files / tables / endpoints it will touch; for an implemented change, the commit range or file list, computed by the orchestrator (never left for the auditor to guess).
   - **Pre-existing code the change relies on but does not write** — *seams-only* (the seams named) or *wholesale re-audit*: the orchestrator rules it. A ruling that is genuinely the user's rides as a pending decision and the auditor reads seams-only meanwhile; either way, a seam the change's safety depends on is read for what it actually enforces (lens method rule 4 below).
   - **Out of scope** — listed explicitly, one reason each.

   The auditor's report OPENS by restating the scope and naming anything it excluded on its own; an exclusion the ruling did not list is a disagreement to resolve (Step 3), not a note to read past.
3. **Claims-to-verify** — the falsifiable factual assertions the plan rests on, each with a pointer (file/symbol/table) where checkable.
4. **Checklist** — at minimum: (a) per-claim verification, (b) blueprint-vs-code drift (docs older than recent changes to the same region — check dates/commits), (c) cross-item interaction risks, (d) ordering verdict with the strongest counter-argument, (e) one risk nobody listed, (f) **grill-coverage hunt** — a materially-relevant dimension the plan has NO decision on (the question nobody asked: rollout window, abuse/fraud, scale, state transitions — materiality, not exhaustion), surfaced as a **pending decision** with its consequence, never proposed-and-settled (absence is a fact to flag; the WHAT is the human's, I12).
   **(f)'s rationale form (v1.50.1; field 2026-12-25: a plan carried two rules that contradicted each other — a numbered decision and a standing constraint — two audits passed it, and a later whole-diff review enforced the unwritten one).** For every decision and every standing or task-doc rule whose text says "must, otherwise X": where does X come from — the requirement, code / docs / config, or the user's recorded words? A consequence found nowhere is the plan author's belief: surface it as a pending decision with its consequence, never settled by the audit. And read each task-doc rule against the decisions section — a rule no decision supports, or two plan rules that contradict each other, is a finding regardless of which one looks safer.
   **Plus the mandatory security lens — five questions over the change's surface** (for a plan audit: the surface the plan creates or touches — read the code it will modify as it stands today; in the implemented-change lane, the ruled change set's actual diff), each answered in the standard findings format (VERDICT + `file:line`); a "no such code" answer must name the search actually run (I16's rule — the attack attempted):
   1. **Credentials** — every credential/token/secret the change creates, moves, or returns: where does it live (server / cache / browser / logs), how long does it live, and what can its bearer do? A high-privilege credential leaving the server without a threat-model backing it = a finding.
   2. **Trust** — identity / authorization / money-relevant facts read from a token / JWT / request payload instead of the DB or a server-side computation (signature-verified ≠ content-true).
   3. **Exposure** — new endpoints, new response fields, new log lines: what do they leak (internal topology, credentials, PII), and what do they require (an authorization check or anonymous)?
   4. **Boundaries & failure direction** — attacker-controlled input feeding an unbounded cache/map; exception paths that fail open (swallow the error and proceed) where the surface must fail closed; new queries missing corporate/entity scoping.
   5. **Degradation** — every dependency (cache, pool, upstream service): does it fail open or fail closed when down, and is that consistent with the plan's (or the doc's) ruling?

   **How each question is answered — four lens method rules (v1.48.0; field origin 2026-12-17: a leaked token under-graded from the project's own capability notes, a fallback lane left unexamined, a cited defense never read). Wherever the five questions are carried — this skill, `spec-3rd-opinion`'s Brief B, the supervisor / secretary / lite / task-loop review briefs, a custom dispatch — these ride with them:**
   1. **Full capability before any grade.** For a credential the change did not issue itself (an upstream identity provider's token, an API key, a signed handle), "what can its bearer do" comes from the ISSUER's real permission surface — the provider's app-client / scope / attribute-write settings and the full API set that token type can call — never from the project's own docs or spike notes, which list only what the project uses. Settings not readable in the repo → grade on the provider's documented DEFAULTS (the permissive reading) and name the setting to confirm. For a credential the change issues itself, enumerate by searching where it is ACCEPTED (every verifier / consumer), not where it is issued.
   2. **Grade = the worst traced consequence.** A finding's severity is the worst consequence reachable through a chain traced to a concrete call (credential → what it can change → what that change unlocks); the finding names that chain in one line. Anchors: **HIGH** — an attacker obtains or does what they must not be able to, or a must-block control becomes bypassable, under preconditions an outsider or an ordinary user can meet; **MEDIUM** — real exposure that needs a further precondition (another credential, a config state, volume); **LOW** — information disclosure, hygiene. A chain not traced to its end → the grade is marked **PROVISIONAL** with the untraced step named (Step 3 completes it); an untraced payoff never quietly lowers a grade.
   3. **Every lane, per must-block control.** For each control that must block (auth, MFA, lockout, quota, scope checks), list every route that reaches the protected asset — primary lane, fallback / legacy lane, agent / service lane, flag-off lane — and answer per lane. "The primary lane is sound" generalizes to nothing.
   4. **A cited defense is verified.** The moment a verdict leans on a defense ("cannot — X rejects it"), X is in scope: read what X actually enforces — which checks, which token types / issuers, which failure direction. An unread defense is a claim, not evidence.
5. **Output format demanded** — per item: VERDICT (confirmed / refuted / partially) + `file:line` evidence; final section "AUDITOR POSITION": agree / disagree with the plan + required amendments + missed risks. **Every "OK" must name the attack attempted** (I16's rule — no rubber-stamping). In the implemented-change lane the final section is the ranked findings report (the lane section below).
6. **The standing file-tools rule, verbatim** — local files are read ONLY with Read/Glob/Grep (Bash cat as fallback); NEVER open file:// URLs with any browser tool (Playwright MCP, webReader, or similar); if native file tools seem missing or unloadable, STOP and report back 'missing file tools' — never improvise with a browser (global CLAUDE.md does not reach dispatched contexts — the brief is the carrier).

Never include expected verdicts or your confidence — that's contamination, not context.

### Step 2 — Dispatch ONE auditor, read-only
- Agent type: general-purpose (or equivalent). **Read-only**: the brief says so explicitly (no file modifications, no git writes).
- Model: **TOP tier** (I19(a) — this is a review dispatch).
- Background mode; announce to the user what is being audited (and the lane, when it is the implemented-change one), that results arrive by notification, and the coarse wall-clock estimate — the same minutes-to-tens bound that governs the death re-dispatch below (expectation management, not a promise). **You know nothing about its results until the completion notification arrives — never report, assume, or predict them.**
- **Evidence on disk (v1.48.0):** the brief is saved as a file BEFORE dispatch and its path announced; the auditor's report is saved verbatim beside it on arrival. Location = the user's designated long-term agent storage (the place the user's instructions name for long-term agent files); no instruction names one → ask the user ONCE where audit evidence goes, reuse that answer for every later audit, and offer to record it in the user's instructions (never edit them unasked). Names: `YYYY-MM-DD-<label>-audit-brief.md` / `-audit-report.md`; the brief file's first lines record the dispatch's requested model and effort — a later capability comparison needs them. A brief and report that live only in the conversation cannot be re-scored, compared across runs, or checked against a later claim.
- **The notification never comes?** A background child can die silently (the family's twice-learned lesson) — a dispatch that shows failed, or sits silent past a coarse bound (read-only plan audits run minutes-to-tens), gets **ONE fresh re-dispatch** (nothing is inherited), disclosed; still nothing → report the stall to the user. A silently-dead audit is not an agreed one.
- **No dispatch tool available?** STOP and disclose: the plan (in the lane: the change) may be presented only marked **UNAUDITED** — a silent self-audit is worthless by this skill's own thesis (adversarial-grill's rule); whether to proceed unaudited is the user's call (I12).

### Step 3 — Merge the verdicts (the gate)
- **A credential finding graded PROVISIONAL** (lens method rule 2 — its consequence chain not traced to the end) → complete the trace before anything is presented. The missing link is one readable fact (a config setting, a single file) → read it in-session; anything larger → it becomes the ONE targeted re-audit below — the trace stays the auditor's work, not the orchestrator's guess. A provisional grade is never reported as the finding's grade.
- **Agree** (auditor's position endorses the plan, no critical claim refuted) → Step 4.
- **Disagree** → surface it per point: who claimed what, the auditor's evidence, your position. Then either (a) you side with the auditor with stated reasons and amend the plan, (b) you defend your position with evidence the auditor lacked, or (c) it's genuinely the user's call — ask. Amended points may get **ONE targeted re-audit** (fresh context, scoped to the amendments, the disagreement history written into the brief). The bound is I16's — audit plus one re-audit, never a loop — the auditor is deliberately FRESH, a stated deviation: I16 keeps the same auditor because adoption-check needs its memory, while an amended point is a new claim to verify and freshness serves that (adversarial-grill's contrast: attack wants freshness, adoption-check wants memory).
- **Grill-coverage finding** (a (f)-class gap — the plan decides nothing about a material dimension) → the audit caught the grill under-asking at the cheapest moment, pre-implementation. Route: surface the gap to the user — the dimension is theirs to decide (I12), never silently defaulted into the plan — settle it via the grill family (or inline if the user answers directly), fold the decision in as an attributed amendment, then the amended points get the same **ONE targeted re-audit** bound above. A gap surfaced and then absorbed with a silent default is the fuzz again, one layer deeper.

### Step 4 — Present the FINAL PLAN
(The plan flow's close — the implemented-change lane ends with its findings report instead; see the lane section below.) Format: the items and order; the rationale; **audit amendments integrated and attributed** ("per audit: …" — never silently absorbed); pending user decisions restated; residual risks the audit surfaced but did not block on. **Write the final plan back to the persisted doc** — amendments folded in with their attribution, superseded text struck through, not deleted (task-loop's write-back shape): the handoff moves by doc path (I19(c)), and a doc still holding the pre-audit version is exactly the blueprint-vs-reality drift this skill audits in others. **Provisional tier tags on write-back (I23 Axis 4):** if the plan doc carries an explicit implementation-tier tag (e.g. "implement with `spec-tdd-lite`") and audit amendments altered scope, mark that tag provisional ("re-verify against actual start-time shape, I23") on write-back so an outdated draft label never rides unchallenged into implementation. Then STOP — this skill plans, it does not implement; hand off explicitly (e.g. to the implementation flow of the user's choosing).

## The implemented-change lane (v1.48.0)

The same audit aimed at code that already exists: the user points at a finished change — a branch, a commit range, an unmerged diff — and wants it independently audited before it is kept, merged, or used as a base. Field origin 2026-12-17: the plan flow was reused on a finished 46-file branch with no lane defined, and improvised silently — none of the 19 changed test files was opened (no checklist item named tests), an "ordering verdict" was spent on already-built work, and the findings had no document to land in.

**Announce the lane in one line at entry** ("implemented-change lane — auditing `<range>` on `<branch>`"); never reuse the plan flow silently. Read-only throughout — no builds either (build outputs mutate the tree, and other sessions may share the machine); the brief says so.

**Four substitutions; everything else is unchanged** — the pre-flight disclosure, ONE read-only TOP auditor, the brief discipline (scope ruling, lens + method rules, output format, file-tools rule), the dispatch / death re-dispatch rules, evidence on disk, the merge gate, the ONE re-audit bound:

1. **Audit object** — the scope ruling's exact change set, plus the change's own spec / plan / acceptance docs as the claims source. No doc exists → the orchestrator first persists a one-page statement of intended behavior from the commit trail and the user's words, at the project's spec-doc location (I17's spirit), and the report discloses that the change was audited against its stated intent.
2. **Claims-to-verify** — the spec's decisions, each with where the code should honor it; plus, for every must-block control the diff touches, "what enforces this, on every lane" (lens method rule 3).
3. **Checklist substitutions** — (b) becomes **spec-vs-code drift** (doc promise → code reality → verdict). (d) "ordering verdict" is replaced by the **test-pin check**: every test file in the change set is READ, and each pinned behavior is either the spec's intent (the decision cited) or a bug pinned as a feature (a finding). A test that pins the buggy behavior is evidence FOR the finding, never reassurance. Tests outside the change set are read where the diff breaks or relies on them.
4. **Output — a findings report, not a plan.** Findings ranked by grade, each with `file:line` and its consequence chain; the scope restated and the auditor's own exclusions listed; pending user decisions restated; residual risks. Written beside the change's own spec docs as `YYYY-MM-DD-<change>-audit.md` (path announced) — this merged report is the deliverable; the auditor's raw report additionally stays where the evidence-on-disk rule puts it. No plan write-back — there is no plan; fixes are NOT this skill's job (it audits, it does not fix): the user routes them.

**Merge, in this lane:** the orchestrator re-reads each HIGH finding in the code before reporting it as fact — a HIGH that survives that re-read is the lane's main product (the same field run produced a novel HIGH that an independent security pass had missed); one that does not is withdrawn with the reason. Absent user decisions are surfaced as pending, never settled by the audit.

## Common Mistakes
| Mistake | Fix |
|---|---|
| Auditing a plan with open decision gaps | Grill first. An audit certifies a settled plan, not a draft. |
| A grill-coverage finding answered by the orchestrator picking the answer | The gap goes to the user / grill family; the decision folds in attributed, then ONE targeted re-audit on the amended points. Absorbing it silently re-creates the fuzz. |
| A plan rule whose "otherwise X" consequence is found nowhere in the requirement, the code, or the user's words — audited as if X were a fact | (f)'s rationale form (v1.50.1): X is the author's belief — surface it as a pending decision; read each task-doc rule against the decisions section, and flag two plan rules that contradict each other |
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
| Dispatching a brief with no scope ruling | Silence hands the auditor the pen — it draws its own boundary and excludes silently. Write the three lines (exact surface, relied-on pre-existing code, out of scope) before dispatch. |
| Grading a leaked credential by the attacks the project already thought of | Enumerate the issuer's real permission surface first; grade = the worst traced consequence; an untraced chain is PROVISIONAL until the orchestrator completes it. |
| Verifying only the lane the change wrote | List every lane that reaches the protected asset; answer per lane. |
| A verdict that leans on a defense nobody read ("the filter rejects it") | Read what it enforces; an unread defense is a claim, not evidence. |
| An implemented change audited by silently reusing the plan flow | Announce the implemented-change lane and apply its substitutions — tests in scope, no moot ordering verdict, a findings report as output. |
| Brief and report left in the conversation only | Save both to the designated storage and announce the paths; a later re-score or a claim check needs the files, not the chat. |
| Presenting the final plan and then starting implementation | This skill ends at the plan. Implementation routes elsewhere. |

## Red Flags — STOP
- About to write the final plan with no auditor notification on record.
- About to present the plan while the audit dispatch is dead or stalled — a dead audit is not an agreed one (fresh re-dispatch or report the stall).
- About to re-dispatch a second re-audit round on the same points (the bound is one).
- The auditor's report has verdicts without file:line evidence, or "OK"s that name no attempted attack — demand the evidence, don't proceed on vibes.
- About to dispatch a brief whose scope ruling is blank, or whose change range the auditor must guess.
- About to present a credential finding whose consequence chain stops at "can call some APIs", or one still graded PROVISIONAL.
- About to audit a finished change without announcing the implemented-change lane.
- About to treat a user-owned pending decision as settled because the audit didn't flag it — absence of an audit flag is not user consent.
- About to implement. Not this skill's job.
