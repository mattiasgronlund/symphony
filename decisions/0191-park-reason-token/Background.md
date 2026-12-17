# Background — 0191 A park reason spelt in the text and published nowhere

## Context

Reported from `symphony-rs` as issue #192, against `cfe849d`, and settled in that thread.

`SPEC.md` Section 14.2 (Recovery Behavior) lists five conditions that are parked or held rather than
failed or retried. `conformance/vocabulary.json`'s `non_failure_conditions` group, published by
decision 0184, has a token for four of them, five tokens in all, since the `await_checks` bullet
has two: `routing_ambiguous`, `standing_condition_lost`, `await_checks:still_pending`,
`await_checks:budget_floor`, and the OPTIONAL `token_budget_exceeded`. The fifth condition is the
bullet decision 0186 added. It says that a base mismatch (`integrate:base_mismatch`,
`push:base_mismatch`, `create_pr:base_mismatch`), "which Symphony surfaces as
`pr_identity_mismatch`, is **parked**". Section 16.6 writes it as
`park_run(run_id, "pr_identity_mismatch")`.

The issue asked whether the group should gain `pr_identity_mismatch`, or whether the omission was
deliberate because the token is the Symphony name for three engine reasons the engine registry
already carries.

## What the gap does

The group exists so that a consumer reading it can tell a report that carries no failure class from
a fault. Its note says so: "A report carrying one of these carries no failure class, so an operator
filtering the record can tell it from a fault." A park under `pr_identity_mismatch` is such a
report, and its token was in neither Symphony registry group.

- **An operator's filter for non-failures** built from the group misses the base-mismatch park. The
  report carries no failure class either, so a filter for faults misses it as well. The park is
  reported, and no published spelling finds it.
- **A generator built on the group** produces a type that cannot spell the reason. `symphony-rs`'s
  `NonFailureCondition` enum, rendered from the pinned registry, has no variant for it, so its
  `ParkReason::PrIdentityMismatch` is spelt by hand (`crates/symphony-model/src/park.rs:104` at
  `f75f9f3`).
  Nothing compares the hand spelling with the text.

Measured at `cfe849d` with `grep -c`: `SPEC.md` spells `pr_identity_mismatch` 9 times, and nothing
under `conformance/` spells it. `scripts/validate_spec_consistency.py` reports no errors at that
revision. Its registry-completeness check covers only groups the text closes, and this group is
`exhaustive: false`, so no mechanical check could have caught the gap.

## How it was missed

Decision 0186's `Background.md` ("Reasons and the Symphony-side token") reused the token that
Section 9.10 already names for the forge-verb identity refusal. It gave the reason as "so nothing
new reaches the broker's verbs". That holds for the broker. It does not hold for the record, because
0186 also gave the token a second role, the issue's park reason. In Section 9.10,
`pr_identity_mismatch` is one of the brokered-result reason codes, a set `conformance/README.md`
defers. As a park reason it belongs to a group that is published. The reused token kept the
unpublished status of its first role. So 0186's `Plan.md` named `conformance/vcsx/vocabulary.json`,
for the engine reasons, and not `conformance/vocabulary.json`.

The shape to watch for: **a token given a second role keeps the publication status of its first.**
The check is to ask, for each role a token has, which registry group that role's reader uses.

## Why an entry, and not a sentence saying the omission is deliberate

The second reading in the issue was that the engine registry already carries the three reasons
under their operations, so a sentence in Section 14.2 or in the group's note could say so. Steelman:
it adds no entry, and it keeps one condition from being spelt in two registries. It loses on two
counts.

- **The group already holds engine reasons.** `await_checks:still_pending` and
  `await_checks:budget_floor` are in `conformance/vcsx/vocabulary.json` under `await_checks` and in
  `non_failure_conditions` as well. The two registries have different readers. The engine's is read
  by an action policy keyed on an operation result. Symphony's group is read by an operator
  filtering Symphony's record. Appearing in one registry does not answer the other's reader.
- **Here the spellings differ, which `await_checks` did not.** For `await_checks`, the token
  Symphony reports is the engine's spelling, so the engine registry at least spells what the record
  carries. For a base mismatch, Symphony folds three engine reasons into one token of its own. The
  sentence would point the operator at three spellings that do not occur in the record being
  filtered, and leave the one that does occur unpublished.

The entry also meets the group's own definition without a change to it: "conditions Symphony reports
under a REQUIRED token that are not Section 14.1 failure classes". Section 14.2 says the base
mismatch "is not a failure class" and spells the token it is surfaced as.

## The entry is the park reason, not the brokered-result code

`pr_identity_mismatch` keeps its first role. Section 9.10 still lists it among the forge verbs'
reason codes ("for example `pr_conflict`, `scope_denied`, `pr_identity_mismatch`"), and
`conformance/README.md` still defers those codes, because Section 10.8 illustrates them rather than
enumerating them. The new entry publishes the park reason only. The group's note says so, so that
no reader takes the entry as the first published member of the brokered-result set. That deferral is
unchanged.

`symphony-rs` confirmed on the thread, at `f75f9f3`, that its build already keeps the two roles
apart:

- `refusal_outcome` (`crates/symphony-runner/src/broker.rs:366`) parks on any of the three engine
  `base_mismatch` reasons and answers the agent with the engine's own reason.
- `request_merge`'s second-writer refusal is answered to the agent as `pr_identity_mismatch`, with
  no park (`broker.rs:248-256`).

The review of this decision's pull request (#195) asked whether that first answer is right: does
Section 9.10's "Symphony surfaces each as `pr_identity_mismatch`" cover the result the agent's verb
returns, or only the park record? It covers the verb result. Two bullets earlier, Section 9.10 uses
"surfaced" for exactly that ("surfaced through the broker's forge verbs with a stable reason
code"), and the base mismatch is a case of the identity refusal the verb list names
`pr_identity_mismatch`, since the re-read checks that the pull request "still targets the resolved
base". So `refusal_outcome` should answer the agent with `pr_identity_mismatch` too, and
`symphony-rs` changes it at the re-pin that takes this decision. The roles still differ in their
disposition, park against no park, which is what the entry's note separates. The text leaves room
for the other reading, because the brokered reason codes are only given by example, so the
sentence that closes it is issue #198, outside this decision. This entry and its note are unchanged
by it.

## Options not taken

- **A `reasons` list naming the three engine reasons**, as `standing_condition_lost` carries its
  three. Steelman: the operator would see which of the back-merge, a push or `create_pr` refused,
  which places the refusal in the run. It loses on two counts. First, `reasons` describes what a
  report under the token carries, and neither Section 14.2 nor Section 16.6 requires the park report
  to carry the engine reason, so the list would create an obligation instead of describing one.
  Second, the repair is the same for all three: one of the two that Section 9.10 names. The
  distinction does not change what the operator does.
- **A mechanical check** that every literal park reason in the Section 16 pseudocode is in the
  group. It would have caught this gap, and it is cheap. It loses because it reads a set of one: the
  base-mismatch arm is the only `park_run` in the pseudocode, and the `await_checks` parks are
  stated in prose. A check over one call site guards that one call site, and this decision already
  fixes it.

## Recorded as found, not settled here

One token, two dispositions. The forge-verb refusal Section 9.10 states for a second writer is
surfaced as `pr_identity_mismatch` and is "not retried" and "does not enter the Section 8.4
backoff". Section 14.2 states no disposition for it, and `symphony-rs` returns it to the agent
without parking. Whether that refusal should also park the issue is a separate question. The entry's
note says it states no disposition for that refusal, which leaves the question open.

## Decision and reasoning

`conformance/vocabulary.json`'s `non_failure_conditions` gains `pr_identity_mismatch`, `core: true`,
`spec_ref: "Section 14.2"`, after the two `await_checks` entries, in Section 14.2's bullet order.
The group's note says the token is Symphony's one spelling for the three engine `base_mismatch`
reasons, and that the record carries this spelling rather than theirs. It says the token is
published as the park reason while the brokered-result codes stay deferred, and that the entry
states no disposition for the second-writer refusal. `SPEC.md` needs no change, because Sections
14.2 and 16.6 already spell the token. No `Implementation-defined` obligation is added, so neither
Conformance Statement template changes.

`symphony-rs`'s `xtask vocab` gate fails when it re-pins past this decision, until it renders the
new variant. Their 0011 R118 moves to `accepted` at that re-pin. They checked at `f75f9f3` that the
new variant breaks no `match`: outside the generated file, `NonFailureCondition` is used only
through `.token()` calls.

## Reconsideration triggers

- **A second literal park reason in the Section 16 pseudocode.** The mechanical check then reads a
  set it can guard, and is worth adding.
- **The Section 9.10 second-writer refusal given a disposition in Section 14.2.** If it parks, the
  entry covers both roles, and its note, which separates them, has to be rewritten. If it does not,
  the two roles may want two spellings.
- **The brokered-result reason codes enumerated** (the `conformance/README.md` deferral's own
  trigger). `pr_identity_mismatch` then appears in two published groups. The note has to say they
  are one spelling with two roles, not a duplicate.
- **A park report required to carry the engine reason.** The `reasons` list declined above then
  describes an obligation instead of creating one.

## Folded in from a duplicate record

A second session wrote decision 0191 again on 2026-12-11, as pull request #196, without finding this
one. Its `gh issue view --comments` read of the thread does not show linked pull requests, and its
`ls decisions` on `main` could not see this folder, which lives on an unmerged branch. It reached
the same entry and the same declined options. Three of its points were better and are taken here:
the note says the record carries Symphony's spelling rather than the engine's, and that the entry
states no disposition for the second-writer refusal; and the second-writer trigger names the case
where the refusal does not park. #196 was closed unmerged. The `decision-record` skill now asks for
the check that would have found this record.
