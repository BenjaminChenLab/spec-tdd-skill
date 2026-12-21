# State note, watchdog ring, and backups

Field origin 2026-12-21: the top compacted three times in one evening and wrote a 77 KB state note; push broke mid-round and a git bundle carried 7 local-only commits. The formats below are what worked, with the two defects the field exposed already fixed (stale-bullet risk, mutable authority in prompts).

## State note format

One file per round in the phase evidence directory, updated at every authority change and every wave boundary:

```markdown
# Going-dark state — <round name> (<date>)

**Written**: <time> · **Window**: attended / return time UNKNOWN (treat as overnight)
**Top session**: <name> · **Checkout**: <path> · **Branch**: <branch>
**Base commit**: <hash> · **Version at base**: <x.y.z>

> A fresh or recovered context has NO memory of the conversation. THIS NOTE plus the board are everything.
> Everything here is IDEMPOTENT: if a step is already done, report it — do not redo it.

## CURRENT STATE (newest on top — a fresh context reads HERE first)
- <one bullet per live fact: in-flight cards, last merge, next action. Newest bullet FIRST.>

## Authority — the going-dark gate (verbatim rulings, valid for THIS absence only)
<the gate's rows: commit per role, push, worker-checkout writes, recovery, quality floor, adversarial, scope, deadline>

## OVERRIDE — <owner>, <time> (supersedes: <rows>)
<the verbatim words and their consequences>

## Hard stops — never done unattended
<the never-list>

## Log (append-only; cap at <N> lines — fold settled history into CURRENT STATE)
- <time> <one line>
```

Rules the field taught:

- **CURRENT STATE sits on top and is newest-first.** A pure append-only log reads oldest-first, and a fresh context acts on the oldest pending line — a stale instruction (field-observed risk).
- **Size cap.** Fold settled history into CURRENT STATE; if the file grows past the cap, restructure it before continuing, not after the next compaction.
- **Idempotency rule in the header** — a recovering session reports done steps instead of redoing them.
- **Plan-copy snapshots**: copy the plan doc into the evidence directory at every authority change (cheap insurance against a mid-edit board).
- **Write timestamps from your own clock only.**

## Watchdog ring (recurring schedule)

One recurring ring for the whole round (task-dag's rule — one schedule per run, never per card), re-verified create-if-missing at every dispatch. Its prompt shape:

```
Wake: re-read <state note path> and the board. For EACH in-flight card, read its worker checkout:
git -C <path> status --short --branch, and the XML mtimes of its results dir.
A worker whose tree has not moved past its budget's pace, or whose declared files drifted, or that
holds an undeclared change: message it (template: park check) and record the finding.
Everything else: update CURRENT STATE if anything moved; no further action.
If the state note's authority section conflicts with anything in this prompt, THE STATE NOTE WINS.
```

- **No mutable authority inside the prompt.** The ring fires for hours; any rule embedded in it goes stale at the first override. It points at the state note; the note wins (field: an embedded "never git push" stayed false for 11 minutes after the override).
- **The ring's working value is the objective re-read** — worker checkouts are read from disk every tick; reports are not trusted. This is what caught the field run's undeclared shared file, silent failures, and an uncommitted mutation.
- **It fires only when the session is idle** — busy turns are the top working; that is fine.

## Backup ladder

1. **Push after every merge and every board update** (the integration branch is the primary backup — it is on the remote).
2. **Push breaks** (remote unreachable, auth expired): do not block the round. Keep committing locally, and cut a **git bundle** of the integration branch + card branches into the evidence directory: `git bundle create <evidence dir>/feature-round-<HHMM>.bundle --branches='task/*' <integration branch>`. Refresh it at every subsequent landing (field: 7 commits existed only in the bundle when the remote came back).
3. **Bundle is the floor** — a bundle in the evidence directory plus the workers' own checkouts mean the round survives even the top's checkout being lost.
