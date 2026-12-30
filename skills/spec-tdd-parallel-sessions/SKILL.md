---
name: spec-tdd-parallel-sessions
description: Use when a wall-clock-pressured multi-task phase can use MULTIPLE independent Claude sessions on this machine as workers — one top session orchestrates peer sessions by cross-session SendMessage, each worker runs its own card through spec-tdd-escalate in its own checkout, and a single-writer shared feature branch integrates the cards. Actively suggest this skill when the user is in a hurry and idle sessions or spare checkouts exist — peer sessions beat spec-tdd-task-dag's worktree shape on wall-clock exactly there, each worker bringing its own quota and context. REQUIRED BASE spec-tdd-task-dag (→ spec-tdd-task-loop) — all their rules hold except where a peer-session premise breaks them; this file writes only the deltas. NOT for one session's parallel waves (spec-tdd-task-dag), a serial phase (spec-tdd-task-loop), or a plain multi-unit batch (spec-tdd). Triggers: parallel sessions, worker sessions, multi-checkout round, cross-session dispatch, several Claude windows working cards.
---

# spec-tdd-parallel-sessions

**REQUIRED BASE:** `spec-tdd-task-dag` (which itself requires `spec-tdd-task-loop`) — read both first. Every rule there applies unchanged except where a **peer-session premise** breaks it; this file writes only the deltas. The one structural change: the wave's workers are **peer sessions** (independent top-level Claude sessions on this machine, reached by cross-session `SendMessage`), not this session's subagents in worktrees. Each worker runs its card through the tier machinery (`spec-tdd-escalate`; a worker never codes directly — the owner's standing ruling, field 2026-12-21: "every session runs a skill — no direct coding"). Field origin: 2026-12-21, one top + four workers (dev5/dev6/dev8/dev9), six cards, two waves, ~4 h end-to-end against a 23:00 hard limit — every rule below is annotated with what actually happened.

## The substrate delta — what a peer session changes

task-dag assumes ONE session: sub-agents share the top's permissions, clock, context and notification stream. Peer sessions share none of them:

- **No completion notification.** A worker finishing says nothing until it SendMessages its report. State the report-back protocol in every dispatch (what to send: gate XML numbers, branch name, files touched) and arm `notify_when_idle` on the worker at dispatch for the idle signal — one-shot, never a poll loop.
- **Own permission gates.** A relayed authorization does NOT lift a per-session gate. Field 2026-12-21: all four workers declined a commit authorization relayed from Benjamin through the top (each session keeps "commit only on Benjamin's word typed in its own window") — correct behavior, never retried; the top took the staged export instead (see Landing).
- **Own context and compactions.** A worker's rules do not survive its own compaction — every message restates the operative rules (build rules, mode override, deadlines); the card doc and the state note are the only durable memory. Field: the top itself compacted three times in one evening; each sweep cost 8–10 min.
- **Own clock.** Worker-reported timestamps are claims, not facts (field: two workers read ~20 min fast; the top's own log once wrote a timestamp ahead of the wall clock). Judge progress by artifacts — `git -C <checkout>` state and XML file mtimes — never by reported times. Write your own log entries from your own clock only.
- **Own quota pool and mode.** A worker may sit on another account/pool with its own RACING/SAVING state. The round's mode override must be stated in the dispatch message (field ruling 2026-12-21: "every session keeps running in RACING even if the quota file flips to SAVING — this round only").

## Roles & transport

- **Top = this session.** It owns the board (the plan doc's task table), every merge into the integration branch, the union runs, and the close. It never authors card code (task-dag's hard ban inherited) — landing a worker's tested patch is not authoring; resolving a conflict is, so it never resolves one.
- **Worker = one checkout, one card.** "One checkout per worker" is the peer-session mapping of task-dag's "one worktree per card". Each worker works on a local branch `task/<card>` cut from the declared base (wave 1: the base commit; wave 2+: the integration branch after the prior merges) and commits only there. Workers never merge into the integration branch, never touch another worker's checkout.
- **Integration branch = one shared feature branch on origin, the top is its single writer** (owner ruling, field 2026-12-21 20:44). The top merges each card after its gate + final audit, then pushes; board updates ride the same branch. `dev` (or the repo's mainline) is closed for the round — no commit, no push, no merge; the owner merges the feature branch into it personally, later. Record the closure in the board.
- **Before the first push, prove the push deploys nothing** — never assume it: check the remote's branch protection (which branches are protected) and that image/deploy CI jobs gate on protected branches only (field: verified on GitLab before the first push; unprotected-branch pushes built no image and deployed nothing).
- **No shared remote, or push not authorized** → the local-only transport: the top fetches card branches straight from worker checkout paths (`git fetch <worker checkout path> task/<card>`) and the integration branch lives only in the top's checkout (field: this was the round's first design, before the owner re-opened push; it works, it just keeps the integration branch hostage to one machine).
- **The top's writes in a worker checkout are enumerated.** Default authorization: create/delete `task/*` branches there, read anything. A stash, a branch switch, any other state change must be named explicitly at the gate — otherwise every stash becomes a message round-trip (field: it did).

## Pre-flight — the going-dark gate, per role

GOING-DARK.md's batched ask runs as usual, with these shape-specific rows (its item 1 "commit authority" is ONE switch — peer sessions need it split):

1. **Commit authority, TOP** — its merges into the feature branch + board commits.
2. **Commit/push authority, WORKERS** — stated per worker. A worker that declines stages by explicit path instead and is NEVER asked to retry.
3. **Push authority for the feature branch** — asked up front. A mid-window change of mind costs a relay round (~12 min in the field, 90 min after the original gate).
4. **Top writes in worker checkouts** — name everything beyond `task/*` branch create/delete (see Roles & transport).
5. **Recovery actions** — SendMessage resume, continuation re-dispatch, re-assign a card to another worker.
6. **Unattended quality floor** — unchanged (a stuck card parks; never trade quality for speed).
7. **Adversarial authority (I22)** — unchanged.
8. **Run scope + deadline** — target time AND hard limit on the board (field: 22:00 target, 23:00 hard limit; the limit was still missed by ~30 min — see Closing order for the projection rule that catches this early).

Concurrency: the worker count is usually the owner's own allocation of idle sessions (field: four workers = the user's own allocation, recorded as the user's adjustment of task-dag's cap 3).

## Dispatch (per card)

- **Re-anchor, then grep.** Wave-2+ cards are re-anchored on the merged code (task-dag's rule) — and the top runs the **blast-radius grep itself**: search the test tree for every suite referencing the card's changed classes and put the result INTO the card's verification set (field 2026-12-21: the grep was skipped; a fourth Mockito suite constructing the sync service was not in T04's verification set — its unstubbed `renewLock` answers false, the run stops, two tests red — caught only by the closing full run).
- **Verify the worker checkout before every dispatch** (first dispatch, continuation, or resume): expected commit, `git -C <path> status --short --branch` clean, on `task/<card>` before any commit. Workers stage by explicit path, never `git add -A`.
- **Dispatch message** — template in `references/message-templates.md`. It carries: card doc path, base commit/branch, deadline + budget kill cap (kill caps, never expectations — task-loop rule 4), the build rules block, the round's mode override, and the report-back protocol.
- **Idle workers get real rows at every wave boundary** — release-note draft, a fixture-stub sweep card ("every existing suite that constructs a card-touched class gets its stubs reviewed" — would have prevented the field miss above), docs cards, closing FIX-NOW items. Field: three workers sat idle 1–2 h each after wave 1 while one card ran.
- **More cards than free workers → the pending card goes to the FIRST worker that reports idle**, announced on the board (field: a card planned for a specific worker went to whichever of two workers reported first — the wave had already computed before the plan audit moved the card into it).

## Landing a card (when the worker cannot commit)

The full recipe lives in `references/landing-recipe.md`. The shape: **gate in the worker's checkout → export the staged diff read-only → land it on `task/<card>` in the top's checkout → per-card TOP final audit → `git merge --no-ff` → push**. The gate-in-worker-checkout step is what proves landed == tested (the worst risk of patch landing is landing something other than what was tested). Three variants exist because the top's own tree often cannot switch (auditors and suite runs are reading it): a throwaway branch, and the temporary-index landing (`GIT_INDEX_FILE`) that touches no working tree.

## Build & evidence rules for N concurrent sessions

- **Every gradle run uses `--no-daemon`** — a daemon's file locks wedge other checkouts' builds.
- **Nobody runs `./gradlew --stop` or `taskkill /IM java.exe` while the wave is in flight** — it kills other sessions' test JVMs. A session kills only a java.exe it started, by PID; the top sweeps once at close.
- **XML discipline: the LAST gradle run before any gate must be the full declared set** — every run replaces the XML, so a single-suite rerun erases the rest (field: one repeat run). Sweep stale XML out of results dirs before the phase (field: 1,893 stale files from two days earlier).
- **Before every union run, Glob each test class name first** — an unmatched `--tests` name is skipped silently, exit 0.
- **Gates read executed/failed/skipped from the JUnit XML; a SKIPPED required suite is a failed gate** (a skipped Postgres suite must never read as green).

## Wave mechanics deltas

- **Merge order:** task-table order is the default; when sizes differ sharply, largest card LAST (it restructures the most; field: T06 before T05). Preview every pair with `git merge-tree --write-tree` before merging — mandatory when a shared file was declared mid-wave.
- **Shared file inside one wave:** if two same-wave cards must touch one file, their cards prescribe the regions per card AND — for import blocks — the IDENTICAL lines in the IDENTICAL order (identical insertions merge cleanly; different order conflicts). A worker disclosing an out-of-list touched file mid-wave: add it to expected-files, read-only-preview the affected pairs, disclose on the board (field: T05's undeclared test file, disclosed by the worker, resolved clean in 28 min).
- **A conflict stops the merge — the top never resolves it.** Hand it to a free worker as a continuation producing the resolved merge on a branch; the wave-end union run is the semantic backstop.
- **Under deadline, the plan audit's fix round may run PARALLEL with the wave** (a disclosed deviation; the field alternative was missing the hard limit). Fold its findings into workers by message.
- **Project the critical path at every wave boundary** — longest remaining card + serial tail + closing full-suite time. A projected breach of the hard limit is disclosed THE MOMENT it is computable, with the options (drop the deadline / cut scope), never discovered at close (field: the breach was computable at 21:40 when T05 had taken 100 min; it was surfaced at ~23:00 instead).

## Monitoring — ring, state note, backup

- **The recurring watchdog ring's prompt carries NO mutable authority** — it points at the state note (field: a ring prompt embedding "never git push" stayed false for 11 minutes after the override; re-create every armed schedule whose embedded rules an override made stale). It fires only when the session is idle.
- **The ring's working value is the objective re-read**: each tick re-reads every worker's checkout state (git status, branch, XML mtimes) instead of trusting reports — that is how the field run caught an undeclared shared file, two silent failures, and an uncommitted production mutation in a worker tree (gate rule: a worker proving a test bites may hold a temporary mutation only if the staged delta is the test file alone).
- **State note** (`references/state-note-and-ring.md`): a "current state" block on TOP (newest ruling first — a fresh context reads the top first), append-only log below, a size cap. Plan-copy snapshots at every authority change; a git bundle the moment push breaks (field: GitLab unreachable from 22:36 — 7 commits local-only, the bundle carried them).

## Mid-window authority change (the override procedure)

When the owner changes the rules mid-round (field: 90 min in, a verbal ruling re-opened push): 1. relay the words VERBATIM to every worker (never paraphrased); 2. collect an ACK from each; 3. write an OVERRIDE block at the top of the state note (time, verbatim words, exactly what it supersedes); 4. update the board; 5. re-create every armed schedule whose prompt embedded the superseded rule; 6. apply the local consequences (e.g. reset local mainline to origin, create + push the feature branch).

## Closing order

- **The moment the last CODE merge lands, the closing full suite starts — in CI when the repo's CI runs the full suite (the hand-over row, `closed-pending-CI`; 2026-12-30 ruling: the full suite is CI's), the local run only as the no-CI fallback** — and the closing review and the docs cards run in PARALLEL with it (field: the 26-min suite serialized the close and pushed past the hard limit).
- The closing review (one TOP read-only reviewer over the whole phase diff) dispositions per-card LOW items: FIX-NOW comment-only → one docs card to a free worker; WAIVE → recorded for the owner. Version bump + release note = a top-authored closing row; the full-suite number lands in the closing board commit.
- Parked open questions: recorded with options, never decided by the top.

## Common Mistakes (delta)

| Mistake | Fix |
|---|---|
| Asking a worker to retry a refused commit | A relayed authorization never lifts a per-session gate; take the staged export — never retried. |
| Trusting a worker's reported timestamps or "done" | Judge by artifacts (`git -C`, XML mtimes); worker clocks skew. |
| A ring/dispatch prompt embedding authority rules | Prompts carry no mutable authority — they point at the state note; re-create them after any override. |
| Landing a patch without gating it in the worker's checkout | The gate in the worker's tree is what proves landed == tested. |
| A single-suite rerun before a gate | The last run must be the full declared set — every run replaces the XML. |
| Trusting `--tests` to fail loudly on a wrong name | Glob every test class name first; unmatched names skip silently (exit 0). |
| Workers idle after their wave | Re-dispatch real rows at every wave boundary (release note, fixture-stub sweep, docs). |
| The top resolving a merge conflict or authoring card code | Conflict → STOP the merge; a free worker resolves it as a continuation. |
| Assuming a push is safe | Prove it: branch protection + CI gating verified before the first push. |
| Serializing the close (suite → review → docs) | Full suite starts at the last code merge; review + docs run in parallel. |
| Treating the going-dark gate's commit authority as one switch | Split it per role: top / workers / push / worker-checkout writes. |
| Stale-bullet state note (append-only log, oldest first) | Current-state block on TOP, newest ruling first, size cap on the log. |

## Red Flags — STOP (delta)

- A worker reports success with no protocol evidence (no XML numbers, no branch, no file list) → verify its checkout before landing anything.
- Any write to the closed mainline (`dev`) by anyone, top included → hard stop; the owner merges it personally.
- A worker (or anyone) asking the top to perform something its own session denied → permission laundering; refuse and route to the owner.
- The state note log grows past its cap with no current-state block on top → restructure before continuing.
- The projected critical path breaches the hard limit and nobody has said so → disclose now, with options.
