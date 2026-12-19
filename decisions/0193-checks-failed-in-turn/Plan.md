# Plan — 0193 Failed checks return to the agent, and a run failed inside a turn has a path

## Scope

- **`SPEC.md` Section 9.10 (Forge Operations, Pull Requests, and Review Writes):** the
  `await_checks` outcomes bullet, and a new bullet with the reason for `checks_failed`.
- **`SPEC.md` Section 10.8 (Privileged Operation Broker (`symphony` CLI)):** the `scope_denied`
  bullet of the result contract.
- **`SPEC.md` Section 16.6 (Worker Attempt (Workspace + Prompt + Agent)):** the turn loop gains the
  brokered-failure arm.
- **`SPEC.md` Sections 17.4, 17.5, 18.1.2 and 18.1.4:** the matching checks and items.
- **Unchanged in `SPEC.md`:** Section 9.9 (its "`scope_denied` fails the run (Section 10.8)" still
  holds), Sections 14.1 and 14.2 (no class or disposition changes for `scope_denied`), Section 16.7.
- **Unchanged elsewhere:** `VCSX-SPEC.md`, `VCSX-CONTRACT.md`, `conformance/` and both Conformance
  Statement templates.

## Steps

1. **The `await_checks` outcomes.** Ensure the `SPEC.md` Section 9.10 bullet that begins "The
   operation's five outcomes" says that `await_checks:checks_failed` is returned to the agent as an
   ordinary failure of the `request-merge` that met it (Section 10.8), with the reason code that
   verb returns for `merge:checks_failed`, and that the run continues. Done when the bullet names
   `merge:checks_failed` and says the run continues.
2. **The reason.** Ensure a `SPEC.md` Section 9.10 bullet that begins "`checks_failed` is returned
   rather than failing the run attempt" follows the outcomes bullet and gives three points: a retry
   re-reads the same head's failed checks; the agent that can push the commit is the one a failure
   would release, and the retry's prompt carries `attempt` and not the reason (Section 5.4);
   returning it is the ordinary path of Section 10.8 and the disposition `merge` gives the same
   condition. Done when the bullet exists and names `need-help`.
3. **The failure, wherever it arises.** Ensure the `SPEC.md` Section 10.8 bullet that begins "A
   `scope_denied` result is treated as a policy violation" says that the socket is mounted in the
   sandbox, which is scoped to the run attempt (Section 9.4), so the result can arise inside a
   turn, between turns, from an in-sandbox hook half, or from a process the agent left running.
   Ensure it has three sub-bullets. The first says the broker answers the request and MUST answer
   every later request from the run with the same result and perform none of them. The second says
   the executor cancels a turn in flight (Section 10.7) and no later turn starts, after which the
   session is released, both `after_run` halves run, and the worker fails (Section 16.6). The third
   says that before a normal exit the broker stops serving the socket and the attempt then tests
   for the failure. Done when the bullet has the three sub-bullets.
4. **The three tests.** Ensure the `SPEC.md` `run_agent_attempt` function tests
   `broker.run_failure` in three places, each calling `fail_worker` with the reason
   `"broker error: "` joined to `broker.run_failure.reason`:
   - at the top of the `while true:` body, ahead of `build_turn_prompt`, with the release and both
     `after_run` halves first;
   - after the `agent.run_turn(` call and before `if turn_result failed:`, with the release and
     both `after_run` halves first;
   - after the teardown's `run_hook_best_effort("after_run", workspace.path)` and after
     `broker.close()`, ahead of `exit_normal(run_id)`.

   Done when `broker.run_failure` is tested three times in Section 16.6 and `broker.close()`
   precedes the last test.

Done for the whole plan when `python3 scripts/validate_spec_consistency.py` reports no errors and
no changed line is longer than 100 characters.

## Cross-cutting sync

- **`SPEC.md` Section 6.4:** unchanged. No configuration key is added.
- **`SPEC.md` Section 17.4:** the check that begins "A `merge:checks_pending` dispatches the
  engine's" says that `await_checks:checks_failed` is returned to the agent's `request-merge` with
  the `merge:checks_failed` reason code and that the run continues.
- **`SPEC.md` Section 17.5:** the check that begins "A `scope_denied` result fails the run rather"
  says that every later request gets the same result and writes nothing, that a turn in flight is
  cancelled and no later turn starts, that the release and both `after_run` halves come before the
  worker fails, and that a `scope_denied` met between turns or during the teardown fails the run
  and does not reach a normal exit.
- **`SPEC.md` Section 18.1.2:** the broker item says that `scope_denied` fails the run wherever in
  the attempt it arises, with no later request performed.
- **`SPEC.md` Section 18.1.4:** the item that begins "A `merge:checks_pending` is met by" says the
  failed outcome is returned to the agent as `merge:checks_failed` is.
- **`CONFORMANCE-STATEMENT-TEMPLATE.md`:** unchanged. No `Implementation-defined` obligation is
  added (decision 0128).
- **`conformance/vocabulary.json`:** unchanged. It publishes no brokered-result code.

## Anchor changes

None. The pseudocode gains the name `broker.run_failure` and a reason string. Neither renames or
removes an anchor.

## Plan review

`check_plan_anchors.py` against `bb10071`: 4 findings from 10 quoted spans. Against the working
tree: 2. The review ran after the edits, not before them, which is out of the order `CLAUDE.md`
asks for.

- **Q, two spans** in `SPEC.md` ("`checks_failed` is returned rather than failing the run attempt"
  and "broker error:") occur nowhere at `bb10071`. Both are text that steps 2 and 4 add, and both
  occur in the working tree at the section the plan names.
- **R, two sites** carry "rather than failing the": `SPEC.md` Section 10.4 (an unrecognized event)
  and `VCSX-SPEC.md` Section 13.2 (a throttle). Neither is about checks or the broker, and neither
  needs a change.
- **A first draft cited Section 18.1** for two items that are in Sections 18.1.2 and 18.1.4. The
  checker found it, and the plan now names the subsections.
- **C:** sibling worktree. Sections 6.4, 17 and 18 are named. No `Implementation-defined`
  obligation is added, so no template row is owed (decision 0128).
- **P, the premise removed:** that `await_checks:checks_failed` fails the run. Checked for text
  that depended on it with `grep -n -i 'fails the run\|fail the run\|failing the run'` over the
  corpus. No other site states it. `SPEC.md` Section 9.10's "a repository binds `await_checks:*` as
  it binds `merge:*`" still holds and now holds with one disposition for both. Section 17.2 carries
  the same words in its policy-machine check, which also still holds. `VCSX-SPEC.md` Section 4.3's
  "mirrors `merge:checks_failed`" still holds: the class does not change. The other run-failing
  sites (Section 10.5's user-input policy and Section 12.4's prompt failure) end the turn or the
  attempt through the paths Section 16.6 already has, not through the broker.

Second pass, after the review finding that `Background.md` records under Review findings. Steps 3
and 4, and the Section 17.5 and 18.1.2 items, were rewritten. The checker was run again against
the working tree. A first draft of the P note cited Section 9.12 for words that are in Section
9.10, and did not name Section 17.2, which carries the same words. The checker found both. After
the correction it reports 0 findings from 14 quoted spans.

## Status

Applied to `SPEC.md` on branch `0193-checks-failed-in-turn`.
