# Message templates — top ↔ worker sessions

Why templates: a peer session shares no context with the top, and its own compaction can erase earlier instructions. Every message therefore restates what the receiver must know to act correctly alone. Keep each message self-contained; never reference "as I told you earlier" as the only carrier of a rule.

## Card dispatch

```
Card <id> is dispatched to you — start now. [reason it matters: longest card / on the critical path / deadline pressure]

WHAT: one line — the card's business goal.
CARD DOC: <absolute path in the top's checkout or on the pushed branch> — authoritative; read it fully first.
BASE: branch/commit to cut task/<id> from.
DEADLINE: target <time>, hard limit <time>. Budget kill cap: <N> min (a kill cap, not an expectation).
BUILD RULES: every gradle run --no-daemon; never ./gradlew --stop or taskkill /IM java.exe (other sessions'
  tests are in flight — kill only a java.exe you started, by PID); last run before your gate = the full
  declared set (each run replaces the XML); Glob every test class name before --tests (unmatched = silent skip).
MODE OVERRIDE: this round runs <RACING/SAVING rule> regardless of the quota file.
REPORT BACK: when the gate is green, SendMessage the top: XML executed/failed/skipped, branch name,
  files staged. If your session cannot commit, stage by explicit path and say so — never retry a refusal.
IF BLOCKED: park and message the top immediately (do not improvise around a spec defect or a missing ruling).
```

## Rule relay (an owner ruling that changes the round's rules)

```
AUTHORITY CHANGE from the owner, verbatim: "<the owner's words>"
This supersedes: <exactly which prior rules>.
Acknowledge with one line. Until you ACK, keep operating under the old rules.
```

Collect one ACK per worker before acting on the new rules fleet-wide; record receipt times in the state note (your own clock).

## Park / progress report (worker → top)

```
[PARK] card <id>: <what blocks it — the spec defect / missing ruling / harness block, one paragraph>.
State left in: <branch, staged or committed, what was proved so far>. Awaiting the top.
[PROGRESS] card <id>: <one line>. No action needed.
```

A park is information, not a failure — the top decides re-anchor, re-assign, or escalate to the owner.

## Mid-wave declaration (worker discloses an out-of-list touched file)

```
DECLARATION: card <id> also modified <file>, which is <other card>'s region. Hunks: <line ranges>.
<Other card>'s lines untouched. Requesting a merge-preview check.
```

Top's response: add the file to expected-files, `git merge-tree --write-tree` the affected pairs, disclose on the board.
