# Background — 0193 Failed checks return to the agent, and a run failed inside a turn has a path

## Context

Reported from `symphony-rs` decision 0174 (its roadmap G13) and filed as issue #201, against
`bb10071`. `SPEC.md` Section 9.10 (Forge Operations, Pull Requests, and Review Writes) said:
"`await_checks:checks_failed` fails the run attempt, the checks having completed and not passed."

Symphony dispatches `await_checks` when a `merge` reports `checks_pending`. The agent asks for that
`merge` through the broker's `request-merge` verb during a turn. The outcome therefore arrives
inside a turn. Section 16.6 (Worker Attempt) has no path that fails the worker from inside a turn.
Its turn-loop `fail_worker` calls follow a failed prompt, a failed turn or a failed refresh, and
each comes after `agent.release` and both `after_run` halves. The issue asks four questions: what
the agent is told, which reason the failure carries, what the broker does with a later request, and
why `merge:checks_failed`, the same condition, does not fail the run too.

## What the rule does

The rule fails the run on a condition that the failure cannot change, and it releases the one party
that can change it.

- **A retry re-reads the same failed checks.** The checks ran against the pull request's head. Only
  a pushed commit moves that head. A failed attempt arms a Section 8.4 backoff retry, and the
  retry's agent finds the same head with the same failed checks. Section 8.4's backoff exists for
  transient failures. Section 9.10 already uses that argument to park `still_pending` rather than
  retry it: "a check run that is still running is not failing — a retry re-enters a wait that
  exhausts the same bound again". The same argument applies here: a check run that failed does not
  pass on a second read.
- **The retry's agent is not told why.** Section 5.4 (Prompt Template Contract) gives the template
  `issue` and `attempt`. The retry entry carries the error (Section 16.7,
  `"worker exited: %reason"`), but no template variable reaches it. So the agent that starts the
  retry does not know that the checks failed. It sees only that it is a retry. Checked at
  `bb10071`: Section 5.4 and Section 12.1 (Inputs) list `issue` and `attempt` and nothing else.
- **The agent that could repair the checks is the one released.** The agent asked for the merge in
  the belief that its work was complete. The failed checks are the evidence that it was not. Under
  Section 10.8, "Ordinary failures are returned to the agent so it can adapt". A failed check run is
  that kind of failure: the agent can read the work again, fix it, push and ask for the merge
  again, all in the same session.
- **One condition has two dispositions, and the forge's timing selects one.** `merge:checks_failed`
  (`VCSX-SPEC.md` Section 4.3: "Required checks failed.") had no Symphony disposition, so it took
  Section 10.8's ordinary path and returned to the agent. `await_checks:checks_failed` failed the
  run. Which one the agent meets depends on whether the checks were still running when the agent
  asked for the merge. That is a property of the code host's timing and not of the work.
  `VCSX-SPEC.md` Section 4.3 says the `await_checks` reason "mirrors `merge:checks_failed`".

The reasoning for the original rule was not recorded. Decision 0112 gave `checks_failed` its class,
`error`, "mirroring `merge:checks_failed`, because there is nothing to wait for". Decision 0115
argued at length for parking `still_pending` and `budget_floor`. Neither argued for failing the run
on `checks_failed`. The class `error` says that waiting does not help. It does not say that the run
must fail: `merge:checks_failed` has the same class and returns to the agent.

## A second defect the same question exposes

Section 16.6 has no in-turn failure path for any brokered result, not only for this one. Section
10.8 already requires one: "A `scope_denied` result is treated as a policy violation: the run MUST
fail rather than allowing the agent to retry around the boundary." `scope_denied` arrives inside a
turn too, and the issue's three other questions are open for it in the same way. What does the
agent get? Which reason does the failure carry? What happens to a request that arrives after the
failure and before the turn ends? Removing `checks_failed` from the set does not close the gap. It
leaves `scope_denied` as the one case.

The third question matters most. A broker that performed a later request would let the agent do
the thing the boundary refused, through a second request sent before the turn ends. That is the
"retry around the boundary" that Section 10.8 forbids.

`symphony-rs` already has the mechanism. At `63ed0a7` its broker routes `scope_denied`
(`crates/symphony-broker/src/result.rs`, `BrokerFailure::ScopeDenied(_) => Disposition::FailRun`)
and `await_checks:checks_failed` (`crates/symphony-runner/src/broker.rs`,
`AwaitChecksDisposition::FailRunAttempt`) through one `FailRun` outcome. The host maps that outcome
to `AttemptEffect::FailWorker` (`crates/symphony-host/src/composition/attempt.rs`). The issue
reports what that path does: it answers every later request with the same answer and performs
nothing, cancels the turn, releases the session and runs both `after_run` halves. The specification
now states that path once, for `scope_denied`.

## Options considered

### For `await_checks:checks_failed`

- **Return it to the agent, as `merge:checks_failed` is.** Chosen. The agent gets an ordinary
  failure of its `request-merge`, and the run continues.
- **Keep failing the run, and specify the in-turn path.** This is what `symphony-rs` built. The
  steelman: a run that cannot merge because its checks fail is a run that did not do its job, and
  ending it bounds the cost. An agent that cannot fix the checks can loop: ask for the merge, wait
  up to `vcs.await_bound_ms`, read `checks_failed`, ask again. Each loop spends forge budget and a
  turn. Failing the run stops that loop at once. A failure also leaves a record an operator reads
  (`worker exited: ...`), and a returned result leaves only the agent's transcript.

  It loses on its own terms. The cost it bounds is not bounded: the retry starts a new agent session
  with the full prompt, which spends more tokens than a turn, on a schedule that never ends, because
  the backoff is capped at `agent.max_retry_backoff_ms` and not counted. Each retry meets the same
  failed checks, because nothing in the retry pushes a commit unless its agent decides to without
  knowing why. The loop it fears is already bounded where the checks are returned: by
  `agent.max_turns`, by the turn timeouts and by the await bounds, and, under the task model, by
  `need-help`. The record argument also fails. The `await_checks` behind the agent's
  `request-merge` is a call that reached the code host, and Section 13.1 (Logging Conventions)
  requires a record of it with its outcome and its failure reason. Checked at `bb10071`: `SPEC.md`
  has no retry limit (no `max_retries` or attempt cap), so "never ends" holds.
- **Park it.** The steelman: a failure the agent cannot repair needs a human, and parking is how
  Symphony hands an issue to a human. It loses because most failed checks are repairable by the
  agent: they are failing tests, lint and type errors that it introduced. Parking every one makes
  the ordinary case the one that needs an operator, which is the reason Section 9.10 gives for not
  parking `no_checks`. An agent that finds it cannot repair the checks can ask for help itself.

### For the in-turn failure path

- **One path in Section 16.6 for a brokered result that fails the run, stated in Section 10.8.**
  Chosen. The broker answers the request and every later one with the failure and performs none of
  them. The executor cancels the turn. The attempt then releases the session, runs both `after_run`
  halves and fails the worker, in the order the other turn-loop failures take.
- **Let the turn run to its end, with every later request refused.** The steelman: no `cancel` is
  needed, and an agent that reads the refusal may stop by itself, so the turn ends cleanly with a
  resumable continuation. It loses because nothing bounds the turn but the turn timeout, and the
  agent spends tokens on a run that has already failed. The continuation it keeps has no use: the
  run is failing, and Section 16.7's retry starts a new session.
- **Leave the broker's answer to later requests unstated.** The steelman: the cancel ends the turn
  soon after the failure, so few requests can arrive. It loses because "few" is not "none". A
  request that arrives in that window and is performed is the retry around the boundary.

### For the scope of this decision

- **Fail paths only.** Chosen. The in-turn parks (`pr_identity_mismatch` on a brokered `push`,
  `back-merge` or `pr`, and `still_pending` or `budget_floor` on `request-merge`) arrive inside a
  turn in the same way, and Section 16.6 has no path for them either.
- **Fail and park paths together.** The steelman: the mechanism is the same, and a second decision
  repeats the analysis. It loses because the park path is not only an in-turn question. Section
  16.6 already calls `park_run` after `integrate`, and `on_worker_exit` (Section 16.7) has no arm
  for a park, so a park reason falls to the `else` arm and arms a backoff retry, which Section 14.2
  forbids. Repairing that needs a decision on what holds a parked issue against the next tick's
  dispatch, and the park record is optional today (Section 14.2). It is recorded below and filed
  as issue #202.

## Decision and reasoning

- **Section 9.10:** `await_checks:checks_failed` is returned to the agent as an ordinary failure of
  the `request-merge` that met it, with the reason code that verb returns for `merge:checks_failed`.
  The run continues. A new bullet gives the reasoning above. One spelling, for the reason decision
  0192 gave for `pr_identity_mismatch`: the agent meets one condition with one code, whichever
  operation found it. The spelling itself stays with the deferred brokered-result set
  (`conformance/README.md`).
- **Section 10.8:** the `scope_denied` bullet says how the failure ends the run wherever in the
  attempt it arises. The broker MUST answer every later request with the same result and perform
  none of them. The executor cancels a turn in flight, and no later turn starts. The attempt ends
  in the turn loop's order. Before a normal exit, the broker stops serving the socket and the
  attempt tests for the failure.
- **Section 16.6:** the attempt tests `broker.run_failure` in three places, and each failure calls
  `fail_worker` with `"broker error: " + reason`:
  - at the top of each pass of the turn loop, so that no turn starts for a run the broker ended;
  - after `run_turn` returns and before `turn_result` is tested, because the cancelled turn's
    outcome is a consequence of the failure, not its cause;
  - after the normal teardown and `broker.close()`, in place of `exit_normal`.
- **Sections 17.4, 17.5, 18.1.2, 18.1.4:** the matching checks and items. The third place and the
  first item were added after review (see "Review findings").

The answers to the issue's four questions:

1. **What the agent is told.** For `checks_failed`: the ordinary failure that `merge:checks_failed`
   gives. For `scope_denied`: the failure result, for that request and for every later one.
2. **The failure reason.** `checks_failed` no longer fails the run. A run that `scope_denied` fails
   carries `"broker error: scope_denied"`, in the shape of `"integrate error: " + reason`.
3. **A later request.** The broker answers it with the same result and performs nothing, until it
   stops serving the socket before the normal exit.
4. **Why `merge:checks_failed` does not fail the run.** It does not, and now neither does
   `await_checks:checks_failed`. The two have one disposition.

The guarantee in Section 10.8 is stated over what a consumer can check: after a `scope_denied`, a
later request from the run returns the same failure, and nothing reaches the remote, the forge or
the tracker.

No `Implementation-defined` obligation is added, so neither Conformance Statement template changes
(decision 0128). No registry changes: `conformance/vocabulary.json` publishes no brokered-result
code, and `VCSX-SPEC.md`'s reason and class for `await_checks:checks_failed` do not change. Only
Symphony's disposition does.

`symphony-rs` changes `await_checks_disposition` so that `checks_failed` answers `Ordinary` with the
`merge:checks_failed` answer, and retires `an_await_checks_checks_failed_fails_the_run` and
`a_live_merge_whose_checks_failed_fails_the_run`. Its `FailRun` path stays and serves
`scope_denied`. Its G15 ordering defect (the failure reported before the `after_run` halves) now
applies to `scope_denied`.

## Review findings

### The test after `run_turn` covered only a failure inside a turn

Reported on issue #201 by the `symphony-rs` side, against the first version of #203 (`400610b`).
The first version tested `broker.run_failure` only after `run_turn` returned. The broker serves the
per-run socket for the whole attempt, not only during a turn. A request that the agent started in
the background and did not wait for can reach the broker after `run_turn` returns. If it meets
`scope_denied`, the broker refuses it and every later request, but the run does not fail:

- If the issue is no longer active, or `turn_number >= max_turns`, the loop breaks and reaches
  `exit_normal`. A scope violation then ends as a normal exit, and Section 10.8 says "the run MUST
  fail".
- Otherwise a new turn starts in which every brokered request fails, and the run fails only when
  that turn ends.

Checked at `bb10071`. Section 9.4 (Workspace Hooks) scopes the sandbox to the run attempt: it
"exists from workspace provisioning until the attempt ends". Section 9.6 mounts the socket in it.
Section 10.7 already names a process the agent backgrounded. The finding holds.

The window is wider than the report. The report proposed two more tests: one before each
`build_turn_prompt`, and one after the loop, before the teardown. That second test still misses a
request sent during the teardown. The in-sandbox `after_run` half runs in the same sandbox and can
call the `symphony` CLI, and a process the agent left running can still be alive. The in-sandbox
`after_create` and `before_run` halves can also call it before the first turn. The repair therefore
puts the last test after the teardown, and makes the broker stop serving the socket before it. Then
no request reaches the broker after the last test, and the order stays release, both `after_run`
halves, then the failure.

The shape of the defect: a rule stated over "inside a turn" for a resource whose scope is the
attempt. The first version took the issue's framing ("in the middle of a turn") as the scope of the
failure, and did not check the scope of the socket. This is the first review finding on this
decision. It was not introduced by the repair of an earlier finding. The report's own repair had a
smaller form of the same shape: it moved the last test to the end of the loop, which is still
earlier than the end of the socket's scope.

The spec did not say when the per-run socket closes. It still says so only for the normal exit,
the one exit where a later request could change the outcome. A failed exit already fails.

## Recorded as found, not settled here

- **`park_run` has no exit arm.** Section 16.6 calls `park_run(run_id, "pr_identity_mismatch")`
  after `integrate`. Section 16.6's header comment names the exits that `fail_worker`,
  `fail_engine_invocation` and `exit_normal` produce, and not `park_run`. `on_worker_exit` (Section
  16.7) branches on `normal` and `engine_invocation_failures`, and every other reason arms a backoff
  retry. Section 14.2 says the base mismatch is "parked, not retried and not failed". Filed as
  issue #202.
- **The in-turn parks have no Section 16.6 path.** `pr_identity_mismatch` on a brokered verb, and
  `still_pending` and `budget_floor` on `request-merge`, park the issue from inside a turn. The
  park path in the item above has to exist first. Filed in issue #202 with it.

## Reconsideration triggers

- **A prompt variable that carries the retry's reason.** If Section 5.4 gains a variable that tells
  a retry's agent why the attempt before it failed, the "not told why" argument goes. The "same
  head, same checks" argument and the one-disposition argument remain.
- **A brokered verb that reads the checks' details.** If the agent can read which checks failed and
  why, returning the result becomes more useful. If evidence shows that agents cannot repair failed
  checks from inside the sandbox in most cases, parking becomes the better disposition, and this
  decision is reopened.
- **A second brokered result that fails the run.** The Section 16.6 path is stated over
  `broker.run_failure`, not over `scope_denied` alone, so a second one uses it. Whether that result
  fails the run is its own decision.
- **The brokered-result reason codes enumerated** (the `conformance/README.md` deferral's
  trigger). The enumeration then names the one spelling that `merge:checks_failed` and
  `await_checks:checks_failed` share.
