# Plan — 0191 A park reason spelt in the text and published nowhere

## Scope

- **`conformance/vocabulary.json`:** the `non_failure_conditions` group, one entry and its `note`.
- **`SPEC.md`:** unchanged. Section 14.2 (Recovery Behavior) and Section 16.6 (Worker Attempt)
  already spell `pr_identity_mismatch` as the park reason.
- **`conformance/README.md`:** unchanged. Its paragraph on groups that are not closed sets names no
  members of `non_failure_conditions`. Its deferral of brokered-result reason codes stays accurate.
- **`CONFORMANCE-STATEMENT-TEMPLATE.md`:** unchanged, because no `Implementation-defined`
  obligation is added (decision 0128).

## Steps

1. **The entry.** Ensure `non_failure_conditions.entries` holds
   `{ "token": "pr_identity_mismatch", "core": true, "spec_ref": "Section 14.2" }`, directly after
   the `await_checks:budget_floor` entry and before `token_budget_exceeded`, with no `reasons` key.
   Done when the group has six entries and `pr_identity_mismatch` occurs once in the file.
2. **The note.** Ensure the group's `note` says, after the sentence on `reasons`, that:
   - `pr_identity_mismatch` is Symphony's one spelling for the three engine `base_mismatch` reasons
     that `conformance/vcsx/vocabulary.json` carries under `integrate`, `push` and `create_pr`
     (Section 14.2), and the record an operator filters carries this spelling, not theirs;
   - it is published here as the park reason, and the brokered-result reason codes, among which
     Section 9.10 also lists it, stay deferred (`conformance/README.md`);
   - the entry states no disposition for the second-writer refusal Section 9.10 surfaces under the
     same token.

   Done when the note names `pr_identity_mismatch`, the brokered-result codes and the second-writer
   refusal.
3. **The group's other fields.** Ensure `spec_refs` still cites `SPEC.md` Section 14.2 and
   `exhaustive` is still `false`. Neither changes.

Done for the whole plan when the file parses as JSON and `python3
scripts/validate_spec_consistency.py` reports no errors.

## Cross-cutting sync

- **`SPEC.md` Sections 6.4, 17 and 18:** unchanged. Section 17.4's base-mismatch row and Section
  18.1.4's item already name the park and its token.
- **`VCSX-SPEC.md` Section 13:** unchanged.

## Anchor changes

- Added: `pr_identity_mismatch` to `conformance/vocabulary.json` `non_failure_conditions`.

## Plan review

`check_plan_anchors.py --rev HEAD` against `cfe849d`: 0 findings from 5 quoted spans.

- **C:** sibling worktree. Sections 6.4, 17 and 18 are named as unchanged, with the rows that
  already carry the token. No `Implementation-defined` obligation is added, so no template row is
  owed (decision 0128).
- **P:** the plan removes no premise. The one claim a later reader could doubt is that nothing else
  publishes the token. Checked with `grep -rn pr_identity_mismatch conformance/`, which finds nothing
  at `cfe849d`.

## Status

Applied to `conformance/vocabulary.json` on branch `0191-park-reason-token`.
