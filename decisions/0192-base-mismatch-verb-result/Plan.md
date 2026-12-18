# Plan — 0192 The verb that meets a base mismatch answers `pr_identity_mismatch`

## Scope

- **`SPEC.md` Section 9.10 (Forge Operations, Pull Requests, and Review Writes):** one sentence in
  the engine base-clause bullet, and one clause in the `pr_identity_mismatch` bullet of the forge
  verb list.
- **`SPEC.md` Section 17.4 (Orchestrator Dispatch, Reconciliation, and Retry):** the base-mismatch
  check names the agent's verbs and the result they return.
- **`SPEC.md` Section 18.1.4 (VCS Engine):** the base-mismatch item names the verb result.
- **Unchanged:** Section 9.8 (the run-start back-merge answers no verb), Section 14.2 and Section
  16.6 (the disposition and the park reason do not change), Section 17.9 (its check already spells
  `pr_identity_mismatch`), `conformance/` and both Conformance Statement templates.

## Steps

1. **The engine bullet.** Ensure the Section 9.10 bullet that begins "The engine applies the base
   clause itself" says, after "parks the issue (Section 14.2)", that where the refusal answers a
   brokered verb (`push` or `back-merge`, Section 9.9, or `pr`), the verb's result carries
   `pr_identity_mismatch` as its reason code, not the engine's `base_mismatch` token, so the agent
   meets one spelling whichever check found the mismatch. Done when the bullet names the three verbs
   and says the result carries `pr_identity_mismatch`.
2. **The verb-list definition.** Ensure the Section 9.10 bullet that begins "`pr_identity_mismatch`
   is the refusal above" defines the token as the re-read's refusal or the engine's refusal of the
   write on the base clause. Done when that bullet names the base clause.
3. **The Section 17.4 check.** Ensure the check that begins "An issue whose per-issue target is
   corrected" lists `push:base_mismatch`, `create_pr:base_mismatch` and `integrate:base_mismatch`
   reached later in a run through the agent's `push`, `pr` or `back-merge` verb, and says the verb
   returns `pr_identity_mismatch` rather than the engine's token. Done when the check names all
   three verbs and the verb result.
4. **The Section 18.1.4 item.** Ensure the item that begins "A pull request targeting a base other
   than the resolved target" says that a brokered verb that met the refusal returns
   `pr_identity_mismatch` as its reason code. Done when the item names the verb result.

Done for the whole plan when `python3 scripts/validate_spec_consistency.py` reports no errors and
no changed line is longer than 100 characters.

## Cross-cutting sync

- **Section 6.4:** unchanged. No configuration key is added.
- **Section 17:** step 3. Section 17.9 already requires `pr_identity_mismatch` for every refused
  write and needs no change.
- **Section 18:** step 4.
- **`CONFORMANCE-STATEMENT-TEMPLATE.md`:** unchanged. No `Implementation-defined` obligation is
  added (decision 0128).
- **`conformance/vocabulary.json`:** unchanged. The `non_failure_conditions` note already says the
  record carries Symphony's spelling, and the brokered-result codes stay deferred.
- **`VCSX-SPEC.md`, `VCSX-CONTRACT.md`:** unchanged. The engine's reasons and their classes do not
  change. Only Symphony's answer to its agent does.

## Anchor changes

None.

## Plan review

`check_plan_anchors.py --rev HEAD` against `2391237`: 4 findings from 5 quoted spans, all R. The
review ran after the edits, not before them, which is out of the order `CLAUDE.md` asks for.

- **R, four `VCSX-SPEC.md` sites** (Sections 4.1, 4.3, 13.1 and 13.2) carry "other than the
  resolved" or "pull request targeting a". They need no change. Each states the engine's refusal
  and its reason, and this decision changes neither. It changes only the answer Symphony gives its
  agent.
- **C:** sibling worktree. Sections 6.4, 17 and 18 are named. No `Implementation-defined`
  obligation is added, so no template row is owed (decision 0128).
- **P, the premise removed:** that an engine token can reach the agent for this refusal. Checked
  for consequences that depended on it. Section 9.9's and Section 10.8's "Ordinary failures are
  returned to the agent" still hold: a base mismatch parks, so it is not an ordinary failure.
  Section 17.9's first check already spells `pr_identity_mismatch` and now holds whichever check
  finds the mismatch. The `non_failure_conditions` note still holds: it publishes the park reason
  and leaves the brokered-result set deferred, and this decision publishes nothing.

## Status

Applied to `SPEC.md` on branch `0192-base-mismatch-verb-result`.
