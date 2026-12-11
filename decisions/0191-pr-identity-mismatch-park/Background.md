# Background — 0191 The base-mismatch park reason in the non-failure group

## Context

Reported from `symphony-rs` as issue #192.

Section 14.2 (Recovery Behavior) lists the conditions that are parked or held rather than failed or
retried. `conformance/vocabulary.json`'s `non_failure_conditions` group published a token for four
of them: `routing_ambiguous`, `standing_condition_lost`, `await_checks:still_pending` and
`await_checks:budget_floor`, with the OPTIONAL `token_budget_exceeded` beside them. The fifth was
the bullet decision 0186 added: "A base mismatch (`integrate:base_mismatch`, `push:base_mismatch`,
`create_pr:base_mismatch`; Sections 9.8, 9.10), which Symphony surfaces as `pr_identity_mismatch`,
is **parked**, not retried and not failed." Section 16.6 writes the same park as
`park_run(run_id, "pr_identity_mismatch")`. The token appeared nowhere in `vocabulary.json`.

The issue asked two questions. Should the group gain `pr_identity_mismatch`? Or is the omission
deliberate, because the token is the surfaced name of three engine reasons the engine's registry
already carries under their operations?

## What the gap does

The group's reader is an operator who filters Symphony's record for reports that carry no failure
class. Its note says so: "A report carrying one of these carries no failure class, so an operator
filtering the record can tell it from a fault." An operator building that filter from the registry
builds it without `pr_identity_mismatch`. A parked base mismatch then falls outside the filter.
Depending on how the filter treats an unrecognized token, the park is either missed or counted as a
fault, and the issue's work is in fact intact, because the refusal came before the write.

A generated type has the same hole. `symphony-rs` renders `NonFailureCondition` from the pinned
registry. It hand-spells `pr_identity_mismatch` in its own park-reason type
(`crates/symphony-model/src/park.rs:104`), because there is no generated variant to take it from.
A second implementation reading the registry gets no spelling for this park at all.

## Why the omission is not deliberate

Two things in the corpus rule out the reading of question 2.

- **0186 did not consider it.** 0186 wrote the Section 14.2 bullet and the Section 16.6 `park_run`
  call. Its `Plan.md` scope names `conformance/vcsx/vocabulary.json` and
  `conformance/vcsx/README.md` and never names Symphony's registry. The omission is a gap in that
  plan, not a choice it recorded.
- **The registry already rejects the reasoning, in the two `await_checks` entries.** Both are engine
  reasons. `conformance/vcsx/vocabulary.json` lists `await_checks:still_pending` and
  `await_checks:budget_floor` under the `await_checks` operation, and Symphony's group lists them as
  well. The two registries have different readers. The engine's is read by an action policy that
  keys on an operation result. The non-failure group is read by the operator above. A token listed
  in the engine registry is therefore not removed from Symphony's group.

The base mismatch needs the entry more than `await_checks` did. For `await_checks`, Symphony reports
the engine's own spelling, so an operator who looked in the engine registry would at least find the
string the record carries. Here Symphony folds three engine reasons into one token with a different
spelling. The three engine spellings are published, but the one the operator actually filters on was
published nowhere. A sentence saying "see the engine registry" would point the operator at three
spellings that never appear in the record they are filtering.

The entry meets the group's own definition, "conditions Symphony reports under a REQUIRED token
that are not Section 14.1 failure classes". Section 14.2 says the condition is not a failure class,
and it gives the spelling.

## Decision

`non_failure_conditions` gains `{ "token": "pr_identity_mismatch", "core": true, "spec_ref":
"Section 14.2" }`, after the two `await_checks` entries, which follows Section 14.2's bullet order.
The group's `note` gains two points:

- The token is Symphony's one spelling for the three engine `base_mismatch` reasons, which
  `conformance/vcsx/vocabulary.json` carries under their operations, and it is the spelling the
  record carries.
- The entry is the **park reason**. The same token is also one of Section 9.10's brokered-result
  reason codes ("for example `pr_conflict`, `scope_denied`, `pr_identity_mismatch`").
  `conformance/README.md` defers that set because the codes are given as examples, not as an
  enumeration. The entry does not publish that set, and the note says so, so that no one reads the
  entry as the first member of an enumeration the specification has not made.

The group's `spec_refs` already cite Section 14.2, and `exhaustive` stays `false`. `SPEC.md` needs
no normative change: Sections 9.10, 14.2 and 16.6 already spell the token. `conformance/README.md`
needs none either: its description of the group gives no members, and its brokered-result deferral
stays accurate. No `Implementation-defined` obligation is added, so no Conformance Statement row is
owed (decision 0128).

`symphony-rs` checked the cost against its tree at `f75f9f3`, with the registry pinned at
`c9f031f`. `crates/symphony-vocab/src/generated.rs:1201` is rendered from the pinned registry, and
`xtask vocab` fails when the two differ. So the gate fires when it re-pins past this decision, not
when the decision merges here. The new variant breaks no `match`, because the only uses of
`NonFailureCondition` outside the generated file are `.token()` calls.

## Options considered

- **A. Leave the group as it was and add a sentence pointing to the engine registry** (question 2).
  The steelman: the registry would not carry two names for one condition, and the engine reasons
  are the more precise record, since they say which operation refused. It loses because the
  sentence points at spellings the operator never sees. The record carries `pr_identity_mismatch`,
  and a filter built from the three engine tokens matches nothing.
- **B. Add the entry with a `reasons` list naming the three engine reasons**, the way
  `standing_condition_lost` lists `required_labels`, `assignee` and `routing`. The steelman: an
  operator would see whether the back-merge, a push or `create_pr` refused, without a second lookup.
  It loses on two counts. `reasons` lists the reason tokens a report under that token carries
  alongside it, and neither Section 14.2 nor Section 16.6 requires the park report to carry the
  engine reason, so the list would add an obligation rather than describe one. And the repair is
  the same in all three cases, one of the two Section 9.10 names, so knowing which operation refused
  does not change what the operator does.
- **C. Add a mechanical check that every literal park reason in Section 16 appears in the group.**
  The steelman: it would have caught this gap, and 0186 was not the first decision whose plan missed
  a registry. It loses because it would read a set of one. The base-mismatch arm is the only
  `park_run` in the pseudocode (`grep -n 'park_run(' SPEC.md` at `cfe849d`: one hit), and the
  `await_checks` parks happen in prose. A check over one call site guards little more than the entry
  itself does.

## Recorded as found, not settled here

The token names two things. One is the result a forge verb returns to the agent when Section 9.10
refuses a write because a second writer acted. The other is the issue's park reason when the engine
refuses a base mismatch. Section 14.2 gives a disposition only for the second. For the first,
Section 9.10 says only that the refusal is not retried and does not enter the Section 8.4 backoff.
Whether that refusal should also park the issue rather than go back to the agent is a separate
question. The note is worded so that it does not settle it.

`symphony-rs` already keeps the two meanings apart. `refusal_outcome`
(`crates/symphony-runner/src/broker.rs:366`) parks on any of the three engine `base_mismatch`
reasons and answers the agent with the engine's own token (`broker.rs:355-362`). `request_merge`'s
`MergeOutcome::PrIdentityMismatch` answers the agent with `pr_identity_mismatch` as an ordinary
result and does not park (`broker.rs:248-256`). If the question is settled toward parking, that is
the one arm that changes there.

## Reconsideration triggers

- **Section 10.8 enumerates the brokered-result reason codes.** The entry's note then has to say how
  the park reason relates to the published set, and the README's deferral goes.
- **The second-writer refusal is given a disposition in Section 14.2.** If it parks, the entry
  covers both meanings and the note's last sentence goes. If it does not, the two meanings may want
  two spellings.
- **A second literal park site appears in Section 16.** Option C then reads more than one call site
  and becomes worth adding.

Relates to 0186 (the Section 14.2 bullet and the Section 16.6 arm), 0184 (the group), and 0175 (the
`reasons` field option B would have used).
