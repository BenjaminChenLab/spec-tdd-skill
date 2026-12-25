# Landing recipe — a card whose worker cannot commit

Field origin 2026-12-21: all four workers declined a relayed commit authorization (a relayed authorization does not lift a per-session gate), so every card landed through this recipe. It went through three shapes in the field; all three are here because which one applies depends on what else is reading the top's checkout.

## The invariant

**The gate runs in the worker's checkout, on the worker's tree, before anything is exported.** The exported patch must be exactly what the gate tested. The worst failure of patch landing is landing something other than what was tested — the gate-in-worker-checkout step is the proof, and the export is read-only.

## Step 1 — gate in the worker's checkout

1. Verify the worker's tree: `git -C <worker checkout> status --short --branch` — clean except the card's deliverables, staged **by explicit path** (never `git add -A`).
2. Run the card's declared test set there (or read the worker's fresh JUnit XML — mtimes prove freshness). Numbers go to the board row.
3. Export read-only: `git -C <worker checkout> diff --binary --cached > <evidence dir>/patches/<card>.patch` (uncommitted deliverables are staged, so `--cached`). Keep patches in the phase evidence directory beside the audit reports.

## Step 2 — land on `task/<card>` in the top's checkout

Pick ONE variant by what else is reading the top's tree:

**Variant A — the top's tree may switch** (nothing is auditing or testing in it right now):

```bash
git checkout -b task/<card> <base>       # base = the card's declared cut point
git apply --index <evidence dir>/patches/<card>.patch
git commit -m "<card commit message>"    # top's own commit authorization
git checkout <previous branch>           # switch back
```

**Variant B — a worker delta on top of an earlier landing** (e.g. a test-only fix round): cut a throwaway branch at the first landing, apply the delta patch, diff the result against the worker's branch to prove the delta is exactly the delta, then commit on `task/<card>`.

**Variant C — the top's tree must NOT switch** (auditors or the full suite are reading it — the field's steady state after the first merges): a temporary index touches only the object database and a branch ref, never the working tree. `<parent>` is the branch's current tip for a delta, or the card's cut point for a first landing (when `task/<card>` does not exist yet, `update-ref` creates it):

```bash
export GIT_INDEX_FILE=$(mktemp)
git read-tree <parent>
git apply --cached <evidence dir>/patches/<card>.patch
TREE=$(git write-tree)
COMMIT=$(git commit-tree $TREE -p <parent> -m "<card commit message>")
git update-ref refs/heads/task/<card> $COMMIT
unset GIT_INDEX_FILE                           # the working tree was never touched
```

## Step 3 — close the card (the per-card-audit order — parallel-sessions' own; task-dag's default since v1.50.0 is `lean`)

per-card TOP final audit (read-only, over the landed diff) → `git merge --no-ff task/<card>` into the integration branch → push → board row update (commit hash + audit verdict).

A worker whose session DOES accept the relayed authorization may instead commit and push its own `task/<card>` directly; the top then fetches (from origin or from the worker's checkout path) and merges. Both transports end in the same place: the top is still the only writer of the integration branch.
