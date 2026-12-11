# Plan — 0191 The base-mismatch park reason in the non-failure group

## Scope

- **`conformance/vocabulary.json`:** the `non_failure_conditions` group, one entry and its `note`.

`SPEC.md`, `conformance/README.md`, `CONFORMANCE-STATEMENT-TEMPLATE.md`, `VCSX-SPEC.md`,
`VCSX-CONTRACT.md` and `conformance/vcsx/vocabulary.json` are unchanged (see `Background.md`,
Decision).

## Steps

1. **The entry.** Ensure `non_failure_conditions` holds an entry whose `token` is
   `pr_identity_mismatch`, whose `core` is `true` and whose `spec_ref` names Section 14.2, with no
   `reasons`, and that it sits immediately after the `await_checks:budget_floor` entry. Done when
   the group holds six entries and `pr_identity_mismatch` is the fifth.
2. **The note.** Ensure the group's `note` states:
   - that `pr_identity_mismatch` is listed as the park reason Section 14.2 gives a base mismatch,
     citing decision 0191;
   - that it is Symphony's one spelling for `integrate:base_mismatch`, `push:base_mismatch` and
     `create_pr:base_mismatch`, which `conformance/vcsx/vocabulary.json` carries under their
     operations, and that the record carries this spelling, not theirs;
   - that the token is also a Section 9.10 brokered-result reason code, and that the entry neither
     publishes that set, which `conformance/README.md` keeps deferred, nor states a disposition for
     that refusal.

   Done when the note names `integrate:base_mismatch` and `conformance/README.md`.
3. **Unchanged, by check.** Ensure the group's `spec_refs` still name `SPEC.md` Section 14.2
   (Recovery Behavior) and that `exhaustive` is still `false`.

   Done when `python3 scripts/validate_spec_consistency.py` reports no errors.

## Cross-cutting sync

- **`SPEC.md` Sections 6.4, 17 and 18:** unchanged. No configuration key, behavior or check is
  added; Sections 17.4 and 18.1.4 already name `pr_identity_mismatch`.
- **`CONFORMANCE-STATEMENT-TEMPLATE.md`:** unchanged. No `Implementation-defined` obligation is
  added (decision 0128).
- **`VCSX-SPEC.md` Section 13:** unchanged.

## Anchor changes

- Added: `pr_identity_mismatch` as a `non_failure_conditions` entry (`conformance/vocabulary.json`).
  The token itself already existed in `SPEC.md` Sections 9.10, 14.2 and 16.6.

## Plan review

`check_plan_anchors.py --rev HEAD` against `cfe849d`. The first pass reported one finding: step 1
quoted the entry's JSON, and the tool read the quoted `spec_ref` value as a span claimed for
`conformance/vcsx/vocabulary.json`. Step 1 now names the fields without quoting them. The second
pass reports 0 findings. The claims the plan turns on were read against the corpus:

- 0186's `Plan.md` scope names only the engine's registry and README.
- `conformance/vcsx/vocabulary.json` carries all three `base_mismatch` tokens and both
  `await_checks` tokens.
- `pr_identity_mismatch` occurs nowhere in `conformance/vocabulary.json` before this change.
- `SPEC.md` holds one `park_run(` call.
- The README's brokered-result deferral cites Section 10.8 and names no member, so the entry does
  not contradict it.

## Status

Applied to `conformance/vocabulary.json` on branch `0191-pr-identity-mismatch-park`.
