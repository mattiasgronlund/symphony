---
name: decision-record
description: Create or revise a decision in DECISIONS.md and decisions/NNNN-short-slug/, including the folder mechanics, the reasoning bar a Background.md must clear, and how a re-evaluation or a review finding is logged. Use before making a substantive change to SPEC.md or the vcsx documents.
---

# Decision Record

Capture the reasoning behind a change to `SPEC.md`, `VCSX-SPEC.md`, or `VCSX-CONTRACT.md` so the
decision can be re-evaluated later without re-deriving its context. Capture it *before* making the
spec change, so the reasoning is never lost to a change that already landed.

## Required reading

`DECISIONS.md` and its States legend; `decisions/_template/`; the two or three most recent decision
folders, which set the voice and depth; the sections of the spec the decision touches.

## Workflow

1. Check that the decision is not already under way. Run `git fetch --prune` first: remote
   branches are only as current as the last fetch.
   - **For an issue, read every pull request that mentions it.** `gh issue view --comments` does
     not show them, and a thread that ends in "go ahead" still reads as open work after the pull
     request exists. `closedByPullRequestsReferences` is not enough: it lists only pull requests
     with a closing keyword, so it misses a plain mention and includes any pull request whose body
     quotes "fix #N". The timeline lists every mention, and it uses the REST quota, which is often
     still there when the GraphQL quota is spent:

     ```sh
     gh api 'repos/{owner}/{repo}/issues/N/timeline' --paginate -q '.[]
       | select(.event == "cross-referenced" and .source.issue.pull_request != null)
       | "#\(.source.issue.number) \(.source.issue.state) \(.source.issue.title)"'
     ```

     The list also holds pull requests that mention the issue only in passing: read the titles.
   - **Find the numbers already taken from the folders, not from branch names.** `ls decisions` on
     `main` cannot see a folder on an unmerged branch or in a sibling worktree, and not every
     branch is named after its folder. This lists the folders on every local and remote branch,
     then the folders in each worktree, committed or not:

     ```sh
     { git for-each-ref --format='%(refname)' refs/heads refs/remotes \
         | while read -r ref; do git ls-tree --name-only "$ref" decisions/; done
       git worktree list --porcelain | sed -n 's/^worktree //p' \
         | while read -r wt; do ls -d "$wt"/decisions/*/ | sed "s|^$wt/||; s|/$||"; done
     } | sort -u
     ```

   Work that is found is continued, not written again. Decision 0191 was written twice, as #195
   and #196, by a session that ran neither check.
2. Copy `decisions/_template/` to `decisions/NNNN-short-slug/`, using the next zero-padded number
   above every folder the check listed. When a pull request closes unmerged, delete its branch, so
   that its folder does not hold a number that no decision will use.
3. Write `Background.md` to the bar below.
4. Write `Plan.md` as declarative post-conditions addressed by stable identity — see "Addressing
   SPEC.md from a Plan.md" in `CLAUDE.md` (decision 0002). Record renamed or removed anchors
   append-only in the `Anchor changes` section.
5. Add or update the decision's chapter in `DECISIONS.md`, including its **State**.
6. Append the session to `Sessions.md`: the transcript filename without `.jsonl` under
   `~/.claude/projects/<project>/`, plus a short human name.
7. Make the spec change, then reconcile the cross-cutting sections named in `CLAUDE.md`.

## The bar for Background.md

- **Argue from the mechanism.** Lead with what the defect does — the concrete failure path, which
  call branches on the bad value, what ships broken. Cite a prior decision as support, never as the
  reason: a decision justified by "a previous decision said to" preserves no reasoning that survives
  the precedent being revisited.
- **Verify the claims the recommendation turns on.** Check them against the real artifact — the
  upstream schema, the tool, the document — before recommending. Flagging a fact as needing
  verification is good; doing the check is better.
- **Steelman the option not taken** and record why it loses, in its own terms rather than as a foil.
- **Name a reconsideration trigger**: the evidence that would reopen this, stated so a later reader
  can recognize it arriving.
- **Record measurements next to the claim they support**, with the tool and version, so a later
  reader can re-run them instead of taking the conclusion on trust. A measurement kept elsewhere
  becomes a moral.

## Re-evaluating a decision

Logged like any other decision: update the **State**, extend `Background.md` with the new reasoning
rather than erasing the old, and append the session.

## Review findings

When a review changes a decision, record the finding in `Background.md` rather than fixing it
quietly. Name the shape the defect had, and say whether it was introduced by the repair for a
previous one — a repair that reproduced the failure it was repairing is usually the more useful
finding, and the count of recurrences belongs in the text.

## Boundary

This skill governs the decision log, not the spec's prose. For the wording of a normative clause the
decision introduces, use the `spec-guarantee` skill.
