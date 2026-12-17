# Background — 0192 The verb that meets a base mismatch answers `pr_identity_mismatch`

## Context

Reported from `symphony-rs` in the review of #195 (decision 0191) and filed as issue #198, against
`2391237`. The maintainer settled the reading on the issue. This record writes it down and adds the
sentence that closes it.

`SPEC.md` Section 9.10 (Forge Operations, Pull Requests, and Review Writes) says the engine refuses
`integrate`, `push` and `create_pr` on an open pull request that targets a base other than the one
resolved, as `base_mismatch`, and that "Symphony surfaces each as `pr_identity_mismatch` and parks
the issue (Section 14.2)". Three of the broker's verbs reach those operations: `push` and
`back-merge` (Section 9.9) and `pr` (Section 9.10). The text does not say whether "surfaces" covers
the result such a verb returns to the agent, or only the park record.

`symphony-rs` reads it as the park record only. At `f3d4bc9`, `refusal_outcome`
(`crates/symphony-runner/src/broker.rs:341`) parks the run as `pr_identity_mismatch` and answers the
agent's verb with the engine's own token, for example `push:base_mismatch`. Its doc comment says
`pr_identity_mismatch` "names this side's classification and not the engine's reason". Read at that
commit with `git show f3d4bc9:crates/symphony-runner/src/broker.rs`.

## What the gap does

One condition reaches the agent under two spellings, and timing selects which one the agent gets.

- **Two checks find the same base mismatch.** Section 9.10 requires Symphony to re-read the pull
  request immediately before a mutating forge write, and the re-read checks that the pull request
  "still targets the resolved base". The engine checks the same base clause at the write. A pull
  request retargeted before the re-read is refused by Symphony, and the verb list spells that
  refusal `pr_identity_mismatch`. A pull request retargeted between the re-read and the write is
  refused by the engine. Under the park-record-only reading, the agent then gets
  `create_pr:base_mismatch`. The `pr` verb therefore answers one condition with one of two codes,
  and the agent cannot know which.
- **Decision 0186 moved the check, and under that reading it also changed the spelling.** 0186's
  failure path (its `Background.md`, step 4) ended with the `pr` re-read refusing as
  `pr_identity_mismatch`. 0186 added the engine's check at `integrate` and `push`, so the same
  scenario is now refused earlier, at the agent's first `push`. Under the park-record-only reading,
  the agent now gets `push:base_mismatch` where it got `pr_identity_mismatch` before. 0186 did not
  intend that change. Its reason for reusing the token was "so nothing new reaches the broker's
  verbs", which is a statement about the verb result.
- **A Section 17 check branches on the value.** Section 17.9 (Concurrency Stress) requires that
  "every mutating forge write either applies to the pull-request identity its session established or
  is refused with `pr_identity_mismatch`". Its third check puts a pull request retargeted to a
  different base under the same guard. Under the park-record-only reading, an implementation fails
  that check whenever the engine, not the re-read, finds the mismatch. The alternative is a check
  that knows which side found it, and a consumer cannot see that.

## The reading, and why the text needs a sentence

The text supports the verb-result reading in three places.

- **Section 9.10 already uses "surfaced" for the verb result.** Two bullets before the engine
  bullet, the identity refusal "is surfaced through the broker's forge verbs with a stable reason
  code (below)". The engine bullet's "surfaces each as `pr_identity_mismatch`" uses the same word
  for a case of the same refusal.
- **The base mismatch is a case of that refusal.** The re-read checks the base, and the engine
  bullet applies "the base clause itself". The verb list then says "`pr_identity_mismatch` is the
  refusal above".
- **Decision 0186's stated reason**, quoted above, is about the broker's verbs.

The text also leaves room for the other reading. Section 10.8 gives the brokered reason codes by
example only, and `conformance/README.md` defers that set, so nothing says that an engine token does
not pass through to the agent. The verb list defines `pr_identity_mismatch` by "the one the re-read
found", which a reader can take to exclude a refusal the engine made. A reading that two careful
readers took differently needs a sentence, not a thread.

## Options considered

- **The verb result carries `pr_identity_mismatch`, with no further detail required.** Chosen.
- **The verb result carries `pr_identity_mismatch` and, as required detail, the engine's reason.**
  Steelman: the agent, or a later reader of the transcript, would see which of the back-merge, a
  push or `create_pr` refused, and so where in the run the mismatch was found. It loses for the
  reason decision 0191 declined a `reasons` list on the park report. The repair is the same for all
  three: one of the two that Section 9.10 names, and both are an operator's. The agent cannot act on
  the difference, because the run parks. Section 10.8's result contract already says "at least" a
  status and a reason code, so an implementation that adds the engine's reason as detail conforms
  without a sentence that requires it.
- **The verb result carries the engine's token, and only the park uses `pr_identity_mismatch`.**
  This is `symphony-rs`'s reading. Steelman: the agent's verb ran an engine operation, and the
  engine's token says exactly which operation refused. Symphony would not translate a result, so
  each brokered result would be the engine's, whatever the reason. It loses because the agent would
  then see one condition under two spellings, chosen by timing, as "What the gap does" shows. It
  also contradicts 0186's reason for reusing the token. A uniform pass-through of engine tokens is a
  question about the whole brokered-result set, which stays deferred (below). It is not a reason to
  answer this one refusal in two ways.
- **No change, and the reading stays in the issue thread.** Steelman: the maintainer settled it, and
  one implementation changes one expression. It loses because the next implementation reads the
  same text and can reach the same other reading. The thread is not part of the specification.

## Decision and reasoning

Section 9.10's engine bullet gains one sentence. Where the engine's `base_mismatch` refusal answers
a brokered verb (`push`, `back-merge` or `pr`), the verb's result carries `pr_identity_mismatch` as
its reason code, not the engine's token. The verb list's definition of `pr_identity_mismatch` names
the engine's base refusal beside the re-read. Section 17.4's base-mismatch check and Section
18.1.4's item say the same of the verb result. The run-start back-merge (Sections 9.8, 16.6) answers
no verb, because the agent has not started, and the sentence says "brokered verb" so that it does
not reach that case.

The disposition does not change. The issue is parked as before (Section 14.2). The sentence decides
only the spelling the agent gets.

No registry changes. The brokered-result reason codes stay deferred (`conformance/README.md`), and
`conformance/vocabulary.json`'s `non_failure_conditions` note already says that the record carries
Symphony's spelling, not the engine's. No `Implementation-defined` obligation is added, so neither
Conformance Statement template changes (decision 0128).

`symphony-rs` changes `refusal_outcome` so that the `Park` arm's `answer` is `pr_identity_mismatch`,
at the re-pin that takes this decision.

## Recorded as found, not settled here

The engine-token question is wider than this refusal. At `f3d4bc9`, `refusal_outcome`'s other arm
answers every ordinary refusal with the engine's full token (`BrokerVerbOutcome::Ordinary`), for
example `push:non_fast_forward`. Sections 9.9 and 10.8 give the bare `non_fast_forward` as their
example. Whether a brokered result spells an ordinary refusal as the engine's `op:reason` or as a
bare reason is part of the deferred brokered-result set. This decision does not settle it. It only
makes sure that, whatever that set becomes, one condition does not have two spellings.

## Reconsideration triggers

- **The brokered-result reason codes enumerated** (the `conformance/README.md` deferral's own
  trigger). If the enumeration passes engine tokens through as a rule, this sentence becomes the
  documented exception, and the enumeration has to say so.
- **A case where the agent can act on a base mismatch**, for example a verb that lets the agent ask
  for a retarget. The agent then needs to know which operation refused, and the detail declined
  above becomes worth requiring.
- **The Section 9.10 re-read removed in favour of the engine's check alone.** Then only one check
  finds the mismatch, and the two-spellings argument no longer holds. The Section 17.9 argument and
  0186's stated reason still do.
