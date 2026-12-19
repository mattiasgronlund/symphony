# Symphony Service Specification

Status: Draft v1 (language-agnostic)

Purpose: Define a service that orchestrates coding agents to get project work done.

## Normative Language

The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `MAY`, and
`OPTIONAL` in this document are to be interpreted as described in RFC 2119.

`Implementation-defined` means the behavior is part of the implementation contract, but this
specification does not prescribe one universal policy. Implementations MUST document the selected
behavior.

## 1. Problem Statement

Symphony is a long-running automation service that continuously reads work from an issue tracker
(at least Linear and Forgejo), creates an isolated workspace for each issue, and runs a coding agent
session for that issue inside the workspace.

The service solves four operational problems:

- It turns issue execution into a repeatable daemon workflow instead of manual scripts.
- It isolates agent execution in per-issue workspaces so agent commands run only inside per-issue
  workspace directories.
- It keeps the workflow policy in-repo (`WORKFLOW.md`) so teams version the agent prompt and its
  in-sandbox hooks with their code.
- It provides enough observability to operate and debug multiple concurrent agent runs.

Implementations are expected to document their trust and safety posture explicitly, in the
Conformance Statement (Section 19). This specification does not require a single approval, sandbox,
or operator-confirmation policy; some
implementations target trusted environments with a high-trust configuration, while others require
stricter approvals or sandboxing.

Important boundary:

- Symphony is a privileged broker: it performs all outward side effects (VCS remote operations,
  pull-request creation, and issue-tracker interaction) on the agent's behalf, holding the
  credentials those operations require.
- The coding agent runs sandboxed and credential-less. It supplies only the content of those
  operations (commit and pull-request text, comments, milestone signals) and requests them through a
  `symphony` broker CLI rather than acting on credentials directly.
- Symphony *enables* Ways of Working and *enforces* none beyond the **secret-isolation invariant**:
  the coding agent never needs VCS, Forge, or tracker credentials (Sections 10.8, 15.3), with a
  companion scope guard that confines every brokered operation to the run's repository, issue, and
  work branch. How a repository commits, reviews, transitions tickets, formats messages, and merges
  is repository-owned configuration (Section 5), not Symphony-enforced policy. This principle
  organizes the service into layers and deployment topologies (Section 3.4).
- A successful run can end at a workflow-defined handoff state (for example `Human Review`), not
  necessarily `Done`.

## 2. Goals and Non-Goals

### 2.1 Goals

- Poll the issue tracker on a fixed cadence and dispatch work with bounded concurrency.
- Maintain a single authoritative orchestrator state for dispatch, retries, and reconciliation.
- Create deterministic per-issue workspaces and preserve them across runs.
- Run each coding-agent session inside a configurable sandbox so credentials and the host stay
  outside the agent's reach.
- Stop active runs when issue state changes make them ineligible.
- Recover from transient failures with exponential backoff.
- Load runtime behavior from a repository-owned `WORKFLOW.md` contract.
- Expose operator-visible observability (at minimum structured logs).
- Support tracker/filesystem-driven restart recovery without requiring a persistent database; exact
  in-memory scheduler state is not restored.
- Let a repository own its Way of Working (commit, review, ticket transitions, message formatting,
  merge) through repository-owned configuration (Section 5), while Symphony guarantees only the
  secret-isolation invariant and its scope guard.

### 2.2 Non-Goals

- Enforcing a particular Way of Working — commit conventions, review or merge policy, message
  format, or content hygiene. Those are repository-owned (Section 5); Symphony enables them and
  enforces only secret isolation and scope.
- Rich web UI or multi-tenant control plane.
- Prescribing a specific dashboard or terminal UI implementation.
- General-purpose workflow engine or distributed job scheduler.
- Built-in product logic for *what* to write in tickets, PRs, or comments. Symphony brokers those
  operations and enforces authorization scope; the content is supplied by the agent and the workflow
  prompt.
- Mandating a single default approval, sandbox, or operator-confirmation posture for all
  implementations (the sandbox is REQUIRED but its profile is configurable; see Section 9.6).

## 3. System Overview

### 3.1 Main Components

1. `Workflow Loader`
   - Reads the repository's `WORKFLOW.md` from the working tree the run acts in (Section 5.1).
   - Parses YAML front matter and prompt body.
   - Returns `{config, prompt_template}`.

2. `Config Layer`
   - Exposes typed getters for workflow config values.
   - Applies defaults and environment variable indirection.
   - Performs validation used by the orchestrator before dispatch.

3. `Issue Tracker Client`
   - Fetches candidate issues in active states.
   - Fetches current states for specific issue IDs (reconciliation).
   - Fetches terminal-state issues during startup cleanup.
   - Normalizes tracker payloads into a stable issue model.

4. `Orchestrator`
   - Owns the poll tick.
   - Owns the in-memory runtime state.
   - Decides which issues to dispatch, retry, stop, or release.
   - Tracks session metrics and retry queue state.

5. `Workspace Manager`
   - Maps issue identifiers to workspace paths.
   - Ensures per-issue workspace directories exist.
   - Runs workspace lifecycle hooks.
   - Cleans workspaces for terminal issues.

6. `Agent Runner`
   - Creates workspace.
   - Builds prompt from issue + workflow template.
   - Launches the coding agent app-server client.
   - Streams agent updates back to the orchestrator.

7. `Privileged Operation Broker`
   - Exposes the `symphony` CLI to the sandboxed agent over a per-run socket.
   - Performs VCS remote, pull-request, and issue-tracker operations using credentials the agent
     never sees.
   - Enforces per-run authorization scope on every brokered operation.

8. `Status Surface` (OPTIONAL)
   - Presents human-readable runtime status (for example terminal output, dashboard, or other
     operator-facing view).

9. `Logging`
   - Emits structured runtime logs to one or more configured sinks.

The per-issue run is carried by an `Execution Process` (the *executor*): for one issue it composes
the `Workflow Loader` (1), the `Workspace Manager` (5), the `Agent Runner` (6), and a per-run
`Privileged Operation Broker` (7) — workspace and object-store provisioning, reading the
repository's `WORKFLOW.md` from the tree it derived (Section 5.1), prompt construction, the agent
turn loop, privileged-operation mediation, and workspace lifecycle hooks. The `Orchestrator` (4)
dispatches a run to exactly one executor across an orchestrator↔executor seam that is always
present; locally the seam is an in-process call (the executor runs in the orchestrator's host), and
it MAY instead be a network transport to a remote executor (Section 9.11). The executor is the host
relative to its own agent sandbox (Section 9.6), so it runs both hook trust levels (Section 15.4)
and instantiates the secret-isolation boundary — sandbox, per-run broker socket, credential-less
agent — wherever it runs.

### 3.2 Abstraction Levels

Symphony is easiest to port when kept in these layers:

1. `Policy Layer` (repo-defined)
   - `WORKFLOW.md` prompt body.
   - Team-specific rules for ticket handling, validation, and handoff.

2. `Configuration Layer` (typed getters)
   - Parses the three configuration artifacts into typed runtime settings (Sections 5, 6.1); the
     `WORKFLOW.md` front matter supplies the in-sandbox hook halves.
   - Handles defaults, environment tokens, and path normalization.

3. `Coordination Layer` (orchestrator)
   - Polling loop, issue eligibility, concurrency, retries, reconciliation.

4. `Execution Layer` (the execution process / executor)
   - Filesystem lifecycle, workspace preparation, the coding-agent protocol, and per-run
     privileged-operation mediation, carried by one execution process per issue.
   - Reached from the Coordination Layer across an always-present orchestrator↔executor seam whose
     local form is an in-process call and whose remote form is a network transport (Sections 9.11,
     10).

5. `Integration Layer` (Linear adapter)
   - API calls and normalization for tracker data.

6. `Observability Layer` (logs + OPTIONAL status surface)
   - Operator visibility into orchestrator and agent behavior.

### 3.3 External Dependencies

- Issue tracker API (at least Linear and Forgejo; selected by `tracker.kind`).
- Local filesystem for workspaces and logs.
- A conforming VCS engine (Section 3.4), and through it the VCS host API (GitHub or Forgejo) and
  whatever local version-control tooling its backend needs, for repository provisioning, push, and
  pull requests.
- A supported coding agent (for example Codex or Claude Code) and its adapter (Section 10.9).
- Agent sandbox mechanism (for example `jai` on Linux, https://jai.scs.stanford.edu, or an
  equivalent on other platforms).
- Host environment authentication for the issue tracker and coding agent.

### 3.4 Layers, the VCS Engine, and Deployment Topologies

Symphony *enables* Ways of Working and *enforces* only the secret-isolation invariant (Section 1).
That principle factors the service into three layers:

1. `Broker Core`
   - Secret isolation, the per-run scope guard, the per-run broker socket, and
     credentialed-operation mediation (Sections 9.6, 10.8, 15.3). It is the only Core-Conformance
     guarantee in the VCS/Forge/tracker domain and is independently conformant: it can be satisfied
     for a single interactive agent session, with no polling daemon, in a workspace that already
     exists (Section 18.1.1). Its conformance profile is `Broker Core Conformance` (Section 17).

2. `VCS Engine`
   - The VCS-workflow mechanics: obtaining and maintaining a repository's checkout (Section 9.7),
     the `ship`/`land` entry points, and one policy-graph executor that runs the action-policy
     machine (Section 9.12) over a repository's Way of Working (Section 5).
   - REQUIRED of any deployment that obtains or maintains a repository, or that performs a remote
     VCS or forge operation: this specification gives those operations to the engine and defines no
     other component that performs them (Sections 9.7, 18.1.4). A deployment that performs none of
     them — a single agent session in a workspace that already exists — needs no engine.
   - Symphony consumes the engine through its **contract**, not its implementation, the way this
     specification defers to the coding-agent app-server protocol (Section 10): the engine's entry
     points and policy vocabulary are named here, and its wire, configuration, and plugin schemas
     are deferred to the engine contract document (`VCSX-CONTRACT.md`).
   - The engine is an independent deliverable, pinned as an external tool and released on its own
     cadence; this specification names no engine implementation or language normatively. One
     realization is the `vcsx` engine.

3. `Autonomous Daemon`
   - Polling, dispatch, bounded concurrency, multi-repo routing, task management (Section 4.1.9),
     and the autonomous driver. It is layered on the Broker Core and consumes the VCS Engine. Its
     conformance profile is `Daemon Conformance` (Section 17).

Conformance follows the layers, not the topologies: each layer has its own profile, and a topology
claims the profiles it composes (below). The engine layer has no profile in this specification — a
conforming engine's obligations are those of the engine contract and its specification, and Section
18.1 states only the condition under which a conforming engine is REQUIRED.

One executor, two front-ends: interactive `ship`/`land` and the autonomous daemon — the engine's
embedded-driver front-end — run the **same** policy-graph executor over the **same** repository Way of
Working (`repo.policy.toml`, Section 5), differing only in their initiator and in how the abstract
`escalate` action binds (Section 9.12). A given repository policy therefore yields the same operation
flow through either front-end.

Three deployment topologies compose the layers:

- `daemon` — the autonomous daemon over the Broker Core, driving the VCS Engine. The full service
  described by this specification. Claims `Broker Core Conformance` and `Daemon Conformance`, plus
  a conforming engine, which it obtains repositories through (Sections 9.7, 18.1).
- `interactive-agent` — the Broker Core plus the VCS Engine's `ship`/`land`, driving one interactive
  agent session with no polling daemon. It gets secret isolation and Way-of-Working automation
  without dispatch. Claims `Broker Core Conformance` plus a conforming engine.
- `engine-direct` — the VCS Engine alone, run directly by an operator who holds the credentials, with
  no Broker Core sandbox. It is outside the agent-secret-isolation model, for a human-driven
  workflow. Claims a conforming engine only, and therefore no profile defined here.

The Broker Core's secret-isolation invariant holds in every topology that runs a coding agent
(`daemon` and `interactive-agent`); `engine-direct` has no sandboxed agent and therefore no
agent-secret boundary to instantiate.

## 4. Core Domain Model

### 4.1 Entities

#### 4.1.1 Issue

Normalized issue record used by orchestration, prompt rendering, and observability output.

Fields:

- `id` (string)
  - Stable tracker-internal ID.
- `identifier` (string)
  - Human-readable ticket key (example: `ABC-123`).
- `title` (string)
- `description` (string or null)
- `priority` (integer or null)
  - Lower numbers are higher priority in dispatch sorting.
- `state` (string)
  - Current tracker state name.
- `branch_name` (string or null)
  - Tracker-provided branch metadata if available. OPTIONAL and tracker-dependent: an adapter whose
    tracker has no native branch metadata leaves it null or MAY synthesize one.
- `url` (string or null)
- `labels` (list of strings)
  - Normalized with `Lowercase Normalization` (Section 4.2).
- `assignees` (list of strings)
  - The tracker principals the issue is assigned to; a list because a tracker MAY assign several.
    OPTIONAL and tracker-dependent: an adapter whose tracker has no assignee model leaves it empty
    and declares that it populates none (Section 11.7), so no assignee filter is configurable
    against it (Section 6.3) and assignee-gated dispatch (Section 8.2) does not gate.
  - Normalized with `Lowercase Normalization` (Section 4.2), as `labels` are.
  - The identifier an adapter publishes here MUST distinguish the tracker's principals under
    `Lowercase Normalization`: an adapter whose stable identifier does not — a case-significant
    opaque id, two of which can normalize to one value — publishes the tracker's login or handle
    instead. Which identifier it publishes is `Implementation-defined` and MUST be documented
    (Section 19).
- `project` (string or null)
  - The tracker container the issue belongs to: a Linear project, and for the `forgejo` adapter the
    owning repository. OPTIONAL and tracker-dependent: an adapter whose tracker has no such model
    leaves it null.
  - Normalized with `Lowercase Normalization` (Section 4.2), as `labels` are.
  - The identifier an adapter publishes here MUST distinguish the tracker's containers under
    `Lowercase Normalization`: an adapter whose stable identifier does not publishes the
    human-facing key or slug instead. Which identifier it publishes is `Implementation-defined` and
    MUST be documented (Section 19).
- `team` (string or null)
  - The tracker's owning group for the issue, where its model has one distinct from `project` — a
    Linear team. OPTIONAL and tracker-dependent: an adapter whose tracker has no such model leaves
    it null. Normalized, published, and documented as `project` is.
- `blocked_by` (list of blocker refs)
  - OPTIONAL and tracker-dependent: an adapter whose tracker has no dependency model leaves it
    empty, and blocker-gated dispatch (Section 8.2) then observes no blockers.
  - Each blocker ref contains:
    - `id` (string or null)
    - `identifier` (string or null)
    - `state` (string or null)
- `created_at` (timestamp or null)
- `updated_at` (timestamp or null)
- `metadata` (map)
  - Opaque, adapter-owned key/value pairs carrying tracker-specific data the fields above do not
    capture (for example Jira custom fields or board columns); empty when the adapter has none. The
    orchestrator core does not interpret it. An adapter MAY use it to round-trip a provider write
    handle (for example a GitHub Projects v2 item id) instead of re-resolving it per write.

#### 4.1.2 Workflow Definition

Parsed `WORKFLOW.md` payload:

- `config` (map)
  - YAML front matter root object.
- `prompt_template` (string)
  - Markdown body after front matter, trimmed.

#### 4.1.3 Service Config (Typed View)

Typed runtime values derived from the resolved configuration of all three artifacts (Sections 5,
6.1) plus environment resolution. Most come from the operator policy config; what
`WorkflowDefinition.config` supplies is the in-sandbox half of the workspace hooks (Sections 5.3.4,
15.4).

Examples:

- poll interval (operator policy config)
- workspace root (operator policy config)
- active and terminal issue states (operator policy config)
- concurrency limits (operator policy config)
- coding-agent executable/args/timeouts (operator policy config)
- workspace hooks (repository-owned: host-side in `repo.policy.toml`, in-sandbox in `WORKFLOW.md`)

#### 4.1.4 Workspace

Filesystem workspace assigned to one issue identifier.

Fields (logical):

- `path` (absolute workspace path)
- `workspace_key` (sanitized issue identifier)
- `created_now` (boolean, used to gate `after_create` hook)
  - True when this call created the directory, including recreating one that was uncreated (Section
    9.2); false only for a workspace that is created.

#### 4.1.5 Run Attempt

One execution attempt for one issue.

Fields (logical):

- `run_id`
  - Identifies this run attempt. REQUIRED and never null: an attempt has one from the point it is
    dispatched (Section 16.4), before its first message.
  - No two run attempts in one deployment share a `run_id`, including across process restarts. The
    property is stated over the distinction the value makes rather than over a generation scheme:
    two consumers read an identifier a previous process may have issued — Section 13.1's
    `origin_run_id`, which groups the records of a retry sequence, and Section 9.11's
    `lookup_by_run_id`, which reattaches to an in-flight remote run after a restart — and either is
    falsified by a value a second process reissues.
  - How the value is derived is `Implementation-defined` and MUST be documented (Section 19).
    Section 16.1 establishes a process identity and Section 16.4 composes the `run_id` from it and a
    per-process counter; that is the reference composition, not the only admissible one.
  - `origin_run_id` (Section 13.1) is a `run_id`: the one belonging to the attempt its retry
    sequence began at. A retried attempt therefore carries both — its own and its origin's — and
    every attempt in one sequence carries the same `origin_run_id`, which is why it is not the value
    a worker-lifecycle message is judged against (Section 8.5).
- `issue_id`
- `issue_identifier`
- `attempt` (integer or null, `null` for first run, `>=1` for retries/continuation)
- `workspace_path`
- `started_at`
- `status`
- `error` (OPTIONAL)

#### 4.1.6 Live Session (Agent Session Metadata)

State tracked while a coding-agent subprocess is running. These are the neutral logical fields each
agent adapter normalizes its own protocol's session, turn, and usage identifiers into (Section
10.9). The `thread_id` / `turn_id` shapes shown are the Codex adapter's session identity (Section
4.2); another adapter supplies its own.

Fields:

- `session_id` (string, `<thread_id>-<turn_id>`)
- `thread_id` (string)
- `turn_id` (string)
- `pid` (string or null)
- `last_event` (string/enum or null)
- `last_timestamp` (timestamp or null)
- `last_message` (summarized payload)
- `input_tokens` (integer)
- `output_tokens` (integer)
- `total_tokens` (integer)
- `last_reported_input_tokens` (integer)
- `last_reported_output_tokens` (integer)
- `last_reported_total_tokens` (integer)
- `turn_count` (integer)
  - Number of coding-agent turns started within the current worker lifetime.

#### 4.1.7 Retry Entry

Scheduled retry state for an issue.

Fields:

- `issue_id`
- `identifier` (best-effort human ID for status surfaces/logs)
- `attempt` (integer, 1-based for retry queue)
- `generation` (integer; identifies the arming this entry owns, so a fire from an arming that was
  cancelled is distinguishable from a fire from the live one)
- `due_at_ms` (monotonic clock timestamp)
- `timer_handle` (runtime-specific timer reference)
- `error` (string or null)

#### 4.1.8 Orchestrator Runtime State

Single authoritative runtime state owned by the orchestrator, held in memory. Each field has a
recovery class (Section 14.3) that governs its behavior across a process restart; class `Durable`
and class `Cached external signal` fields MAY additionally be backed by a durable store.

Fields (with recovery class):

- `poll_interval_ms` (current effective poll interval) — `Reconstructable` (re-read from config).
- `max_concurrent_agents` (current effective global concurrency limit) — `Reconstructable` (re-read
  from config).
- `running` (map `issue_id -> running entry`) — `Reconstructable` (rebuilt from tracker state and
  workspaces during reconciliation). The map is keyed by the issue; each entry carries the `run_id`
  of the run attempt it holds (Sections 4.1.5, 16.4), so the key and the entry's identity are
  different things and a message can be decided against the entry rather than against the key. Each
  entry also carries the `repository` it was dispatched to (Sections 8.7, 16.4), recorded once at
  dispatch rather than recomputed, so a later re-evaluation of the routing mapping has a fixed value
  to compare against. The member holds a `Repository Key` (Section 4.2), and does not change how the
  field recovers: the workspace path carries that key as `repo_key` (Section 9.1) and the value is
  read back from it exactly, the key being constrained where it is configured rather than sanitized
  where it is used.
- `claimed` (set of issue IDs reserved/running/retrying) — `Reconstructable` (re-derived from
  `running` and `retry_attempts`).
- `retry_attempts` (map `issue_id -> RetryEntry`) — `Ephemeral` (timers are not restored; backoff
  restarts from the first attempt).
- `completed` (set of issue IDs; bookkeeping only, not dispatch gating) — `Ephemeral` (re-derived as
  empty; loss is harmless).
- `agent_totals` (aggregate tokens + runtime seconds) — `Ephemeral` for observability (resets to
  zero); becomes `Durable` when a budgeting extension enforces on it, and then MUST be
  Symphony-attributed rather than account-wide.
- `repository_backoff` (map `repository -> { due_at_ms, attempt }`; the per-repository backoff
  Section 14.2 requires where an engine policy could not be used at all) — `Ephemeral` (a restarted
  orchestrator retries every backed-off repository on its next tick and backs off from the first
  attempt again). It carries no park state: whether persistent failures are parked at all is a
  choice Section 14.2 leaves to the implementation, so a park record is state Core behavior MAY
  introduce rather than state this enumeration mandates a shape for, and Section 14.3 governs it.
- `provider_rate_limits` (latest rate-limit snapshot from agent events) — `Ephemeral` for
  observability (resets to absent, so the status surface reports no rate-limit reading until the
  next agent update refreshes it); becomes `Cached external signal` when the provider-quota
  extension (Section 8.9) enforces on it, which is where its staleness bound (`stale_after_ms`) and
  its `UNKNOWN` policy come from. An absent value denotes `UNKNOWN` (distinct from any reading; in
  particular not `0`).

#### 4.1.9 Task (OPTIONAL, Daemon Task Management)

A unit of work the autonomous daemon tracks so completion is computed rather than asserted (Section
8.10). OPTIONAL and daemon-only; interactive sessions use `ship`/`land` and have no task manager.

Fields:

- `id` (string)
  - Stable task identifier; the idempotency key for materialization and durable re-seed (Sections
    8.10, 14.3).
- `description` (string)
- `status` (string/enum)
  - One of `open`, `closed`, `blocked`.
- `assignee` (string/enum)
  - One of `agent`, `human`.
- `parent` (string or null)
  - OPTIONAL parent task id for split subtasks.
- `tracker_ref` (string or null)
  - OPTIONAL link to the materialized tracker artifact (sub-issue or checklist item) when
    write-through sync is active (Section 8.10).

### 4.2 Stable Identifiers and Normalization Rules

- `Issue ID`
  - Use for tracker lookups and internal map keys.
- `Issue Identifier`
  - Use for human-readable logs and workspace naming.
- `Workspace Key`
  - Derive from `issue.identifier` by replacing every byte of its UTF-8 encoding not in
    `[A-Za-z0-9._-]` with `_` (Section 9.5, Invariant 3); a non-ASCII code point yields one `_` per
    byte.
  - Use the sanitized value for the workspace directory name.
- `Repository Key`
  - The name a `repository` entry is keyed by (Section 5.3.7): the value routing selects (Section
    8.7), the repository half of the `(repository, issue)` key, and the `repo_key` component of the
    per-issue workspace path (Section 9.1).
  - Permitted characters are `[A-Za-z0-9._-]`. A name outside that set fails configuration
    validation (Section 6.3) rather than being sanitized, so one value appears in the configuration,
    in the workspace path, and in a running entry's `repository` (Section 4.1.8).
  - It is constrained where it is written rather than sanitized where it is used, which
    `Workspace Key` cannot be: that key is derived from an identifier the tracker owns, so
    sanitization is the only option and is deliberately lossy. This value is the operator's own, and
    the workspace path is where it is read back from after a restart (Section 4.1.8).
- `Lowercase Normalization`
  - The Unicode Default Case Conversion to lowercase (The Unicode Standard, Section 3.13 "Default
    Case Algorithms"), using the full mappings rather than the simple ones: the mapping is not
    one-to-one, so `İ` (U+0130) normalizes to `i` followed by U+0307.
  - No language-specific tailoring is applied. An implementation MUST NOT use a locale-sensitive
    lowercasing: under a Turkish tailoring `I` maps to `ı` (U+0131), so `In Progress` and
    `in progress` would stop matching on a host whose locale happens to be Turkish, making the
    host's environment an input to the comparison.
  - No Unicode normalization form is applied. The normalized value is the code-point sequence the
    mapping produces, so two spellings of the same name that differ only in normalization form do
    not compare equal.
  - Every case-insensitive comparison in this specification is defined over this operation:
    `Normalized Issue State` below, and label and assignee normalization (Sections 4.1.1, 5.3.1,
    11.3).
- `Normalized Issue State`
  - Compare states after `Lowercase Normalization`.
  - The normalized value is a comparison key, not a display string. `active_states` and
    `terminal_states` membership (Sections 8.2, 16.3), `max_concurrent_agents_by_state` lookup
    (Sections 5.3.5, 8.3), and `(from, on)` transition uniqueness (Section 11.6) all test it; a
    state written back to the tracker carries the provider's own spelling (Section 11.1).
- `Session ID`
  - Compose from the agent adapter's thread and turn identifiers. The Codex adapter composes them as
    `<thread_id>-<turn_id>`.

## 5. Configuration Contracts

Symphony reads configuration from three artifacts, distinguished by who owns them and — for
repository-owned artifacts — which revision each part is sourced from (Section 15.4):

- `WORKFLOW.md` — repository-owned, in-sandbox. It contains only settings used *inside* the agent
  sandbox: the per-issue prompt template and in-sandbox hooks. The operator policy config points
  each managed repository at its own through `repository.<name>.workflow` (Section 5.3.7), and it is
  sourced from the worktree — the working tree the run acts in (Sections 5.1, 15.4) — so an agent
  edit is honored where it is harmless. Like `repo.policy.toml` it is read once at the start of each
  unit of work rather than watched (Section 6.2). Because anyone who can commit — including the
  agent — can edit it, it is untrusted and MUST NOT carry credentials, authorization scope, any
  setting Symphony executes with host access, or any setting that governs Symphony's own behavior
  outside the sandbox. The bound on a workspace hook is of that last kind and is declared in
  `repo.policy.toml` (Sections 5.3.4, 15.4).
- `repo.policy.toml` — repository-owned, host-side. It holds the repository's **Way of Working**: the
  work-branch name pattern (`scope.branch_pattern`), the action-policy edges and host-side hooks
  (Section 9.12), the bound on every workspace hook half (`hooks.workspace.timeout_ms`, Section
  5.3.4), the workflow transitions (`tracker.transitions`, Section 11.6), the daemon task
  settings `[tasks]` / `[driver]` (Section 8.10), and the engine `version_floor` the document
  requires of its reader (`[requires]`, Section 5.6). Its host-side-executed parts are sourced from
  the **policy branch** (`vcs.policy_branch`, Section 9.7) — which the agent cannot push to and
  which nothing Symphony merges reaches — so Way-of-Working trust equals policy-branch trust
  (Section 15.4). The branch is named by the operator and not by this file, because a value that
  selects the trusted revision cannot be read from the revision it selects. Configuring Symphony
  therefore
  needs no knowledge of a repository's policy machine, host-side hooks, transitions, or
  branch-name pattern. An engine-native config file (`vcsx.toml`) is merged into this surface
  (`VCSX-CONTRACT.md`).
- Operator policy config — operator-owned, not modifiable by the repository or the agent. It holds
  what the operator, not the repository, owns: outward credentials, the sandbox profile, the tracker
  and code-host selections with their endpoints and access parameters, polling and concurrency,
  agent selection, the managed repositories with their issue→repo routing (Section 8.7), and, per
  repository, pointers to that repository's `repo.policy.toml` and `WORKFLOW.md`. It does not
  contain the workflow state-machine or hooks. Its format and discovery path are
  `Implementation-defined` and MUST be documented.

The dividing rules:

- If a setting is the *repository's Way of Working* — how it commits, reviews, transitions tickets,
  formats messages, or merges — it belongs to `repo.policy.toml`, sourced by trust (the policy
  branch for host-side parts; the worktree for the in-sandbox `before:commit` gate; Section 15.4).
- If a setting is consumed *inside the sandbox* (prompt template, in-sandbox hooks), it belongs to
  `WORKFLOW.md`. The bound on a workspace hook is not such a setting — nothing in the sandbox reads
  it and Symphony waits on it from the host — so it belongs with the Way of Working (Sections 5.3.4,
  15.4).
- Everything else Symphony uses outside the sandbox that is an *operator or deployment* concern
  (credentials, sandbox profile, the tracker and code-host selections with their endpoints and
  access parameters, polling, concurrency, agent selection, repo routing) belongs to the operator
  policy config. The values needed to *obtain* a repository cannot be configured inside it, so the
  code-host selection, its access parameters, its credentials, and the remote are operator-owned
  even though they concern one repository (Section 9.7). The policy branch is operator-owned on the
  same shape of reasoning one step further in: it selects the revision `repo.policy.toml` is read
  from, so it cannot be read from `repo.policy.toml` (Sections 9.7, 15.4).

The work-branch-only / assigned-issue-only **scope guard** is a Broker Core built-in (Sections 3.4,
10.8), enforced regardless of any configuration; only the branch *name* pattern is repository config
(`scope.branch_pattern`).

### 5.1 WORKFLOW.md Discovery and Path Resolution

`WORKFLOW.md` is resolved **within the working tree the run acts in**, and MUST NOT be read from a
host location outside one. It is repository-owned and worktree-sourced (Sections 5, 15.4), so the
revision it is read from is the one that tree holds; a copy at a path the deployment happens to keep
belongs to no run and is not this artifact.

Two cases name that tree, and they are one rule:

- A dispatched run: the tree is the per-issue workspace (Section 9.1), and the file is at that
  repository's `repository.<name>.workflow` pointer within it (Section 5.3.7, Default:
  `WORKFLOW.md`).
- A deployment that drives a session in a workspace it did not dispatch — the `interactive-agent`
  topology (Section 3.4), which reads the artifact for the in-sandbox halves of its workspace
  lifecycle hooks (Section 5.3.4): the tree is the workspace the process runs in, named by an
  explicit application/runtime setting (set by CLI startup path), otherwise by the current process
  working directory.

Loader behavior:

- The file is read once at the start of each unit of work, with that repository's `repo.policy.toml`
  (Section 6.2). The prompt template and in-sandbox hook halves in force for a run are the ones read
  when that run started.
- If the file cannot be read at the resolved path, return `missing_workflow_file` error, which fails
  that run attempt (Section 5.5).
- Every managed repository therefore carries its own workflow file, version-controlled with the code
  it describes. Two repositories under one instance carry their own prompt templates and their own
  in-sandbox hook halves, and neither reads the other's.

### 5.2 File Format

`WORKFLOW.md` is a Markdown file with OPTIONAL YAML front matter.

Design note:

- `WORKFLOW.md` SHOULD contain only what the agent needs inside the sandbox: the prompt template and
  in-sandbox hooks. The repository's Way of Working (host-side hooks, the action-policy edges,
  transitions, the branch-name pattern, task settings) lives in `repo.policy.toml`, and operator or
  deployment settings (tracker, the code-host selection and its VCS access, polling, concurrency,
  agent selection, sandbox profile, credentials) live in the operator policy config — neither in
  `WORKFLOW.md`.

Parsing rules:

- If file starts with `---`, parse lines until the next `---` as YAML front matter.
- Remaining lines become the prompt body.
- If front matter is absent, treat the entire file as prompt body and use an empty config map.
- YAML front matter MUST decode to a map/object; non-map YAML is an error.
- Prompt body is trimmed before use.

Returned workflow object:

- `config`: front matter root object (not nested under a `config` key).
- `prompt_template`: trimmed Markdown body.

### 5.3 Configuration Schema

This section documents the operator policy config keys. Repository Way-of-Working keys —
`tracker.transitions` (Section 11.6), the action-policy edges and host-side hooks (Section 9.12), and
the daemon task settings `[tasks]` / `[driver]` (Section 8.10) — live in `repo.policy.toml` (Section
5.6), not here. Workspace `hooks` (Section 5.3.4) are repository-owned: in-sandbox hooks in
`WORKFLOW.md`, host-side hooks in `repo.policy.toml`. Every other key below belongs to the operator
policy config.

Top-level operator-config keys:

- `tracker` (its `transitions` field is repository-owned; see Section 5.3.1)
- `polling`
- `workspace`
- `vcs` (the code-host selection, its access parameters and credentials, the remote, the policy
  branch, the default pull-request target and its bound, and the commit/actor identities; its fields
  are documented in Section 9.7). Written per managed repository under `repository` (Section 5.3.7);
  this orchestrator-level block supplies what an entry does not carry
- `agent`
- `codex`
- `repository` (the managed repositories, one entry each: that repository's `repo.policy.toml` and
  `WORKFLOW.md` pointers, its `vcs`, its agent selection, and its routing rules; see Section 5.3.7)

Unknown keys SHOULD be ignored for forward compatibility.

Note:

- The configuration is extensible. Extensions MAY define additional top-level keys without changing
  the core schema above.
- Extensions SHOULD document their field schema, defaults, validation rules, whether they belong to
  the policy config or `WORKFLOW.md`, and whether changes apply dynamically or require restart.

#### 5.3.1 `tracker` (object)

One instance configures one tracker, and the managed repositories draw work from it: it is polled
once per cycle and the returned issues are routed to repositories (Section 8.7). This block is
orchestrator-level and has no per-repository form.

Fields:

- `kind` (string)
  - REQUIRED for dispatch.
  - Supported values: `linear`, `forgejo`.
- `endpoint` (string)
  - Adapter-specific; `none`-mode/local adapters have none (Section 11.7). Default for
    `tracker.kind == "linear"`: `https://api.linear.app/graphql`. The `forgejo` adapter uses the
    configured Forgejo instance API base.
- `api_key` (string)
  - Used by `secret`-mode tracker adapters (Section 11.7); `none`-mode adapters do not use it.
  - Resolved through the secret-provider interface (Section 15.3); a file provider is REQUIRED.
  - Environment variables MUST NOT be used as a secret channel into the agent. `$VAR_NAME`
    indirection is not used for this value.
  - If the resolved secret is empty, treat the key as missing.
- `project_slug` (string)
  - REQUIRED for dispatch when `tracker.kind == "linear"`.
- `required_labels` (list of strings)
  - Default: `[]`.
  - An issue MUST contain every configured label to dispatch or continue.
  - Matching ignores surrounding whitespace on both sides, and compares under
    `Lowercase Normalization` (Section 4.2).
  - A blank configured label matches no issue.
- `assignee` (string)
  - Default: `null` (no assignee filter; assignment does not gate).
  - An issue MUST be assigned to the configured assignee to dispatch or continue: its `assignees`
    (Section 4.1.1) contain the configured value.
  - Matching ignores surrounding whitespace on both sides, and compares under
    `Lowercase Normalization` (Section 4.2).
  - A blank configured assignee matches no issue.
  - A non-null value REQUIRES a tracker adapter that populates `assignees`; dispatch preflight
    refuses one that does not (Sections 6.3, 11.7).
- `active_states` (list of strings)
  - Default: `Todo`, `In Progress`
- `terminal_states` (list of strings)
  - Default: `Closed`, `Cancelled`, `Canceled`, `Duplicate`, `Done`
- `transitions` (list of `{from, on, to}` entries)
  - The workflow state-machine (Section 11.6): a directed graph over tracker workflow-state names.
    Each entry transitions an issue from state `from` to state `to` when trigger `on` fires — an
    agent milestone signal or an observed run outcome (Section 11.6). Each entry is a `set_state`
    binding within the action-policy machine (Section 9.12).
  - Repository-owned: this field lives in `repo.policy.toml` (Section 5.6), not the operator policy
    config, because transitions are part of the repository's Way of Working. The other `tracker`
    fields above are operator config.
  - Default: `[]` (no policy-driven transitions).

#### 5.3.2 `polling` (object)

Fields:

- `interval_ms` (integer)
  - Default: `30000`
  - Changes SHOULD be re-applied at runtime and affect future tick scheduling without restart.

#### 5.3.3 `workspace` (object)

Fields:

- `root` (path string or `$VAR`)
  - Default: `<system-temp>/symphony_workspaces`
  - `~` is expanded.
  - Relative paths are resolved relative to the directory containing the policy config.
  - The effective workspace root is normalized to an absolute path before use.

#### 5.3.4 `hooks.workspace` (object)

Important boundary: this is a repository-owned surface rather than an operator one, so unlike the
rest of Section 5.3 it documents keys that live in `repo.policy.toml` and `WORKFLOW.md`. It is
described here because the workspace lifecycle is Symphony's, not the engine's — the engine has no
notion of a workspace being created or removed — and the two artifacts it lives in are covered in
Sections 5.2 and 5.6.

The namespace is `hooks.workspace` rather than `hooks`, and the engine's named units are
`hooks.engine.<name>` (`VCSX-CONTRACT.md`). Both artifacts carry both namespaces. Prefixing them is
what keeps a lifecycle point and a named unit of the same name from colliding, and what stops a
loader having to infer which schema owns an entry from whether it is a scalar or a table.

Hooks exist at two trust levels, distinguished by where they run and which revision they are sourced
from (Section 15.4):

- Host-side hooks are defined in `repo.policy.toml`, sourced from the protected policy branch, and
  run on the host outside the sandbox with host access. They are for privileged setup (for example
  dependency bootstrap that reaches credentialed mirrors). Because they are policy-branch-sourced,
  an agent cannot alter them from within a run (Section 15.4).
- `WORKFLOW.md` hooks are sourced from the worktree, run inside the sandbox without credentials, and
  are untrusted. They are for in-sandbox build/test/workspace preparation.

Both sets share the same lifecycle points. A lifecycle point MAY be defined in either artifact; when
both define it, the `repo.policy.toml` hook runs on the host and the `WORKFLOW.md` hook runs inside
the sandbox.

What the split assigns is the hook *bodies* — the scripts below, each running where its artifact
places it. `timeout_ms` is not one of them: it runs nowhere and bounds Symphony's wait, so it is
declared in one artifact and bounds both halves (see its field below and Section 15.4).

Fields:

- `after_create` (multiline shell script string, OPTIONAL)
  - Runs only when a workspace directory is created, which includes recreating one whose creation
    never completed (Section 9.2).
  - Failure aborts workspace creation and leaves the workspace uncreated, so the next attempt runs
    it again on a freshly created directory (Section 9.2).
- `before_run` (multiline shell script string, OPTIONAL)
  - Runs before each agent attempt after workspace preparation and before launching the coding
    agent.
  - Failure aborts the current attempt.
- `after_run` (multiline shell script string, OPTIONAL)
  - Runs after each agent attempt (success, failure, timeout, or cancellation) once the workspace
    exists.
  - Failure is logged but ignored.
- `before_remove` (multiline shell script string, OPTIONAL)
  - Runs before workspace deletion if the directory exists and is a created workspace (Section
    9.2). Discarding an uncreated directory runs it in neither half (Section 9.4).
  - Failure is logged but ignored; cleanup still proceeds.
- `timeout_ms` (integer, OPTIONAL)
  - Default: `60000`
  - Declared in `repo.policy.toml` and read from the policy source with that artifact's other
    host-side parts (Section 15.4). A `timeout_ms` in `WORKFLOW.md` front matter MUST NOT be
    honored; an implementation MAY report it.
  - Bounds both halves of every lifecycle point (Section 9.4).
  - Invalid values fail configuration validation.
  - A change takes effect for work started after it, through the read at the start of each unit of
    work (Section 6.2).

#### 5.3.5 `agent` (object)

The selection fields — `default_agent`, `default_effort` and `agent_by_label` — are per managed
repository: a `repository` entry MAY carry its own (Sections 5.3.7, 10.9), and this block supplies
the value for an entry that carries none. The remaining fields — `max_concurrent_agents`,
`max_turns`, `max_retry_backoff_ms` and `max_concurrent_agents_by_state` — are orchestrator-level
and have no per-repository form: Section 8.3 computes the concurrency limits over the instance's
`running` map and Section 8.4's backoff is per issue, so a per-repository value would bound
something this specification does not count.

Fields:

- `default_agent` (string)
  - The agent adapter used for the repository. Supported values: `codex`, `claude_code`.
  - Default: `Implementation-defined`.
- `default_effort` (adapter-native value)
  - Passed through to the selected agent as its native effort/reasoning value (Section 10.9).
  - Default: `Implementation-defined`.
- `agent_by_label` (map `label -> {agent, effort}`)
  - Per-issue override of `default_agent`/`default_effort`, keyed by tracker label.
  - Only mapped labels take effect; unmapped labels are ignored.
  - Default: empty map.
- `max_concurrent_agents` (integer)
  - Default: `10`
  - Changes SHOULD be re-applied at runtime and affect subsequent dispatch decisions.
- `max_turns` (positive integer)
  - Default: `20`
  - Limits the number of coding-agent turns within one worker session.
  - Bounds turns (orchestration-initiated prompt cycles, Section 10.3), not the agent's internal
    tool-call steps within a turn.
  - Invalid values fail configuration validation.
- `max_retry_backoff_ms` (integer)
  - Default: `300000` (5 minutes)
  - Changes SHOULD be re-applied at runtime and affect future retry scheduling.
- `max_concurrent_agents_by_state` (map `state_name -> positive integer`)
  - Default: empty map.
  - State keys are normalized for lookup (`Normalized Issue State`, Section 4.2).
  - Invalid entries (non-positive or non-numeric) are ignored.

#### 5.3.6 `codex` (object — Codex adapter)

This block configures the `codex` adapter. Each agent adapter owns its own configuration block; the
adapter selected by `agent.default_agent` reads the block named for it.

Fields:

For Codex-owned config values such as `approval_policy`, `thread_sandbox`, and
`turn_sandbox_policy`, supported values are defined by the targeted Codex app-server version.
Implementors SHOULD treat them as pass-through Codex config values rather than relying on a
hand-maintained enum in this spec. To inspect the installed Codex schema, run
`codex app-server generate-json-schema --out <dir>` and inspect the relevant definitions referenced
by `v2/ThreadStartParams.json` and `v2/TurnStartParams.json`. Implementations MAY validate these
fields locally if they want stricter startup checks.

- `command` (string shell command)
  - Default: `codex app-server`
  - The runtime launches this command via a non-login shell (`bash -c`, Section 10.1) in the
    workspace directory.
  - The launched process MUST speak a compatible app-server protocol over stdio.
- `approval_policy` (Codex `AskForApproval` value)
  - Default: implementation-defined.
- `thread_sandbox` (Codex `SandboxMode` value)
  - Default: implementation-defined.
- `turn_sandbox_policy` (Codex `SandboxPolicy` value)
  - Default: implementation-defined.
- `turn_timeout_ms` (integer)
  - Default: `3600000` (1 hour)
- `read_timeout_ms` (integer)
  - Default: `5000`
- `stall_timeout_ms` (integer)
  - Default: `300000` (5 minutes)
  - If `<= 0`, stall detection is disabled.

#### 5.3.7 `repository` (map of objects)

The managed repositories (Section 8.7). Each entry is keyed by the repository's name, which is the
`Repository Key` of Section 4.2, and holds what belongs to that repository rather than to the
instance. Two of its fields are pointers into the repository itself — `policy` and `workflow`, the
two repository-owned artifacts of Section 5 — and both have a built-in default rather than an
orchestrator-level counterpart, a path inside one repository saying nothing about another's layout.

A deployment that manages a repository configures at least one entry. An entry MAY carry nothing but
its key: every field below is OPTIONAL, and an absent one resolves from the orchestrator-level block
of the same name. A single-repository deployment therefore writes its `vcs` and `agent` settings
once at the top level and names the repository here; a deployment with several writes per entry what
differs and leaves the rest at the top level.

Fields:

- `policy` (path string)
  - The pointer to that repository's `repo.policy.toml` (Section 5.6). Resolved relative to the
    repository, not to the host filesystem: the file is read from a revision on a remote (Sections
    6.2, 15.4).
  - Default: `repo.policy.toml`
- `workflow` (path string)
  - The pointer to that repository's `WORKFLOW.md` (Section 5.1). Resolved relative to the
    repository, not to the host filesystem: the file is read from the working tree the run acts in
    (Sections 6.2, 15.4).
  - Default: `WORKFLOW.md`
- `vcs` (object)
  - That repository's `vcs` block. Its fields are documented in Section 9.7.
  - Default: empty — every field resolves from the orchestrator-level `vcs`.
- `agent` (object)
  - That repository's agent selection: `default_agent`, `default_effort` and `agent_by_label`
    (Sections 5.3.5, 10.9). No other `agent` field is accepted here; the rest of Section 5.3.5 is
    orchestrator-level.
  - Default: empty — selection resolves from the orchestrator-level `agent`.
- `routing` (list of rules)
  - That repository's share of the issue-to-repository mapping (Section 8.7). Each rule is a
    conjunction of conditions over the normalized issue record's `project`, `team`, `labels`,
    `assignees` and `state` (Sections 4.1.1, 4.2); a condition on a list-valued field is membership
    and a condition on a scalar field is equality. A rule holds for an issue when every condition in
    it holds, and it selects the entry it is written in.
  - Default: unset — the entry matches every issue. That is what makes a single-repository
    deployment need no mapping at all, and it is why two entries that both configure none leave
    every issue matched by more than one repository and therefore unrouted (Section 8.7).

Resolution against the orchestrator level:

- A key an entry does not carry takes the orchestrator-level value for the same key. Resolution is
  per leaf key rather than per block, so an entry setting `agent.default_effort` keeps the
  orchestrator-level `agent.default_agent`, and an entry setting `vcs.forge_credential` keeps the
  orchestrator-level `vcs.remote`.
- It happens before built-in defaults are applied (Section 6.1). A default filled into an entry
  first would shadow the orchestrator-level value the entry meant to inherit, and the entry would
  read as having chosen it.

### 5.4 Prompt Template Contract

The Markdown body of `WORKFLOW.md` is the per-issue prompt template.

Rendering requirements:

- Use a strict template engine (Liquid-compatible semantics are sufficient).
- Unknown variables MUST fail rendering.
- Unknown filters MUST fail rendering.

REQUIRED minimal template subset. Every conforming implementation MUST render the following
constructs, spelled in Liquid syntax, on a `WORKFLOW.md` that uses only them:

- `{{ }}` interpolation of a template input variable or a member reached from it by dotted access
  (for example `{{ issue.identifier }}`).
- `{% for x in seq %}…{% endfor %}` iteration over a list and over a map (Section 12.2).
- Indexed access to the two elements of the key/value pair a map iteration yields (Section 12.2),
  for example `{{ kv[0] }}` and `{{ kv[1] }}` where `kv` is the loop variable.

A construct beyond this subset — whitespace control, a conditional, assignment, or a tag not listed
above — is `Implementation-defined` and MUST be documented (Section 19). A `WORKFLOW.md` using one
is not portable across implementations: it renders only where the implementation documents that it
supports the construct.

The subset defines no filters, so "Unknown filters MUST fail rendering" above is checked against
that empty set by default. An implementation MAY offer filters beyond it and MUST document those it
offers (Section 19); a template using a filter is outside the portable surface.

Template input variables:

- `issue` (object)
  - Includes all normalized issue fields, including labels and blockers.
- `attempt` (integer or null)
  - Always bound (Section 12.1). `null` on a first attempt, an integer on a retry or continuation
    run. Strict variable checking (above) is a rule about names the render context does not define,
    and `attempt` is a name this specification defines, so it is never unknown.

Fallback prompt behavior:

- If the workflow prompt body is empty, the runtime MAY use a minimal default prompt
  (`You are working on an issue from the issue tracker.`).
- Workflow file read/parse failures are configuration/validation errors and SHOULD NOT silently fall
  back to a prompt.

Prompt authority:

- The prompt template advises the agent and tells it how to signal progress; it does not perform
  privileged operations and MUST NOT be relied on to enforce them. Commits, branch pushes,
  pull-request creation, and tracker transitions occur only through the broker (Section 10.8) and
  the repository's action-policy machine (Sections 9.12, 11.6) — never because the prompt instructs
  the agent.
- Because `WORKFLOW.md` is repository-owned and untrusted (Section 5.2), prompt text that directs a
  privileged side effect is a request, not an authorization: the broker still scopes every
  operation to the run's repository, issue, and work branch, and an instruction the agent cannot
  satisfy through the broker has no effect.
- The prompt SHOULD describe how the agent expresses intent — when to emit which milestone signal
  (Section 11.6) — rather than which tracker transitions to perform. The transitions are defined in
  `repo.policy.toml` (policy-branch-sourced, Section 15.4), not in the worktree-sourced prompt, so
  no prompt wording widens the transitions an agent can cause.

### 5.5 Workflow Validation and Error Surface

Error classes. These spellings are REQUIRED: where one of the conditions below occurs, the workflow
loader (Section 5.1) or the prompt renderer (Sections 5.4, 12.4) MUST fail with the class named for
it.

- `missing_workflow_file` (the workflow file cannot be read at the resolved path)
- `workflow_parse_error` (the YAML front matter is not well-formed)
- `workflow_front_matter_not_a_map` (the front matter is well-formed YAML that does not decode to a
  map)
- `template_parse_error` (the prompt body is not well-formed template syntax)
- `template_render_error` (the body is well formed and names something the engine cannot resolve: an
  unknown variable, an unknown filter, an invalid interpolation, or a member of the `issue` object
  outside the field set Section 4.1.1 defines)

A class names the condition, not the stage at which an implementation detects it. An unknown
variable and an unknown filter are both `template_render_error` however early the template engine
resolves them; `template_parse_error` is reserved for a body that is not well-formed template syntax
at all.

The set is not closed: an implementation MAY define additional classes for conditions these five do
not name. It MUST document any class it defines, and each one takes the dispatch gating behavior
below, there being one.

Dispatch gating behavior:

- Every class in this section fails the affected run attempt, and none blocks new dispatches for the
  instance. `WORKFLOW.md` is read from the working tree the run acts in, at the start of that unit
  of work (Sections 5.1, 6.2), so a read or parse failure is discovered inside a run attempt and
  there is no earlier point at which it could gate dispatch — which is why dispatch preflight does
  not read the file (Section 6.3). A repository whose workflow file cannot be read therefore fails
  its own runs and leaves every other repository dispatching (Section 14.2). That is the disposition
  a template error already took; the two are read from one file at one moment, and the behavior that
  distinguished them assumed a file a preflight could check.

### 5.6 `repo.policy.toml` (Repository Way of Working)

`repo.policy.toml` is the repository-owned Way-of-Working surface (Section 5). The operator policy
config points each managed repository at its `repo.policy.toml` through `repository.<name>.policy`
(Section 5.3.7); the repository owns the contents, so configuring Symphony needs no knowledge of its
policy machine, host-side hooks, transitions, or branch-name pattern. Symphony consumes it through
the VCS engine contract (`VCSX-CONTRACT.md`, Section 4); this specification names its sections and
defers the field-level schema to that contract.

The file carries no code-host selection, access parameters, credentials, or remote: those are read
before the repository exists and are operator-owned (Sections 5, 9.7). What remains is what a clone
inherits unchanged.

Sections:

- `[requires]` — what the policy document requires of the engine reading it, namely the engine
  `version_floor` (Sections 14.1, 18.1.4).
- `scope.branch_pattern` — the work-branch name pattern (Default: `symphony/<identifier>`, Section
  9.8). Only the branch *name* is configurable here; the scope guard itself is a Broker Core built-in
  (Section 10.8).
- the base branch — the repository's own contribution to the pull-request target, and the lowest of
  its three sources (Section 9.7). An operator who supplies neither of the higher two leaves the
  repository to state it here, which is why this section is read for it rather than configured for
  it.
- the action-policy edges and host-side hooks — the `(trigger) → (action)` machine (Section 9.12).
- `hooks.workspace` — the host-side halves of Symphony's workspace lifecycle hooks and the
  `timeout_ms` bounding every half (Section 5.3.4). The namespace is Symphony's; the engine's named
  units are `hooks.engine.<name>` (`VCSX-CONTRACT.md`).
- `tracker.transitions` — the workflow state-machine, expressed as `set_state` bindings in the
  machine (Sections 5.3.1, 11.6).
- `[tasks]` and `[driver]` — daemon task management and computed completion (Section 8.10).

An engine-native config file (`vcsx.toml`) is merged into this surface.

Trust sourcing:

- Host-side-executed sections (host-side hooks, the operation flow, the branch-name pattern) are
  read from the policy branch (`vcs.policy_branch`, Section 9.7); the in-sandbox `before:commit`
  gate is read from the worktree (Section 15.4). Way-of-Working trust therefore equals
  policy-branch trust.

Discovery and reload:

- The file path is `repository.<name>.policy` (Section 5.3.7, Default: `repo.policy.toml`),
  resolved relative to the repository. Changes are re-read and re-applied like other configuration
  (Section 6.2), with last-known-good on invalid reload.

## 6. Configuration Specification

### 6.1 Configuration Resolution Pipeline

Configuration is resolved in this order:

1. Load the operator policy config and resolve each managed repository's `repository.<name>.policy`
   and `repository.<name>.workflow` pointers (Sections 5.1, 5.3.7, 5.6).
2. Parse the operator policy config, each repository's `WORKFLOW.md` front matter (read from the
   working tree the run acts in; Section 5.1), and each `repo.policy.toml` (host-side sections from
   the policy branch, the in-sandbox `before:commit` gate from the worktree; Section 15.4) into raw
   config maps.
3. Resolve each `repository` entry against the orchestrator-level blocks, leaf by leaf, and then
   apply built-in defaults for missing OPTIONAL fields (Section 5.3.7). In that order: a default
   filled into an entry before resolution would shadow the orchestrator-level value the entry meant
   to inherit.
4. Resolve secrets through the secret-provider interface, and `$VAR_NAME` indirection for non-secret
   path values that explicitly contain `$VAR_NAME`.
5. Coerce and validate typed values.

Environment variables do not globally override YAML values. They are used only when a config value
explicitly references them.

Secret values are not resolved through `$VAR_NAME` indirection; they use the secret-provider
interface (Section 15.3). `$VAR` expansion applies only to non-secret path values.

Value coercion semantics:

- Path/command fields support:
  - `~` home expansion
  - `$VAR` expansion for env-backed path values
  - Apply expansion only to values intended to be local filesystem paths; do not rewrite URIs or
    arbitrary shell command strings.
- Relative `workspace.root` values resolve relative to the directory containing the policy config.

### 6.2 Dynamic Reload Semantics

Dynamic reload is REQUIRED:

- The software MUST detect changes to the one configuration artifact it holds locally: the operator
  policy config (Section 5).
- **Neither repository-owned artifact is watched.** `repo.policy.toml`'s host-side sections are read
  from the policy source (Section 9.7), which is a revision on a remote rather than a file on disk,
  so there is nothing to watch that does not amount to polling a remote ref on an unstated cadence.
  `WORKFLOW.md` is read from the working tree the run acts in (Section 5.1), of which there is one
  per workspace, so a watch would not say which copy it binds. Both are instead read once at the
  start of each unit of work. The policy, the prompt template, and the in-sandbox hook halves in
  force for a run are therefore the ones read when that run started, and a change to either source
  takes effect for work started after it rather than for work already under way. The in-sandbox
  `before:commit` gate continues to be read from the worktree (Section 15.4).
- On change, the software MUST re-read and re-apply the operator policy config without restart. Live
  operator-config reload includes credentials and scope; implementations SHOULD apply such changes
  to future operations rather than disrupting in-flight runs. A repository's policy, prompt template
  and hook bodies reach a future run through the per-unit-of-work read above rather than through a
  reload, which is what keeps a restart off the path for a change to either.
- The software MUST attempt to adjust live behavior to the new operator policy config (for example
  polling cadence, concurrency limits, active/terminal states, codex settings, and workspace paths).
- Reloaded config applies to future dispatch, retry scheduling, reconciliation decisions, hook
  execution, and agent launches.
- Implementations are not REQUIRED to restart in-flight agent sessions automatically when config
  changes.
- Extensions that manage their own listeners/resources (for example an HTTP server port change) MAY
  require restart unless the implementation explicitly supports live rebind.
- Implementations SHOULD also re-validate/reload defensively during runtime operations (for example
  before dispatch) in case filesystem watch events are missed.
- Invalid reloads MUST NOT crash the service; keep operating with the last known good effective
  configuration and emit an operator-visible error.

### 6.3 Dispatch Preflight Validation

This validation is a scheduler preflight run before attempting to dispatch new work. It validates
the operator configuration needed to poll and launch workers, not a full audit of all possible
workflow behavior.

Startup validation:

- Validate configuration before starting the scheduling loop.
- If startup validation fails, fail startup and emit an operator-visible error.

Per-tick dispatch validation:

- Re-validate before each dispatch cycle.
- If validation fails, skip dispatch for that tick, keep reconciliation active, and emit an
  operator-visible error.

Validation checks:

- At least one `repository` entry is configured; otherwise configuration error.
- Every `repository` entry's key is a valid `Repository Key` (Sections 4.2, 5.3.7); otherwise
  configuration error.
- Every `repository` entry's `vcs.policy_source`, after resolution against the orchestrator level
  (Section 5.3.7), names a policy source the implementation supports (Sections 9.7, 15.4); otherwise
  configuration error. A value outside `policy_branch` | `target_branch` is refused, never read as
  the default: the rule that unknown keys SHOULD be ignored (Section 5.3) concerns keys, not values.
- The `vcs` fields Section 9.7 requires are resolved for every `repository` entry after resolution
  against the orchestrator level (Section 5.3.7), so a deployment supplying no `vcs.local_vcs` for
  one repository, or under the default `vcs.policy_source` no `vcs.policy_branch`, fails
  configuration rather than defaulting one for it. A required field is unresolved when it is absent
  or empty; a value with any character in it is resolved, and a malformed one is judged where its
  value is used. Under `policy_source = "target_branch"` this check does not reach
  `vcs.policy_branch`, which that mode neither requires nor consults (Section 9.7).
- Every `vcs.base_branch_allowed` entry, after the same resolution, is a well-formed pattern that
  does not begin with an unescaped `!` (Section 9.7); otherwise configuration error. The engine
  refuses every base under such a bound (`VCSX-SPEC.md` Section 8.1), so a deployment carrying one
  would otherwise find out at the first issue naming a target rather than at startup.
- `tracker.kind` is present.
- `tracker.kind` names a kind the implementation supports.
- `tracker.api_key` is present after `$` resolution when the selected tracker adapter is
  `secret`-mode (Section 11.7); `none`-mode adapters require no key.
- `tracker.project_slug` is present when REQUIRED by the selected tracker kind.
- When `tracker.transitions` is non-empty, the selected tracker adapter declares the `set_state`
  capability (Section 11.7); otherwise configuration error.
- When `tracker.assignee` is non-null, the selected tracker adapter declares that it populates
  `assignees` (Section 11.7); otherwise configuration error.
- Every record field a `routing` rule keys on (Sections 5.3.7, 8.7) is one the selected tracker
  adapter declares it populates (Section 11.7); otherwise configuration error.
- Every `tracker.transitions` entry's `on` value is in the trigger vocabulary (Section 11.6);
  otherwise configuration error. The VCS engine cannot make this check on Symphony's behalf: a bare
  token is a well-formed signal to the engine, whose signal set is open because the consumer raises
  what its policy binds (`VCSX-SPEC.md` Section 5.1), so a misspelled trigger would otherwise
  validate and then never fire.
- `codex.command` is present and non-empty.

Each check above fails with a stable reason token, surfaced with the operator-visible error so an
operator or a monitoring surface (Section 13.3) can branch on the cause without parsing a message:

| Condition | Reason |
|---|---|
| No `repository` entry is configured | `no_repository_configured` |
| A `repository` entry's key is not a valid `Repository Key` (Section 4.2) | `invalid_repository_key` |
| A `vcs.policy_source` names a policy source the implementation does not support (Sections 9.7, 15.4) | `unsupported_policy_source` |
| A `vcs` field Section 9.7 requires is unresolved for an entry after resolution against the orchestrator level (Section 5.3.7) | `missing_vcs_field` |
| A `vcs.base_branch_allowed` entry begins with an unescaped `!` or is not a well-formed pattern (Section 9.7) | `invalid_base_branch_pattern` |
| `tracker.kind` is absent | `missing_tracker_kind` |
| `tracker.kind` names a kind the implementation does not support | `unsupported_tracker_kind` |
| `tracker.api_key` is absent after `$` resolution for a `secret`-mode adapter (Section 11.7) | `missing_tracker_api_key` |
| `tracker.project_slug` is absent where the selected kind REQUIRES it | `missing_tracker_project_slug` |
| `tracker.transitions` is non-empty and the adapter declares no `set_state` capability (Section 11.7) | `set_state_capability_unmet` |
| `tracker.assignee` is non-null and the adapter declares it populates no `assignees` (Section 11.7) | `assignee_capability_unmet` |
| A `routing` rule keys on a record field the adapter declares it does not populate (Sections 5.3.7, 8.7, 11.7) | `routing_field_unpopulated` |
| A `tracker.transitions` entry's `on` is outside the Section 11.6 trigger vocabulary | `unknown_transition_trigger` |
| The selected agent adapter's launch command is absent or empty (`codex.command`, Section 5.3.6) | `missing_agent_command` |

Where several conditions hold at once, an implementation MUST report the reason of whichever is
first in the table's order above. The order follows what each check reads: the `repository` set,
then each entry's resolved `vcs` — its policy source first, since that fixes which `vcs` fields
Section 9.7 requires — then `tracker.kind` — which fixes the capability descriptor the
three capability-dependent checks below it read — then the key and slug that kind requires, then
those capability-dependent checks, then the trigger vocabulary, then the agent launch command.

This table covers refusals of an operator configuration that has already been read and decoded; it
does not cover an operator policy config that fails to parse. This specification names no failure
class for that case — Section 5.5's classes are `WORKFLOW.md`'s.

Neither repository-owned artifact is read here. A repository's `WORKFLOW.md` is inside a per-issue
working tree that does not exist until the issue is dispatched (Sections 5.1, 9.2), and its
`repo.policy.toml` is read from a revision on a remote at the start of each unit of work (Sections
6.2, 9.7); neither is readable where this validation runs. A workflow file that cannot be read or
parsed is disposed of at the run attempt instead (Sections 5.5, 14.2).

### 6.4 Core Config Fields Summary (Cheat Sheet)

This section is intentionally redundant so a coding agent can implement the config layer quickly.
Extension fields are documented in the extension section that defines them. Core conformance does
not require recognizing or validating extension fields unless that extension is implemented.

Configuration lives in three artifacts (Section 5): the operator policy config, the repository's
`repo.policy.toml` (Way of Working), and `WORKFLOW.md` (in-sandbox). Each field below is tagged with
its owner. The operator policy config enumerates the managed repositories in `repository` (Section
5.3.7), one entry each, carrying that repository's `vcs`, its agent selection, pointers to its
`repo.policy.toml` and its `WORKFLOW.md`, and its routing rules keyed on the normalized record's
`project`, `team`, `labels`, `assignees` and `state` (Sections 4.1.1, 8.7) — which of those an
adapter populates is tracker-specific and declared (Section 11.7). A key an entry does not carry
resolves from the orchestrator-level block of the same name, leaf by leaf (Section 5.3.7); the rows
below are written at the orchestrator level and read the same way under an entry.

Operator policy config:

- `tracker.kind`: string, REQUIRED, `linear` | `forgejo`
- `tracker.endpoint`: string, default `https://api.linear.app/graphql` when `tracker.kind=linear`
- `tracker.api_key`: resolved via the secret-provider interface (file provider REQUIRED), not via `$VAR`/env (Section 15.3)
- `tracker.project_slug`: string, REQUIRED when `tracker.kind=linear`
- `tracker.required_labels`: list of strings, default `[]`
- `tracker.assignee`: string, default `null` (no assignee filter); REQUIRES an adapter that populates `assignees` (Sections 6.3, 11.7)
- `tracker.active_states`: list of strings, default `["Todo", "In Progress"]`
- `tracker.terminal_states`: list of strings, default `["Closed", "Cancelled", "Canceled", "Duplicate", "Done"]`
- `polling.interval_ms`: integer, default `30000`
- `workspace.root`: path resolved to absolute, default `<system-temp>/symphony_workspaces`
- `vcs.forge`: string, `github` | `forgejo`, the code host the repository is published on (operator-owned, Section 9.7)
- `vcs.git_access` / `vcs.forge_access`: where the version-control operations reach the remote, and where the forge operations reach the code host
- `vcs.forge_parameters`: OPTIONAL per-backend extension bag, carried to the selected backend uninterpreted
- `vcs.git_credential` / `vcs.forge_credential`: resolved via the secret-provider interface (file provider REQUIRED), not via `$VAR`/env; `vcs.forge_credential` defaults to `vcs.git_credential`. Both MAY be written **under a `repository` entry**, where they resolve as every other entry key does (Section 5.3.7): that value applies to the repository's calls and this orchestrator-level value applies to repositories configuring none (Sections 8.7, 15.3). An implementation MUST support the per-repository form; using it is the operator's choice
- `vcs.remote`: the remote the repository is provisioned from and the operations that touch one act against
- `vcs.policy_source`: string, `policy_branch` | `target_branch`, default `policy_branch`; where host-side Way of Working is read from (Sections 9.7, 15.4). An implementation MAY decline `target_branch`; a value it does not support is refused at preflight (Sections 6.3, 15.4)
- `vcs.policy_branch`: REQUIRED under `policy_source = "policy_branch"`, no default; the branch `repo.policy.toml`'s host-side parts are read from. Never a pull-request target (Sections 9.7, 9.10, 15.4)
- `vcs.base_branch`: the operator's default pull-request target; middle of three sources (issue, then this, then `repo.policy.toml`), default unset
- `vcs.base_branch_allowed`: OPTIONAL bound on the targets a per-issue source may name, default unset (unbounded), and an empty list admits no target; each entry a whole-name gitignore-pattern glob, matched by byte (`VCSX-SPEC.md` Section 8.1)
- `vcs.local_vcs`: REQUIRED; the VCS backend the engine loads, and the checkout mode for one it creates. For a checkout it did not create the backend detects the mode (Section 9.7)
- `vcs.author` / `vcs.actor`: identity mapping for commits and the push/PR actor
- `vcs.await_bound_ms` / `vcs.await_max_reads` / `vcs.await_interval_ms`: the bounds Symphony hands the engine's `await_checks` on `merge:checks_pending` (Sections 8.11, 9.10); defaults `Implementation-defined` and documented. Reaching either bound parks the issue; a pull request with no required checks returns `no_checks` and the flow continues
- `vcs.await_budget_floor`: OPTIONAL bucket name and minimum remaining below which the wait stops and the issue parks, default unset
- `forge_budget.enabled` / `forge_budget.warn_percent` / `forge_budget.<bucket>_floor`: the OPTIONAL forge budget guard (Section 8.11); defaults `false` and `80`. Recording the snapshot is Core and needs none of these
- `repository.<name>.policy`: path resolved relative to the repository, default `repo.policy.toml`; the pointer to that repository's `repo.policy.toml` (Sections 5.3.7, 5.6)
- `repository.<name>.workflow`: path resolved relative to the repository, default `WORKFLOW.md`; the pointer to that repository's `WORKFLOW.md`, read from the working tree the run acts in (Sections 5.1, 5.3.7)
- `repository.<name>.vcs`: that repository's `vcs` block, fields as above (Sections 5.3.7, 9.7). `repository.<name>.vcs.git_credential` and `repository.<name>.vcs.forge_credential` are where the per-repository credential scope is written (Sections 8.7, 15.3)
- `repository.<name>.agent`: that repository's `default_agent`, `default_effort` and `agent_by_label` (Sections 5.3.7, 10.9); no other `agent` field
- `repository.<name>.routing`: that repository's routing rules over `project`, `team`, `labels`, `assignees` and `state`, default unset — matches every issue (Sections 5.3.7, 8.7)
- `observability.*`: namespace for OPTIONAL observability settings, no core fields (Section 18.2)
- `observability.ledger.*`: usage-ledger settings, no core fields (Section 13.6)

Repository Way of Working (`repo.policy.toml`, Section 5.6):

- `[requires]`: the engine `version_floor` the policy document requires of its reader (Sections 14.1, 18.1.4)
- base branch: the repository's own contribution to the PR target and back-merge source; lowest of
  three sources (Section 9.7)
- `scope.branch_pattern`: string, default `symphony/<identifier>` (work-branch name; the scope guard is a Broker Core built-in)
- action-policy edges and host-side hooks: the `(trigger) → (action)` machine (Section 9.12)
- `tracker.transitions`: list of `{from, on, to}` entries, default `[]` (workflow state-machine, Sections 9.12, 11.6)
- `[tasks]` / `[driver]`: OPTIONAL daemon task management and computed completion (Section 8.10)

Workspace hooks (repository-owned; the hook bodies are in-sandbox in `WORKFLOW.md` and host-side in `repo.policy.toml`, each read from its own artifact's source, while the bound is `repo.policy.toml`'s alone, Sections 5.1, 5.3.4, 15.4):

- `hooks.workspace.after_create`: shell script or null
- `hooks.workspace.before_run`: shell script or null
- `hooks.workspace.after_run`: shell script or null
- `hooks.workspace.before_remove`: shell script or null
- `hooks.workspace.timeout_ms`: integer, default `60000`; declared in `repo.policy.toml` and read from the policy source, bounding both halves — a value in `WORKFLOW.md` is not honored (Sections 5.3.4, 15.4)
- `hooks.engine.<name>`: a named unit a `[policy]` `run` edge invokes; its context follows the
  artifact (`VCSX-CONTRACT.md`)

Operator policy config (agent selection, adapter settings, and execution placement):

- `agent.default_agent`: string, `codex` | `claude_code`, default implementation-defined
- `agent.default_effort`: adapter-native value passed through to the agent, default implementation-defined
- `agent.agent_by_label`: map `label -> {agent, effort}` (per-issue override), default `{}`
- `agent.max_concurrent_agents`: integer, default `10`
- `agent.max_turns`: integer, default `20`
- `agent.max_retry_backoff_ms`: integer, default `300000` (5m)
- `agent.max_concurrent_agents_by_state`: map of positive integers, default `{}`
- `codex.command` (Codex adapter): shell command string, default `codex app-server`
- `codex.approval_policy`: Codex `AskForApproval` value, default implementation-defined
- `codex.thread_sandbox`: Codex `SandboxMode` value, default implementation-defined
- `codex.turn_sandbox_policy`: Codex `SandboxPolicy` value, default implementation-defined
- `codex.turn_timeout_ms`: integer, default `3600000`
- `codex.read_timeout_ms`: integer, default `5000`
- `codex.stall_timeout_ms`: integer, default `300000`
- `compute.kind` (node-scheduler extension, Section 9.11): string, default `local` (in-process executor)
- `compute.variant_by_label`: map passed through to the node-scheduler for instance selection, default `{}`
- `compute.variant_by_repo`: map passed through to the node-scheduler (repo-level default), default `{}`
- `compute.sharing`: `exclusive` | `shared`, hint to the node-scheduler, default `exclusive`
- `compute.sharing_key`: template over known inputs, default `repository`
- `compute.max_wall_clock_ms`: integer wall-clock bound sent to the executor, default implementation-defined
- `compute.release`: `decommission` | `return_to_pool` | `noop`, disposition on `signal_done`, default `decommission` (remote) / `noop` (local)

## 7. Orchestration State Machine

The orchestrator is the only component that mutates scheduling state. All worker outcomes are
reported back to it and converted into explicit state transitions.

That authority is over the orchestrator's own *scheduling* state (claim, run, retry). *Tracker*
(issue) state is a shared ledger rather than an orchestrator-exclusive one: the broker that performs
tracker writes runs in the executor for the duration of a run (Sections 10.8, 11.5), so an in-flight
run's transitions and comments (`set_state`, Section 11.8) are committed by the executor, while the
orchestrator reconciles its view from the tracker each tick (Section 8.5) — as it must anyway, because
humans also edit tickets. The orchestrator remains the sole writer of scheduling state; for tracker
state it is the reconciler and the executor is the in-flight writer.

### 7.1 Issue Orchestration States

This is not the same as tracker states (`Todo`, `In Progress`, etc.). This is the service's internal
claim state.

1. `Unclaimed`
   - Issue is not running and has no retry scheduled.

2. `Claimed`
   - Orchestrator has reserved the issue to prevent duplicate dispatch.
   - In practice, claimed issues are `Provisioning` (remote acquire), `Running`, or `RetryQueued`.

3. `Provisioning` (remote executor only, Section 9.11)
   - The issue is claimed and a remote executor is being acquired — a node requested and the executor
     brought up — but its turn loop has not started. The entry `dispatch_issue` wrote is already in
     the `running` map (Section 16.4), so the run holds a dispatch slot but is not yet
     `Running`. A local (in-process) executor has no distinct provisioning window and goes straight to
     `Running`.

4. `Running`
   - Worker task exists and its turn loop is under way.
   - A dispatched run occupies one entry in the `running` map from the point `dispatch_issue` writes
     it until the run ends. `Provisioning` and `Running` name phases of that one entry rather than
     membership tests against the map: both are counted by `running_count` (Section 8.3), and an
     implementation holds one collection for dispatched runs rather than two.

5. `RetryQueued`
   - Worker is not running, but a retry timer exists in `retry_attempts`.

6. `Released`
   - The claim is removed where the run it was held for ends and no retry takes it over
     (Section 8.5). Each listed cause has a producer in Section 16:
   - Terminal or non-active issue: reconciliation terminates the run and `terminate_running_issue`
     releases the claim with the running entry (Sections 8.5, 16.3).
   - A standing condition of the run no longer holding — a required label removed, the configured
     assignee no longer assigned, or the mapping no longer routing the issue to the repository the
     run holds: reconciliation terminates the run the same way, through
     `terminate_running_issue`, with no retry taking the claim over (Sections 8.2, 8.5, 8.7, 16.3).
   - An engine invocation inside the run that produced no usable result — the engine unavailable,
     non-conforming, or reporting that the policy did not run: the worker exits through
     `fail_engine_invocation` and `on_worker_exit` releases the claim with the entry it removes,
     arming no retry, because that class's recovery is the repository's or the instance's rather
     than this worker's (Sections 14.1, 14.2, 16.6, 16.7).
   - Issue missing from the candidate set, or a retry path that completed without re-dispatch:
     `on_retry_timer` releases the claim with the retry entry the fire consumes, and the two
     branches that neither dispatch nor re-arm leave it released — the issue absent from the
     candidate set, and the issue present but no longer satisfying a condition of Section 8.2
     (Sections 8.2, 8.4, 16.7).

Important nuance:

- A successful worker exit does not mean the issue is done forever.
- The worker MAY continue through multiple back-to-back coding-agent turns before it exits.
- After each normal turn completion, the worker re-checks the tracker issue state.
- If the issue is still in an active state, and still carries every label in
  `tracker.required_labels` and the configured `tracker.assignee` (Section 5.3.1) — the two standing
  conditions the worker can evaluate from the record it has just re-fetched — the worker SHOULD
  start another turn on the same live coding-agent thread in the same workspace, up to
  `agent.max_turns`.
- The worker's re-check does not extend to routing. Routing is evaluated over the run's recorded
  `repository` against a fresh evaluation of the whole mapping (Sections 8.7, 16.3), which is
  reconciliation's check rather than one the worker's post-turn loop repeats.
- The first turn SHOULD use the full rendered task prompt.
- Continuation turns SHOULD send only continuation guidance to the existing thread, not resend the
  original task prompt that is already present in thread history.
- Once the worker exits normally, the orchestrator still schedules a short continuation retry
  (about 1 second) so it can re-check whether the issue remains active and needs another worker
  session.

### 7.2 Run Attempt Lifecycle

A run attempt transitions through these phases:

1. `PreparingWorkspace`
2. `BuildingPrompt`
3. `LaunchingAgentProcess`
4. `InitializingSession`
5. `StreamingTurn`
6. `Finishing`
7. `Succeeded`
8. `Failed`
9. `TimedOut`
10. `Stalled`
11. `CanceledByReconciliation`

Distinct terminal reasons are important because retry logic and logs differ.

Note:

- Under the OPTIONAL autonomous task management extension (Section 8.10), when a run has no seeded
  task list the first turn is a planning turn that decomposes the issue into tasks before
  implementation turns begin. The planning turn is an ordinary `StreamingTurn`; it seeds tasks
  through the broker task verbs (Section 10.8) rather than adding a new run phase.

### 7.3 Transition Triggers

- `Poll Tick`
  - Reconcile active runs.
  - Validate config.
  - Fetch candidate issues.
  - Dispatch until slots are exhausted.

- `Worker Exit (normal)`
  - Remove running entry.
  - Update aggregate runtime totals.
  - Schedule continuation retry (attempt `1`) after the worker exhausts or finishes its in-process
    turn loop.

- `Worker Exit (abnormal)`
  - Remove running entry.
  - Update aggregate runtime totals.
  - Schedule exponential-backoff retry.
  - Except for an exit carrying `engine_invocation_failures` (Sections 14.1, 16.6): release the
    claim and schedule none, that class's recovery being the repository's or the instance's rather
    than this worker's (Section 14.2).

  Note: both worker-exit triggers fire for an exit the orchestrator did not initiate. Where
  reconciliation terminated the worker it has already removed the running entry and updated the
  totals (Section 8.5), so the exit arrives with no running entry and triggers nothing. More
  generally, an exit whose `run_id` does not equal the issue's current running entry's fires
  nothing (Sections 4.1.5, 8.5): a run the orchestrator replaced keeps sending, and neither trigger
  is decided on issue identity alone.

- `Agent Update Event`
  - Update live session fields, token counters, and rate limits.
  - An update whose `run_id` does not equal the issue's current running entry's fires nothing
    (Sections 4.1.5, 8.5). Without the condition a replaced run's trailing events keep refreshing
    `last_timestamp` for the entry that replaced it, which is the reference stall detection reads.

- `Retry Timer Fired`
  - Re-fetch active candidates and attempt re-dispatch, or release claim if no longer eligible.

- `Reconciliation State Refresh`
  - Stop runs whose issue states are terminal or no longer active.
  - Stop runs whose standing conditions no longer hold (Sections 8.2, 8.5, 8.7).
  - Schedule no retry for a run stopped in either way.

- `Stall Timeout`
  - Kill worker and schedule retry. The retry is queued by reconciliation, not by the killed
    worker's exit.

### 7.4 Idempotency and Recovery Rules

- The orchestrator serializes state mutations through one authority to avoid duplicate dispatch.
- `claimed` and `running` checks are REQUIRED before launching any worker.
- Reconciliation runs before dispatch on every tick.
- Restart recovery is tracker-driven and filesystem-driven: `Reconstructable` and `Ephemeral`
  state (Section 14.3) is rebuilt or reset, and no durable orchestrator database is REQUIRED. An
  OPTIONAL extension MAY introduce `Durable` state, and `Cached external signal` state a store
  backs, which are then the only state restored from a store across a restart.
- Startup terminal cleanup removes stale workspaces for issues already in terminal states.

## 8. Polling, Scheduling, and Reconciliation

### 8.1 Poll Loop

At startup, the service validates config, performs startup cleanup, schedules an immediate tick, and
then repeats every `polling.interval_ms`.

The effective poll interval SHOULD be updated when workflow config changes are re-applied.

Tick sequence:

1. Reconcile running issues.
2. Run dispatch preflight validation.
3. Fetch candidate issues from the configured tracker, once for the cycle, and route them to
   repositories (Section 8.7).
4. Sort issues by dispatch priority.
5. Dispatch eligible issues while slots remain.
6. Notify observability/status consumers of state changes.

If per-tick validation fails, dispatch is skipped for that tick, but reconciliation still happens
first.

### 8.2 Candidate Selection Rules

An issue is dispatch-eligible only if all are true:

- It has `id`, `identifier`, `title`, and `state`.
- Its state is in `active_states` and not in `terminal_states`, both tested as
  `Normalized Issue State` (Section 4.2).
- It contains every label in `tracker.required_labels`.
- It is assigned to `tracker.assignee`: its `assignees` contain the configured value, matched as
  Section 5.3.1 states. A null `tracker.assignee` does not gate.
- It is not already in `running`.
- It is not already in `claimed`.
- Global concurrency slots are available.
- Per-state concurrency slots are available.
- Blocker rule for `Todo` state passes:
  - If the issue state is `Todo`, do not dispatch when any blocker is non-terminal.
  - An adapter that does not populate `blocked_by` reports no blockers, so this rule does not gate.

Two sites dispatch, and both evaluate every condition above. A poll tick reaches `dispatch_issue`
after testing them (Section 16.2); a retry timer fire reaches it when its backoff elapses (Sections
8.4, 16.7). The second is a dispatch and not a resumption — no run is in flight, no workspace is
held, and what it starts is a run attempt like any other — so none of the conditions above is
evaluated at one site and skipped at the other. A retry timer fire MUST NOT dispatch an issue that
has stopped satisfying one of them while its backoff elapsed. Where a condition no longer holds the
fire dispatches nothing and releases the claim, and a later poll tick dispatches the issue at a
fresh attempt if it becomes eligible again; where what no longer holds is a concurrency condition —
no dispatch slot available under either limit — the fire re-arms instead, that being the transient
case and the one whose attempt count is worth keeping (Sections 8.3, 8.4).

The `claimed`-membership condition is what would otherwise put the second site out of reach of
these conditions: arming a retry takes the claim (Section 8.4), so an issue with a retry entry is
claimed by construction and the conditions evaluated whole would refuse every issue a fire could ask
about. The fire releases that claim with the retry entry it consumes rather than excepting the
condition (Section 16.7). Routing is not among the conditions either site tests: `dispatch_issue`
evaluates the mapping for both callers (Sections 8.7, 16.4), and Section 8.7's standing routing
condition is stated over a run's recorded `repository`, which a fire has none of. Each site
also evaluates the mapping to report an ambiguity, which Section 8.7 scopes by the record and not
by the instance's capacity (Sections 16.2, 16.7).

Which of these conditions a reconciliation pass may re-test is fixed here rather than left to
Section 8.5. The conditions this section states over the issue record are **standing**: re-evaluated
on every issue-state refresh for as long as the run is in flight, rather than tested once at
dispatch and then assumed. Section 5.3.1 already requires two of them of a run that continues and
not only of one that starts — an issue MUST contain every configured label, and MUST be assigned to
`tracker.assignee`, "to dispatch or continue" — and Section 8.5 Part B is where that clause is
evaluated. Every condition above is accounted for:

- The state-membership condition is standing already: Part B tests it every tick and stops the run
  where it fails. The rule stated here extends that practice to the record's remaining filters
  rather than introducing it.
- `tracker.required_labels` and `tracker.assignee` are standing.
- Routing is standing too, and is stated over the run rather than over the record (Section 8.7):
  what it tests is which repository the run's authority lives in, not a property of the issue.
- The field-presence condition is not standing. It is a well-formedness test on the record the
  adapter returned: a refresh whose record omits `id`, `identifier`, `title`, or `state` has not
  returned the normalized record Section 4 defines, which every adapter owes on every read
  (Section 11.2). That surfaces as a refresh failure, and it MUST NOT be read as a
  standing-condition loss that stops the run.
- The `running`-membership condition, the `claimed`-membership condition, and both concurrency-slot
  conditions are dispatch-time only. A run already in flight holds the `running` entry and the
  `claimed` membership the first two test, and occupies the slot the other two count, so re-tested
  against that run every one of the four is false by construction — an implementation that re-ran
  this predicate whole on every refresh would stop every run it checked.
- The `Todo` blocker rule is dispatch-time only by choice rather than by construction. Making it
  standing would put the issue's dependency graph into every refresh, on every tick, for every
  running issue, to re-check a gate the run has already cleared.

Sorting order (stable intent):

1. `priority` ascending (1..4 are preferred; null/unknown sorts last)
2. `created_at` oldest first
3. `identifier` lexicographic tie-breaker

### 8.3 Concurrency Control

Global limit:

- `available_slots = max(max_concurrent_agents - running_count, 0)`
- `running_count` is the number of entries in the `running` map (Section 4.1.8) — one agent session
  each, which is what the placement-opaque rule below counts. `claimed` does not enter the
  computation: an issue reserved but not running, such as one queued for retry (`RetryQueued`,
  Section 7.1), occupies no slot. That is what makes Section 8.2's `claimed` condition and its two
  concurrency conditions independent tests rather than one condition stated twice.

Per-state limit:

- `max_concurrent_agents_by_state[state]` if present (both the state and the map key normalized,
  `Normalized Issue State`, Section 4.2)
- otherwise fallback to global limit

The runtime counts issues by their current tracked state in the `running` map.

An issue has a dispatch slot when both limits admit it: `available_slots` is above zero, and the
number of running issues whose current tracked state equals the issue's is below the limit resolved
for that state. That pair is exactly Section 8.2's two concurrency conditions, and a dispatch site
needing them without the rest of Section 8.2 tests the pair as `dispatch_slot_available(issue,
state)` (Section 16.7). `available_slots` is the global half alone: an issue it admits may still be
at `max_concurrent_agents_by_state` for its state, so a site testing only `available_slots` admits a
run past the per-state limit.

Slot accounting is placement-opaque: it counts agent sessions, not where they run. When a remote
node-scheduler (Section 9.11) packs several executor processes onto one node, that packing does not
affect these limits; a deployment that wants to bound co-location does so with the same
`max_concurrent_agents` limits.

### 8.4 Retry and Backoff

Retry entry creation:

- Cancel any existing retry timer for the same issue.
- Assign a `generation` for the issue and arm the timer with it. The fire MUST carry the same value
  back, so the orchestrator can tell which arming it came from.
- Store `attempt`, `identifier`, `error`, `due_at_ms`, `generation`, and new timer handle.

A generation value MUST NOT be reused for an issue for as long as the orchestrator process lives.
This holds across the removal of a retry entry: a value derived only from the entry being replaced
restarts once retry handling has removed that entry, and does not satisfy the requirement.

Cancelling a timer is not synchronous with the timer it cancels. A fire already in flight when its
entry is replaced still arrives, and it arrives for an issue that has a retry entry — the new one.
An implementation MUST discard a fire whose `generation` does not equal that of the issue's current
retry entry, leaving both that entry and its armed timer unchanged (Section 16.7). Testing only
whether an entry is present does not satisfy this: the entry that a discarded fire must not consume
is present by construction.

Design note: the fire is matched on identity rather than on whether it is due. Continuation retries
use a fixed `1000` ms delay, so two continuation entries created in the same millisecond carry the
same `due_at_ms`, and comparing the current time against it cannot separate a stale fire from a live
one. Matching on `generation` separates them without reading a clock, which is also what lets the
behavior be checked by a vector (Section 17.4).

Backoff formula:

- Normal continuation retries after a clean worker exit use a short fixed delay of `1000` ms.
- Failure-driven retries use `delay = min(10000 * 2^(attempt - 1), agent.max_retry_backoff_ms)`.
- Power is capped by the configured max retry backoff (default `300000` / 5m).

Retry handling behavior:

1. Fetch active candidate issues (not all issues).
2. Release the claim. It was taken when the retry was armed, and the entry it was taken for has been
   consumed; every step below either takes it back or leaves the issue `Released` (Section 7.1).
3. Find the specific issue by `issue_id`. If not found, nothing further is owed and the release
   above is the whole disposition.
4. If found and no dispatch slot is available under either concurrency limit (Section 8.3), requeue
   with error `no available orchestrator slots`, which takes the claim back.
5. If found and every condition of Section 8.2 holds, dispatch at the entry's `attempt`.
6. If found and a condition of Section 8.2 no longer holds, do nothing further: the issue stays
   released, and a poll tick dispatches it at a fresh attempt when it is eligible again. State
   membership is one of those conditions rather than a step of its own — an issue this step reaches
   came from a candidate fetch, which returns only issues in the configured active states
   (Section 11.1).

Note:

- Terminal-state workspace cleanup is handled by startup cleanup and active-run reconciliation
  (including terminal transitions for currently running issues).
- Retry handling mainly operates on active candidates and releases claims when the issue is absent
  or no longer dispatch-eligible, rather than performing terminal cleanup itself.
- The executor owns continuation within a run (the turn loop, Section 16.6); the orchestrator owns
  retry across runs. For a remote executor (Section 9.11) the orchestrator MAY request a fresh node
  on re-dispatch but MUST NOT compel the node-scheduler to supply one; a refusal is a `Node
  Provisioning Failure` (Section 14.1), recovered repo/scope-scoped (Section 14.2).

### 8.5 Active Run Reconciliation

Reconciliation runs every tick and has two parts.

Part A: Stall detection

- For each running issue, compute `elapsed_ms` since:
  - `last_timestamp` if any event has been seen, else
  - `started_at`
- If `elapsed_ms > codex.stall_timeout_ms`, terminate the worker and queue a retry.
- If `stall_timeout_ms <= 0`, skip stall detection entirely.

Part B: Tracker state refresh

- Fetch current issue states for all running issue IDs.
- For each running issue — the ids in `running` the refresh was asked about, not the records it
  returned:
  - If the refresh returned no record for that id: leave the run untouched — worker running, entry
    in place, claim held, no retry armed — and reconcile it again on the next tick.
  - If tracker state is terminal: terminate worker and clean workspace.
  - If tracker state is still active and the run's standing conditions still hold (Sections 8.2,
    8.7): update the in-memory issue snapshot.
  - If tracker state is still active but a standing condition no longer holds — a label in
    `tracker.required_labels` removed, the configured `tracker.assignee` no longer among the issue's
    `assignees` (Section 5.3.1), or the mapping no longer routing the issue to the repository the
    run holds (Section 8.7) — terminate the worker without workspace cleanup, release the claim,
    and schedule no retry.
  - If tracker state is neither active nor terminal: terminate worker without workspace cleanup.
- If state refresh fails, keep workers running and try again on the next tick.
- The absent-id branch takes that same disposition, for the same reason: a refresh that did not
  answer for an id is not a tracker that revoked it, and the partial failure is not treated more
  harshly than the total one. An id can go unanswered because the issue was deleted, because the
  adapter's own scope moved, or because a backend answered partially in a way its error path did not
  catch, and only the first is a revocation. The cost is that a permanently absent id — a genuinely
  deleted issue — leaves a run reconciliation never stops, until the worker exits through
  `agent.max_turns` or its own failure. Part A is a weak backstop for that case: a run making
  progress against a deleted issue is not stalled. The branch is on neither side of the claim
  partition below, because it does not end a dispatched run — the partition is over the sites that
  end one.
- A stop for a standing-condition loss is reported to the operator naming the condition that
  failed, in the shape Section 8.7 already uses for a reported routing ambiguity. The report
  carries the token `standing_condition_lost` and a reason token naming which condition failed —
  `required_labels`, `assignee` or `routing`. Both spellings are REQUIRED, on the ground Section
  14.1 states for its own tokens: two implementations reporting the same condition report the same
  token, or an operator comparing them has to know which implementation produced the record. It is
  **not** a Section 14.1 classification, and none of the nine describes it: nothing failed. The
  refresh succeeded — that is how the loss was observed — and the run is being stopped because the
  conditions it was dispatched under stopped holding. Its disposition is stated in Section 14.2
  beside the other conditions that are neither retried nor failed. The other two stopping branches
  need no such report: an operator reads a terminal or non-active cause off the issue, while a
  standing-condition loss may trace to a third party's label or assignment edit, or to an
  operator's own mapping change, neither of which is visible from the issue.
- For a remote executor (Section 9.11), a terminal, non-active, or standing-condition-loss decision
  is forwarded to the executor over the seam while it is connected, so the executor stops; while the
  executor is disconnected it re-reads the issue state itself before finalizing any push, pull
  request, or tracker write, so it does not act for an issue that has gone terminal. Reconciliation
  emits `signal_done` (Section 9.11) when it stops a remote run.

Note: whether a stopping branch cleans the workspace follows what its cause says about the work in
that workspace. A terminal issue's work is finished, so the tree holds nothing wanted and is
removed. A non-active issue's is not finished; nor is a standing-condition loss, which is reversible
besides — a label re-added, an assignment restored, a mapping edit corrected — so removing the tree
would be an unrecoverable response to what may be an operator's own typo. The cost is that a
re-routed issue's workspace becomes an orphan: Section 9.1 keys the per-issue path by `repo_key`, so
the tree stays under the repository the run was dispatched to while any later, correctly routed run
for the same issue is provisioned at a different path, and nothing sweeps it.

Important: reconciliation owns the runs it terminates. Where either part terminates a worker, it
removes that issue's running entry and adds that run's runtime to the aggregate totals at the point
of termination. The terminated worker's own exit then arrives with no running entry, and a worker
exit for an issue with no running entry is a no-op — so a termination the orchestrator initiated
never produces a retry the orchestrator did not ask for.

That is the narrow case of a rule stated over identity, and the rule is over the
worker→orchestrator channel rather than over the exit alone. A worker-lifecycle message — a worker
exit or an agent update — whose `run_id` (Section 4.1.5) does not equal the `run_id` of the issue's
current running entry MUST be discarded, leaving that entry and its worker untouched. Testing only
whether a running entry is present does not satisfy this: after a reconciliation-initiated
termination and a re-dispatch the entry a stale message must not consume is present by construction
— the same shape Section 8.4 states for a retry timer fire, where a replaced entry is present too.
An exit arriving with no running entry is then the case where there is nothing to match rather than
a rule of its own.

The agent-update half is not covered by the exit half: a late `agent_update` writes
`last_timestamp`, which is Part A's own stall reference (Section 16.3), so a dead run's trailing
events would keep a stalled replacement alive — the one consequence with no second line of defence,
since nothing downstream re-checks whose run produced the timestamp.

Two consequences follow, and they are why the invariant is stated here rather than left to the
reference algorithms in Section 16:

- A stalled run schedules exactly one retry. Part A queues it after terminating the worker; the exit
  that termination causes queues nothing.
- A run stopped because its issue reached a terminal or non-active state, or because one of its
  standing conditions no longer holds (Section 8.2), schedules no retry at all.
  Without the invariant its worker's abnormal exit would queue one for an issue the tracker has
  already closed, and that issue would hold its own claim until the retry fired and released it — up
  to `agent.max_retry_backoff_ms`, default `300000`, for every issue closed while its worker was
  running. The cost falls on that issue rather than on the deployment: a claim is not a running
  entry and takes no concurrency slot (Section 8.3), so other issues dispatch unaffected, while an
  issue closed and reopened inside that window is skipped by every tick in between (Section 8.2).

The claim follows the same ownership, as a partition rather than as a rule per site: every site that
ends a dispatched run either releases the claim or hands it to a retry entry, and there is no third.

- `terminate_running_issue` (Section 16.3) releases it with the entry. All three of Part B's
  terminating branches and Part A's stall path reach it; Part A then arms a retry, which takes the
  claim back, which is why it terminates first and arms second.
- `on_worker_exit` (Section 16.7) removes the entry itself. For every exit but one it arms a retry,
  and arming takes the claim; for an exit carrying `engine_invocation_failures` it releases the
  claim instead and arms none, that class's recovery being the repository's or the instance's rather
  than this worker's (Sections 14.1, 14.2, 16.6). Either way the site takes one side of the
  partition rather than sitting astride it.
- `dispatch_issue`'s spawn-failure early return (Section 16.4) writes no entry and arms a retry,
  which takes the claim. Its `ensure_object_store` failure writes no entry and arms no retry, and
  leaves the issue unclaimed so a later tick retries it — the case that makes the partition complete
  rather than an exception to it. That holds because `dispatch_issue` is entered unclaimed from both
  of its callers: a poll tick because the conditions of Section 8.2 refused a claimed issue, and a
  retry timer fire because it released the claim with the entry it consumed (Sections 8.4, 16.7).
  Entered still claimed, the same branch would leave a claim no site could remove, since the fire's
  retry entry is gone and no running entry was written.

A site added later MUST state which side of that partition it is on. So stated, Section 7.1's
`Released` state is derivable from Section 16 rather than asserted beside it, and a reader can check
the coverage without enumerating call sites. A retry timer fire's own release (Section 16.7) is on
neither side, for the reason Part B's absent-id branch is on neither: the partition is over sites
that end a dispatched run, and a fire ends a retry entry with no run in flight.

### 8.6 Startup Terminal Workspace Cleanup

When the service starts:

1. Query tracker for issues in terminal states.
2. For each returned issue identifier, remove the corresponding workspace directory. Only the
   host-side `before_remove` half runs: no issue is dispatched at service start, so there is no run
   context for an in-sandbox half and the skip is logged (Section 9.4). A directory whose creation
   never completed is discarded instead, with no `before_remove` half (Sections 9.2, 9.4).
3. If the terminal-issues fetch fails, log a warning and continue startup.

This prevents stale terminal workspaces from accumulating after restarts.

### 8.7 Multiple Repositories and Shared Polling

One Symphony instance MAY manage multiple repositories.

Configuration:

- The policy config enumerates the managed repositories in `repository` (Section 5.3.7): one entry
  per repository, keyed by its `Repository Key` (Section 4.2), carrying that repository's VCS
  configuration (Section 9.7), its agent selection (Section 10.9), its `repo.policy.toml` pointer
  (Section 5.6), and its routing rules (below). A key an entry does not carry resolves from the
  orchestrator-level block of the same name, so a single-repository deployment configures one entry
  and writes the rest once at the top level.

Issue-to-repository routing:

- Each polled issue is routed to exactly one repository. An issue maps to one repository only;
  cross-repository changes are handled as separate issues.
- Routing is a pure function of the normalized issue record (Section 4.1.1) and an explicit mapping
  in the policy config, evaluated after normalization (Section 4.2) rather than over the tracker
  payload the adapter read it from.
- The mapping is the union of the entries' `routing` rules (Section 5.3.7). A rule selects the
  repository whose entry it is written in, so it cannot name a repository that is not configured,
  and the case below of two rules reaching one repository is one entry carrying two rules. An entry
  with no `routing` matches every issue: that is what a single-repository deployment relies on, and
  it is why two entries that both configure none leave every issue matched by more than one
  repository — the reported condition below, reached by configuration rather than by a new rule.
- The mapping's key space is the record's own comparable fields — `project`, `team`, `labels`,
  `assignees`, and `state` — rather than per-tracker key names, so one mapping grammar serves every
  adapter and what varies per tracker is which of those fields an adapter populates (Section 11.7).
  For example, the `linear` adapter populates `project` and `team` and maps issue assignment into
  `assignees`; the `forgejo` adapter populates `project` with the owning repository, leaves `team`
  null, and maps issue tags into `labels` and open/closed status into `state`.
- Routing MUST NOT depend on untrusted free-form issue content beyond what the mapping names: the
  mapping names the fields above, and `title`, `description` and `metadata` — which the
  orchestrator core does not interpret (Section 4.1.1) — are not among them.
- Where the mapping matches an issue to more than one repository, that issue is not routed and not
  dispatched, and the condition is reported to the operator under the token `routing_ambiguous`,
  naming every repository the mapping matched. Two rules naming the same repository
  are not an ambiguity: what must be unique is the repository, not the rule that reached it. The
  rule is stated over the issue rather than over the configuration, because two rules may be
  disjoint over every issue that exists today and overlap on one filed tomorrow, so no configuration
  check stands in for it. A dispatch grants an agent commit and pull-request authority in the
  repository it routes to, so an implementation that picked a match would be choosing where to grant
  that.
- The `routing_ambiguous` report is owed for an issue that fails none of Section 8.2's conditions
  over the record — field presence, state membership, `tracker.required_labels`, `tracker.assignee`
  and the `Todo` blocker rule — whatever the instance's own state. The `running` and `claimed`
  memberships and both concurrency limits do not gate it: they describe the instance rather than the
  issue, so a report they gated would follow load, and a saturated instance would hear nothing of an
  issue it can never run. An issue a condition over the record holds back is not reported, because
  on a shared tracker those conditions can be what separates this instance's issues from another's,
  and nothing is withheld from an issue that could not dispatch anyway. The spelling is REQUIRED, on
  the ground Section 14.1 states for its own tokens. It is **not** a Section 14.1 classification:
  the fetch succeeded and the mapping answered, and the repair may be a label edit on one issue
  rather than a configuration edit. Its disposition is stated in Section 14.2. How often a standing
  overlap is reported is not fixed.
- Routing is a standing condition of a dispatched run and not only a dispatch-time computation
  (Section 8.2). For as long as a run is in flight the mapping is re-evaluated against the current
  normalized record on every issue-state refresh, and the result MUST still name the repository the
  run holds — the `repository` its running entry recorded at dispatch (Sections 4.1.8, 16.4). Where
  it does not, including where the issue now routes nowhere or to more than one repository, the
  run's standing conditions no longer hold and Section 8.5 Part B disposes of it. The condition is
  stated over the run rather than over the issue because routing is the computation that decides
  which repository "the issue's repository" names: asked of the issue alone it is circular, and at
  dispatch there is no earlier answer to compare against. Re-evaluating is a live check rather than
  a recomputation of a value already known, because the mapping's own artifact — the operator policy
  config — is re-read and re-applied without restart (Section 6.2), so the mapping in force at
  refresh time need not be the one in force at dispatch.

Shared polling:

- The instance configures one tracker (Section 5.3.1) and the managed repositories share it: it is
  polled once per cycle and the returned issues are routed to repositories via the mapping, rather
  than polling per repository. This minimizes redundant background polling.

Keying:

- Workspace identity, the per-repository object store (Section 9.7), and concurrency accounting are
  keyed by `(repository, issue)`.
- For a dispatched run the repository half of that key is the `repository` its running entry
  recorded at dispatch (Sections 4.1.8, 16.4), not a fresh evaluation of the mapping. Keyed on a
  fresh evaluation, a run's workspace and object store would move under it the moment the mapping
  changed — which is the condition Section 8.5 Part B stops the run for, not one it works through.

Credential scope:

- The outward credentials are **not** keyed that way by default: a code host meters a credential
  rather than a repository, so repositories sharing one are a single spender as far as the forge is
  concerned. A runaway loop in one repository therefore exhausts the budget of every repository
  beside it, and the budget guard (Section 8.11) can observe and pause on that but cannot separate
  it — a guard that pauses on a low bucket pauses every repository, including the ones spending
  nothing. Configuring the credentials per repository (Section 15.3) is what turns a shared failure
  into a local one; nothing else here does.

### 8.8 Token Budget Guards (OPTIONAL)

An OPTIONAL extension of `Daemon Conformance` that bounds token spend. The unit of account is
tokens; a cost/currency layer is deferred (see below). Budgets are enforced against
Symphony-attributed cumulative usage (Section 13.5), not provider account totals.

Budget scopes and exhaustion semantics:

- A per-session cap and a per-issue cap, when exceeded, abort the running worker and requeue that
  one issue as a budget failure (below); other issues are unaffected, preserving throughput.
- A global cap (for example, a rolling window across all issues), when exceeded, pauses new dispatch
  while in-flight runs continue. The pause is a dispatch gate composing with Concurrency Control
  (Section 8.3): a paused scope contributes zero available slots; running workers are not
  terminated. Dispatch resumes when the scope is back under its cap.

Failure disposition:

- Budget exhaustion is its own failure category, `token_budget_exceeded`. It is parked, not retried:
  the run is aborted rather than scheduled for exponential-backoff retry (Section 8.4), and the
  orchestrator fires the `token_budget_exceeded` trigger (Section 11.6) in place of `run_failed` for
  that attempt, so the repository's `tracker.transitions` say where the issue goes. Where no
  transition binds the trigger, the issue is parked in the state it holds. An implementation SHOULD
  record why the issue was parked.

Soft warning:

- Each cap MAY define a soft warning threshold, `<cap>_warning_pct` (Default: `80`), that emits a
  one-shot warning signal when crossed. Crossing the warning threshold does not abort or pause.

Durable, idempotent counters:

- Budget counters are class `Durable` (Section 14.3). They MUST be re-seeded from durable spend —
  for example, by replaying the per-execution usage ledger (Section 13.6) — before any enforcement
  decision, and re-applying a usage report MUST be idempotent (keyed by an absolute snapshot), so a
  restart neither grants a partially-spent issue a fresh budget nor double-counts. With no durable
  store configured, the extension degrades as documented for class `Durable`.

Constrained recovery (OPTIONAL):

- On a cap breach, an implementation MAY allow one constrained continuation: retry once through a
  narrow handoff prompt if the workspace shows fresh local progress, otherwise park. A second breach
  without new progress parks terminally.

Tripwire semantics:

- A cap is evaluated against observed cumulative usage and therefore MAY be overshot by roughly one
  agent report before it trips; it bounds runaway spend rather than pre-authorizing it.
  Estimate-based pre-authorization (gating a dispatch on a projected cost) is a separate, advisory
  option and is not REQUIRED here.

Deferred cost layer:

- Budgets here are denominated in tokens. A cost/currency overlay — dollars as the unit, with an
  `Implementation-defined` per-model pricing table converting token counts to currency — is a future
  layer over this extension. If added, it MUST document how pricing is sourced and kept current and
  the policy for an unpriced model (fail-open vs fail-closed).

Configuration:

- The extension owns its configuration under the `budget.*` namespace, documented with it. Caps
  default to disabled (no limit); `<cap>_warning_pct` defaults to `80`. Core conformance does not
  require these fields.

### 8.9 Provider Quota Backpressure (OPTIONAL)

An OPTIONAL extension of `Daemon Conformance` that pauses taking on new work when the underlying
provider account is near a usage limit. It governs account headroom, which is distinct from
Symphony's own token budgets (Section 8.8): account-wide quota MUST NOT be summed into
Symphony-attributed consumed-token totals or budgets.

Normalized quota snapshot:

- Heterogeneous provider quota is normalized into one snapshot with fields:
  - `provider` (which provider the snapshot describes)
  - `source` (how it was obtained — see ingestion below)
  - `fetched_at` (when the value was last successfully obtained)
  - `stale_after_ms` (the age past which the snapshot is treated as `UNKNOWN`)
  - `buckets` (one or more named usage buckets, each with a `used_percent` in `0`–`100` and an
    OPTIONAL `resets_at`)
  - OPTIONAL `error` (set when the most recent refresh failed)
- Bucket identity is opaque: bucket names are provider-specific and unstable, so the gate only
  compares each `used_percent` against a threshold and never depends on a specific bucket name.

Ingestion (two paths, one shape):

- In-band: the rate-limit payloads already tracked per Section 13.5 are normalized into the snapshot
  for providers that report quota on their turn stream.
- Out-of-band (OPTIONAL): a poller queries a provider usage interface and normalizes the result into
  the same snapshot. The poller's credential source and any refresh subprocess are
  `Implementation-defined` and MUST be documented and bounded.

Recovery semantics:

- The snapshot is class `Cached external signal` (Section 14.3): the last-known-good value is
  carried across a failed refresh, and across a process restart where a store backs it; once older
  than `stale_after_ms` it becomes `UNKNOWN`, which is distinct from any `used_percent` value,
  including `0`. With no store configured the snapshot starts `UNKNOWN` after a restart and the
  gate's `UNKNOWN` policy below governs until the first reading of the new process arrives.
- A restored snapshot is a reading; a restore that produced none is not. An `UNKNOWN` that has never
  held a reading in this process is therefore a different condition from one whose reading aged past
  `stale_after_ms`, and only the second can be a temporary block.

Dispatch gate:

- When any bucket's `used_percent` is at or above `dispatch_pause_percent`, the extension pauses new
  dispatch. Running workers and reconciliation are not affected. Resume is implicit: the gate is
  re-evaluated each tick and there is no dedicated paused state.
- On `UNKNOWN`, behavior follows a configured policy: fail-open (proceed) or fail-closed (pause). A
  permanently `UNKNOWN` signal (a provider/agent that exposes no quota interface) SHOULD default to
  fail-open; a transiently `UNKNOWN` one (a temporary block) MAY fail-closed.
- Where no out-of-band refresh path is configured, a fail-closed policy MUST NOT pause dispatch
  outright on `UNKNOWN`: the gate clamps its own headroom to one run in flight until a reading
  arrives. The only source of readings is then an agent update (Section 13.5), which a paused
  dispatch prevents, so a fail-closed policy would never release — and one run is what makes an
  agent update arrive, which is as far as the argument reaches. The clamp is the gate's headroom
  and does not alter `max_concurrent_agents` (Section 8.3). The exit from the clamp is the SHOULD
  above: permanence is a property of the provider rather than of a reading, so a provider or agent
  that exposes no quota interface is classified without waiting for one and defaults to fail-open.

Configuration:

- The extension owns its configuration under the `quota.*` namespace, documented with it:
  `enabled` (Default: `false`), `dispatch_pause_percent` (Default: `95`), `stale_after_ms`
  (Default: `180000`), and a poller `refresh_ms` for the out-of-band path. Core conformance does not
  require these fields.

### 8.10 Autonomous Task Management (OPTIONAL)

An OPTIONAL extension of `Daemon Conformance` that makes run completion *computed* rather than
asserted. It is daemon-only.
Interactive sessions use `ship`/`land` and have no task manager. Tasks are the `Task` entity (Section
4.1.9); their configuration is `[tasks]` / `[driver]` in `repo.policy.toml` (Section 5.6).

Seeding:

- Tasks seed from the ticket when the tracker exposes structured tasks — a checklist or sub-issues —
  gated by the adapter declaring `fetch_structured_tasks` (below, Section 11.7). Otherwise an
  opening planning turn (Section 7.2) creates them.

Tracker operations:

- The extension adds two operations to a tracker adapter. They are not among Section 11.1's
  operations, an adapter that implements them declares each in its capability descriptor (Section
  11.7), and the gate there applies to them as it does to the writes:
  - `fetch_structured_tasks(issue_id)` — the issue's structured tasks (checklist items or
    sub-issues), each returned as a `Task` (Section 4.1.9) with its `tracker_ref`, and with its `id`
    where one was recorded on the artifact.
  - `write_structured_task(issue_id, task)` — creates or updates the artifact for `task`, keyed by
    its `id`, and returns the `tracker_ref`. The write records the `id` on the artifact in a form
    `fetch_structured_tasks` returns, so a list read back after a restart matches the tasks already
    materialized rather than duplicating them.
- How an artifact carries a task's `id`, `status` and `assignee` is `Implementation-defined` and
  MUST be documented per adapter. An artifact with no recorded `id` — for example a checklist item
  the ticket's author wrote — is given one when it is seeded, and write-through records it.

Agent verbs:

- The agent manages tasks through credential-free broker verbs (Section 10.8): `add`, `split`,
  `close`, `need-help`, `update`.

Computed completion:

- Symphony watches its own task state for the `[driver]` `on` condition — `tasks:all_closed`, every
  implementation task closed — and invokes the entry point `run` names, which is `ship`. Completion
  is derived from task state, not from an asserted `done`. The watching is Symphony's: the engine
  matches lifecycle positions and typed operation results and is told an entry point, not an event
  (Section 9.12).

Escalation as tasks:

- A conflict or other need bound by `escalate` (Section 9.12) becomes an agent-assigned task.
  `need-help` creates a human-assigned task that parks the run for feedback (for example a `blocked`
  state and an operator notification).

Write-through materialization:

- The agent's `add` / `split` cause the broker (credentialed; the agent stays credential-free, Section
  10.8) to create and maintain structured tracker artifacts — sub-issues or checklist items —
  mirroring the task list. This is gated by the adapter declaring `write_structured_task` (Section
  11.7) and is default on where it is declared; a repository disables it in `repo.policy.toml`.
  Materialization and the durable fallback are keyed by the stable task `id` (Section 4.1.9), so a
  crash mid-planning reconstructs the partial list rather than duplicating it.

Recovery classification:

- The task list is classified under Section 14.3: `Reconstructable` where materialized into the
  tracker (the tracker is the source of truth and nothing is primary-persisted), which needs both
  operations declared — the write to materialize the list and the read to rebuild it — and `Durable`
  (idempotent re-seed) where the tracker cannot represent structured tasks or write-through is off. It
  is never `Ephemeral` by default.

Configuration:

- The extension owns `[tasks]` and `[driver]` in `repo.policy.toml` (Section 5.6). Core conformance
  does not require these fields.

### 8.11 Forge API Budget

The code host meters the credential Symphony reaches it with, and the engine reports what each call
observed: every forge-touching operation carries a budget snapshot in its result envelope, on a call
that succeeded exactly as on one that did not (Section 9.7, `VCSX-CONTRACT.md`). The snapshot is one
or more named buckets, each with a limit, a remaining count and an OPTIONAL reset time, under the
names and in the units the forge used.

This section has two halves with different requirement levels, because they have different costs.

Recording (`Core Conformance`):

- Symphony MUST record the snapshot each engine invocation reported, against the run and repository
  that produced it (Section 13.5).
- It is Core because it is free. The figure arrives unbidden, attached to a call Symphony already
  made for another purpose; nothing is polled, configured or spent to obtain it. A deployment that
  discards it has thrown away the only evidence that would afterwards explain where a budget went,
  and it paid nothing for that evidence.
- Recording is not acting. Nothing in this half paces a call, defers a dispatch, or withholds work.

Budget guard (OPTIONAL):

- An OPTIONAL extension of `Daemon Conformance` that acts on the recorded snapshot. It performs a
  pre-emptive check **before a mutating forge call** — not only a gate on taking new work — because
  the expensive moment for this budget is the write: a run that has already provisioned a workspace
  and spent an agent session fails differently from one that was never dispatched.
- It MAY emit a one-shot warning when a bucket crosses a warn threshold, and MUST NOT make a
  mutating call while a bucket the operator named is below its configured floor; a run stopped that
  way is parked (below), not failed.
- Bucket identity is the forge's and is opaque here as it is in the envelope: the operator names the
  bucket a threshold applies to, and Symphony compares that bucket against itself. Buckets are never
  summed, averaged, or normalized into a single headroom figure — a credential may hold several
  independent budgets in different units, and one bucket's percentage is not the deployment's
  headroom.
- The extension owns its configuration under the `forge_budget.*` namespace: `enabled`
  (Default: `false`), `warn_percent` (Default: `80`), and a per-bucket floor. Core conformance
  requires none of these fields.

Important boundary: this is not Section 8.9. That section governs the **coding-agent provider's**
account headroom — a different account, reached with a different credential, spent by different
operations, and metered in different units. Section 8.9 states the rule this section inherits rather
than repeats: one account's quota is never summed into another's totals or budgets. The two are also
shaped differently for a reason a reader should not have to infer. Section 8.9's snapshot carries
`fetched_at`, `stale_after_ms` and an `UNKNOWN` state because a provider quota is fetched out of band
and can be old. A forge budget cannot be old: it arrives attached to the call that just spent it. So
this section carries no staleness machinery and no `UNKNOWN`, and an implementation building a poller
for it has built one for a figure that needs none.

## 9. Workspace, VCS, and Safety

### 9.1 Workspace Layout

Workspace root:

- `workspace.root` (normalized absolute path)

Per-issue workspace path:

- `<workspace.root>/<repo_key>/<sanitized_issue_identifier>`, where `repo_key` is the
  `Repository Key` of the repository the issue routes to (Sections 4.2, 8.7) and the issue component
  is the `Workspace Key` (Sections 4.2, 9.5).
- The path is repository-qualified whether the instance manages one repository or several. A
  single-repository deployment is one `repository` entry rather than a distinct mode (Section
  5.3.7), and a layout that varied with the number of entries would re-key every existing workspace
  the moment a second entry was added — orphaning trees Section 9.2 would otherwise have reused, on
  an edit to an unrelated part of the configuration, with nothing to report it.

Workspace persistence:

- Workspaces are reused across runs for the same issue. What is reused is a *created* workspace; a
  directory whose creation never completed is recreated instead (Section 9.2).
- Successful runs do not auto-delete workspaces.

VCS-backed workspaces:

- When the issue's repository is VCS-managed (Section 9.7), the per-issue workspace is a working
  tree derived from that repository's shared object store, not a bare directory. The path layout
  above is unchanged.

### 9.2 Workspace Creation and Reuse

Input: `issue.identifier`

Created and uncreated workspaces:

- A workspace is *created* once its `after_create` halves have completed, or once step 5 below
  completes where neither half is configured. A directory at the workspace path that is not created
  is *uncreated*: an `after_create` half failed, timed out, or was terminated by a signal, or the
  attempt ended before the halves completed, by an error or by the process ending.
- Symphony records the moment of creation in a *completion record*. The record MUST be held by the
  party holding the workspace (Section 3.1) — on the node, for a remote executor (Section 9.11) — so
  that the record and the directory it describes cannot fail separately. It MUST be held outside the
  workspace and outside anything the sandbox can write (Section 9.6): a record the sandbox could
  write lets an in-sandbox `after_create` half write it and then fail, leaving a directory that
  reads as created.
- The record MUST be written atomically, or be a marker whose existence alone is the signal, so that
  a partly written record never reads as present. Where this section requires an operation on the
  record to be durable, it means the operation survives a crash of the host holding it.
- Removing or discarding a workspace MUST clear its record before removing the directory. A crash
  between the two leaves an uncreated directory, which the next attempt discards; the reverse order
  would leave a record with no directory, which step 3 clears.
- Where the record is held is `Implementation-defined`; an implementation MUST document it. An
  operator who deletes a record causes the workspace to be recreated from scratch.
- How an implementation treats a directory that predates its writing of completion records is
  `Implementation-defined`; an implementation MUST document it. Under step 3 such a directory is
  uncreated and is discarded, and it may hold agent work that was never pushed. The loss does not
  arise after migration, because no agent session starts against an uncreated directory.

Algorithm summary:

1. Sanitize identifier to `workspace_key`.
2. Compute workspace path under workspace root.
3. Ensure the workspace path exists as a directory, and for a VCS-managed repository derive the
   working tree there (Section 9.7):
   - Where the path holds an uncreated directory, it is discarded first: its completion record is
     cleared, then the directory is removed, and no `before_remove` half runs (Section 9.4). The
     path then holds no directory, and the next bullet applies.
   - Where the path holds no directory, any completion record for it is cleared before the
     directory is created, and the clear MUST be durable before the directory is created. A record
     left by a directory removed outside Symphony would otherwise mark the new directory created
     before its `after_create` ran, so that an `after_create` failure leaves a directory that reads
     as created. Issuing the clear first is not enough: a removal and a creation are separate
     operations, which a filesystem need not make durable in the order they ran.
4. Mark `created_now=true` if the directory was created during this call, including after a
   discard; otherwise the workspace is a created one and `created_now=false`.
5. Read the repository's `WORKFLOW.md` from that tree (Section 5.1). It declares the in-sandbox
   halves of this workspace's lifecycle hooks (Sections 5.3.4, 15.4), so the tree is derived before
   the halves run rather than after.
6. If `created_now=true`, run the `after_create` hook halves that are configured: the host-side half
   first, then the in-sandbox half (Section 9.4). A fatal half ends creation here, and no record is
   written.
7. If `created_now=true`, write the completion record. The write MUST be durable before any agent
   session starts against the workspace: a record lost to a crash after the agent had started would
   make the next attempt discard a workspace holding the agent's work.

Notes:

- The rule turns on whether creation completed, never on why it did not. An `after_create` half
  failing, timing out, or being terminated by a signal; an attempt ending for another reason between
  step 3 and step 7; and the process holding the workspace ending mid-creation all leave an
  uncreated directory, and the next attempt's step 3 recovers each the same way. A rule that acted
  when an attempt ended would need a process still running to act, which the last case does not
  leave.
- An uncreated directory is recreated, not resumed. An `after_create` script is written for a new
  directory and is not required to be re-entrant.
- For VCS-managed repositories, workspace creation derives a working tree from the repository's
  shared object store through the VCS engine (Section 9.7) rather than only an empty directory.
- Additional workspace preparation (for example dependency bootstrap, build, or code generation) is
  handled via in-sandbox hooks (Section 5.3.4).

### 9.3 Workspace Population

For VCS-managed repositories, repository population and synchronization are first-class Symphony
behavior (Section 9.7), not an implementation-defined hook concern. For non-VCS workspaces,
implementations MAY still populate or synchronize using hooks (for example `after_create` and/or
`before_run`).

Failure handling:

- Workspace population/synchronization failures return an error for the current attempt.
- If failure happens while creating a brand-new workspace, implementations MAY remove the partially
  prepared directory. Whether or not it is removed, the directory is uncreated, and the next attempt
  discards it and creates it again (Section 9.2); correctness does not depend on the removal.
- Reused workspaces SHOULD NOT be destructively reset on population failure unless that policy is
  explicitly chosen and documented. A reused workspace is a created one; discarding an uncreated
  directory under Section 9.2 is not a reset.

### 9.4 Workspace Hooks

Supported hooks:

- `hooks.workspace.after_create`
- `hooks.workspace.before_run`
- `hooks.workspace.after_run`
- `hooks.workspace.before_remove`

Execution contract:

- A lifecycle point has two halves, one per execution context (Sections 5.3.4, 15.4): the half
  declared in `repo.policy.toml` runs on the host outside the sandbox, and the half declared in
  `WORKFLOW.md` runs inside the run's sandbox. A lifecycle point MAY be defined in one artifact or
  in both; every half that is defined runs, and each bullet below applies to each half
  independently rather than to the lifecycle point as a whole.
- Execute in a local shell context appropriate to the host OS, with the script the first thing the
  shell runs: no startup file is sourced ahead of it, which rules out a login shell. On POSIX
  systems, `sh -c <script>` is a conforming default. `bash -c` sources the file `BASH_ENV` names
  even under `--norc` and `--noprofile`, so an implementation using it MUST ensure that variable
  does not reach the shell.
- The working directory differs by execution context and is stated in Section 15.4: an in-sandbox
  half runs with the workspace directory as `cwd`; a host-side half does not, and receives the
  workspace path as an argument or environment value. Section 15.4 owns the rule and the reason it
  exists.
- Hook timeout uses `hooks.workspace.timeout_ms` (Section 5.3.4), declared in `repo.policy.toml`
  and read from the policy source; default: `60000 ms`. The bound applies to each half, not to the
  pair. One artifact's value governs both halves because the wait is one party's: the executor runs
  both trust levels and waits on each from outside the sandbox (Sections 3.1, 15.4).
- Log hook start, failures, and timeouts, naming the execution context the half ran in.

Note: the shell rule holds for both halves, for reasons that differ by half. In either, a startup
file runs before the script's first line, so the script cannot decline it, while under a shell
that sources none a script opts in with one line — a hook that needs a version manager's toolchain
writes `. "$HOME/.profile"`, or the narrower file it needs, in reviewed text. A login shell does not
reliably deliver that toolchain either: where `/etc/profile` assigns `PATH` rather than extending
it, the path the shell was started with is lost. In-sandbox, a startup file that exports a
location-bearing variable is what Section 9.6 forbids reaching the run. Host-side, Section 9.6 does
not apply; there the reason is that the body is read from the policy branch so that a reviewed
revision decides what runs (Section 15.4), and a per-host file run ahead of it makes one revision
behave differently from host to host.

Order:

- At `after_create` and `before_run`, the host-side half runs first and the in-sandbox half second:
  privileged setup precedes the untrusted preparation that builds on it.
- At `after_run` and `before_remove`, the in-sandbox half runs first and the host-side half second,
  so teardown unwinds setup.

Availability:

- An in-sandbox half runs in the sandbox of the run attempt it belongs to — the sandbox of Section
  9.6, which the executor instantiates (Section 3.1). That sandbox is scoped to the run attempt: it
  exists from workspace provisioning until the attempt ends, and it outlives
  `release(continuation_ref)` (Section 10.7), which frees the agent session's warm resources and not
  the sandbox around them.
  Without that scope the in-sandbox `after_run` half would have nowhere to run, since every
  `after_run` call site follows the release (Section 16.6).
- Where no run context exists, the in-sandbox half is not run and the skip is logged. This is the
  disposition at every workspace-removal path this specification defines: startup terminal workspace
  cleanup (Section 8.6) runs at service start with nothing dispatched, and reconciliation removes a
  workspace only after terminating the worker (Section 16.3). A `before_remove` half declared in
  `WORKFLOW.md` is therefore valid configuration that no removal path defined here runs.
- The host-side half needs no sandbox and runs at every lifecycle point, including both removal
  paths.
- Discarding an uncreated directory (Section 9.2) is not a workspace removal, and no `before_remove`
  half runs on it, in either execution context. A removal path that finds an uncreated directory
  discards it the same way. Teardown unwinds a setup that completed, and running `before_remove`
  against one that did not may undo what never happened or miss what partly did; a host-side
  `after_create` half that must undo its own partial effects does so itself.

Failure semantics:

- `after_create` failure or timeout in either half is fatal to workspace creation. The workspace is
  left uncreated, so the next attempt discards the directory and runs `after_create` again on a
  freshly created one (Section 9.2).
- `before_run` failure or timeout in either half is fatal to the current run attempt.
- `after_run` failure or timeout is logged and ignored, in either half.
- `before_remove` failure or timeout is logged and ignored, in either half.
- A fatal half short-circuits the lifecycle point: where the half that runs first at `after_create`
  or `before_run` fails or times out, the other half does not run. At `after_run` and
  `before_remove`, whose failures are logged and ignored, both halves run.
- A hook whose process was **terminated by a signal** is a failed hook, whatever its exit status.
  This is the narrower form of the rule Section 10.7 states for a turn: a shell script carries no
  event vocabulary, so there is no terminal signal to require, and what is checkable instead is the
  wait status. Without it a hook killed by the sandbox, the OOM killer, or an operator is a passed
  hook, and an `after_create` that never ran to completion is fatal to nothing.

### 9.5 Safety Invariants

This is the most important portability constraint.

Invariant 1: Run the coding agent only in the per-issue workspace path.

- Before launching the coding-agent subprocess, validate:
  - `cwd == workspace_path`

Invariant 2: Workspace path MUST stay inside workspace root.

- Normalize both paths to absolute.
- Require `workspace_path` to have `workspace_root` as a prefix directory.
- Reject any path outside the workspace root.

Invariant 3: Workspace key is sanitized.

- Only `[A-Za-z0-9._-]` allowed in workspace directory names.
- Operate on the identifier's UTF-8 encoding: replace every byte not in `[A-Za-z0-9._-]` with `_`, so
  a non-ASCII code point yields one `_` per UTF-8 byte. The identifier is not normalized first; the
  invariant is a safe directory name, not a reversible one.
- Only the issue component is sanitized. The repository component is a `Repository Key` (Section
  4.2), already restricted to the same character set where it is configured and refused there if it
  is not (Section 6.3) — because the workspace path is where that value is read back from after a
  restart (Section 4.1.8), and a lossy derivation would make the read-back name a different
  repository.

### 9.6 Agent Sandbox and Execution Isolation

Each coding-agent run MUST be runnable inside a sandbox that isolates the agent from the host and
from Symphony's credentials. The sandbox profile is configurable; a strict containment profile is
the assumed default.

The requirement is fail-closed: where the sandbox, the per-run broker socket, or the
secret-isolation boundary cannot be instantiated, the run is refused rather than started without
it. That failure is
classified `agent_session_failures` where the run was to execute on the orchestrator's own host and
`executor_bring_up_failures` where it was to execute on a node, and each class's recovery is its own
(Sections 14.1, 14.2, 9.11). The two differ in what a deployment can do next, not in whether the run
proceeds.

Sandbox profile:

- The reference baseline is `jai` (https://jai.scs.stanford.edu) in its `Strict` mode on Linux — a
  containment tool for AI agents — with an equivalent local mechanism on other platforms. The
  selected profile is `Implementation-defined` and MUST be documented in the Conformance Statement
  (Section 19).
- `jai` describes itself as a casual sandbox that reduces rather than eliminates risk, so
  deployments needing stronger isolation SHOULD layer additional controls (container, VM, or network
  policy).

Privileged channel:

- The per-run broker socket (Section 10.8) is the only privileged channel into the sandbox. It is
  mounted into the sandbox and bound to exactly one run, so the broker attributes every request to
  that run's repository, issue, and work branch.
- No credentials are present inside the sandbox. Every secret-bearing environment variable MUST be
  scrubbed before the sandbox starts (Section 15.3).

Constructed environment:

- The agent's environment is **composed** from what the run needs, not inherited wholesale from the
  orchestrator's process. Variables the deployment intends are passed explicitly.
- A variable naming a **location outside the run's own workspace** — a build output directory, a
  cache root, a toolchain or interpreter path, a temporary directory — MUST NOT reach the run unless
  the deployment named it deliberately. The prohibition is stated over what a variable *names*
  rather than over a list of variable names, because such a list is per-ecosystem and would be
  incomplete before it was written.
- Where a run needs such a location, it resolves inside the run's workspace (Section 9.1), so two
  concurrent runs cannot name the same one.
- Where the agent command is resolved **by name** rather than by absolute path, the composed set
  MUST include the search path that resolves it. The launch contract runs the command through a
  non-login shell (Section 10.1), so nothing outside the composed set supplies one; a deployment
  whose agent lives behind a version manager or a per-user prefix names that directory here. This is
  the same deliberate naming the bullets above require of every other location-bearing variable,
  applied to the one the launch itself depends on.
- The composed set is `Implementation-defined` and MUST be documented in the Conformance Statement
  (Section 19), the disposition the sandbox profile and the egress policy already have. This
  specification cannot enumerate every ecosystem's variables; what it fixes is that a deployment can
  say what its agents get.

Important nuance: an inherited build-output or interpreter path is **not** a containment failure, and
a stronger sandbox profile does not address it. The variable was legitimately inherited, the location
it names legitimately reachable, and the agent legitimately used it — every component behaved as
configured, and the outcome was a session acting on a sibling's configuration. What this clause fixes
is how the environment is constructed, not how strongly the sandbox contains. Nor is it specific to
concurrency: a single-session deployment with an inherited build-output directory writes somewhere it
did not intend too, and only lacks a sibling for the mistake to collide with.

Working tree:

- The per-issue working tree is a host directory bind-mounted into the sandbox. The agent edits and
  runs local git there; Symphony performs credentialed git (fetch, push) on the host against the
  same directory, with the pushed ref pinned by Symphony. The agent can read repository git state
  but cannot authenticate to a remote or change which ref Symphony pushes.

Network egress:

- Egress policy is configurable. Under the strict default, egress is denied except for an
  operator-maintained allowlist (for example the agent's model API and package registries) plus the
  broker socket. Implementations MUST document the effective egress policy.

### 9.7 Repository Provisioning and the VCS Engine

Symphony owns all interaction with the version-control remote and realizes every part of it through
the **VCS engine contract** (Section 3.4, `VCSX-CONTRACT.md`), in two roles:

- **Repository provisioning** — obtaining the repository where it is absent, refreshing it where
  it is present, and deriving the working tree a run acts in (below) — is the engine's `provision`
  operation. Symphony decides when it runs and classifies its typed result; the engine performs it.
- The per-issue git and forge **operations** the broker exposes — commit, push, back-merge, pull
  request, merge (Sections 9.8–9.10) — are realized through the same contract. The engine's
  plugin layer provides the code-host backends (`github`, `forgejo`, and others); there are no
  parallel Symphony VCS/forge adapters for those operations or for provisioning. The engine runs
  in the executor's credentialed context (Sections 10.8, 15.3), so the agent never holds VCS or
  Forge credentials.

Repository provisioning:

- Symphony keeps one fetched copy of each repository on the host — its object store — and each
  issue's working tree is derived from that copy and shares it, created under the workspace root and
  bind-mounted into the sandbox (Section 9.6). Sharing keeps provisioning fast and disk-efficient as
  the number of repositories and concurrent issues grows.
- How that sharing is realized belongs to the engine's backend; this specification names the
  relationship and presumes no storage model. A backend that cannot share storage across working
  trees declares so in its capability descriptor, so the condition is reported when the
  invocation is validated rather than at first use (`VCSX-CONTRACT.md`).
- Provisioning runs host-side under the operator's `vcs.git_credential`, which the agent never sees,
  and is never performed by the agent: the broker exposes no provisioning verb (Section 9.9). Local
  VCS operations inside the working tree remain available to the agent.

What a provisioned workspace contains:

- A tool the workspace depends on MUST be usable from a workspace Symphony provisioned, with no step
  the agent has to take first. The guarantee is stated over what the workspace **contains** rather
  than over clone depth, submodule recursion, or how a store is shared — all of which are the
  engine's determinations and vary by backend and checkout mode (`VCSX-CONTRACT.md`). It is
  checkable the way a repository author would check it: provision a workspace from scratch, run the
  tool.
- It follows that a tool distributed as a **submodule** does not satisfy the guarantee. Whether
  provisioning populates one is the engine's determination rather than something a repository can
  rely on, so a workspace-dependency tool arrives empty exactly when the engine's acquisition did
  not fetch it. A deployment needing such a tool distributes it as a pinned release the workspace
  resolves, or vendors it into the tree.
- Symphony owns the part the engine cannot state, because it is the party that starts the agent: an
  implementation MUST NOT start an agent session against a workspace whose working-tree derivation
  has not completed. Provisioning has two halves (Section 16.5) — maintaining the store, and
  deriving the tree — and a repository's own tools are present only after the second.

Degradation when the host cannot store more:

- A provisioning run the host's storage cannot complete — a full filesystem, an exhausted quota — is
  a `repository_provisioning_failures` condition and takes that class's existing disposition
  (Sections 14.1, 14.2): repo-scoped, new dispatches for the repository skipped, the service kept
  alive, retried on a later tick. It introduces no class and no disposition of its own.
- A partially written store or working tree MUST NOT be presented as a usable one. This is the case
  Section 9.3's allowance to remove a partially prepared workspace exists for, and the one where a
  directory exists, looks plausible, and is not what the next step expects.
- The retry is that class's repo-scoped one and MUST NOT be converted into a per-worker backoff
  (Section 14.2): a filesystem that is full is not a condition one issue's retry clears.
- The reference algorithm is `ensure_object_store` (Section 16.5); it invokes the engine once per
  repository ahead of `provision_for_issue`. A provisioning failure is classified from the engine's
  typed result as `repository_provisioning_failures` (Section 14.1) and recovered per Section 14.2.

Configuration:

- Operator policy config (`vcs` object, per managed repository — Sections 5.3, 8.7). Written under
  a `repository` entry as `repository.<name>.vcs`, with the orchestrator-level `vcs` supplying what
  an entry does not carry (Section 5.3.7):
  - `forge` (string) — the code host the repository is published on (`github`, `forgejo`, and
    others). The operator names it, not the repository: it is read before the repository exists, so
    it cannot be configured inside it (Section 5).
  - `git_access` / `forge_access` (objects) — where the version-control operations reach the
    remote, and where the forge operations reach the code host.
  - `forge_parameters` (object) — OPTIONAL per-backend extension bag, carried to the selected
    backend uninterpreted.
  - `git_credential` (string) — the credential presented at `git_access`. Resolved through the
    secret-provider interface (Section 15.3).
  - `forge_credential` (string) — the credential presented at `forge_access`. Resolved through the
    secret-provider interface (Section 15.3).
    - Default: `git_credential`.
  - `remote` (string) — the remote the repository is provisioned from, and the one the operations
    that touch a remote act against.
  - `policy_source` (string) — `policy_branch` | `target_branch`, naming where host-side Way of
    Working is read from.
    - Default: `policy_branch`.
    - `target_branch` reads it from the pull-request target itself, so no separate branch is
      needed. What that gives up is stated in Section 15.4; it is an operator's choice to make
      knowingly, not a convenience. The target is then REQUIRED from the issue or from
      `vcs.base_branch`, since it is what says where the Way of Working is read from and
      `repo.policy.toml` cannot supply it (below).
    - An implementation MAY decline `target_branch` (Section 15.4). A value the implementation does
      not support, including one outside the two, is refused at dispatch preflight rather than read
      as the default (Section 6.3).
  - `policy_branch` (string) — the branch `repo.policy.toml`'s host-side-executed parts are read
    from (Section 15.4). REQUIRED under `policy_source = "policy_branch"`, and it has no default
    there, because every default that resolves to the pull-request target would make the trust root
    a branch Symphony merges into. It is neither required nor consulted under `target_branch`. It
    MUST NOT be the target of a pull request Symphony creates or merges (Section 9.10), and MUST be
    a branch the agent cannot write to by any route (Section 15.4).
    - It resolves to the copy the configured `remote` holds, never to a local branch of the same
      name. A checkout MAY carry both, and for the trust root the difference is which host-side
      hooks run: a local copy is writable by whoever controls the checkout, which for a checkout
      Symphony did not create is not the operator (`VCSX-CONTRACT.md`).
    - A configuration in which it equals the resolved pull-request target is refused before any
      operation runs, so a deployment never discovers the conflict after a work branch has been
      published. It is also never a permitted target for a per-issue source, whatever
      `vcs.base_branch_allowed` lists (below).
  - `base_branch` (string) — the default pull-request target and back-merge source for the
    repository. The middle of three sources (below).
    - Default: unset — the repository's `repo.policy.toml` supplies one, or the invocation does.
  - `base_branch_allowed` (list of strings) — OPTIONAL bound on the targets a per-issue source may
    name, as branch names or patterns. An issue naming a target outside it is refused
    (`VCSX-CONTRACT.md`).
    - Default: unset — a per-issue target is otherwise unbounded.
    - A configured empty list permits no per-issue target, and is distinct from the key being unset.
      Read as unset, a bound whose last entry was removed would admit every target.
    - Each entry is a glob in the syntax of a gitignore pattern, matched against the whole branch
      name as `VCSX-SPEC.md` Section 8.1 defines for the engine's bound. Symphony applies the same
      match when it refuses a per-issue target, so the orchestrator and the engine refuse the same
      targets: `main` does not admit `release/main`, `release/*` does not admit
      `release/1.2/hotfix`, and an entry with no metacharacter admits exactly its own spelling.
    - An entry beginning with an unescaped `!`, or one that is not a well-formed pattern, is a
      configuration error (Section 6.3). A gitignore negation has no meaning in an allow-list, and
      read as a literal entry it would leave unapplied the exclusion it was written for.
    - `vcs.policy_branch` is excluded whatever this lists and whether or not it is configured. A
      bound an operator must remember to set is a guarantee that fails by omission, and this one is
      the specification's rather than the operator's.
  - `local_vcs` (string) — the VCS backend the engine loads, and the checkout mode for a checkout it
    creates. REQUIRED. For a checkout the engine did not create, the backend detects the *mode*
    instead and this value names only which backend detects it (`VCSX-CONTRACT.md`).
  - the store and working-tree locations — supplied per invocation rather than configured: the store
    path is `object_store_path(repo)` (Section 16.5) and the tree path is the per-issue workspace
    (Section 9.1). Symphony names both because it owns the host layout, and the engine materializes
    what they name (`VCSX-CONTRACT.md`).
  - `author` / `actor` (objects) — identity mapping for commits and for the push/PR actor (Section
    9.8).
- Repository Way of Working (`repo.policy.toml`, Section 5.6):
  - the base branch — the repository's own contribution to the pull-request target, and the lowest
    of the three sources below.
  - `scope.branch_pattern` — the deterministic work-branch name pattern (Section 9.8). Default:
    `symphony/<identifier>`.

The **pull-request target** — the branch pull requests target and back-merges pull from — resolves
from three sources, most specific first:

1. the issue, where the deployment supplies a per-issue target (below);
2. `vcs.base_branch`, the operator's default for the repository;
3. the base branch in `repo.policy.toml`, which the repository states for itself.

Under `vcs.policy_source = "target_branch"` the third source does not apply, and a target from one
of the first two is REQUIRED. That mode reads host-side Way of Working from the target itself, so
the target is what says which revision `repo.policy.toml` is read from, and a branch named inside
that file cannot select the revision the file is read from (`VCSX-SPEC.md`, Sections 6.4, 8.1). An
issue dispatched under that mode with no per-issue target and no `vcs.base_branch` is an engine
usage/configuration failure rather than a run that picks a default (Section 14.2).

A deployment MAY let an issue name its target. Which carrier does so — a label the operator maps, a
tracker field, or something tracker-specific — is `Implementation-defined` and MUST be documented,
as the `branch_name` hint's treatment is (Section 9.8). Where `vcs.base_branch_allowed` is
configured, a per-issue target outside it is refused before the run starts and no work branch is
created for the issue. A per-issue target naming `vcs.policy_branch` is refused the same way whether
or not that bound is configured.

Where an issue is refused for either reason, Symphony:

- MUST log the event, on every occurrence. The log is the only part that depends on nothing an
  adapter may decline, so it is where the requirement sits.
- SHOULD comment on the issue where the tracker adapter supports `add_comment` (Section 11.7),
  naming the target it refused and why. The comment is written once per (issue, target) rather than
  once per evaluation: the daemon re-evaluates every candidate each `polling.interval_ms` (Section
  8.2), so an unbounded write here would repeat indefinitely on a ticket nobody has changed. A
  comment whose outcome could not be determined counts as written (Section 11.8), and the
  (issue, target) record is runtime state with a documented recovery class (Section 14.3).

The issue is not dispatched and no work branch is created. Correcting the issue's target makes it
dispatchable again with no other action, which is why the refusal changes nothing else about it:
Symphony does not transition a refused issue. It stays a candidate and is filtered on each
evaluation, as an ineligible candidate is (Section 8.2). A transition would take it out of
`active_states`, so correcting the target would no longer be enough, and under
`vcs.policy_source = "target_branch"` the transition would be read from the `repo.policy.toml` of
the very target that was refused.

Important boundary: the pull-request target is not the policy branch and carries none of its trust
weight (Section 15.4). A target reaches the working tree — through the back-merge — and therefore
reaches the in-sandbox parts, which run without credentials and without host access; it never
selects the revision host-side hooks are read from. That is why the target is configurable from
three sources including an issue, while the policy branch is the operator's alone.

Where no source supplies a target, the operations that need one are refused before the run does
anything (`VCSX-CONTRACT.md`); the operations that do not need one — commit, push, provisioning —
are unaffected.

### 9.8 Git Automation and Work Branch

Division of labor:

- The agent uses local git in the worktree, including `git commit`, and resolves conflicts. Symphony
  performs every operation that touches the remote — provisioning, back-merge, push, and the
  pull-request and review operations — and realizes each of them through the VCS engine
  (Sections 9.7, 9.10). Symphony decides when an operation runs and classifies its typed result; it
  holds no VCS or forge adapter of its own.
- The agent's high-value contributions are commit and pull-request *messages* and *conflict
  resolution*; Symphony automates the surrounding git mechanics.

Work branch:

- The work branch is derived deterministically from issue identity using `scope.branch_pattern`
  (`repo.policy.toml`, Section 5.6; Default: `symphony/<identifier>`). It does not depend on agent
  input; a tracker-provided `branch_name` is at most a hint.
- Because the branch is fixed and Symphony-derived, the broker can enforce "push only to the work
  branch" (Section 10.8).

Commit message:

- The commit message is authored by the agent in-sandbox, with conventions conveyed by the prompt,
  and validated by the repository's `before:commit` gate / `scan-content` (Section 9.12). Its content
  is the agent's; the commit author/committer *identity* is configuration (`vcs.author`), distinct
  from content. A mechanical merge commit uses the engine's default message.

Push:

- The agent commits locally and requests a push through the broker. Symphony pushes the work branch
  from the host through the engine, with the refspec pinned to the work branch; it does not push
  agent-specified refs.

Back-merge and conflict handoff:

- At the start of a run, Symphony attempts to bring the work branch up to date with the resolved
  pull-request target (Section 9.7). If the update applies cleanly it is taken; if it would
  conflict, it is postponed so the agent is not interrupted up front. Any other result ends the
  attempt before the agent starts (Section 16.6): the agent is not started against a work branch
  the run could not bring up to date.
- Where an open pull request for the work branch targets a base other than the resolved target —
  the issue's target corrected after the pull request was opened (Section 9.7), or the pull request
  retargeted on the forge — the engine's back-merge refuses before it touches the work branch
  (`integrate:base_mismatch`; `VCSX-SPEC.md` Section 4.1), and Symphony parks the issue rather than
  starting the agent (Sections 9.10, 14.2). The check has to precede the back-merge: once the new
  target's history is merged in, every later push carries it onto a pull request for the old one,
  and no refusal afterwards takes it out. It is the engine's check rather than Symphony's, against
  the base the engine resolved, so Symphony passes no expected base.
- Conflict resolution is required only when a push is rejected as non-fast-forward. The engine's
  back-merge then stages the merge in the worktree; Symphony hands the conflicted tree to the agent
  (via continuation guidance) to resolve, and dispatches the completing operation once the agent
  signals done.

Identity:

- The commit author/committer and the push/pull-request actor are configurable per repository
  (`vcs.author`, `vcs.actor`). Where branch protection requires review, the actor SHOULD be distinct
  from the approver so a pull request cannot be self-approved.
- `vcs.author` attributes every commit Symphony's automation writes, the mechanical merge commit of
  a back-merge included; the engine attributes no commit to an identity derived from the host it
  runs on (`VCSX-SPEC.md` Section 10.1). Attribution therefore does not vary with the machine a run
  lands on.

### 9.9 Broker Git Verbs

- The broker exposes a fixed neutral core of git verbs over the per-run socket (Section 10.8): for
  example `push` and `back-merge`. These are realized through the VCS engine (Section 9.7), whose
  plugin layer keeps them identical across code hosts (`github`, `forgejo`, …). Pull-request and
  review verbs are forge operations (Section 9.10). Policy MAY extend this set. Repository
  provisioning is not among the verbs and MUST NOT be added to them: it runs host-side before the
  agent session and is not reachable from the sandbox (Sections 9.6, 9.7).
- Each verb returns a structured result with a stable reason code on failure (for example
  `non_fast_forward`, `scope_denied`). Ordinary failures are returned to the agent to adapt to;
  `scope_denied` fails the run (Section 10.8).

### 9.10 Forge Operations, Pull Requests, and Review Writes

Symphony performs pull-request and code-review operations through the VCS engine's forge plugin — the
code host's collaboration layer above the git remote — for the code host the operator selects
(`vcs.forge`: `github`, `forgejo`, and others; Section 9.7), reaching it at `vcs.forge_access` under
`vcs.forge_credential`; the agent never holds forge credentials.

Pull requests:

- Symphony maintains one pull request per issue. It is created on first push and updated (new
  commits, refreshed title/body) on later runs, and reused across retries and continuations. The
  title and body are composed (below); the base is the resolved pull-request target (Section 9.7)
  and the head is the work branch. Symphony MUST NOT create or merge a pull request whose base is
  the policy branch (`vcs.policy_branch`), so no work the service lands can reach the revision its
  host-side Way of Working is read from (Section 15.4). The guarantee is enforced ahead of the
  operation rather than at it: a configuration whose policy branch equals the resolved target is
  refused before anything runs, and a per-issue target naming it is refused before the run starts
  (Section 9.7). Reaching `create_pr` with such a base is therefore unreachable rather than merely
  forbidden.
Pull-request identity under concurrency:

- Symphony resolves the pull request for an issue to the forge's own pull-request identity and
  carries **that identity** — not the work branch — into every subsequent mutating operation for the
  run. A branch name is a lookup key rather than the identity of the thing being written, and what
  it resolves to depends on the forge's state at the moment of the lookup rather than on anything
  the run established.
- Immediately before a mutating forge write, Symphony re-reads that identity and checks it against
  what the run established: the pull request still exists, still carries this run's work branch as
  its head, and still targets the resolved base. A mismatch MUST refuse the write.
- A refusal is not retried. It means a second writer is acting on the same pull request, so the
  repair is an operator's: a retry re-reads a state that writer is still changing, and the second
  attempt is as likely to overwrite as the first. The refusal is surfaced through the broker's forge
  verbs with a stable reason code (below) and does not enter the Section 8.4 backoff.
- The engine applies the base clause itself on every operation that writes for the pull request:
  `integrate`, `push` and `create_pr` each refuse an open pull request targeting a base other than
  the one resolved, as `base_mismatch` (`VCSX-SPEC.md` Sections 4.1, 4.3). Symphony surfaces each
  as `pr_identity_mismatch` and parks the issue (Section 14.2). Where the refusal answers a brokered
  verb — `push` or `back-merge` (Section 9.9), or `pr` — the verb's result carries
  `pr_identity_mismatch` as its reason code, not the engine's `base_mismatch` token, so the agent
  meets one spelling for the mismatch whichever check found it. A pull-request state the engine
  could not determine is not a base that matched: `integrate` and `push` then write nothing and
  report `failed`.

Important nuance: "immediately before" bounds the pair — the re-read and the write are the closest
the forge's interface allows, with no intervening Symphony operation — and **narrows** the window
rather than closing it. Symphony cannot make the pair atomic; what the rule converts is a silent
overwrite into a detected refusal wherever the competing write lands outside the pair. A forge
offering a conditional update closes the window entirely, and a forge plugin whose code host has one
SHOULD use it, which is the shape the conditional merge already takes through `expected_head`
(Section 9.7, `VCSX-CONTRACT.md`).

The concurrency this guards against is not only Symphony's own. Concurrency Control (Section 8.3)
keeps two of Symphony's workers off one issue; it does not bound a second deployment against the
same repository, a developer's interactive engine invocation, or a skill-driven agent invoking the
engine directly. Nor is concurrency required: a pull request closed by a human between two runs, or
retargeted to a different base, is the same mismatch, and the rule refuses that write too. What
concurrency supplies is the most visible way to reproduce the failure — and its consequence outlives
the run, because a squash subject is derived from the pull-request title verbatim (below), so a title
another writer replaced is what enters history at the merge.

Note: a base mismatch needs no second writer. A per-issue target corrected after the pull request
was opened (Section 9.7) produces one with nobody else acting, and it does not clear by itself,
because the work branch carries the old target's history. There are two repairs, and both are an
operator's:

- Restore the issue's earlier target. The next run continues against the pull request it opened.
- Move the work to the new target by hand: rebuild the work branch on it and retarget the pull
  request to it. The base then matches, and the branch carries only the new target's history.

Closing the pull request is not a repair on its own. The pull request is looked up by the work
branch, and the work branch is derived from the issue (Section 9.8), so the next run finds the
closed one and `push` refuses over it (`push:pr_closed`).

- Issue link: when the tracker is the same platform as the forge, the forge establishes the
  pull-request-to-issue link natively (for example a reference in the pull-request body). When the
  tracker is a separate system (for example Linear), the pull-request reference is written onto the
  tracker item through the tracker's `link_pull_request` (Section 11.1); a same-platform tracker
  adapter MAY declare `link_pull_request` unsupported (Section 11.7), because the link is
  forge-native.

Message composition:

- The pull-request title and body are content composed from agent-supplied prose and/or durable
  inputs. The default body is auto-composed from the ticket (title and link) and the closed task
  list (Section 8.10), which Symphony supplies, and the commit subjects, which the engine reads from
  the work branch itself (`VCSX-SPEC.md` Section 10.2); agent-supplied prose, when present,
  overrides (replaces) it. The title is scanned strictly; the body is scanned with the tracker-key
  relaxation the code host's integration needs.
- The agent supplies pull-request text across the sandbox boundary through a credential-free content
  seam on the broker CLI (Section 10.8); it never holds forge credentials to do so. Text is the
  whole of what it supplies for a pull request: the base is the resolved target (Section 9.7) and
  the head is the work branch, both Symphony's, and the `pr` verb carries neither (Section 10.8).

Squash message:

- When a repository squash-merges, the squash subject and body are mechanically derived from the pull
  request by a repository-owned `pr_to_squash` transform at the `before:merge` position (Section
  9.12): title verbatim, body laundered (for example stripping tracker keys) so history is stricter
  than the live pull-request surface. `land` runs this transform; it never authors a message.

Awaiting required checks:

- A `merge` that reports `checks_pending` has exited without merging. Symphony responds by
  dispatching the engine's `await_checks` operation with the bounds it supplies — `vcs.await_*`
  (Section 6.4) — and does **not** write a poll loop of its own. The engine's operation is already
  bounded, already reads conditionally where the forge supports it, and already stops on a budget
  floor (Section 9.7, `VCSX-CONTRACT.md`); a second loop around it would be two bounds with no
  defined relationship, and the one that fired first would decide behavior no one specified.
- The operation's five outcomes are disposed of as follows. `await_checks:ok` continues the flow.
  `await_checks:no_checks` continues it too, the forge reporting no required checks for the pull
  request and such a pull request being mergeable. `await_checks:checks_failed` is returned to the
  agent as an ordinary failure of the `request-merge` that met it (Section 10.8), with the reason
  code that verb returns for `merge:checks_failed`, so the agent meets one spelling for checks that
  completed and did not pass whichever operation found them; the run continues.
  `await_checks:still_pending` and `await_checks:budget_floor` **park** the issue (Sections 11.6,
  14.2).
- `checks_failed` is returned rather than failing the run attempt because a retry does not change
  it. The checks ran against the pull request's head, and only a pushed commit changes that head, so
  a retry re-reads the same failed checks. The one party that can push the commit is the agent a
  failure would release, and the retry's prompt carries `attempt` and not the reason (Section 5.4).
  Returning it is what Section 10.8 does with every ordinary failure and what `merge` already does
  for the same condition (`VCSX-SPEC.md` Section 4.3). An agent that cannot repair the checks ends
  its turn, or under the task model asks for help (`need-help`, Section 8.10), as it does for any
  other failure it cannot resolve.
- `no_checks` continues rather than parking because Symphony holds no opinion about whether a
  repository ought to require checks; that is the repository's Way of Working, expressed in
  `repo.policy.toml` by binding the reason (Section 9.12), and a deployment that wants an ungated
  merge surfaced binds it there. Parking every merge in every repository that runs no checks would
  make the ordinary case the one that needs an operator.
- Parking is the disposition rather than retry or failure, and the reasoning is worth stating.
  Retrying is wrong because Section 8.4's backoff schedule exists for transient failures and a check
  run that is still running is not failing — a retry re-enters a wait that exhausts the same bound
  again while holding a worker slot each time. Failing is wrong because nothing failed. An operator
  bound that was reached is the condition `token_budget_exceeded` is already parked for (Section
  8.8), and this is the same shape. `budget_floor` parks for an additional reason: the work is fine
  and the budget is not, so waking it on a schedule would spend the budget the floor was protecting.
- No `checks:*` trigger vocabulary is defined. The engine's outcomes are `<op>:<reason>` results, so
  the action-policy machine (Section 9.12) already routes them through the same matching and
  `#class` fallback it applies to every other operation result, and a repository binds
  `await_checks:*` as it binds `merge:*`.

Important nuance: a successful `await_checks` is **not** authority to merge. It reports that the
required checks passed for the head **it** read, and awaiting and merging are two operations with a
gap between them — a push into that gap is exactly the condition `merge:head_moved` names. The merge
still conditions on the head it reads itself (Section 9.7) and still re-verifies the pull-request
identity (above). Treating an await's success as a token that licenses an unconditioned merge would
undo that guarantee by way of a feature added to serve it.

Review writes (OPTIONAL):

- The engine's forge plugin MAY support code-review writes — posting a review comment, replying to a
  review thread, and resolving a review thread — so a review or overseer workflow can record findings
  on the pull request. They are OPTIONAL and capability-gated.

Forge verbs:

- The broker exposes forge verbs over the per-run socket (Section 10.8), realized through the VCS
  engine (Section 9.7): `pr` (create/update), `request-merge`, and, where supported, the review
  writes above. Each verb returns a structured result with a stable reason code on failure (for
  example `pr_conflict`, `scope_denied`, `pr_identity_mismatch`).
- `pr_identity_mismatch` is the refusal above: the pull request the run established is no longer the
  one the re-read found, or the engine refused the write on the base clause. It is distinct from
  `pr_conflict`, which names a pull request that could not be created or updated cleanly — one is a
  write that could not be applied, the other a write that would have been applied to the wrong
  thing.

Capability descriptor:

- Like the agent (Section 10.9) and tracker (Section 11.7) adapters, the engine's forge plugin
  advertises a static capability descriptor (data, not a runtime call) declaring which forge writes
  it supports. Pull-request create/update is REQUIRED of every forge plugin; review-thread writes are
  OPTIONAL.

### 9.11 Node-Scheduler Adapter (OPTIONAL)

An OPTIONAL extension of `Daemon Conformance` that lets the executor (Section 3.1) run on a remote
node instead of in the orchestrator's process. Symphony connects to an external *node-scheduler*
that owns node lifetimes — provisioning and reaping nodes, deploying the executor software,
bootstrapping the mutual-auth trust material (Section 15.3), and everything cloud-shaped: vendor
APIs, the instance-variant catalog and
its selection logic, pooling, autoscaling, billing, and teardown timing. Those are the scheduler's and
are `Implementation-defined`; Symphony treats a node as opaque. The adapter is a sibling of the tracker
(Section 11.7), VCS (Section 9.7), and forge (Section 9.10) adapters, selected by `compute.kind`,
which defaults to `local` (the in-process executor, with no scheduler). An implementation that does not
ship this extension behaves exactly as the core specification.

Adapter operations:

- `request_node(selection, bound)` — request a node for a run. `selection` carries inputs Symphony
  already computes: the repository identity (Section 8.7), the issue's normalized labels (Section
  11.3), the resolved `agent`/effort (Section 10.9), and a sharing key and hint (below). `bound` is
  the wall-clock ceiling the orchestrator sets and the remote executor enforces, reporting a timeout
  outcome if it is exceeded.
- `node_ready(endpoint, trust_material)` — return a dialable endpoint for the executor plus the
  bootstrap material the orchestrator uses to mutually authenticate the secret channel (Section 15.3).
- `lookup_by_run_id(run_id) -> endpoint` — return the current endpoint for an in-flight run, so the
  orchestrator can reattach after a moved node or a restart (Sections 10, 14.4).
- `signal_done(run_id)` — report that a run has finished. The scheduler decides whether the node is
  kept warm, reused, or destroyed, and reaps idle or orphaned nodes; teardown timing is the
  scheduler's, not Symphony's.

The adapter advertises a static capability descriptor (data, not a runtime call), like the agent
(Section 10.9), tracker (Section 11.7), and forge (Section 9.10) adapters, declaring at least whether
it is `local` or `remote`, which `sharing` modes it supports, and what `signal_done` requests.

Boundary travel (REQUIRED for `remote`):

- A remote executor MUST instantiate the same secret-isolation boundary the in-process executor
  provides: the sandbox (Section 9.6), the per-run broker socket (Section 10.8), and a
  credential-less agent (Section 15.3). The shared object store is provisioned on the node's own
  context using the directly delivered credentials (`ensure_object_store`, Section 16.5), fresh per
  executor process. If the boundary cannot be instantiated, bring-up fails closed (`Executor Bring-up
  Failures`, Section 14.1); the run MUST NOT proceed credential-exposed.

Acquisition and lifecycle:

- Acquiring a node is asynchronous: while a node is requested and the executor is brought up, the
  issue is in the `Provisioning` orchestration state (Section 7.1). It holds a dispatch slot because
  the entry `dispatch_issue` wrote into the `running` map exists from dispatch onward and
  `Provisioning` is a phase of it (Sections 7.1, 8.3, 16.4) — no second counter is involved — and it
  is not yet `Running`, so a slow acquire does not block the poll tick.
- `signal_done` is emitted when a run completes and when reconciliation stops a run — for a terminal
  or non-active issue, or because one of the run's standing conditions no longer holds (Sections
  8.2, 8.5, 8.6, 8.7). A stop that does not signal leaks the node. Reclaiming a leaked node is the
  scheduler's responsibility; Symphony only signals.

Sharing:

- `compute.sharing_key` (a template over inputs Symphony already has; Default: `repository`) and
  `compute.sharing` (`exclusive` or `shared`; Default: `exclusive`) are passed on `request_node`. The
  scheduler maps sessions to instances by packing executor processes; each executor is independently
  isolated — its own sandbox, broker, and secrets over its own mutual-auth channel — so packing does
  not weaken isolation. Symphony stays placement-opaque (Section 8.3).

Configuration:

- The extension owns its configuration under the `compute.*` namespace (Section 6.4), in the operator
  policy config. `compute.kind` defaults to `local`; the variant maps (`compute.variant_by_label`,
  `compute.variant_by_repo`) are passed through to the scheduler and not interpreted by Symphony. Core
  conformance does not require these fields. Provider-specific configuration — vendor credentials, the
  variant catalog, pool sizing, billing — lives with the provider and is `Implementation-defined`.

### 9.12 The Action-Policy Machine

The repository's Way of Working is a single `(trigger) → (action)` machine defined in
`repo.policy.toml` (Section 5.6) and run by the VCS engine's policy-graph executor (Section 3.4). It
subsumes three previously separate shapes: the workflow transition graph (Section 11.6), positional
lifecycle hooks, and ad-hoc VCS-outcome handling. This specification names the machine's vocabulary
and defers its schema to the engine contract (`VCSX-CONTRACT.md`).

Triggers:

- Lifecycle positions around an engine operation: `before:commit`, `before:push`, `before:create_pr`,
  `before:merge`.
- Typed operation results of the form `<op>:<reason>` (for example `push:ok`,
  `push:non_fast_forward`, `integrate:merge_conflicts`), where the operations are `commit`,
  `integrate` (back-merge), `push`, `pull`, `create_pr`, `merge`, `await_checks`, `status`, and
  `diff`. `provision` and `load_policy` raise no `<op>:<reason>` trigger: the edges that would route
  either are in the document those operations exist to obtain, so a gate on one would be present on
  an invocation that refreshed a checkout and absent on the one that created it. Symphony dispatches
  both and classifies their results itself (Sections 9.7, 14.1).

There is no third kind. An event Symphony observes — an agent milestone, or every implementation
task closing under the task model — selects a tracker transition (Section 11.6) or the entry point
the `[driver]` wiring names (Section 8.10); it does not enter the engine's executor, whose triggers
are the two kinds above, both produced by the engine itself.

Actions:

- `run_op` (run an engine operation), `run` (run a repository hook), `escalate` (raise a need bound
  per front-end, below), `create_task`, `set_state`, `notify`, `park`, and `fail`.

Matching and the `#class` fallback:

- Every reason token carries a proto outcome **class** — one of `done`, `needs_caller`, `error` —
  which is part of the public contract because configurations branch on it.
- Matching is most-specific-wins over a fallback ladder, so a configuration need not enumerate every
  reason and can survive new ones: `op:reason` → `op:#class` → `#class` → a built-in default (for
  example `push:non_fast_forward` → `push:#needs_caller` → `#needs_caller` → default).

Unmatched policy:

- An unmatched **lifecycle position** is a benign no-op: nothing runs at the position and the
  operation proceeds.
- An unmatched **operation outcome** MUST be fail-safe: it is parked or failed with its proto reason
  surfaced, never silently dropped, because a dropped operation outcome would strand a run.

Hooks are edges:

- A repository hook is an action (`run`) on a lifecycle-position or result trigger; there is no
  separate hook axis. The lifecycle positions map the earlier positional hook names as `before_commit`
  → `before:commit`, `before_push` → `before:push`, `after_push` → `push:ok`, and `before_pull_request`
  → `before:create_pr`.

Abstract `escalate`:

- `escalate` names a need whose resolver the front-end binds: under the autonomous daemon it becomes
  an agent-assigned task (Section 8.10); under interactive `ship`/`land` it returns a typed result to
  the human. This is what lets one `repo.policy.toml` run under both front-ends (Section 3.4).

## 10. Agent Runner Protocol (Coding Agent Integration)

This section defines Symphony's agent-neutral responsibilities for running a coding agent. Symphony
supports more than one agent (at least Codex and Claude Code) through per-agent *adapters*: each
adapter implements the same neutral runner contract over its agent's own protocol, which is the
source of truth for that agent's protocol schemas, message payloads, transport framing, and method
names.

Sections 10.1–10.6 describe these responsibilities using the Codex adapter as the worked example;
another adapter (for example Claude Code) provides the same responsibilities over its own protocol.
Section 10.9 defines the neutral contract, the available adapters, and how an agent is selected.

Protocol source of truth:

- Implementations MUST send messages that are valid for the targeted agent adapter's protocol
  version.
- Implementations MUST consult the targeted agent's documentation or generated schema instead of
  treating this specification as a protocol schema.
- If this specification appears to conflict with the targeted agent's protocol, that protocol
  controls protocol shape and transport behavior.
- Symphony-specific requirements in this section still control orchestration behavior, workspace
  selection, prompt construction, continuation handling, and observability extraction.
- Because this specification pins no protocol version and no schema, which version an adapter
  targets is the implementation's choice and MUST be documented (Section 19): the protocol version
  each adapter targets, the transport framing it targets, and whether a published schema exists for
  that version and which one composed payloads are validated against. Section 17.5's checks are
  stated against that documented target rather than against a version this specification names,
  because a self-contained conformance run cannot discharge a claim about a document this
  specification declines to pin. The requirements above are unaffected: an adapter is held to the
  real protocol, and what the documented target changes is what a check may assert.

Orchestrator↔executor protocol:

- The agent app-server protocol terminates at the executor (Section 3.1). The executor speaks it
  locally — in-process for a local executor, on the node for a remote one (Section 9.11) — and the
  orchestrator is never in agent communication. Across the seam the orchestrator sends a *run-spec*
  (the normalized issue, the `agent`/effort selection, `agent.max_turns`, a wall-clock bound, and
  any `continuation_ref`) plus the run's secrets, and receives only normalized runtime events
  (Section 10.4), token usage (Section 13.5), the outcome, and committed-state notifications. The
  workflow template does not cross the seam: it is read from the working tree the executor derived
  (Sections 5.1, 16.6), which for a remote executor is derived on the node against a store
  provisioned there (Section 9.11), so the orchestrator never holds it.
- When the executor is remote, the wire contract between the orchestrator and the executor — its
  message shapes, framing, and version grammar — is defined by its own versioned protocol document
  that the implementation MUST consult; this specification owns the orchestration semantics (what
  crosses the seam and when, and the secret and isolation rules), not the schema, mirroring the
  agent-protocol deferral above.
- The up-channel is durably buffered on the executor with a monotonic sequence cursor and replayed
  from the orchestrator's last acknowledged position on reconnect, so an orchestrator disconnect
  loses no event or token-usage increment. On a mid-run disconnect the orchestrator reconnects to the
  executor's known endpoint, or re-addresses it through the node-scheduler (Section 9.11) if that
  endpoint is stale; the executor continues the run autonomously while disconnected.
- The executor advertises its protocol version at bring-up; the orchestrator negotiates a
  mutually-supported version and refuses, fail-closed, below a documented minimum floor, so a stale
  remote-executor image fails cleanly at bring-up rather than mis-parsing mid-run.

### 10.1 Launch Contract

Subprocess launch parameters:

- Command: `codex.command`
- Invocation: `bash -c <codex.command>` — a shell, so `codex.command` MAY use pipelines,
  redirections and `&&`, but **not** a login shell
- Working directory: workspace path
- Transport/framing: the protocol transport required by the targeted Codex app-server version

Notes:

- The default command is `codex app-server`.
- The shell is non-login for two reasons, and the first is a framing requirement rather than a
  convenience. A login shell sources `/etc/profile`, `/etc/profile.d/*.sh` and the user's profile
  files, any of which MAY write to stdout — the same stdout the app-server protocol stream is read
  from (Sections 10.2, 10.4). A frame reader that ingests a system banner has already parsed the
  stream wrong, and no adapter can distinguish a profile's output from a malformed frame. Second,
  profile sourcing is a construction step that runs after Symphony composed the environment and can
  re-populate part of it, which the composed-environment requirement forbids (Section 9.6).
- Approval policy, sandbox policy, cwd, prompt input, and OPTIONAL tool declarations are supplied
  using fields supported by the targeted Codex app-server version.

RECOMMENDED additional process settings:

- Max line size: 10 MB (for safe buffering)

### 10.2 Session Startup Responsibilities

Reference: https://developers.openai.com/codex/app-server/

Startup MUST follow the targeted Codex app-server contract. Symphony additionally requires the
client to:

- Start the app-server subprocess in the per-issue workspace.
- Initialize the app-server session using the targeted Codex app-server protocol.
- Create or resume a coding-agent thread according to the targeted protocol.
- Supply the absolute per-issue workspace path as the thread/turn working directory wherever the
  targeted protocol accepts cwd.
- Start the first turn with the rendered issue prompt.
- Start later in-worker continuation turns on the same live thread with continuation guidance rather
  than resending the original issue prompt.
- Supply the implementation's documented approval and sandbox policy using fields supported by the
  targeted protocol.
- Include issue-identifying metadata, such as `<issue.identifier>: <issue.title>`, when the targeted
  protocol supports turn or session titles.
- Advertise any implemented in-protocol client-side tools using the targeted protocol. Privileged
  operations are not exposed this way; they are performed through the broker CLI (Section 10.8).

Session identifiers:

- Extract `thread_id` from the thread identity returned by the targeted Codex app-server protocol.
- Extract `turn_id` from each turn identity returned by the targeted Codex app-server protocol.
- Emit `session_id = "<thread_id>-<turn_id>"`
- Reuse the same `thread_id` for all continuation turns inside one worker run

### 10.3 Streaming Turn Processing

A *turn* is one orchestration-initiated prompt-to-completion cycle on the live agent thread:
Symphony sends a prompt (the full task prompt on the first turn, continuation guidance on later
turns) and the adapter streams the targeted protocol's updates until that cycle terminates. A turn
is the targeted protocol's own turn unit; the Codex adapter maps it to one `turn_id` (Section 10.2).

Within a turn the coding agent autonomously conducts any number of internal *steps* (model
inferences and the tool calls they drive) to satisfy the prompt. Steps are agent-internal: Symphony
neither initiates nor counts them, and `agent.max_turns` bounds turns, not steps. An adapter MAY
enforce its own per-turn step limit (for example a native `--max-turns`-style control); that limit
is adapter-owned and distinct from Symphony's `agent.max_turns`, and a breach of it is surfaced to
Symphony as a turn-ending signal, not as a step count. A worker *run* (Section 7.2) is the full
sequence of turns for one issue attempt, so a run contains one or more turns and each turn
contains one or more steps.

The client processes app-server updates according to the targeted Codex app-server protocol until
the active turn terminates.

Completion conditions:

- Targeted-protocol turn completion signal -> success
- Targeted-protocol turn failure signal -> failure
- Targeted-protocol turn cancellation signal -> failure
- turn timeout (`turn_timeout_ms`) -> failure
- subprocess exit -> failure

Continuation processing:

- Continuation state is carried in an opaque `continuation_ref` returned by each turn (Section
  10.7). If the worker decides to continue after a successful turn, it starts another turn passing
  that `continuation_ref` and continuation guidance rather than the original prompt.
- Keeping the app-server subprocess alive across continuation turns is the Codex adapter's way of
  realizing a warm `continuation_ref`; the contract does not require it. Another adapter MAY resume
  from a token or re-establish the session (Section 10.9).

Transport handling requirements:

- Follow the transport and framing rules of the targeted Codex app-server version.
- For stdio-based transports, keep protocol stream handling separate from diagnostic stderr
  handling unless the targeted protocol specifies otherwise.

### 10.4 Emitted Runtime Events (Upstream to Orchestrator)

The app-server client emits structured events to the orchestrator callback. Each event SHOULD
include:

- `event` (enum/string)
- `timestamp` (UTC timestamp)
- `pid` (if available)
- OPTIONAL `usage` map: the neutral token-usage record (`input_tokens`, `output_tokens`,
  `total_tokens`; Section 13.5), with any adapter-specific counts (for example cache tokens) in an
  opaque extras field
- payload fields as needed
- free-text payload fields (an agent message or notification text, carried into `last_message`,
  Section 4.1.6) are agent-produced content and MUST be redacted of the run's resolved secret values
  before the event is emitted (Section 15.3)

Important emitted events include:

- `session_started`
- `startup_failed`
- `turn_completed`
- `turn_failed`
- `turn_cancelled`
- `turn_ended_with_error`
- `turn_input_required`
- `approval_auto_approved`
- `unsupported_tool_call`
- `notification`
- `other_message`
- `malformed`

Note:

- The list is not exhaustive. An adapter MAY emit additional events for conditions this
  specification does not name, and a consumer MUST tolerate an unrecognized event name rather than
  failing the turn or the session.
- The names are nonetheless fixed for the conditions they do name: an implementation that emits an
  event for one of the conditions above MUST spell it as listed, which is what Section 10.7's
  requirement that each adapter emit the neutral event vocabulary means in practice. The turn
  processing (Section 10.3), the live session's `last_event` (Section 4.1.6), and the usage ledger's
  `source_event` (Section 13.6) key on these spellings.

### 10.5 Approval, Tool Calls, and User Input Policy

Approval, sandbox, and user-input behavior is implementation-defined.

Policy requirements:

- Each implementation MUST document its chosen approval, sandbox, and operator-confirmation
  posture.
- Approval requests and user-input-required events MUST NOT leave a run stalled indefinitely. An
  implementation MAY either satisfy them, surface them to an operator, auto-resolve them, or
  fail the run according to its documented policy.

Example high-trust behavior:

- Auto-approve command execution approvals for the session.
- Auto-approve file-change approvals for the session.
- Treat user-input-required turns as hard failure.

Unsupported dynamic tool calls:

- Supported dynamic tool calls that are explicitly implemented and advertised by the runtime SHOULD
  be handled according to their extension contract.
- If the agent requests a dynamic tool call that is not supported, return a tool failure response
  using the targeted protocol and continue the session.
- This prevents the session from stalling on unsupported tool execution paths.

Privileged operations:

- Privileged, outward-facing operations (VCS remote actions, pull-request creation, issue-tracker
  reads and writes) are not exposed as in-protocol tools. They are performed through the broker CLI
  described in Section 10.8, which the agent invokes as an ordinary command inside its sandbox.
- This supersedes the former `linear_graphql` client-side tool: raw tracker access is no longer an
  in-protocol tool but a brokered operation subject to authorization scope.

User-input-required policy:

- Implementations MUST document how targeted-protocol user-input-required signals are handled.
- A run MUST NOT stall indefinitely waiting for user input.
- A conforming implementation MAY fail the run, surface the request to an operator, satisfy it
  through an approved operator channel, or auto-resolve it according to its documented policy.
- The example high-trust behavior above fails user-input-required turns immediately.

### 10.6 Timeouts and Error Mapping

Timeouts:

- `codex.read_timeout_ms`: request/response timeout during startup and sync requests
- `codex.turn_timeout_ms`: total turn stream timeout
- `codex.stall_timeout_ms`: enforced by orchestrator based on event inactivity

Error mapping (RECOMMENDED normalized categories):

- `agent_not_found`
- `invalid_workspace_cwd`
- `response_timeout`
- `turn_timeout`
- `port_exit`
- `response_error`
- `turn_failed`
- `turn_cancelled`
- `turn_input_required`

The set is not closed: an implementation MAY define additional categories for conditions these do
not name. It MUST document any category it defines (Section 19).

Note:

- A turn stopped early (timeout, stall, or operator/budget interruption) is cancelled through
  the contract's `cancel` operation (Section 10.7). A `turn_timeout` reached without a clean
  interrupt-then-drain leaves the underlying turn still running, so the session is not safely
  resumable and the turn fails; an adapter that can drain cleanly MAY instead yield a resumable
  `continuation_ref`.
- A process's **exit status is not a turn outcome**. It is evidence that a process ended and no
  evidence of what the process accomplished, so it MUST NOT be read as an outcome in either
  direction: an exit `0` carrying no terminal signal is a failed turn (Section 10.7), and a non-zero
  exit is classified by the terminal signal the adapter observed where it observed one. `port_exit`
  above names the condition that the transport ended, which is why it is an error category rather
  than a way of reporting what the turn did.

### 10.7 Agent Runner Contract

The `Agent Runner` is the neutral, turn-centric contract between the orchestrator and an agent
adapter. It is keyed by the selected adapter (Section 10.9) and exposes these operations:

- `run_turn(workspace, prompt, issue, continuation_ref, on_event)` — run one turn (Section 10.3),
  returning a result with its outcome, normalized token usage (Section 13.5), session/turn identity,
  and a new `continuation_ref`. The first turn passes `continuation_ref = null` and the full task
  prompt; later turns pass the prior turn's `continuation_ref` and continuation guidance. There is
  no separate session-start operation: an adapter establishes whatever session or process it needs
  lazily on the first `run_turn`.
- `cancel(continuation_ref)` — every adapter MUST support cancelling an in-flight turn.
  `continuation_ref` is OPTIONAL and is absent where the turn in flight is the first, which has none
  by the rule above. It is not a handle on the turn: it names the continuation the cancelled turn
  was **started from**, which is the state an adapter that can drain cleanly produces a resumable
  outcome from. A cancelled first turn is therefore resumable only where the adapter can mint a
  continuation of its own, and an adapter that cannot declares so through its capability descriptor
  (Section 10.9). The adapter SHOULD interrupt the turn and drain to the targeted protocol's real
  terminal signal within a bounded secondary timeout; if it cannot drain cleanly it MUST still
  terminate. Whether the cancelled turn is resumable or failed is reported through the outstanding
  `run_turn`'s own return and not by `cancel`, that being the only call still live when the drain
  answers (Section 10.6).
- `release(continuation_ref)` — free any warm resources (a live subprocess, a session handle) when
  the worker run is ending. `continuation_ref` is OPTIONAL on the same terms: a run that ends
  before any turn returned one passes none — the path Section 16.6 takes when the first turn's
  prompt fails — and the adapter frees whatever it holds for the run.

An Agent Runner instance has **at most one turn in flight** at a time. That is what makes an absent
`continuation_ref` unambiguous on the two operations above: there is exactly one turn a `cancel` can
mean, and exactly one run a `release` can free. It is not a new constraint — Section 16.6's turn
loop calls `run_turn`, awaits it, and assigns its result before the loop can come round, so the
reference algorithm already dispatches turns strictly in sequence, and the behavior outline below
has the same shape.

`continuation_ref` is an opaque, adapter-owned token that is the contract-level continuation state.
An adapter MAY realize it as a live warm session handle (the Codex adapter keeps the app-server
subprocess alive, Section 10.3), a resume token, or declare it non-resumable through its capability
descriptor (Section 10.9).

Each adapter MUST emit the neutral event vocabulary (Section 10.4) and normalize usage into the
neutral token-usage record (`input_tokens`, `output_tokens`, `total_tokens`; Section 13.5), carrying
raw protocol payloads opaquely and any adapter-specific counts in an extras field. On any error the
Agent Runner fails the worker attempt and the orchestrator retries.

Success is evidenced, not inferred:

- A turn is reported successful only where the adapter **observed** the targeted protocol's terminal
  success signal, normalized to `turn_completed` (Section 10.4). A turn whose process ended without
  any terminal signal is a failed turn, whatever its exit status (Sections 10.6, 14.1).
- An adapter MUST NOT report a turn successful on the evidence that a process it backgrounded did
  not report a failure. Absence of a failure report from a process whose liveness is not observed is
  evidence of nothing.

What a terminal signal *means* remains the protocol's and the adapter's: this requirement does not
adjudicate what a completed turn is, which Section 10.7 deliberately defers, and fixes only that the
adapter must have seen the protocol say so. The engine contract already works this way — an engine's
result is evidenced by a composed envelope and an exit code outside its four status-bearing ones
means no result at all (`VCSX-CONTRACT.md`, `VCSX-SPEC.md` Section 8.3) — so a conforming
implementation already builds this discipline for the one subprocess whose contract this
specification defers to, and this states it for the other.

Without the rule the failure is not a run that fails but a run that **succeeds wrongly**: a process
killed by a sandbox filter, the OOM killer, or a signal can end with status `0` having emitted no
terminal event, and a turn reported complete on that basis advances the run attempt (Section 7.2)
and carries whatever was in the working tree toward the merge. A failed run retries; a wrongly
successful one lands.

Behavior outline:

1. Create/reuse workspace for issue.
2. Build prompt from workflow template.
3. `run_turn` with the threaded `continuation_ref`; forward emitted events to the orchestrator.
4. `cancel` an in-flight turn on timeout/stall/interruption; `release` warm resources at run end.
5. On any error, fail the worker attempt (the orchestrator will retry).

Note:

- Workspaces are intentionally preserved after successful runs.

### 10.8 Privileged Operation Broker (`symphony` CLI)

Symphony performs all privileged, outward-facing side effects on the agent's behalf. The agent is
sandboxed and holds no credentials; it requests every side effect — VCS remote operations,
pull-request creation, and issue-tracker interaction — by invoking a `symphony` command-line tool
that is the only privileged channel out of the sandbox.

Channel:

- The agent reaches the broker through a per-run socket (a Unix domain socket on Linux, or an
  equivalent local IPC mechanism on other platforms). The socket is bound to exactly one run, so the
  broker attributes every request to that run's repository, issue, and work branch without trusting
  any identifier supplied by the agent.
- Credentials are never placed in the sandbox: not in its environment, not on its filesystem, and
  not in the broker channel. The broker executes operations using credentials held outside the
  sandbox in the executor's context (*Broker location*, below).

Authorization scope:

- The broker enforces authorization scope, not only credential confidentiality. Each brokered
  operation MUST be constrained to the current run: for example, push only to the run's work branch,
  write only to the assigned issue, and open or update only the pull request for that issue against
  the configured base. Those three examples are constrained by three different mechanisms, and an
  implementation needs to know which applies to each rather than reading them as one kind of check:
  the work branch is derived from the binding and a request naming another ref is refused (Sections
  9.8, 15.4); the issue is derived from the binding and an identifier the agent supplies is not
  trusted (*Channel*, above); and the pull-request base is constrained by the verb carrying none, so
  there is nothing to check rather than a check to perform (below).
- The brokered operations are a fixed neutral core, identical across VCS and tracker backends, plus
  an extension mechanism for adapter- or policy-specific operations. The core verbs are defined
  alongside the VCS and issue-tracker integration contracts. They include:
  - VCS/forge verbs (Sections 9.9, 9.10): `push`, `back-merge`, `pr`, `request-merge`, and the
    OPTIONAL review writes. The `pr` verb carries the agent's pull-request text (below) and **no
    base**: the base is the resolved pull-request target (Section 9.7), which Symphony supplies and
    the agent never names, so a pull-request target cannot be selected from inside the sandbox. That
    is what makes the authorization constraint above hold for it — an agent that cannot name a base
    cannot name a wrong one.
  - Tracker verbs (Section 11.5): `add_comment`, `set_state`, `link_pull_request`.
  - A credential-free content seam for agent-supplied pull-request text (Section 9.10).
  - Daemon task verbs (Section 8.10): `add`, `split`, `close`, `need-help`, `update` — present only
    in the autonomous-daemon topology and carrying no credentials.

Result contract:

- Every brokered operation returns a structured result with at least a success/failure status and,
  on failure, a stable reason code (for example `non_fast_forward`, `pr_conflict`, `scope_denied`).
  Ordinary failures are returned to the agent so it can adapt, for example resolve a conflict and
  retry.
- A `scope_denied` result is treated as a policy violation: the run MUST fail rather than allowing
  the agent to retry around the boundary. The socket is mounted in the sandbox, which is scoped to
  the run attempt (Section 9.4), so the result can arise inside a turn, between turns, from an
  in-sandbox hook half, or from a process the agent left running. Wherever it arises, the failure
  ends the run:
  - The broker answers the request that met it with the failure result, and MUST answer every later
    request from the run with the same result and perform none of them. A request sent after the
    failure therefore writes nothing to the remote, the forge or the tracker.
  - The executor cancels a turn in flight (Section 10.7), and no later turn starts. The attempt then
    ends in the order every other failure inside the turn loop takes: the agent session is released,
    both `after_run` halves run, and the worker fails with the reason code surfaced, which Section
    16.7 retries with backoff (Section 16.6).
  - Before a normal exit, the broker stops serving the run's socket and the attempt then tests for
    the failure. A result that arose after the last turn, during the teardown or from a process the
    agent left running, therefore fails the worker in place of the normal exit, and no request
    reaches the broker after the test.

Broker location:

- The broker runs in the executor's context (Section 3.1), outside the agent sandbox: in-process in
  the orchestrator's host for a local executor, and on the node for a remote one (Section 9.11), where
  it holds the run's directly delivered credentials (Section 15.3). VCS and forge writes (Sections
  9.8–9.10) are the executor's alone, because only the executor holds those credentials. Tracker
  access is shared: the orchestrator already holds tracker credentials to poll (Section 8.1) and the
  executor's broker also reads and writes the tracker (Sections 11.5, 11.8). Wherever it runs, the
  broker keeps the agent sandbox credential-less.

Note:

- The broker supersedes in-protocol client-side tools (such as the former `linear_graphql` tool) as
  the way the agent effects change. Performing privileged operations through a CLI keeps them
  independent of the coding-agent protocol.

### 10.9 Agent Adapters and Selection

Symphony integrates each coding agent through an adapter implementing the neutral runner contract
of Section 10.7: `run_turn` (threading an opaque `continuation_ref`), `cancel`, and `release`,
emitting the neutral event vocabulary (Section 10.4) and normalized token usage (Section 13.5).

Each adapter encapsulates one (agent, transport) pairing and defers to its agent's own protocol as
the source of truth (Section 10 intro). Two transports for the same agent are two adapters; an
implementation MUST NOT require a non-native agent to impersonate another agent's protocol. At least
two adapters are defined: `codex` (the Codex app-server, the worked example in Sections 10.1–10.8)
and `claude_code`.

Capability descriptor:

- Each adapter advertises a static capability descriptor (data, not a runtime call), declaring at
  least: `resume` mode (`warm_session`, `resume_token`, or `none`), whether it streams turn updates,
  whether it enforces a native per-turn step limit (Section 10.3), and its accepted `effort` values.
- The orchestrator reads the descriptor to drive behavior: `resume = none` means it re-feeds context
  or treats each turn as fresh; a native step-limit breach is a turn boundary, not a failure.

Selection:

- The agent and its effort are selected in the operator policy config, because agent choice carries
  model credentials and sandbox shape. Each repository has a `default_agent` and `default_effort`,
  written as `repository.<name>.agent` and resolved from the orchestrator-level `agent` where an
  entry carries none (Sections 5.3.5, 5.3.7).
- A per-issue override is expressed as an explicit policy table mapping tracker labels to an
  `{agent, effort}` pair (`agent.agent_by_label`); only mapped labels take effect.

Effort:

- `effort` is passed through to the selected agent as that agent's native value. Each adapter MUST
  document the values it accepts; a value is not portable across adapters, which is why the label
  mapping pairs an agent with its effort.

Observability normalization:

- Each adapter normalizes its protocol's session and turn identifiers and its usage payloads into
  the neutral logical session fields (Section 4.1.6) and token-usage record (Section 13.5). The
  `thread_id` / `turn_id` identity shown there is the Codex adapter's (Section 4.2); another adapter
  supplies its own.

## 11. Issue Tracker Integration Contract

Symphony performs all issue-tracker reads and writes through a tracker adapter; at least the
`linear` and `forgejo` adapters are defined. Reads feed scheduling and reconciliation; writes
(comments, state transitions, pull-request links) are performed by the broker (Section 10.8) with
content supplied by the agent. The agent never holds tracker credentials.

### 11.1 REQUIRED Operations

Every tracker adapter MUST support the read operations below. The write operations are
capability-gated: each adapter declares which of them it supports through its capability descriptor
(Section 11.7), and the orchestrator does not invoke an undeclared write.

Read operations (REQUIRED of every adapter):

1. `fetch_candidate_issues()`
   - Return all matching issues in the configured active states for a configured project;
     enumeration is complete (Section 11.2).

2. `fetch_issues_by_states(state_names)`
   - Used for startup terminal cleanup.

3. `fetch_issue_states_by_ids(issue_ids)`
   - For every id it resolves, return the complete normalized issue record Section 4.1.1 defines,
     not only that issue's `state`.
   - Two callers consume the result: active-run reconciliation (Section 8.5), which evaluates the
     standing conditions over it, and the worker's post-turn re-check (Section 16.6), which renders
     the next continuation turn's prompt from it. A record narrowed to what the first reads fails
     the second under strict variable checking (Sections 11.2, 12.2).

Write operations (performed by the broker, Section 10.8; the agent supplies the content; supported
per the capability descriptor, Section 11.7):

4. `add_comment(issue_id, body)`
5. `set_state(issue_id, target_state)`
6. `link_pull_request(issue_id, pr_ref)`

### 11.2 Adapter Semantics

Each tracker adapter implements the read and write operations over its own API; the normalized
outputs MUST match the domain model in Section 4. The `forgejo` adapter uses the Forgejo issues API
and maps issue tags and open/closed status to the normalized states.

Candidate enumeration:

- `fetch_candidate_issues` (Section 11.1) MUST return the complete set of matching issues. The
  adapter paginates internally as its API requires (cursor, offset, `has_more`, page token); the
  paging mechanism and page size are adapter-specific. A silently partial result is non-conformant,
  because the orchestrator's priority sort and dispatch (Section 8.2) assume the complete candidate
  set.
- A failed or incomplete enumeration surfaces `tracker_pagination_error` (Section 11.4). Where a
  backend API hard-caps results with no way to page further, the cap is an `Implementation-defined`
  limitation the adapter MUST document; silently dropping issues the adapter could have fetched is
  not permitted.

Refresh completeness:

- `fetch_issue_states_by_ids` (Section 11.1) MUST return the complete normalized record (Section
  4.1.1) for every id it resolves. A silently partial result is non-conformant on both of the paths
  that read it. Section 8.5 Part B evaluates the standing conditions on every tick, and a record
  that omits a
  field they read is indistinguishable from a record whose field is empty — an issue whose labels
  the refresh did not ask for reads as an issue whose labels were removed. Section 16.6's worker
  renders the next turn's prompt from the same record under strict variable checking (Section 12.2),
  so a field a repository's `WORKFLOW.md` names and the refresh omitted fails that turn with
  `template_render_error` (Section 5.5) and so the run attempt (Section 12.4) — a failure the
  operator cannot attribute, since the variable is one the template has always carried.
- The completeness is over the fields of an id the caller supplied, not over a result set the
  adapter pages through, so there is no hard-cap counterpart to the clause above. The operation's
  name names a state; its contract is the record (Section 11.1), and an adapter author reads the
  contract rather than the name.

Linear-specific requirements for `tracker.kind == "linear"`:

- `tracker.kind == "linear"`
- GraphQL endpoint (default `https://api.linear.app/graphql`)
- Auth token sent in `Authorization` header
- `tracker.project_slug` maps to Linear project `slugId`
- Candidate issue query filters project using `project: { slugId: { eq: $projectSlug } }`
- Candidate and issue-state refresh queries include issue labels and assignees, and the routing
  fields the adapter populates (`project`, `team`) — the query shape that satisfies Refresh
  completeness above. Filtering happens after normalization (Section 11.3), never in the query.
- Issue-state refresh query uses GraphQL issue IDs with variable type `[ID!]`
- Pagination REQUIRED for candidate issues
- Page size default: `50`
- Network timeout: `30000 ms`

Important:

- Linear GraphQL schema details can drift. Keep query construction isolated and test the exact query
  fields/types REQUIRED by this specification.

A non-Linear implementation MAY change transport details, but the normalized outputs MUST match the
domain model in Section 4.

### 11.3 Normalization Rules

Candidate issue normalization SHOULD produce fields listed in Section 4.1.1.

Additional normalization details:

- Label names are trimmed, then normalized with `Lowercase Normalization` (Section 4.2).

- `labels` -> strings normalized per `Lowercase Normalization` (Section 4.2)
- `assignees` -> strings normalized per `Lowercase Normalization` (Section 4.2); empty where the
  tracker has no assignee model. Which identifier the adapter publishes is its documented choice
  (Section 4.1.1)
- `blocked_by` -> for `linear`, derived from inverse relations where relation type is `blocks`; an
  adapter whose tracker has no dependency model leaves it empty
- `branch_name` -> tracker-provided when available, otherwise null or adapter-synthesized
- `priority` -> integer only (non-integers become null)
- `created_at` and `updated_at` -> parse ISO-8601 timestamps
- `metadata` -> adapter-defined; an implementation MUST document what its adapter places there
  (`Implementation-defined`)

### 11.4 Error Handling Contract

Error categories are transport-neutral: each adapter maps its transport's failures onto the
categories that name them. The categories carry two requirement levels, not one:

- These spellings are REQUIRED: where the condition each names occurs, an implementation MUST
  report it under that name.
  - `tracker_unsupported_operation` (write not in the adapter capability descriptor, Section 11.7)
  - `tracker_state_unreachable` (`set_state` target unreachable from the current state, Section
    11.8)
  - `tracker_state_conflict` (issue state changed underneath a `set_state` write, Section 11.8)
  - `tracker_pagination_error` (pagination integrity failure, for example a missing continuation
    cursor)
- The remaining categories are RECOMMENDED — a target vocabulary each adapter maps its transport's
  failures onto:
  - `tracker_api_request` (transport or connection failure)
  - `tracker_api_status` (unsuccessful response status, for example non-2xx HTTP)
  - `tracker_backend_errors` (backend-reported errors in a well-formed response, for example a
    GraphQL `errors` array)
  - `tracker_payload_invalid` (unexpected or unparseable response payload)

A category is REQUIRED where it is what makes a guarantee this specification states observable
when it fails: the capability descriptor gating writes (Section 11.7), which Section 17.3 checks
as "never silently no-oped"; `set_state`'s two failure modes and the orchestrator's differing
response to each (Section 11.8); and candidate enumeration's completeness (Section 11.2). The
RECOMMENDED categories name how a transport broke, and no rule in this specification disposes of a
tracker failure by which of them occurred: the orchestrator-behavior bullets below dispose of a
failure by where it arose, not by its category.

The set is not closed: an implementation MAY define additional categories for conditions these do
not name. It MUST document any category it defines (Section 19).

Note: `unsupported_tracker_kind`, `missing_tracker_api_key` and `missing_tracker_project_slug` are
dispatch preflight's reason tokens (Section 6.3), not entries here: each names a configuration
defect refused before any tracker adapter is invoked, so no adapter maps a transport failure onto
it.

Note: `tracker_unsupported_operation` is not mapped from a transport either. Its condition is read
from the capability descriptor, so it is reported by the gate Section 11.7 places before a write is
invoked, whichever component holds that gate. A declared write the backend refuses is a backend
failure, reported under the category its failure fits (for example `tracker_api_status`): the
descriptor is fixed for the run (Section 11.7), so a declared write is never "not in the adapter
capability descriptor".

Note: the Linear adapter, being GraphQL over HTTP, reports a non-2xx response as
`tracker_api_status`, a GraphQL `errors` array as `tracker_backend_errors`, and a missing page
cursor as `tracker_pagination_error`.

Orchestrator behavior on tracker errors:

- Candidate fetch failure: log and skip dispatch for this tick.
- Running-state refresh failure: log and keep active workers running.
- Startup terminal cleanup failure: log warning and continue startup.

### 11.5 Tracker Writes (Broker Boundary)

Issue-tracker writes are performed by the privileged broker (Section 10.8), not by the
orchestrator's scheduling logic and not by the agent using its own credentials.

- Ticket mutations (state transitions, comments, pull-request links) are requested by the agent
  through the `symphony` CLI and executed by the broker using Symphony's configured tracker auth.
  The agent supplies the content; it never holds tracker credentials.
- `link_pull_request` records a pull-request reference on the tracker item — the cross-system
  mechanism (Section 9.10). When the tracker shares the forge's platform the link is forge-native,
  and the adapter MAY declare `link_pull_request` unsupported (Section 11.7).
- The broker mediates tracker writes for scope and isolation even when the adapter has no credential
  (a `none`-mode adapter, Section 11.7); a local adapter's store MUST be host-side, outside the
  bind-mounted workspace, so the sandboxed agent cannot bypass the broker.
- The broker that performs these writes runs in the executor (Section 10.8). For an in-flight run the
  executor commits tracker writes; the orchestrator, which also holds tracker credentials for polling
  (Section 8.1), reads and MAY write the tracker as well. Tracker state is therefore a shared ledger
  the orchestrator reconciles (Sections 7, 8.5), not an orchestrator-exclusive write path. An
  escalation the agent signals (for example `blocked`, Section 11.6) is committed the same way — as a
  state change and comment the executor writes and the orchestrator observes on reconcile.
- Workflow-specific success often means "reached the next handoff state" (for example
  `Human Review`) rather than tracker terminal state `Done`.

### 11.6 Workflow State Machine and Transition Triggers

Symphony drives ticket lifecycle; the agent supplies content and signals progress.

State machine:

- Ticket state transitions are governed by a workflow state-machine defined in `repo.policy.toml`
  (`tracker.transitions`, Sections 5.3.1, 5.6) as `set_state` bindings within the action-policy
  machine (Section 9.12). Because transitions are host-side-executed Way of Working, they are sourced
  from the protected policy branch (Section 15.4), not from `WORKFLOW.md` or the worktree.
- The state-machine is a directed graph over tracker workflow-state names — the `active_states` and
  `terminal_states` of Section 5.3.1, plus any intermediate handoff states such as `Human Review` or
  `Merging`. Each transition is a `{from, on, to}` entry: in state `from`, when trigger `on` fires,
  Symphony performs `set_state(issue_id, to)` (Section 11.1).
- The graph is defined over neutral state names only. The adapter maps each state name to its
  provider representation (Section 11.2); the state-machine MUST NOT name provider-specific
  representations.
- A trigger that fires with no matching `from`-state transition performs no transition.
- The graph MUST be deterministic: at most one transition per `(from, on)` pair. A duplicate
  `(from, on)` is a configuration error (Section 6.3). `from` is compared as
  `Normalized Issue State` (Section 4.2), so two entries whose `from` values differ only in case are
  a duplicate.

Triggers:

Each transition's `on` value is drawn from one closed vocabulary with several origins, listed below.
It is Symphony's vocabulary rather than the engine's trigger vocabulary (Section 9.12), the two
naming what each party observes: the engine matches positions it entered and results its operations
returned, and this table matches conditions the orchestrator and the agent produce. A repository
wires triggers to transitions but does not introduce new trigger names.

These spellings are REQUIRED: an implementation MUST match a transition's `on` value against the
tokens below, so a `repo.policy.toml` authored against one implementation binds the same transitions
on another. An `on` value outside the vocabulary is a configuration error, caught at dispatch
preflight (Section 6.3) — distinct from a trigger that is in the vocabulary and that no transition
binds, which fires nothing and is not an error. The vocabulary is published as data beside the
conformance corpus (Section 17), and Symphony is its authority: `tracker.transitions` travels in
`repo.policy.toml` because the repository owns the wiring, but `set_state` is a consumer-effected
action over a tracker outside the VCS/forge domain, so the engine carries and validates the table
without matching its `on` (`VCSX-SPEC.md` Sections 5.2, 6.7). That is why the tokens below include
conditions no engine operation reports — a milestone the agent signalled, a run that failed, a retry
path that ran out — and why `pull_request_opened` names a pull request opened during the run by any
means rather than one operation's result.

- Milestone signals, emitted by the agent through the broker CLI to express intent, optionally with
  content:
  - `ready-for-review`
  - `blocked`
  - `done`
- Run outcomes, observed by the orchestrator from run mechanics; the agent does not emit these:
  - `dispatched` — the orchestrator has claimed the issue and started its first turn (Sections 7.1,
    7.3).
  - `pull_request_opened` — a pull request was opened for the issue during the run.
  - `run_succeeded` — the run attempt finished in `Succeeded` (Section 7.2).
  - `run_failed` — the run attempt finished in a failure terminal reason (`Failed`, `TimedOut`, or
    `Stalled`; Section 7.2), except an attempt that fires `token_budget_exceeded`.
  - `retries_exhausted` — the retry path completed without re-dispatch (Section 7.1 `Released`,
    Section 8.4).
- Task-state events (OPTIONAL, autonomous daemon, Section 8.10):
  - `tasks:all_closed` — every implementation task for the issue is closed; the daemon's
    computed-completion trigger, which runs `ship` in place of an asserted `done`.
  - `task:#needs_help` — an agent-created human-assigned task parks the run for feedback.
- Budget events (OPTIONAL, token budget guards, Section 8.8), observed by the orchestrator:
  - `token_budget_exceeded` — a per-session or per-issue cap aborted the run attempt. It fires in
    place of `run_failed` for that attempt, so an attempt ends with one run-outcome trigger and no
    `from` state is given two transitions at once.

Process authority:

- The repository-owned prompt (Section 5.4) shapes how the agent works and which milestone signal it
  emits; it does not define the state-machine and cannot grant a trigger a transition the graph does
  not define. Run outcomes are orchestrator-emitted and not influenceable by prompt wording. Process
  authority is repository-owned but policy-branch-sourced (Sections 5.6, 15.4): the transitions live
  in `repo.policy.toml` read from the protected policy branch, while the prompt is worktree-sourced,
  so no prompt wording widens the set of transitions an agent can cause.

### 11.7 Adapter Capability Descriptor

Tracker write support and authentication vary by backend, so the adapter declares both rather than
the core assuming them. This mirrors the agent adapter capability descriptor (Section 10.9).

- Each tracker adapter advertises a static capability descriptor (data, not a runtime call),
  declaring which write operations it supports: `add_comment`, `set_state`, and `link_pull_request`
  (Section 11.1). The three read operations are REQUIRED of every adapter and are not part of the
  descriptor.
- The descriptor also declares the adapter's auth mode: `secret` (a credential resolved through the
  secret provider, Section 15.3) or `none` (no credential; the adapter reaches a host-side store
  such as a local file or database). `tracker.api_key` and `tracker.endpoint` apply only to
  `secret`-mode adapters, and dispatch preflight (Section 6.3) requires `tracker.api_key` only then.
  `linear` and `forgejo` are `secret`-mode; a `none`-mode adapter is admissible as an OPTIONAL
  extension.
- The descriptor also declares whether the adapter populates `assignees` (Section 4.1.1). An adapter
  whose tracker has no assignee model, or that does not query the assignment, publishes none, and an
  issue with no `assignees` matches no configured assignee — so the declaration is what lets an
  operator tell a tracker with no assignee model from a filter that matches nothing.
- The descriptor also declares whether the adapter populates `project` and whether it populates
  `team` (Section 4.1.1) — with `labels`, `assignees` and `state`, the key space Section 8.7's
  routing mapping draws on. An operator can then tell from the descriptor whether a routing key is
  available before configuring a mapping on it.
- Where the adapter implements the OPTIONAL autonomous task management extension's operations
  (Section 8.10), the descriptor also declares whether it supports `fetch_structured_tasks` and
  whether it supports `write_structured_task`. They are declared because they are optional, unlike
  the three REQUIRED reads, and an adapter declaring neither is unaffected by the extension.
- The descriptor MAY depend on resolved config and is fixed for the run. For example, a tracker on a
  plan tier without a comment API declares `add_comment` unsupported, determined once at adapter
  initialization.
- The orchestrator reads the descriptor before invoking a write and MUST NOT invoke an undeclared
  write. An optional write the adapter does not support (for example `link_pull_request` when the
  link is forge-native, Section 9.10) is skipped and logged, not failed. An undeclared write invoked
  anyway returns `tracker_unsupported_operation` (Section 11.4).
- An unsupported write MUST NOT be silently treated as success, no-oped, or replaced by a
  synthesized substitute (for example appending a comment into a description field). Capability gaps
  are explicit.
- A non-empty `tracker.transitions` (Section 5.3.1, Section 11.6) requires the `set_state`
  capability; dispatch preflight (Section 6.3) treats configured transitions on a tracker that does
  not support `set_state` as a configuration error.
- A non-null `tracker.assignee` (Section 5.3.1, Section 8.2) requires an adapter that populates
  `assignees`; dispatch preflight (Section 6.3) treats a configured assignee on a tracker whose
  adapter does not populate the field as a configuration error.
- A routing mapping (Section 8.7) keyed on a record field the descriptor says the adapter does not
  populate is a configuration error on the same terms: dispatch preflight (Section 6.3) refuses it
  rather than admitting a deployment that routes nothing.

### 11.8 State Transition Write Semantics

`set_state(issue_id, target_state)` (Section 11.1) is more than a plain write, because trackers
differ in how a state change is applied (a status field, a workflow transition, a label set). It
MUST observe:

- Idempotent: if the issue is already in `target_state`, `set_state` is a successful no-op. The
  adapter MUST NOT re-apply a transition, because some trackers reject re-applying one already taken
  (for example a Jira workflow transition).
- Unreachable target: if `target_state` cannot be reached from the current state, or is unknown
  to the tracker, `set_state` fails with `tracker_state_unreachable` (Section 11.4) rather than
  silently succeeding.
- Concurrent change: if the issue's state changed underneath the write so the intended transition no
  longer applies, `set_state` fails with `tracker_state_conflict` (Section 11.4). The orchestrator
  re-reconciles from the tracker (Section 8.5) rather than blindly retrying the same transition.
- Verification: where a backend applies state through several eventually-consistent writes (for
  example adding and removing state labels), the adapter SHOULD confirm the resulting state and
  surface a failure if it did not take.
- Required transition input: where a transition requires additional fields (for example a Jira
  transition screen), `set_state` cannot express them; the adapter supplies a documented default or
  fails. This is `Implementation-defined`.

`add_comment(issue_id, body)` has no such rule, because a comment has no identity to compare: the
agent authors its content (Section 11.5), so two identical bodies are two comments. It is not
idempotent, and each successful call is a new comment. An adapter MUST NOT re-send a comment write
whose outcome it could not determine and report the result as one write. An outcome could not be
determined when the failure came after the request may have reached the tracker — a transport
timeout, or a connection lost after sending — and not when the tracker answered with a definite
refusal. A caller that needs at most one comment keeps its own key, as Section 9.7 does, and MUST
NOT release that key on an outcome that could not be determined.

A `set_state` failure is logged and does not by itself fail the run: the agent's work is already
done, and the transition is a side effect the orchestrator reconciles.

## 12. Prompt Construction and Context Assembly

### 12.1 Inputs

Inputs to prompt rendering:

- `workflow.prompt_template`
- normalized `issue` object
- `attempt` (integer or null; retry/continuation metadata)

### 12.2 Rendering Rules

- Render with strict variable checking.
- Render with strict filter checking.
- Convert issue object keys to strings for template compatibility.
- Preserve nested arrays/maps (labels, blockers, metadata) so templates can iterate.
- Yield a map's entries in ascending order of key, comparing keys as strings by Unicode code point.
  Each entry is a two-element key/value pair with the key first. Yield a list's elements in list
  order.
- A bound value that is null renders as the empty string. This covers every nullable value the
  template context carries: Section 4.1.1's nullable fields, a blocker ref's nullable fields, and
  `attempt` on a first run.
- The `issue` object's members are the fields Section 4.1.1 defines and no others. Naming a member
  outside that set — by dotted reference or in iteration — fails rendering with
  `template_render_error` (Section 5.5). `metadata` is carved out: it is adapter-owned and open
  (Section 4.1.1), so a member access under `metadata` is permitted for any key, and a key the
  adapter did not supply is a bound null under the rule above. Closing the set is what keeps the
  null rule safe: under an open set a misspelled field name and a genuinely null field would render
  identically, erasing the only signal a prompt author has that a name does not match a field.
- A `timestamp` value (Section 4.1.1) renders as RFC 3339 in UTC, the form Section 11.3 parses on
  the way in.

Note: comparing by code point makes the order independent of the host's locale, and applies no
Unicode normalization form. Comparing the keys' UTF-8 bytes yields the same order, so an
implementation whose template engine hands it an unordered map can sort on the way out rather than
carry an ordered container.

The maps this order governs are the ones a template names by path: the `issue` object, whose members
are the fields Section 4.1.1 defines, and `metadata`. A blocker ref is reached by iterating
`blocked_by` and its fields are read by name, so iterating a blocker ref's own fields is outside
this contract and no order is fixed for it.

### 12.3 Retry/Continuation Semantics

`attempt` SHOULD be passed to the template because the workflow prompt can provide different
instructions for:

- first run (`attempt` null)
- continuation run after a successful prior session
- retry after error/timeout/stall

### 12.4 Failure Semantics

If prompt rendering fails:

- Fail the run attempt immediately.
- Let the orchestrator treat it like any other worker failure and decide retry behavior.

## 13. Logging, Status, and Observability

### 13.1 Logging Conventions

REQUIRED context fields for issue-related logs:

- `issue_id`
- `issue_identifier`

REQUIRED context for coding-agent session lifecycle logs:

- `session_id`
- `origin_run_id` — the run attempt whose failure produced this one (Sections 4.1.5, 7.2, 8.4); its
  value is that attempt's `run_id`. It names the **origin** of a retry sequence rather than the
  immediate predecessor, so every attempt in the sequence carries one value and the sequence is a
  group rather than a linked list: a record missing
  from the middle loses one member instead of severing the tail, and "everything that came from this
  run" is a filter on one field rather than a traversal. The first attempt of a run is its own
  origin, so the field is always present — a nullable one would invite a consumer to branch on an
  absence that names no condition.
  - Without it a retry sequence is, in the record, a sequence of unrelated sessions against one
    issue, which is the shape a retry storm and a coincidence share. `issue_identifier` and
    timestamps do not close the gap: an issue that failed, retried, succeeded, and was later
    reopened and retried again yields two sequences under one identifier, separable only by
    inferring where the first ended.

REQUIRED context for a log record describing a call that reached the code host:

- `credential_scope` — which credential the call was made under: the repository whose configured
  credential applied, or the orchestrator-level scope where the repository configured none
  (Sections 8.7, 15.3). It names the scope, never the credential or any part of its value. Without
  it an operator reading a budget record afterwards has to reconstruct the scope from the
  configuration as it was at the time, which is the one thing a record exists to avoid.

REQUIRED context for a log record describing a dispatch preflight refusal:

- `reason` — the token Section 6.3's table reports for the condition that failed. Without it the
  record carries only that dispatch was skipped or startup failed, which is the branch the table
  exists to give an operator or a monitoring surface without parsing a message.

Message formatting requirements:

- Use stable `key=value` phrasing.
- Include action outcome (`completed`, `failed`, `retrying`, etc.).
- Include concise failure reason when present.
- A record describing a run reconciliation stopped names the cause: the terminal or non-active
  tracker state, or the standing condition that failed (Sections 8.2, 8.5). Where the cause is
  routing, the record also names the repository the run held (Sections 4.1.8, 8.7) — without it an
  operator cannot tell a mapping edit from a label edit, which are different repairs. The stable
  `key=value` phrasing above carries both; neither is a new context field.
- A record reporting a routing ambiguity (`routing_ambiguous`, Section 8.7) names every repository
  the mapping matched, not only the first two an evaluation met: the operator's repair is to
  separate the rules that overlap, and that needs the whole overlap. This specification does not
  fix how the list is rendered within the stable `key=value` phrasing.
- Avoid logging large raw payloads unless necessary.
- Agent-produced free text reaches the log already redacted of the run's resolved secret values: the
  requirement binds where the text is captured, not at each sink (Section 15.3).

### 13.2 Logging Outputs and Sinks

Where logs are written (stderr, file, remote sink, etc.) is `Implementation-defined`: the sink or
sinks an implementation writes to, and what it does when one of them fails, are part of its contract
and are recorded in its Conformance Statement (Section 19).

Requirements:

- Operators MUST be able to see startup/validation/dispatch failures without attaching a debugger.
- Implementations MAY write to one or more sinks.
- If a configured log sink fails, the service SHOULD continue running when possible and emit an
  operator-visible warning through any remaining sink.

### 13.3 Runtime Snapshot / Monitoring Interface (OPTIONAL but RECOMMENDED)

An OPTIONAL extension of `Daemon Conformance`. If the implementation exposes a synchronous runtime
snapshot (for dashboards or monitoring), it SHOULD return:

- `running` (list of running session rows)
- each running row SHOULD include `turn_count`
- `retrying` (list of retry queue rows)
- session and retry rows SHOULD include the tracker-provided issue URL when available
- `agent_totals`
  - `input_tokens`
  - `output_tokens`
  - `total_tokens`
  - `seconds_running` (aggregate runtime seconds as of snapshot time, including active sessions)
- `rate_limits` (latest coding-agent rate limit payload, if available)

RECOMMENDED snapshot error modes:

- `timeout`
- `unavailable`

### 13.4 OPTIONAL Human-Readable Status Surface

A human-readable status surface (terminal output, dashboard, etc.) is OPTIONAL and
implementation-defined. It extends whichever layer profile the deployment claims.

If present, it SHOULD draw from orchestrator state/metrics only and MUST NOT be REQUIRED for
correctness.

### 13.5 Session Metrics and Token Accounting

Each agent adapter normalizes its protocol's usage payloads into the neutral token-usage record
(`input_tokens`, `output_tokens`, `total_tokens`; Section 4.1.6). The payload names mentioned below
(`thread/tokenUsage/updated`, `total_token_usage`, `last_token_usage`) are Codex-adapter examples.

Token accounting rules:

- Agent events can include token counts in multiple payload shapes.
- Prefer absolute thread totals when available, such as:
  - `thread/tokenUsage/updated` payloads
  - `total_token_usage` within token-count wrapper events
- Ignore delta-style payloads such as `last_token_usage` for dashboard/API totals.
- Extract input/output/total token counts leniently from common field names within the selected
  payload.
- For absolute totals, track deltas relative to last reported totals to avoid double-counting.
- Do not treat generic `usage` maps as cumulative totals unless the event type defines them that
  way.
- Accumulate aggregate totals in orchestrator state.

Forge budget accounting:

- The forge budget snapshot each engine invocation reported (Section 8.11) is recorded against the
  run and repository that produced it. It is kept **separate** from the token-usage record above and
  from any provider quota snapshot (Section 8.9): the three meter different accounts in different
  units, and none is summed into another.
- Buckets are recorded under the names the forge used, with no normalization and no derived headroom
  figure. A snapshot is a reading, not a running total: what is recorded is what a call observed,
  and the difference between two readings is not Symphony's spend where a credential has other
  holders.

Cross-session budget aggregation (OPTIONAL):

- An OPTIONAL extension of `Daemon Conformance` that aggregates the recorded snapshots across
  concurrent sessions, per bucket and keyed by **credential scope** (Sections 13.1, 15.3) rather
  than by repository. The key is what the forge meters: repositories sharing one credential are
  exhausting one bucket, and a per-repository view shows several small numbers where an operator
  needs to see one large one.
- Buckets MUST NOT be summed across scopes. Two credentials' remaining counts add to a figure that
  describes nothing, being counts against separate limits.
- A difference between two readings MUST NOT be attributed as Symphony's consumption where the
  credential has other holders. The forge reports what the credential has left, not what Symphony
  took, so a person running a command-line tool against the same token appears in the reading as
  Symphony's spend.
- The sink and retention are `Implementation-defined` and MUST be documented where the extension is
  shipped (Section 19). Recording the per-run snapshot above is Core and needs none of this: what is
  optional is the aggregation, which requires somewhere to aggregate into for a benefit that exists
  only where sessions are concurrent.

Runtime accounting:

- Runtime SHOULD be reported as a live aggregate at snapshot/render time.
- Implementations MAY maintain a cumulative counter for ended sessions and add active-session
  elapsed time derived from `running` entries (for example `started_at`) when producing a
  snapshot/status view.
- Add run duration seconds to the cumulative ended-session runtime when a session ends (normal exit
  or cancellation/termination).
- Continuous background ticking of runtime totals is not REQUIRED.

Rate-limit tracking:

- Track the latest rate-limit payload seen in any agent update.
- Any human-readable presentation of rate-limit data is implementation-defined.
- The OPTIONAL provider quota backpressure extension (Section 8.9) normalizes these payloads into a
  provider-quota snapshot (class `Cached external signal`, Section 14.3) and MAY pause new dispatch.

### 13.6 Per-Execution Usage Ledger (OPTIONAL)

An OPTIONAL extension of `Broker Core Conformance`, since the executor produces the records: a
durable, append-only record of per-execution token usage, suitable for audit, for debugging an
expensive or looping run, and for cost attribution. It is also the RECOMMENDED realization of the
`Durable` recovery class (Section 14.3): replaying the ledger yields the
cumulative total and re-seeds an enforcement counter idempotently, so a budgeting extension (when
present) MAY source its durable spend from it. The `Durable` contract stays abstract — a non-ledger
durable counter also conforms.

If implemented:

- The ledger is append-only and durable. Each entry is a full absolute snapshot of one session's
  token usage at one observation, consistent with the token accounting rules in Section 13.5
  (absolute totals, never deltas).
- Entries are keyed by `(issue_identifier, session_id)`.

Entry fields:

- `schema_version` (integer)
  - Readers MUST skip entries whose version they do not recognize.
- `observed_at` (timestamp)
- `final` (boolean)
  - `true` for the end-of-session snapshot; `false` for a live observation during the session.
- `issue_id` (string or null)
- `issue_identifier` (string)
  - REQUIRED; an entry without it is invalid and MUST be skipped on read.
- `session_id` (string)
  - REQUIRED; an entry without it is invalid and MUST be skipped on read.
- `turn_count` (integer)
- `input_tokens` (integer)
- `output_tokens` (integer)
- `total_tokens` (integer)
  - Absolute cumulative totals for the session, not per-turn deltas (Section 13.5).
- `source_event` (string)
  - The agent event (or `session_final`) that produced the observation.

Summarization (read side):

- Take the maximum `total_tokens` (and the corresponding `input_tokens` / `output_tokens`) per
  `(issue_identifier, session_id)` — the high-water mark — then sum those per-session maxima.
- Never sum every observed entry. The high-water-mark rule is what makes repeated appends idempotent
  under retries, reconnects, and the end-of-session snapshot, and is what lets the ledger re-seed a
  `Durable` counter without double-counting.

I/O discipline:

- A write failure MUST be logged and MUST NOT crash orchestration.
- Readers MUST tolerate and skip truncated, malformed, or unrecognized-`schema_version` lines (a
  torn final line is normal for an append-only artifact).

Scope and configuration:

- The ledger is observability data, not a billing surface: the entry schema carries no pricing,
  cost, or `model` field. Post-hoc cost attribution would require adding a `model` field, so its
  omission is a deliberate boundary.
- The ledger owns its configuration (for example, a storage location and a retention policy) under
  the `observability.ledger.*` namespace (Section 18.2), documented with the extension. Core
  conformance does not require these fields.

### 13.7 Humanized Agent Event Summaries (OPTIONAL)

Humanized summaries of raw agent protocol events are OPTIONAL. They extend
`Broker Core Conformance`, where the agent events originate.

If implemented:

- Treat them as observability-only output.
- Do not make orchestrator logic depend on humanized strings.

### 13.8 OPTIONAL HTTP Server Extension

This section defines an OPTIONAL HTTP interface for observability and operational control, extending
`Daemon Conformance`.

If implemented:

- The HTTP server is an extension and is not REQUIRED for conformance.
- The implementation MAY serve server-rendered HTML or a client-side application for the dashboard.
- The dashboard/API MUST be observability/control surfaces only and MUST NOT become REQUIRED for
  orchestrator correctness.

Extension config:

- `server.port` (integer, OPTIONAL)
  - Enables the HTTP server extension.
  - `0` requests an ephemeral port for local development and tests.
  - CLI `--port` overrides `server.port` when both are present.

Enablement (extension):

- Start the HTTP server when a CLI `--port` argument is provided.
- Start the HTTP server when `server.port` is present in the operator policy config.
- The `server` top-level key is owned by this extension and belongs to the operator policy config.
  Binding a host port is a deployment concern with a host-side effect, and the listener serves
  instance-wide state — the runtime snapshot (Section 13.3) and the JSON API (Section 13.8.2) carry
  the runs of every repository the instance manages — so a repository-owned, in-sandbox artifact
  MUST NOT carry it (Sections 5, 15.4). This is the placement Section 18.2 states for
  `observability.*`, on the same reasoning.
- Positive `server.port` values bind that port.
- Implementations SHOULD bind loopback by default (`127.0.0.1` or host equivalent) unless explicitly
  configured otherwise.
- Changes to HTTP listener settings (for example `server.port`) do not need to hot-rebind;
  restart-required behavior is conformant.

#### 13.8.1 Human-Readable Dashboard (`/`)

- Host a human-readable dashboard at `/`.
- The returned document SHOULD depict the current state of the system (for example active sessions,
  retry delays, token consumption, runtime totals, recent events, and health/error indicators).
- It is up to the implementation whether this is server-generated HTML or a client-side app that
  consumes the JSON API below.

#### 13.8.2 JSON REST API (`/api/v1/*`)

Provide a JSON REST API under `/api/v1/*` for current runtime state and operational debugging.

Minimum endpoints:

- `GET /api/v1/state`
  - Returns a summary view of the current system state (running sessions, retry queue/delays,
    aggregate token/runtime totals, latest rate limits, and any additional tracked summary fields).
  - Suggested response shape:

    ```json
    {
      "generated_at": "2026-02-24T20:15:30Z",
      "counts": {
        "running": 2,
        "retrying": 1
      },
      "running": [
        {
          "issue_id": "abc123",
          "issue_identifier": "MT-649",
          "issue_url": "https://tracker.example/issues/MT-649",
          "state": "In Progress",
          "session_id": "thread-1-turn-1",
          "turn_count": 7,
          "last_event": "turn_completed",
          "last_message": "",
          "started_at": "2026-02-24T20:10:12Z",
          "last_event_at": "2026-02-24T20:14:59Z",
          "tokens": {
            "input_tokens": 1200,
            "output_tokens": 800,
            "total_tokens": 2000
          }
        }
      ],
      "retrying": [
        {
          "issue_id": "def456",
          "issue_identifier": "MT-650",
          "issue_url": "https://tracker.example/issues/MT-650",
          "attempt": 3,
          "due_at": "2026-02-24T20:16:00Z",
          "error": "no available orchestrator slots"
        }
      ],
      "agent_totals": {
        "input_tokens": 5000,
        "output_tokens": 2400,
        "total_tokens": 7400,
        "seconds_running": 1834.2
      },
      "rate_limits": null
    }
    ```

- `GET /api/v1/<issue_identifier>`
  - Returns issue-specific runtime/debug details for the identified issue, including any information
    the implementation tracks that is useful for debugging.
  - Suggested response shape:

    ```json
    {
      "issue_identifier": "MT-649",
      "issue_id": "abc123",
      "status": "running",
      "workspace": {
        "path": "/tmp/symphony_workspaces/MT-649"
      },
      "attempts": {
        "restart_count": 1,
        "current_retry_attempt": 2
      },
      "running": {
        "session_id": "thread-1-turn-1",
        "turn_count": 7,
        "state": "In Progress",
        "started_at": "2026-02-24T20:10:12Z",
        "last_event": "notification",
        "last_message": "Working on tests",
        "last_event_at": "2026-02-24T20:14:59Z",
        "tokens": {
          "input_tokens": 1200,
          "output_tokens": 800,
          "total_tokens": 2000
        }
      },
      "retry": null,
      "logs": {
        "agent_session_logs": [
          {
            "label": "latest",
            "path": "/var/log/symphony/agent/MT-649/latest.log",
            "url": null
          }
        ]
      },
      "recent_events": [
        {
          "at": "2026-02-24T20:14:59Z",
          "event": "notification",
          "message": "Working on tests"
        }
      ],
      "last_error": null,
      "tracked": {}
    }
    ```

  - If the issue is unknown to the current in-memory state, return `404` with an error response (for
    example `{\"error\":{\"code\":\"issue_not_found\",\"message\":\"...\"}}`).

- `POST /api/v1/refresh`
  - Queues an immediate tracker poll + reconciliation cycle (best-effort trigger; implementations
    MAY coalesce repeated requests).
  - Suggested request body: empty body or `{}`.
  - Suggested response (`202 Accepted`) shape:

    ```json
    {
      "queued": true,
      "coalesced": false,
      "requested_at": "2026-02-24T20:15:30Z",
      "operations": ["poll", "reconcile"]
    }
    ```

API design notes:

- The JSON shapes above are the RECOMMENDED baseline for interoperability and debugging ergonomics.
- Implementations MAY add fields, but SHOULD avoid breaking existing fields within a version.
- Endpoints SHOULD be read-only except for operational triggers like `/refresh`.
- Unsupported methods on defined routes SHOULD return `405 Method Not Allowed`.
- API errors SHOULD use a JSON envelope such as `{"error":{"code":"...","message":"..."}}`.
- If the dashboard is a client-side app, it SHOULD consume this API rather than duplicating state
  logic.
- `last_message` and `recent_events[].message` are agent-produced free text. They are served
  already redacted of the run's resolved secret values, because that requirement is discharged
  where the text enters the process (Section 15.3); this surface inherits both the guarantee and
  its stated residual rather than restating either.

## 14. Failure Model and Recovery Strategy

### 14.1 Failure Classes

Each class carries a name and an identifier-shaped token. The name is what this specification's
prose uses; the token is what an implementation classifies to, what a Conformance Statement is keyed
by, and what the token registry publishes (Section 17). The token spellings are REQUIRED: two
implementations reporting the same condition MUST report the same token, so an operator or a
Conformance Statement reader can compare them without knowing which implementation produced the
record.

1. `Workflow/Config Failures` (`workflow_config_failures`)
   - Missing `WORKFLOW.md`
   - Invalid YAML front matter
   - Unsupported tracker kind or missing tracker credentials/project slug
   - Missing coding-agent executable

2. `Repository Provisioning Failures` (`repository_provisioning_failures`)
   - Classified from the engine's typed provisioning result (Sections 9.7, 16.5): the remote
     unreachable at the configured access parameters, a selected backend that cannot share storage
     across working trees, and any other failure to obtain or refresh the repository
   - Host-side failures Symphony classifies before or around that result: a `vcs.git_credential` or
     `vcs.forge_credential` the secret provider could not resolve (Section 15.3), and an invalid
     object-store path configuration

   Important nuance: provisioning precedes reading `repo.policy.toml` (Sections 5, 15.4), so a
   provisioning failure is recovered repo-scoped through this class (Section 14.2) rather than
   through a policy edge in the repository it would have provisioned.

3. `Workspace Failures` (`workspace_failures`)
   - Workspace directory creation failure
   - Workspace population/synchronization failure (implementation-defined; can come from hooks)
   - Invalid workspace path configuration
   - Hook timeout/failure

4. `Agent Session Failures` (`agent_session_failures`)
   - Startup handshake failure
   - Turn failed/cancelled
   - Turn timeout
   - User input requested and handled as failure by the implementation's documented policy
   - Subprocess exit
   - A turn that ended with no terminal signal, whatever the process's exit status — success is
     evidenced rather than inferred (Sections 10.6, 10.7)
   - Stalled session (no activity)
   - The sandbox, per-run broker socket, or secret-isolation boundary cannot be instantiated for a
     run on this host (Section 9.6) — fail-closed: the run MUST NOT proceed without the boundary.
     The same condition on a node is class 9, which carries a different disposition because it has
     another node to reach for (Sections 9.11, 14.2)

5. `Tracker Failures` (`tracker_failures`)
   - API transport errors
   - Non-200 status
   - GraphQL errors
   - malformed payloads

6. `Observability Failures` (`observability_failures`)
   - Snapshot timeout
   - Dashboard render errors
   - Log sink configuration failure

7. `Engine Invocation Failures` (`engine_invocation_failures`)
   - The VCS engine is unavailable — not installed, not executable, or not resolvable at the
     pinned version
   - The engine does not conform to the invocation contract (an unreadable or malformed result
     envelope)
   - The engine refuses because it is below the repository's declared `version_floor`
   - The engine returns a usage or configuration result in which the policy did not run. Four
     conditions leave it without a usable policy and all four land here: the policy source could not
     be read, no `repo.policy.toml` was found there, one was found and does not parse, or one parses
     and is invalid. They share a disposition (Section 14.2) and differ in the reason token they
     carry, because what differs between them is the repair rather than the response
     (`VCSX-CONTRACT.md`)

   Important boundary: this class covers only failures in which the policy never ran. The outcome of
   an operation that *did* run is owned by the action-policy machine (Section 9.12), which matches
   `<op>:<reason>` edges with the `#class` fallback and is fail-safe on an unmatched outcome; such
   outcomes are not this class.

8. `Node Provisioning Failures` (`node_provisioning_failures`; OPTIONAL, remote execution —
   Section 9.11)
   - The node-scheduler cannot supply a node (no capacity, transport error, invalid placement
     configuration)
   - Node-scheduler authentication/credential failure (the scheduler's own credentials)

9. `Executor Bring-up Failures` (`executor_bring_up_failures`; OPTIONAL, remote execution —
   Section 9.11)
   - Remote executor process fails to start, or fails mutual authentication (Section 15.3)
   - The sandbox, per-run broker socket, or secret-isolation boundary cannot be instantiated on the
     node (Section 9.6) — fail-closed: the run MUST NOT proceed without the boundary. The same
     condition on the orchestrator's own host is class 4, this class being the one a deployment
     running the OPTIONAL node-scheduler extension reaches

Note: the set is not closed. An OPTIONAL extension MAY define additional failure categories outside
this core list, and MUST document each one and its recovery disposition (Section 14.2). For example,
the token budget guards extension (Section 8.8) defines `token_budget_exceeded`, which is parked
rather than retried (Section 14.2); classes 8 and 9 above are defined by the OPTIONAL node-scheduler
extension (Section 9.11). An extension-defined category names its condition rather than a class of
them, which is why `token_budget_exceeded` is not spelled like the nine above: the nine partition
where a failure arose, while an extension elevates one condition it must dispose of differently.

### 14.2 Recovery Behavior

Each bullet names the failure class or classes it disposes of (Section 14.1). The mapping is not
one-to-one: `workspace_failures` and `agent_session_failures` share the worker disposition because
both fail one attempt, and `tracker_failures` and `workflow_config_failures` each take two
dispositions because what the failure costs depends on where it occurred — a candidate fetch skips a
tick, a state refresh keeps the workers it already has; an operator-configuration defect is the
instance's, a repository's workflow file is that repository's.

- Operator-configuration failures (`workflow_config_failures`): an unsupported tracker kind, missing
  tracker credentials or project slug, or a missing coding-agent executable — the conditions
  dispatch preflight reads (Section 6.3):
  - Skip new dispatches.
  - Keep service alive.
  - Continue reconciliation where possible.

- Worker failures (`workspace_failures`, `agent_session_failures`):
  - Convert to retries with exponential backoff.

- Workflow-file failures (`workflow_config_failures`): a repository's `WORKFLOW.md` missing at its
  configured pointer, or its front matter not parsing (Sections 5.1, 5.5):
  - Take the worker disposition above: fail the affected run attempt and convert to a retry with
    exponential backoff (Section 8.4). No backoff schedule of its own is introduced.
  - The artifact is read inside the run, from the working tree that run acts in, so there is no
    earlier point at which the failure could gate dispatch (Section 6.3) and no reason for one
    repository's workflow file to stop another repository's runs. That is why the class splits here
    rather than in Section 14.1, which names conditions rather than dispositions.

- An exhausted wait for required checks (`await_checks:still_pending`, `await_checks:budget_floor`;
  Sections 8.11, 9.10) is **parked**, not retried and not failed. It is not a failure class, being
  an operation result the action-policy machine routes (Section 9.12), and it is listed here because
  its disposition is the one this section governs. Neither condition clears by being attempted
  again: a check run that is still running is not failing, so a retry re-enters a wait that exhausts
  the same operator bound while holding a worker slot, and a budget floor reached would be spent
  against by the very retry meant to get past it. This is the disposition `token_budget_exceeded`
  already takes (Section 8.8), and for the same reason — an operator bound, reached.

- A base mismatch (`integrate:base_mismatch`, `push:base_mismatch`, `create_pr:base_mismatch`;
  Sections 9.8, 9.10), which Symphony surfaces as `pr_identity_mismatch`, is **parked**, not retried
  and not failed. It is not a failure class, being an operation result the action-policy machine
  routes (Section 9.12), and it is listed here for the reason `await_checks` above is. A retry
  re-reads a pull request that still targets the other base, so it finds the same mismatch while
  holding a worker slot. Failing is wrong because the work is intact: the refusal came before the
  write. The repair is one of the two Section 9.10 names.

- A stop for a lost standing condition (`standing_condition_lost`; Sections 8.2, 8.5, 8.7) is
  neither retried nor failed. It is not a failure class (Section 14.1) — nothing failed, the
  issue-state refresh having succeeded — and it is listed here for the reason `await_checks` above
  is: its disposition is the one this section governs. That disposition is the stop Section 8.5 Part
  B states, and is not restated here; a retry is what this section rules out, because the condition
  clears by a label being re-added, an assignment restored or a mapping edit corrected, none of
  which a retry brings about.

- A routing ambiguity (`routing_ambiguous`; Section 8.7) is neither dispatched, retried nor failed.
  It is not a failure class (Section 14.1): the candidate fetch succeeded and the mapping answered.
  It is listed here for the reason `standing_condition_lost` above is. The issue takes no claim,
  no running entry and no retry entry, and stays a candidate that each later tick evaluates again,
  so it dispatches on the first tick after the overlap is removed, whether by a label edit on the
  issue or by a mapping edit, with no other action. Neither `workflow_config_failures` disposition
  fits it: skipping new dispatches stops the whole instance over one issue, and the workflow-file
  disposition retries a run attempt that does not exist.

- Repository provisioning failures (`repository_provisioning_failures`):
  - Skip new dispatches for the affected repository; the object store is shared across all of its
    issues, so the failure is repo-scoped, not a single worker's. Other repositories are unaffected.
  - Keep the service alive and retry on a later tick. Do not convert to a per-worker backoff retry.
  - Persistent authentication/credential or invalid-store-path failures MAY be parked rather than
    retried indefinitely; the choice is `Implementation-defined` and MUST be documented.

- Engine invocation failures (`engine_invocation_failures`):
  - Skip new dispatches for the affected repository. The `version_floor` and the operation flow are
    declared in that repository's `repo.policy.toml`, so the failure is repo-scoped, not a single
    worker's. Other repositories are unaffected.
  - An unavailable or non-conforming engine skips dispatch for every repository that requires one,
    because no repository's policy can be executed.
  - Where the policy could not be used at all — the source unreadable, the file absent, unparseable,
    or invalid — retry is **backed off per repository** rather than attempted every tick. None of
    the four clears without a person acting, so retrying each `polling.interval_ms` produces load
    and log volume against a condition nothing is changing. The backoff schedule is
    `Implementation-defined` and MUST be documented, as the adjacent park-versus-retry choice
    already is. This is not the per-worker backoff the bullet below forbids: the unit here is the
    repository.
  - Each failure MUST be logged with the reason token naming its cause, so the four remain
    distinguishable in the record even though their disposition is not. Implementations SHOULD log
    transitions — the first failure, each backed-off retry, and recovery — rather than every
    evaluation, since logging each evaluation would defeat the backoff's purpose.
  - A policy that was loaded successfully and can no longer be read stays in force for runs already
    under way; new work for that repository is refused until it can be read again. A policy that was
    never loaded has no last-known-good and the refusal is immediate. That is the one axis on which
    the four causes' shared disposition splits, and it splits on history rather than on cause.
  - Keep the service alive and retry on a later tick. Do not convert to a per-worker backoff retry:
    a below-floor engine, a missing engine, and an invalid policy are configuration defects rather
    than transients, and backoff does not converge on them.
  - Persistent failures MAY be parked rather than retried indefinitely; the choice is
    `Implementation-defined` and MUST be documented.

- Node provisioning failures (`node_provisioning_failures`; OPTIONAL extension, Section 9.11):
  - Skip the affected dispatch scope and retry on a later tick, mirroring repository provisioning
    above; keep the service alive and do not convert to a per-worker backoff retry.
  - Persistent node-scheduler authentication or invalid-placement-configuration failures MAY be
    parked rather than retried indefinitely; the choice is `Implementation-defined` and MUST be
    documented.

- Executor bring-up failures (`executor_bring_up_failures`; OPTIONAL extension, Section 9.11):
  - Fail-closed and run-fatal: the run MUST NOT proceed without its sandbox, per-run broker socket,
    and credential-less agent (Section 9.6). The orchestrator MAY re-dispatch onto a fresh node
    (Section 8.4) but MUST NOT run the agent credential-exposed.

- Token budget exhaustion (OPTIONAL extension, Section 8.8):
  - Park the issue (`token_budget_exceeded`); do not convert to a backoff retry.

- Tracker candidate-fetch failures (`tracker_failures`):
  - Skip this tick.
  - Try again on next tick.

- Reconciliation state-refresh failures (`tracker_failures`):
  - Keep current workers.
  - Retry on next tick.

- Dashboard/log failures (`observability_failures`):
  - Do not crash the orchestrator.

### 14.3 State Recovery Classes

Every field of the Orchestrator Runtime State (Section 4.1.8) — any state introduced by an OPTIONAL
extension, and any state Core behavior requires an implementation to hold beyond the fields Section
4.1.8 enumerates — MUST be assigned exactly one recovery class, and the assignment MUST be
documented in the implementation's Conformance Statement (Section 19).

Note: the enumeration in Section 4.1.8 is not closed. Core behavior defined elsewhere in this
document MAY require state it does not list — a park record for either park-versus-retry choice
Section 14.2 leaves open, a counter satisfying the generation non-reuse requirement in Section 8.4,
the process identity and per-process counter `run_id` composes from (Sections 4.1.5, 16.1, 16.4),
and the (issue, target) record bounding Section 9.7's refusal comment are the cases this document
creates today. The last cannot be `Reconstructable`, no tracker read returning comments (Section
11.1); as `Ephemeral`, its reset consequence is one repeated refusal comment per restart. Such state
is governed by this section on the same terms as a listed field: exactly one class, documented, and
where the class is `Ephemeral`, its reset consequence documented with it. The class governs what
happens to the value across a process restart and when a current value is unavailable.

- `Reconstructable` (`R`)
  - An authoritative source of truth lives outside the orchestrator (config, tracker state, the VCS,
    or the workspace). The value is rebuilt at startup by reconciliation and polling.
  - MUST NOT be persisted as a primary copy: the external source is authoritative, and a stored copy
    risks diverging from it.
- `Ephemeral` (`E`)
  - No external source of truth, but loss is harmless or self-correcting. The value is reset at
    startup.
  - The reset consequence MUST be documented (for example, retry backoff restarts from the first
    attempt).
- `Cached external signal` (`C`)
  - The authoritative source is an external, account-wide provider interface that is not exposed by
    every agent and is only intermittently reachable.
  - The most recent successfully fetched value (the last-known-good) MUST be carried across a
    failed refresh: a refresh that fails MUST NOT replace it. Carrying it across a process restart
    requires a store, and such storage is OPTIONAL. Where a store backs the field, the value MUST be
    restored before any decision that enforces on it. When no store is configured, the field starts
    `UNKNOWN` and the implementation MUST document its degradation (for example, that the consuming
    extension's `UNKNOWN` policy governs every decision until the first reading of the new process
    arrives).
  - A value carries an age; once it is older than its configured staleness bound it is promoted to
    an explicit `UNKNOWN`. `UNKNOWN` MUST be represented distinctly from any in-band value — in
    particular it MUST NOT be modeled as `0`.
  - Behavior on `UNKNOWN` is a configured policy: fail-open (proceed) or fail-closed (pause). An
    implementation MAY distinguish a permanently `UNKNOWN` signal (the agent exposes no such
    interface) from a transiently `UNKNOWN` one (a temporary block); a permanently `UNKNOWN` signal
    SHOULD default to fail-open. A restored value is a reading; a restore that produced none is not,
    so an `UNKNOWN` that has never held a reading in this process is a different condition from one
    whose reading aged past the bound, and only the second can be a temporary block.
  - Where no configured refresh path can produce a reading while the consuming extension's response
    to `UNKNOWN` is in force, that response MUST NOT be allowed to stop the only path that would
    produce one, and what the extension releases MUST be no wider than obtaining a reading requires.
    The only source of readings is then the in-band path, which the extension's own response
    prevents from running. The rule is stated over whether a reading can arrive rather than over
    whether one has been held: a restored value already older than its bound, and an idle deployment
    whose snapshot aged out with nothing running, both have a reading behind them and neither has
    any way to obtain the next one. How much is released is the consuming extension's to state
    (Section 8.9 for provider quota); this section classifies state and fixes no dispatch quantity.
- `Durable` (`D`)
  - Symphony-attributed accounting with no external source, where resetting the value is harmful
    (for example, it would grant a partially-spent issue a fresh budget).
  - The value MUST be persisted and restored before any decision that enforces on it. Re-applying a
    usage report MUST be idempotent — keyed by an absolute snapshot rather than added
    incrementally — so a restart can neither double-count nor lose spend.
  - Durable storage is OPTIONAL. When no store is configured, the implementation MUST document its
    degradation (for example, decline enforcement, or fall back to `Ephemeral` with the stated risk
    that the counter resets on restart).

`Reconstructable` and `Ephemeral` are the default character of the service; `Durable` is the narrow
exception that an OPTIONAL accounting or budgeting extension introduces, and `Cached external
signal` is introduced by an OPTIONAL provider-quota extension. Core conformance requires only that
every runtime-state field has a documented class; it does not require any durable store.

The OPTIONAL daemon task list (Section 8.10) is another consumer of this taxonomy: it is
`Reconstructable` where write-through materializes it into the tracker (the tracker is the source of
truth) and `Durable` (idempotent re-seed, keyed by task `id`) where the tracker cannot hold
structured tasks or write-through is off; it is never `Ephemeral` by default.

### 14.4 Partial State Recovery (Restart)

Scheduler state is `Reconstructable` or `Ephemeral` (Section 14.3) and is therefore held in memory:
it is rebuilt or reset at startup rather than restored from a durable store. State whose class
provides for restoration is restored across a restart: `Durable` state, and `Cached external signal`
state where a store backs it, both introduced by OPTIONAL extensions.
Restart recovery means the service can resume useful operation by polling tracker state and reusing
preserved workspaces. It does not mean retry timers, running sessions, or live worker state survive
process restart.

After restart:

- No retry timers are restored from prior process memory.
- No running sessions are assumed recoverable.
- Any `Durable` state (Section 14.3) configured by an OPTIONAL extension is restored from its store
  before that extension enforces on it; with no store, the extension degrades as documented.
- Any `Cached external signal` state (Section 14.3) configured by an OPTIONAL extension is restored
  from its store before that extension enforces on it; with no store, the field starts `UNKNOWN` and
  the extension applies its documented `UNKNOWN` policy.
- Service recovers by:
  - startup terminal workspace cleanup
  - fresh polling of active issues
  - re-dispatching eligible work

Remote executors (OPTIONAL, Section 9.11) add durable run state that local execution does not need.
In remote mode the orchestrator maintains a *run registry* — a `Durable`-class mapping (Section 14.3)
from each in-flight run to its issue, its repository, and its node. The repository is carried for
the same reason the running entry carries it (Sections 4.1.8, 8.7): a run reattached after a restart
or a moved node is checked against the standing conditions like any other, and the registry is the
only left-hand side that check has. On restart the orchestrator reconciles in-flight remote runs by
re-querying the node-scheduler for the current endpoint (`lookup_by_run_id`) and reattaching across
the seam, where the executor replays buffered events (Section 10). This is the one case where a
running session is recoverable, and it is scoped to remote mode: local execution keeps the
reconstruct-from-tracker/filesystem recovery above, with no running session assumed recoverable.

### 14.5 Operator Intervention Points

Operators can control behavior by:

- Editing a repository's `WORKFLOW.md` (its prompt template and in-sandbox hooks). The artifact is
  repository-owned, so the edit is made in the repository and takes effect for work started after it
  reaches the run's working tree; it is not watched (Sections 5.1, 6.2).
- Editing a repository's `repo.policy.toml` (its Way of Working: the host-side hook halves and the
  bound on every half, the action-policy edges, the transitions, and the branch-name pattern). It is
  repository-owned and not watched either, and takes effect for work started after the edit reaches
  the policy source (Sections 5.6, 6.2, 15.4).
- Editing the operator policy config, whose changes are detected and re-applied without restart
  according to Section 6.2.
- Changing issue states in the tracker:
  - terminal state -> running session is stopped and workspace cleaned when reconciled
  - non-active state -> running session is stopped without cleanup
- Removing a required label from an issue, or changing its assignment away from the configured
  `tracker.assignee` -> running session is stopped, the claim released, no retry armed, and the
  workspace left in place when reconciled (Sections 5.3.1, 8.5). Against an issue queued for retry
  rather than running, the same edit stops the re-dispatch: the fire tests the condition, dispatches
  nothing, and releases the claim, so the effect arrives when the backoff elapses rather than on the
  next tick (Sections 8.2, 8.4)
- Editing the routing mapping so the issue no longer routes to the repository its run was dispatched
  to -> the same disposition, and the workspace left behind stays under the old repository's key
  (Sections 8.5, 8.7, 9.1)
- Deleting an issue from the tracker -> the running session is **not** stopped. Reconciliation
  leaves a run whose id the refresh no longer answers for untouched, because an unanswered id is
  not a revocation (Section 8.5), so the worker runs until it exits on its own. Moving the issue to
  a terminal state is the intervention that stops the run and cleans its workspace
- Restarting the service for process recovery or deployment (not as the normal path for applying
  workflow config changes).

## 15. Security and Operational Safety

### 15.1 Trust Boundary Assumption

Each implementation defines its own trust boundary.

Operational safety requirements:

- Implementations SHOULD state clearly whether they are intended for trusted environments, more
  restrictive environments, or both.
- Implementations SHOULD state clearly whether they rely on auto-approved actions, operator
  approvals, stricter sandboxing, or some combination of those controls.
- Workspace isolation and path validation are important baseline controls, but they are not a
  substitute for whatever approval and sandbox policy an implementation chooses.
- The coding agent runs inside the sandbox defined in Section 9.6, and credentials stay outside it;
  privileged side effects happen only through the broker (Section 10.8).

### 15.2 Filesystem Safety Requirements

Mandatory:

- Workspace path MUST remain under configured workspace root.
- Coding-agent cwd MUST be the per-issue workspace path for the current run.
- Workspace directory names MUST use sanitized identifiers.

RECOMMENDED additional hardening for ports:

- Run under a dedicated OS user.
- Restrict workspace root permissions.
- Mount workspace root on a dedicated volume if possible.

### 15.3 Secret Handling

- Secrets are resolved through a secret-provider interface. A file provider (reading from a
  permission-restricted path) is REQUIRED; additional providers (OS keyring, external secret
  managers) MAY be offered as extensions. Environment variables MUST NOT be used as a secret channel
  into the agent.
- Secrets MUST NOT cross into the agent sandbox: not through its environment, its filesystem, or the
  broker channel. Symphony MAY consume standard credential mechanisms (including environment
  variables and tool-native credential files) in its own process, but MUST scrub every
  secret-bearing environment variable before starting the agent sandbox.
- The outward credentials have a **scope**, and it is configured rather than implied. An operator MAY
  configure `vcs.git_credential` and `vcs.forge_credential` per repository, as
  `repository.<name>.vcs.git_credential` and `repository.<name>.vcs.forge_credential` (Sections
  5.3.7, 6.4); where a repository configures none, the orchestrator-level value applies, which is
  the behavior a deployment configuring nothing already has. An implementation MUST support the
  per-repository configuration even though an operator need not use it — otherwise the
  recommendation below is one a multi-tenant operator cannot satisfy on a conforming
  implementation. A deployment whose orchestrator serves repositories under different ownership
  SHOULD partition.
  - Two distinct failures motivate it. A forge meters a **credential**, not a repository, so
    repositories sharing one are one spender to the code host and a runaway loop in one exhausts the
    budget of every other; the budget guard (Section 8.11) can observe and pause on that but cannot
    separate it, because the budgets are not separate. And a credential reaching every repository the
    orchestrator serves is one whose compromise reaches every repository the orchestrator serves.
  - This is orthogonal to the secret-isolation invariant below, which governs **where** a credential
    goes — never into the agent sandbox, only into the executor's broker context. That invariant
    holding perfectly does not bound **how much** a single leaked value unlocks; the two properties
    are independent and this clause addresses the second.
  - Per-agent and per-session credentials are **not** required. The forge meters a credential and the
    observed unit of contention is the repository; minting one per run would require an issuance,
    rotation and revocation lifecycle this specification does not define and should not acquire as a
    side effect of a budget-isolation requirement.
- `$VAR` indirection is retained only for non-secret path values, not for secrets.
- Do not log API tokens or secret values.
- Validate presence of secrets without printing them.
- The secret model splits into two classes:
  - **Outward credentials** — VCS, Forge, and tracker credentials. These are broker-mediated and are
    the subject of the secret-isolation invariant: they never enter the agent sandbox and are used
    only in the executor's broker context (Section 10.8).
  - **Repo-internal integrity values** — repository-owned values a host-side hook needs in its
    environment (for example a gate-cache HMAC key). These are *not* outward credentials: they are
    supplied to a host-side hook (sourced from `repo.policy.toml`, Section 15.4) and are not
    broker-mediated. Symphony ships no such value; whether one exists lives in the repository's wired
    hooks.
- When the executor is remote (Section 9.11), Symphony resolves the run's outward credentials through
  the secret-provider interface and delivers them directly to the executor over a mutually
  authenticated channel; the node-scheduler bootstraps the trust material but is never on the secret
  path. The invariant is unchanged wherever the executor runs: the secret reaches the executor's
  broker context only (Section 10.8), never the agent sandbox (Section 9.6).
- Text Symphony captures from a subprocess it runs — the agent's messages and notifications
  (Section 10.4) and a host-side hook's output (Section 15.4) — is untrusted content, not a
  secret-typed value. The rules above bind values Symphony resolves; an agent that echoes a
  credential into its own message produces ordinary text, and by the time it reaches the process
  nothing distinguishes it from any other message.
- Captured subprocess text MUST be redacted of the run's resolved secret values where it enters the
  process, before it reaches orchestrator state (`last_message`, Section 4.1.6), a log sink, or a
  durable agent-session transcript. The obligation is discharged at that ingest boundary rather than
  at each surface that publishes the text, so every consumer inherits it: the log sinks
  (Section 13.2), the runtime snapshot (Section 13.3), any human-readable status surface
  (Section 13.4), any humanized summary (Section 13.7), and the OPTIONAL HTTP API (Section 13.8.2),
  which is reachable over the network rather than only on the operator's host. These fields are
  observability data and not orchestration inputs (Sections 13.4, 13.7, 13.8), so redacting them
  cannot change behavior.
- The redaction mechanism is `Implementation-defined` above a floor: an implementation MUST replace
  at least every exact occurrence of the secret values this run resolved through the
  secret-provider interface — outward credentials, and any repo-internal integrity value supplied
  to a host-side hook — and MUST document the mechanism and the marker it substitutes (Section 19).
  Pattern or heuristic matching over captured text MAY be added but MUST NOT replace the
  known-value floor: a pattern has both false positives and false negatives, so an implementation
  shipping only one cannot state what it guarantees.
- Redaction is partial by construction and MUST NOT be presented as complete. It does not reach a
  derived form — an encoding of a credential, or one the agent paraphrases — and it cannot reach a
  secret Symphony never resolved, such as one the agent reads out of repository or tracker content,
  because no value exists to match against. Those residuals are governed by the trust boundary and
  harness hardening (Sections 15.1, 15.5). They are why the secret-isolation invariant remains the
  primary control — the credential is never in the sandbox to begin with (Sections 9.6, 10.8) — and
  redaction its backstop for the paths that invariant does not cover.

### 15.4 Configuration Trust Sourcing and Hook Safety

Repository-owned configuration is trusted by *where it is sourced from*, not by an immutability flag.
The agent can edit the worktree and can commit, so Symphony sources each part of a repository's Way of
Working from the revision that makes it safe:

- Host-side-executed Way of Working — host-side hooks, the operation flow, and the branch-name
  pattern (`repo.policy.toml`, Section 5.6) — is read from the **policy branch**
  (`vcs.policy_branch`, Section 9.7), which the operator names and which is not the branch pull
  requests target. Two properties make it trustworthy, and they are separate:
  - The agent cannot push to it. The scope guard permits no branch but the run's work branch
    (Section 10.8), and the engine pins every push refspec to that branch (Section 9.9), so no
    push the agent can request reaches the policy branch. This holds without configuration.
  - Nothing Symphony merges reaches it. No pull request Symphony creates or merges targets the
    policy branch (Section 9.10), so an agent's work cannot arrive there by being reviewed and
    landed either.
  Way-of-Working trust therefore equals policy-branch trust, and the policy branch is a branch the
  service only reads.

  The policy branch MUST be one the agent cannot write to by any route. The two properties above
  close the routes this specification defines; how an implementation establishes that no other route
  exists — branch protection, repository permissions, or a mirror the service alone can write —
  is `Implementation-defined` and MUST be documented.

  Important nuance: this is why the policy branch is separate from the pull-request target rather
  than defaulted to it. Landing pull requests on the target is what Symphony is for, so a target
  that were also the trust root would be a branch the service writes to on every issue it completes,
  leaving Way-of-Working trust resting on each reviewer noticing a host-side hook change in a diff
  otherwise about product code.

  An operator MAY set `vcs.policy_source = "target_branch"` and accept exactly that, which suits a
  deployment with no second party — a solo developer, or a repository nobody outside the operator
  can open a pull request against. Three things are given up and none is recoverable by other
  configuration: the merge path to the trust root reopens, so a host-side hook change that survives
  review executes with the operator's credentials on the next run; any per-branch policy section
  becomes authorable by whoever can land a pull request; and the repository loses the ability to
  state its own pull-request target, since the target is what says where the Way of Working is read
  from — so the issue or `vcs.base_branch` MUST supply one, whatever the operation (Section 9.7).
  All three are consequences of the mode rather than defects in it, which is why the specification
  states them here rather than warning against the choice.

  Whether an implementation supports `target_branch` is `Implementation-defined`, and an
  implementation MUST document it. One that supports the mode MUST behave as Section 9.7 and this
  section state; one that declines it refuses it at dispatch preflight with
  `unsupported_policy_source` (Section 6.3). `policy_branch` is always supported. Declining is
  permitted because an implementation that cannot be configured into the mode guarantees, to anyone
  checking its configuration, that no configuration puts the trust root on a branch the service
  merges into.
- In-sandbox parts — the `WORKFLOW.md` prompt, the in-sandbox halves of its `hooks.workspace`
  lifecycle hooks, and the `hooks.engine` units the `before:commit` gate/scan runs — are read from
  the **worktree**: the working tree the run acts in, at the pointer Section 5.1 resolves, so the
  revision an in-sandbox part is read from is one a reader can point at. An agent edit to one of
  them is harmless: each runs inside the sandbox without credentials or host access, and running a
  pull request's own gate change against that pull request is correct. That is a property of what
  these parts are and not of the artifact holding them, so a value the host acts on is outside it —
  which is why the bound on a hook is sourced with the host-side parts and not here.

Each artifact is read from exactly one revision, which is what makes "sourced by trust" checkable
rather than a rule about parts of a file. A hook's execution context follows the artifact that
declares it — `repo.policy.toml` host-side, `WORKFLOW.md` in-sandbox — so nothing declares a context
that could disagree with where it was read from (`VCSX-CONTRACT.md`).

Symphony reads `WORKFLOW.md` host-side, out of the workspace directory, as **data** — the
read/execute distinction stated below for a host-side hook, which MAY read the workspace and MUST
NOT execute from it. What the file declares is then run where it belongs: an in-sandbox hook half's
body is handed to the sandbox, and the prompt body is rendered into a prompt Section 5.4 already
governs as untrusted content. Reading worktree content host-side grants that content no host
execution.

The gate's *declaration* being in `WORKFLOW.md` does not put the gate in the agent's gift. The
`[policy]` edge that invokes it stays in `repo.policy.toml` and is read from the policy branch, so
the agent can change what the gate does and not whether it runs. That is the division the trust
model wants: control flow trusted, in-sandbox bodies not.

Hook implications:

- Host-side hooks (`repo.policy.toml`, policy-branch-sourced) are trusted and run on the host
  outside the sandbox; they MAY receive repo-internal integrity values (Section 15.3) but never
  place outward credentials in the agent's reach.
- The **unit** a host-side hook runs — the program the hook's declaration names — is resolved from
  the policy branch and MUST NOT be resolved from the working tree. Sourcing the declaration from a
  branch the agent cannot reach establishes nothing if the program it names is one the agent writes,
  so the trust the declaration carries extends to the unit or it does not exist. How an
  implementation resolves a host-side unit is `Implementation-defined` and MUST be documented.
- A host-side hook MAY **read** the workspace and MUST NOT **execute** from it. The distinction is
  what keeps the category useful: a content scan or a build check exists to inspect the working
  tree, and it can do so on content the agent controls precisely because it is being read as data
  rather than run as code.
- Working directories differ by execution context, which is what keeps the rule above from being
  defeated by accident:
  - An in-sandbox hook runs with the workspace directory as its working directory.
  - A host-side hook does not. It receives the workspace path as an argument or environment value,
    so a relative invocation inside it resolves against the policy branch rather than against
    agent-written content. This matters for a workspace lifecycle hook (Section 5.3.4) as much as
    for a `[hooks]` unit: the body is an inline script, trusted when policy-branch-sourced, but a
    relative command inside it would otherwise reach the working tree.
- Hook output SHOULD be truncated in logs.
- Hook timeouts are REQUIRED to avoid hanging the orchestrator.
- The **bound** on a workspace hook — `hooks.workspace.timeout_ms` (Section 5.3.4) — is read from
  the policy source and bounds both halves; a `timeout_ms` in `WORKFLOW.md` MUST NOT be honored. The
  bound is not a body that runs somewhere: the executor waits on the in-sandbox half from the host
  exactly as it does on the host-side one (Section 3.1), so a bound declared in the worktree would
  be a bound the bounded thing sets, and a hook that hangs and a hook whose ceiling was raised to a
  day would be the same hook. It would disarm as readily as it extends: a one-millisecond bound
  times out the host-side `after_run` or `before_remove` half, whose failure Section 9.4 logs and
  ignores, so a trusted teardown would not run and nothing would fail. The engine refuses the
  equivalent repository-declared key outright, on this reasoning and because it never learns which
  revision a value came from (`VCSX-SPEC.md`); Symphony reads each artifact from exactly one
  revision, which is what lets it keep the key on the trusted revision instead of removing it.

Important boundary: the two rules above are about the *host-side* half only. An in-sandbox hook's
unit is worktree-sourced and remains so, because it runs where the agent already has full control
and holds no credentials. What an agent gains by rewriting one is the defeat of a hygiene control,
not reach into credentialed work — the broker already exposes the credentialed operations a policy
edge could dispatch (Section 10.8), so steering a gate obtains nothing asking would not.

### 15.5 Harness Hardening Guidance

Running coding agents against repositories, issue trackers, and other inputs that can contain
sensitive data or externally-controlled content can be dangerous. A permissive deployment can lead
to data leaks, destructive mutations, or full machine compromise if the agent is induced to execute
harmful commands or use overly-powerful integrations.

Implementations SHOULD explicitly evaluate their own risk profile and harden the execution harness
where appropriate. This specification intentionally does not mandate a single hardening posture, but
implementations SHOULD NOT assume that tracker data, repository contents, prompt inputs, or tool
arguments are fully trustworthy just because they originate inside a normal workflow.

Possible hardening measures include:

- Tightening the selected adapter's approval and sandbox settings described elsewhere in this
  specification instead of running with a maximally permissive configuration.
- Adding external isolation layers such as OS/container/VM sandboxing, network restrictions, or
  separate credentials beyond the adapter's built-in policy controls.
- Filtering which Linear issues, projects, teams, labels, or other tracker sources are eligible for
  dispatch so untrusted or out-of-scope tasks do not automatically reach the agent.
- Constraining brokered tracker operations to the intended project/issue scope, rather than exposing
  general workspace-wide tracker access (the broker enforces authorization scope by default; see
  Section 10.8).
- Reducing the set of client-side tools, credentials, filesystem paths, and network destinations
  available to the agent to the minimum needed for the workflow.

The correct controls are deployment-specific, but implementations SHOULD document them clearly and
treat harness hardening as part of the core safety model rather than an optional afterthought.

## 16. Reference Algorithms (Language-Agnostic)

Every `engine.*` dispatch below distinguishes two layers of failure, because they are two failure
classes with two dispositions (Sections 14.1, 14.2). An invocation that produced no readable result
envelope, or one whose status reports that the policy did not run, is `engine_invocation_failures`:
nothing ran, so there is no operation result to classify — the boundary Section 14.1 states for
that class. A result the policy produced is classified by the operation's own domain: a `provision`
result reporting failure is `repository_provisioning_failures`, and a back-merge result reporting a
conflict is an operation outcome the action-policy machine owns (Section 9.12). The distinction
costs nothing to make. The engine's invocation contract fixes four status-bearing exit codes and
states that any other code means no result at all, so a caller separates the two without parsing
(`VCSX-CONTRACT.md`, `VCSX-SPEC.md` Sections 8.2, 8.3) — the same evidenced-result discipline
Section 10.7 requires of an agent adapter, applied to the subprocess it cites as the model. A call
site added below inherits this rule rather than restating it.

### 16.1 Service Startup

```text
function start_service():
  configure_logging()
  start_observability_outputs()

  # The operator policy config is the one configuration artifact this process holds locally, so it
  # is the one that is watched (Section 6.2). Each repository's repo.policy.toml and WORKFLOW.md are
  # read once at the start of each unit of work instead, from the policy source and from the run's
  # own working tree (Sections 5.1, 9.7).
  start_policy_config_watch(on_change=reload_and_reapply_policy_config)

  # Establish an identity for this process, distinct from that of any previous process of the same
  # deployment. run_id (Section 4.1.5) composes from it, so this is where its across-restart
  # uniqueness comes from: an orchestrator whose own state cannot see the process boundary still
  # satisfies the property. How the value is derived is Implementation-defined and MUST be
  # documented (Section 19); the specification fixes the distinction it must make, not the
  # mechanism.
  establish_process_identity()

  state = {
    poll_interval_ms: get_config_poll_interval_ms(),
    max_concurrent_agents: get_config_max_concurrent_agents(),
    running: {},
    claimed: set(),
    retry_attempts: {},
    completed: set(),
    agent_totals: {input_tokens: 0, output_tokens: 0, total_tokens: 0, seconds_running: 0},
    provider_rate_limits: null
  }

  state = restore_cached_and_durable_state(state)

  validation = validate_dispatch_config()
  if validation is not ok:
    log_validation_error(validation)
    fail_startup(validation)

  startup_terminal_workspace_cleanup()
  schedule_tick(delay_ms=0)

  event_loop(state)
```

`restore_cached_and_durable_state` overlays class `Cached external signal` and `Durable` fields
(Section 14.3) from their store when an OPTIONAL extension configures one; otherwise the zero/null
defaults above stand.

`establish_process_identity` fixes a value for this process that MUST differ from that of any
previous process of the same deployment. How it is derived is `Implementation-defined` and
implementations MUST document it (Section 19); the specification fixes the distinction the value
must make and not the mechanism, so no host, runtime, or framework property is required. It is what
`run_id` (Section 4.1.5) composes with a per-process counter, which is how a `run_id` an
orchestrator issues is distinct from every `run_id` an earlier process of the same deployment
issued — the property Section 9.11's `lookup_by_run_id` and Section 13.1's `origin_run_id` both rest
on, and one that state held only in memory cannot supply.

### 16.2 Poll-and-Dispatch Tick

```text
on_tick(state):
  state = reconcile_running_issues(state)

  validation = validate_dispatch_config()
  if validation is not ok:
    log_validation_error(validation)
    notify_observers()
    schedule_tick(state.poll_interval_ms)
    return state

  issues = tracker.fetch_candidate_issues()
  if issues failed:
    log_tracker_error()
    notify_observers()
    schedule_tick(state.poll_interval_ms)
    return state

  # Routing is evaluated for every candidate ahead of the dispatch loop, at step 3 of the tick
  # sequence (Section 8.1), so the slot break below cannot reach the report: an ambiguity is owed
  # for an issue that fails none of Section 8.2's conditions over the record, whatever the
  # instance's own state (Section 8.7). dispatch_issue does not report it again (Section 16.4).
  for issue in issues:
    routed = route_issue(issue)
    if routed.ambiguous and record_conditions_hold(issue):
      log_routing_ambiguous(issue, routed.matched)

  for issue in sort_for_dispatch(issues):
    if available_slots(state) == 0:
      break

    if should_dispatch(issue, state):
      state = dispatch_issue(issue, state, attempt=null)

  notify_observers()
  schedule_tick(state.poll_interval_ms)
  return state
```

### 16.3 Reconcile Active Runs

```text
function reconcile_running_issues(state):
  state = reconcile_stalled_runs(state)

  running_ids = keys(state.running)
  if running_ids is empty:
    return state

  refreshed = tracker.fetch_issue_states_by_ids(running_ids)
  if refreshed failed:
    log_debug("keep workers running")
    return state

  for issue_id in running_ids:
    # The loop is over the ids the refresh was asked about, not over the records it returned, so an
    # id it did not answer for is a case rather than an iteration that never happens (Section 8.5).
    issue = find_by_id(refreshed, issue_id)
    if issue is null:
      # Same disposition as the whole-fetch failure above, on the same reasoning: a refresh that
      # did not answer for an id is not a tracker that revoked it. Section 16.6 covers itself the
      # same way, with `refreshed_issue[0] or issue`.
      log_debug("no refreshed record; keep worker running")
      continue

    # Membership is tested on both sides after normalization (Section 4.2), never on the raw
    # tracker spelling.
    issue_state = normalize_state(issue.state)
    if issue_state in normalize_states(terminal_states):
      state = terminate_running_issue(state, issue.id, cleanup_workspace=true)
    else if issue_state in normalize_states(active_states):
      # Section 8.2's conditions over the record and Section 8.7's routing condition are standing:
      # re-evaluated here on every refresh rather than once at dispatch. Tested before the snapshot
      # is written, so a run that has lost one is stopped against the record that lost it. The
      # routing half compares a fresh evaluation of the mapping against the entry's own
      # `repository` (Section 16.4) - never against a second evaluation of the same mapping, which
      # would agree with itself and see nothing (Section 6.2).
      standing = standing_conditions_hold(state.running[issue.id], issue)
      if standing.holds:
        state.running[issue.id].issue = issue
      else:
        # Reported naming the condition that failed. The branches beside this one need no report:
        # an operator reads their cause off the issue (Section 8.5).
        log_standing_condition_loss(issue, standing.failed)
        state = terminate_running_issue(state, issue.id, cleanup_workspace=false)
    else:
      state = terminate_running_issue(state, issue.id, cleanup_workspace=false)

  return state
```

```text
function reconcile_stalled_runs(state):
  # Part A of Section 8.5. A stall timeout of zero or less disables detection entirely.
  if config.codex.stall_timeout_ms <= 0:
    return state

  for issue_id in keys(state.running):
    running_entry = state.running[issue_id]
    reference = running_entry.last_timestamp or running_entry.started_at
    if now_utc() - reference <= config.codex.stall_timeout_ms:
      continue

    # Terminate first, then queue the retry here. The terminated worker's own exit reaches
    # on_worker_exit with no running entry and is a no-op there (Section 8.5), so this is the
    # single producer of a stalled run's retry.
    state = terminate_running_issue(state, issue_id, cleanup_workspace=false)
    state = schedule_retry(state, issue_id, next_attempt_from(running_entry), {
      identifier: running_entry.identifier,
      error: "stall timeout exceeded"
    })

  return state
```

```text
function terminate_running_issue(state, issue_id, cleanup_workspace):
  running_entry = state.running.remove(issue_id)
  if missing:
    return state

  # The accounting moves here with the removal. An exit the orchestrator initiated is a no-op in
  # on_worker_exit (Section 8.5), so this is where a terminated run's runtime is counted; without
  # it every reconciliation-terminated run would drop out of agent_totals.
  state = add_runtime_seconds_to_totals(state, running_entry)

  # The claim was held for the run whose entry was just removed, so it comes off with it
  # (Section 8.5). Where a caller arms a retry for the same issue - Part A's stall path above -
  # schedule_retry takes the claim back, which is why that path terminates first and arms second.
  # The early return above releases nothing, so a second call releases nothing it did not hold.
  state.claimed.remove(issue_id)

  terminate_worker(running_entry.worker)
  if cleanup_workspace:
    # The entry's own repository, not a re-evaluation of the mapping: Section 9.1 keys the per-issue
    # path by repo_key, so a run whose issue re-routed mid-flight would otherwise have the tree it
    # never used removed and the tree it worked in left behind (Sections 8.7, 16.4).
    # The worker was terminated above, so this run's sandbox is gone: the removal runs the host-side
    # before_remove half only, and the in-sandbox half is skipped and logged (Section 9.4).
    # A worker terminated before its after_create halves completed leaves an uncreated directory,
    # which is discarded with no before_remove half in either context (Sections 9.2, 9.4).
    cleanup_workspace_for(running_entry.repository, issue_id)

  # No retry is scheduled here. Part A of Section 8.5 queues its own after terminating; Part B
  # queues none, for any of its branches.
  notify_observers()
  return state
```

### 16.4 Dispatch One Issue

```text
function dispatch_issue(issue, state, attempt):
  # Ensure the repository's shared object store exists before a per-issue working tree is derived
  # from it (Section 9.7). Host-side and credentialed, performed by the engine, never by the agent.
  # repo_of(issue) is Section 8.7's mapping evaluated over the normalized record: the union of the
  # `repository` entries' routing rules (Section 5.3.7). It returns the issue's Repository Key
  # (Section 4.2), which the running entry below records and the workspace path carries.
  if repo_of(issue) is not exactly one repository:
    # Unrouted, or matched to several (Section 8.7). Not reported here - both callers have already
    # reported an ambiguity (Sections 16.2, 16.7) - and nothing is claimed, so the issue stays a
    # candidate a later tick evaluates again, and a retry fire's issue stays released
    # (Section 14.2).
    return state
  store = ensure_object_store(repo_of(issue))
  if store failed:
    # Two classes reach here and neither is per-worker (Section 14.1): a provisioning result the
    # engine produced is Repository Provisioning Failures, and an invocation that produced none is
    # Engine Invocation Failures. Both skip this dispatch and leave the issue unclaimed so a later
    # tick retries it. They differ in how far the skip reaches, which Section 14.2 states rather
    # than this site - an unavailable or non-conforming engine suppresses dispatch for every
    # repository that requires one, not only for this one.
    log_object_store_failure(repo_of(issue), store)
    return state

  # Hand the run to an executor across the orchestrator↔executor seam (Section 3.1). Locally the
  # executor runs in-process, as below. When a remote node-scheduler is configured
  # (compute.kind != local, Section 9.11), dispatch first acquires a node (request_node) and brings up
  # the executor; the issue is `Provisioning` (Section 7.1) until it is ready, and node-provisioning
  # or bring-up failures are recovered per Section 14.2 rather than as a per-worker spawn failure.

  # The run attempt's identity, composed before the worker exists so the entry below carries it
  # from the moment it is written rather than from a value reported back later: no window remains
  # in which a message from this run cannot be decided (Section 8.5). next_run_id() composes the
  # process identity established in Section 16.1 with a per-process counter; that counter is Core
  # state Section 4.1.8 does not enumerate and Section 14.3's note governs.
  run_id = next_run_id()

  worker = spawn_worker(
    fn -> run_agent_attempt(issue, attempt, run_id, parent_orchestrator_pid) end
  )

  if worker spawn failed:
    return schedule_retry(state, issue.id, next_attempt(attempt), {
      identifier: issue.identifier,
      error: "failed to spawn agent"
    })

  # This entry exists from here until the run ends, including through a remote node acquisition
  # performed inside the worker (Section 16.6): `Provisioning` is a phase of it, not a state before
  # it (Section 7.1). It is what running_count counts (Section 8.3), so the slot is held from
  # dispatch rather than from the first agent turn.
  state.running[issue.id] = {
    run_id,
    # The repository repo_of(issue) selected, recorded once here rather than recomputed later. It
    # is the left-hand side of reconciliation's routing test (Sections 8.7, 16.3): recomputing both
    # sides evaluates the same mapping twice and agrees with itself, which is blind to the reload
    # (Section 6.2) the test exists to catch.
    repository: repo_of(issue),
    worker_handle,
    monitor_handle,
    identifier: issue.identifier,
    issue,
    session_id: null,
    pid: null,
    last_message: null,
    last_event: null,
    last_timestamp: null,
    input_tokens: 0,
    output_tokens: 0,
    total_tokens: 0,
    last_reported_input_tokens: 0,
    last_reported_output_tokens: 0,
    last_reported_total_tokens: 0,
    retry_attempt: normalize_attempt(attempt),
    started_at: now_utc()
  }

  state.claimed.add(issue.id)
  state.retry_attempts.remove(issue.id)
  return state
```

### 16.5 Ensure Repository Object Store

```text
function ensure_object_store(repo):
  # Host-side, credentialed; the agent never sees credentials (Section 15.3). Symphony decides when
  # provisioning runs and classifies its result; the engine performs it, and it is never delegated
  # to the agent. See Section 9.7.
  store_path = object_store_path(repo)          # host-side, outside the workspace root (Section 9.6)
  # No tree location: the store half alone. The per-issue tree is derived later (Section 16.6).
  result = engine.provision(repo, store_location = store_path)
  if result has no readable envelope or reports that the policy did not run:
    return engine_invocation_error(result)      # Engine Invocation Failures (Section 14.1)
  if result failed:
    return provisioning_error(result)           # Repository Provisioning Failures (Section 14.1)
  return store_path
```

The store path is host-side and `Implementation-defined` (for example a sibling of the workspace
root); implementations MUST document where it lives. `ensure_object_store` runs per repository ahead
of `provision_for_issue` (Section 16.4), so a provisioning failure is recovered repo-scoped
(Section 14.2) and no worker is spawned. An invocation failure is recovered through the same section
and no worker is spawned either, but not at the same scope: where the engine itself is unavailable
or non-conforming, the skip reaches every repository that requires one. Whether the engine creates
the store or refreshes an existing one is the engine's determination, not a branch Symphony takes.

The two halves guarantee different things, not only different work: this function maintains the
store, and a repository's own contents — including any tool the workspace depends on (Section 9.7) —
are present in a tree only after `provision_for_issue` derives one. A store that is current is not a
workspace an agent can be started against.

`provision_for_issue` dispatches the same operation naming both locations, so the per-issue tree is
derived from the store this function maintained. That re-runs the store half, which refreshes rather
than re-obtains (`VCSX-CONTRACT.md`) — a redundant acquisition per issue and never a second copy.
Implementations that want the redundancy gone MAY skip this function where the tick already ran it
for the repository; the acquisition is idempotent either way, which is why the skip is a permission
and not a requirement.

### 16.6 Worker Attempt (Workspace + Prompt + Agent)

```text
function run_agent_attempt(issue, attempt, run_id, orchestrator_channel):
  # Every message this function sends the orchestrator carries run_id, so a message from a run the
  # orchestrator has already replaced is distinguishable from one belonging to the live entry
  # (Section 8.5). That covers the agent_update sends below and the exit notification fail_worker,
  # fail_engine_invocation and exit_normal produce.
  # This is the executor's run (Section 3.1). Locally it runs in-process in the orchestrator's host;
  # remotely it runs on a node reached across the orchestrator↔executor seam (Section 9.11), where
  # `orchestrator_channel` is the network up-channel (buffered and replayed on reconnect) instead of
  # an in-process channel. The executor instantiates the sandbox, the per-run broker socket, and the
  # credential-less agent wherever it runs.
  # For a VCS-managed repository this dispatches the engine's provisioning operation naming both the
  # store location and the workspace path as the tree location, so the working tree is derived from
  # the store `ensure_object_store` maintained (Sections 9.2, 9.7, 16.5); for a non-VCS workspace it
  # is a bare directory. It is Section 9.2's steps 1 to 4: an uncreated directory is discarded and
  # created again, the completion record is durably cleared before the directory is created, and
  # workspace.created_now reports whether this call created it.
  workspace = workspace_manager.provision_for_issue(issue)
  if workspace failed:
    fail_worker(run_id, "workspace error")

  # The repository's WORKFLOW.md, read from the tree just derived, at the pointer
  # repository.<name>.workflow names (Sections 5.1, 5.3.7). It is read here rather than sent across
  # the seam, because the tree is the executor's and for a remote executor exists only on the node
  # (Section 10). A read or parse failure fails this attempt and blocks no other repository's
  # dispatches (Sections 5.5, 14.2).
  workflow = workflow_loader.read(workspace, repo_of(issue))
  if workflow failed:
    fail_worker(run_id, "workflow error")

  # Section 9.2's steps 6 and 7. The halves run here rather than inside provision_for_issue because
  # the in-sandbox half is declared in the WORKFLOW.md just read. Host-side first (Section 9.4); a
  # fatal half ends the attempt with the other unrun and no completion record written, so the
  # directory stays uncreated and the next attempt recreates it. The record is durable before
  # mark_created returns, so it is in place before any agent session starts below.
  if workspace.created_now:
    if run_hook("after_create", workspace.path) failed:
      fail_worker(run_id, "after_create hook error")
    if run_sandbox_hook("after_create", workspace) failed:
      fail_worker(run_id, "after_create hook error")
    workspace_manager.mark_created(workspace)

  # Bring the work branch up to date with base. This is the engine's back-merge operation
  # (Sections 9.7, 9.8); Symphony has no VCS adapter of its own. The arms below are this section's
  # rule at this call site. A conflict is the outcome of an operation that ran, owned by the
  # action-policy machine (Section 9.12) and postponed here - resolved later only if a push is
  # rejected - so it takes no arm and the attempt continues. The attempt continues past this call on
  # exactly three results: integrate:ok, integrate:up_to_date and the conflict. An invocation that
  # produced no result ran nothing to postpone, and continuing would start the agent against a work
  # branch never brought up to date with its base (Section 10.7); every other result ends the
  # attempt for the same reason.
  integration = engine.integrate(issue, workspace)
  if integration has no readable envelope or reports that the policy did not run:
    # Engine Invocation Failures (Section 14.1). Not fail_worker: that exit arms the per-worker
    # backoff Section 14.2 forbids for this class. This one releases the claim and arms nothing, so
    # the recovery is the repository's or the instance's - the next tick's ensure_object_store
    # re-discovers the condition and applies that section's disposition (Sections 8.5, 16.5, 16.7).
    fail_engine_invocation(run_id, "engine invocation error")
  if integration is integrate:base_mismatch:
    # An open pull request for the work branch targets a base other than the resolved target
    # (Sections 9.8, 9.10). Nothing was integrated, and the agent does not start against a pull
    # request this run cannot write to. Parked, not failed or retried (Section 14.2).
    park_run(run_id, "pr_identity_mismatch")
  if integration is not integrate:ok, integrate:up_to_date or integrate:merge_conflicts:
    # An operation that ran and refused, so not Engine Invocation Failures (Section 14.1): among
    # others integrate:failed, which includes a pull-request state the engine could not determine,
    # and the forge-reachability reasons integrate:rate_limited and integrate:forge_unavailable.
    # The work branch is not current with its base and, for those three, its pull request's base
    # was never checked, so the agent does not start. Failed with the reason surfaced (Section 9.12)
    # and retried with backoff (Section 16.7), which a forge-reachability reason clears by.
    fail_worker(run_id, "integrate error: " + integration.reason)

  # Both halves of the lifecycle point, host-side first (Section 9.4). The host-side call passes the
  # workspace as an argument rather than as a working directory (Section 15.4); the in-sandbox call
  # runs in this attempt's sandbox, where the workspace is the working directory. The short-circuit
  # is the control flow itself: fail_worker does not return, so a fatal host-side half leaves the
  # in-sandbox half unrun.
  if run_hook("before_run", workspace.path) failed:
    fail_worker(run_id, "before_run hook error")
  if run_sandbox_hook("before_run", workspace) failed:
    fail_worker(run_id, "before_run hook error")

  max_turns = config.agent.max_turns
  turn_number = 1
  continuation_ref = null  # first turn establishes the session lazily (Section 10.7)

  while true:
    # A brokered result that fails the run (scope_denied; Section 10.8) can arise outside a turn
    # too. The broker socket is mounted in the sandbox, which is scoped to the attempt (Section
    # 9.4), so an in-sandbox hook half or a process the agent left running can reach it before the
    # first turn or between turns. No turn starts for a run the broker has ended.
    if broker.run_failure is present:
      agent.release(continuation_ref)
      run_sandbox_hook_best_effort("after_run", workspace)
      run_hook_best_effort("after_run", workspace.path)
      fail_worker(run_id, "broker error: " + broker.run_failure.reason)

    # During each turn the agent uses the symphony broker CLI for privileged operations
    # (push, pull request, tracker writes); Symphony executes them host-side (Sections 10.8, 9.9).
    # First turn: full task prompt; continuation turns: continuation guidance (Section 10.3).
    prompt = build_turn_prompt(workflow.prompt_template, issue, attempt, turn_number, max_turns)
    if prompt failed:
      agent.release(continuation_ref)
      run_sandbox_hook_best_effort("after_run", workspace)
      run_hook_best_effort("after_run", workspace.path)
      fail_worker(run_id, "prompt error")

    turn_result = agent.run_turn(
      workspace=workspace.path,
      prompt=prompt,
      issue=issue,
      continuation_ref=continuation_ref,
      on_event=(msg) -> send(orchestrator_channel, {agent_update, issue.id, run_id, msg})
    )

    # A brokered result that fails the run (scope_denied; Section 10.8) arises inside the turn.
    # The broker answers that request and every later one from the run with the failure and
    # performs none of them, and the executor cancels the turn in flight (Section 10.7), so
    # run_turn returns here. Tested before turn_result: the cancelled turn's own outcome is not
    # the reason the run ends. The order is the other turn-loop failures' order.
    if broker.run_failure is present:
      agent.release(continuation_ref)
      run_sandbox_hook_best_effort("after_run", workspace)
      run_hook_best_effort("after_run", workspace.path)
      fail_worker(run_id, "broker error: " + broker.run_failure.reason)

    if turn_result failed:
      agent.release(continuation_ref)
      run_sandbox_hook_best_effort("after_run", workspace)
      run_hook_best_effort("after_run", workspace.path)
      fail_worker(run_id, "agent turn error")

    continuation_ref = turn_result.continuation_ref

    refreshed_issue = tracker.fetch_issue_states_by_ids([issue.id])
    if refreshed_issue failed:
      agent.release(continuation_ref)
      run_sandbox_hook_best_effort("after_run", workspace)
      run_hook_best_effort("after_run", workspace.path)
      fail_worker(run_id, "issue state refresh error")

    issue = refreshed_issue[0] or issue

    if issue.state is not active:
      break

    if turn_number >= max_turns:
      break

    turn_number = turn_number + 1

  # Teardown unwinds setup, so the in-sandbox half runs first (Section 9.4). It runs after the
  # release because the sandbox is scoped to the attempt and outlives the agent session
  # (Sections 9.4, 10.7); both halves are best-effort, so neither short-circuits the other.
  agent.release(continuation_ref)
  run_sandbox_hook_best_effort("after_run", workspace)
  run_hook_best_effort("after_run", workspace.path)

  # The broker stops serving the run's socket, so no request reaches it after the test below. A
  # brokered result that failed the run after the last turn - during the teardown above, or from a
  # process the agent left running - fails the worker here in place of the normal exit, and the
  # order is still the release, both after_run halves, then the failure (Section 10.8).
  broker.close()
  if broker.run_failure is present:
    fail_worker(run_id, "broker error: " + broker.run_failure.reason)

  exit_normal(run_id)
```

### 16.7 Worker Exit and Retry Handling

```text
function schedule_retry(state, issue_id, attempt, opts):
  # Section 8.4. Cancelling before replacing is what makes a fire from the previous arming stale
  # rather than merely early.
  existing = state.retry_attempts.get(issue_id)
  if existing is present:
    cancel_timer(existing.timer_handle)

  if opts.delay_type == continuation:
    delay = 1000
  else:
    delay = min(10000 * 2^(attempt - 1), config.agent.max_retry_backoff_ms)

  # Section 8.4 requires this value never to repeat for the issue while the process lives, which
  # is why it is not derived from the entry being replaced: retry handling removes that entry, and
  # a counter that restarts with it would repeat.
  generation = next_retry_generation(state, issue_id)

  state.retry_attempts[issue_id] = {
    issue_id: issue_id,
    identifier: opts.identifier,
    attempt: attempt,
    generation: generation,
    due_at_ms: now_utc() + delay,
    timer_handle: arm_timer(delay, on_retry_timer, issue_id, generation),
    error: opts.error
  }

  # Arming a retry takes the claim, so a RetryQueued issue is claimed by construction rather than
  # by inheritance from dispatch_issue - whose spawn-failure early return arms a retry for an issue
  # it never claimed (Section 16.4). Idempotent: the issue may already be claimed from dispatch.
  # The claim is held for this entry and comes off with it: on_retry_timer releases it when the fire
  # consumes the entry, and only a re-arm here or a dispatch takes it back.
  state.claimed.add(issue_id)
  return state
```

```text
on_worker_exit(issue_id, run_id, reason, state):
  running_entry = state.running.get(issue_id)
  if missing:
    # The orchestrator terminated this run itself and has already removed the entry, accounted
    # for its runtime, and decided what happens next (Section 8.5). Nothing is owed here: no entry
    # is the case where there is nothing to match.
    return state

  # Get, compare, then remove. A run the orchestrator replaced keeps sending, and its exit must
  # leave the live entry and its worker untouched - a comparison made after the removal has already
  # taken the entry it must not touch. Same shape as on_retry_timer below (Section 8.4).
  if run_id != running_entry.run_id:
    return state

  state.running.remove(issue_id)

  state = add_runtime_seconds_to_totals(state, running_entry)

  if reason == normal:
    state.completed.add(issue_id)  # bookkeeping only
    state = schedule_retry(state, issue_id, 1, {
      identifier: running_entry.identifier,
      delay_type: continuation
    })
  else if reason == engine_invocation_failures:
    # Section 14.1's Engine Invocation Failures. Section 14.2 scopes this class's recovery to the
    # repository or to the instance and forbids converting it to a per-worker backoff retry, so no
    # retry is armed and the claim comes off with the entry removed above - the releasing side of
    # Section 8.5's partition, and the disposition dispatch_issue already takes for the same class
    # one call earlier (Section 16.4). A later tick re-discovers the condition.
    state.claimed.remove(issue_id)
  else:
    state = schedule_retry(state, issue_id, next_attempt_from(running_entry), {
      identifier: running_entry.identifier,
      error: format("worker exited: %reason")
    })

  notify_observers()
  return state
```

```text
on_retry_timer(issue_id, generation, state):
  retry_entry = state.retry_attempts.get(issue_id)
  if missing:
    return state

  # A cancelled timer that fired anyway (Section 8.4). The live entry and its armed timer stand
  # untouched: removing the entry here would consume an arming this fire does not belong to, and
  # the backoff it was holding would be lost.
  if generation != retry_entry.generation:
    return state

  state.retry_attempts.remove(issue_id)

  candidates = tracker.fetch_candidate_issues()
  if fetch failed:
    return schedule_retry(state, issue_id, retry_entry.attempt + 1, {
      identifier: retry_entry.identifier,
      error: "retry poll failed"
    })

  # The claim was taken for the entry this fire consumed (Section 8.4), so it comes off with it -
  # the discipline terminate_running_issue follows for a running entry (Section 16.3). Released
  # before the eligibility test below rather than inside its branches, because that test is Section
  # 8.2's conditions whole and their claimed-membership condition would otherwise refuse every issue
  # a fire could ask about; released after the fetch rather than before it, so no round trip runs
  # with the issue unclaimed. Each branch below either takes the claim afresh - schedule_retry when
  # it re-arms, dispatch_issue when it writes a running entry - or leaves the issue Released
  # (Section 7.1).
  state.claimed.remove(issue_id)

  issue = find_by_id(candidates, issue_id)
  if issue is null:
    return state

  # Section 8.2's two concurrency conditions, tested apart from the rest because their disposition
  # differs: a slot is transient, so the fire re-arms and keeps counting attempts, while a condition
  # over the record is not, so the fire releases. Both limits, not available_slots alone, which is
  # the global half and admits a run past max_concurrent_agents_by_state (Section 8.3).
  if not dispatch_slot_available(issue, state):
    return schedule_retry(state, issue_id, retry_entry.attempt + 1, {
      identifier: issue.identifier,
      error: "no available orchestrator slots"
    })

  # A fire is a dispatch, so it tests what a dispatch tests: the same conditions on_tick tests, over
  # the record this fetch returned (Sections 8.2, 16.2). Membership in the candidate set is not that
  # test - an issue whose required label was removed, whose assignment moved, or whose blocker
  # reopened during the backoff is still in the set.
  if not should_dispatch(issue, state):
    return state

  # A fire is a dispatch, so it reports a routing ambiguity as on_tick does, here after the record
  # conditions just tested (Section 8.7), and returns with the issue released (Section 14.2).
  routed = route_issue(issue)
  if routed.ambiguous:
    log_routing_ambiguous(issue, routed.matched)
    return state

  return dispatch_issue(issue, state, attempt=retry_entry.attempt)
```

## 17. Test and Validation Matrix

A conforming implementation SHOULD include tests that cover the behaviors defined in this
specification.

The deterministic, host-independent subset of these checks is also published as a machine-readable,
language-neutral vector corpus under `conformance/` (RECOMMENDED); an implementation runs it against
its own binary and records the result in its Conformance Statement (Section 19). The corpus does not
restate or replace the checks below.

The token sets this specification names — the emitted runtime events (Section 10.4) and the fields
of the envelope each carries (Sections 10.4, 10.7), the REQUIRED log context fields (Section 13.1),
the neutral token-usage record (Sections 4.1.6, 10.7, 13.5), the usage-ledger entry fields (Section
13.6), the state recovery classes (Section 14.3), the Orchestrator Runtime State fields and the
class stated for each (Sections 4.1.8, 14.3), the configuration namespaces (Sections 5.3, 18.2),
the workflow and template error classes (Section 5.5), the tracker error categories (Section 11.4),
the agent-runner error categories (Section 10.6), the transition triggers (Section 11.6), the
failure classes (Section 14.1), and the names an implementation claims itself by — the layer
profiles and the validation profiles below, and the deployment topologies (Section 3.4) — are
published beside that corpus as a token registry, so an implementation, a repository author binding
a trigger, or a Conformance Statement author naming what it claims (Section 19) can generate or
check a spelling instead of transcribing it. Each set is published with the requirement level this
specification states for it, since a REQUIRED spelling and a RECOMMENDED one are checked
differently. The registry is a derived view: this specification governs, it restates no
requirement's substance, and a disagreement between them is a defect in the registry.

Validation profiles:

- `Core Conformance`: deterministic tests REQUIRED for all conforming implementations. It comprises
  two layer profiles, and an implementation claims the ones its topology composes (Section 3.4):
  - `Broker Core Conformance`: the secret-isolation invariant and the per-run execution boundary —
    the per-run broker socket and scope guard, the sandbox, the secret split, the executor, the
    workspace manager, the agent runner and its adapters, and the broker-mediated tracker writes.
  - `Daemon Conformance`: the autonomous layer — polling, candidate selection and enumeration,
    concurrency, retry, reconciliation, multi-repository routing, the tracker read surface, and the
    workflow file and prompt template.
- `Extension Conformance`: REQUIRED only for OPTIONAL features that an implementation chooses to
  ship. Each OPTIONAL feature declares the layer profile it extends.
- `Real Integration Profile`: environment-dependent smoke/integration checks RECOMMENDED before
  production use.
- `Concurrency Stress`: RECOMMENDED checks that run several sessions concurrently against one
  repository and one pull request, asserting that every mutating forge write either applies to the
  pull-request identity its session established or is refused (Section 9.10). It is RECOMMENDED
  rather than REQUIRED on the same ground as the profile above: it needs a live forge and real
  concurrency, so it is environment-dependent in a way the deterministic corpus is not, and making
  it REQUIRED would make conformance depend on a harness this specification does not describe.

The VCS engine has no profile here. A conforming engine's own obligations are those of the engine
contract and its specification (Section 3.4); this document states only the condition under which a
conforming engine is REQUIRED (Section 18.1).

Each subsection below states the profile its checks belong to; where a subsection is mixed, a bullet
carries its own profile in parentheses. Bullets that begin with `If ... is implemented` are
`Extension Conformance`.

### 17.1 Workflow and Config Parsing

These checks are `Core Conformance`: the configuration layer is shared by both layer profiles,
except where a bullet states otherwise.

- `WORKFLOW.md` is resolved within the working tree the run acts in and never at a host location
  outside one (Section 5.1): a dispatched run resolves it at `repository.<name>.workflow` inside its
  per-issue workspace, and a session driven in a workspace it did not dispatch resolves it by
  explicit runtime setting, otherwise by the process working directory
- `WORKFLOW.md` is read once at the start of each unit of work and is not watched: a change to a
  repository's workflow file mid-run does not alter that run and takes effect for the next
  (Section 6.2)
- Two repositories under one instance carry their own prompt templates and their own in-sandbox hook
  halves, each read from that run's own working tree, and neither reads the other's (Sections 5.1,
  5.3.7)
- A `WORKFLOW.md` missing at its configured pointer, or whose front matter does not parse, fails
  that run attempt and does not block dispatch for any other repository (Sections 5.5, 14.2)
- Policy config and `WORKFLOW.md` load as separate artifacts; `WORKFLOW.md` carries only in-sandbox
  settings (prompt and in-sandbox hooks)
- A `hooks.workspace.timeout_ms` in `WORKFLOW.md` front matter does not change the bound in force:
  the value read from the policy source governs both halves, and the workflow file's is not honored
  (Sections 5.3.4, 15.4)
- Policy-config changes are detected and re-applied without restart, with last-known-good on invalid
  reload
- Missing `WORKFLOW.md` returns `missing_workflow_file`
- Invalid YAML front matter returns `workflow_parse_error`
- Front matter non-map returns `workflow_front_matter_not_a_map`
- Config defaults apply when OPTIONAL values are missing
- `tracker.kind` validation enforces currently supported kind (`linear`)
- `tracker.api_key` resolves through the secret provider (file provider)
- `vcs.git_credential` and `vcs.forge_credential` resolve through the secret provider, and
  `vcs.forge_credential` defaults to `vcs.git_credential` when unset
- The code-host selection (`vcs.forge`), its access parameters and extension bag, the credential
  pair, the remote, and `vcs.local_vcs` resolve from the operator policy config and not from
  `repo.policy.toml` (Sections 5, 9.7); a deployment supplying no `vcs.local_vcs` for a managed
  repository, at either level, or under the default `vcs.policy_source` no `vcs.policy_branch`,
  fails configuration rather than defaulting one
- A required `vcs` field that is empty fails Section 6.3's check on the required `vcs` fields with
  `missing_vcs_field`, as an absent one does, while a whitespace-only one is resolved for that check
  and judged where its value is used; a `policy_source = "target_branch"` deployment supplying no
  `vcs.policy_branch` passes it (Sections 6.3, 9.7)
- A `vcs.policy_source` outside `policy_branch` | `target_branch`, or a `target_branch` the
  implementation declines, fails with `unsupported_policy_source`, reported ahead of
  `missing_vcs_field` and every later condition; a supported `target_branch` passes that check
  (Sections 6.3, 15.4)
- A `repository` entry's key overrides the orchestrator-level value for that key leaf by leaf, and a
  key the entry does not carry inherits: an entry setting `agent.default_effort` keeps the
  orchestrator-level `agent.default_agent` (Section 5.3.7)
- Resolution against the orchestrator level precedes defaulting, so an orchestrator-level value an
  entry inherits is not shadowed by the default that would have filled the entry's own key
- A `Repository Key` outside `[A-Za-z0-9._-]` fails configuration validation rather than being
  sanitized, and a policy config with no `repository` entry fails it too (Sections 4.2, 5.3.7, 6.3)
- Each dispatch preflight condition (Section 6.3) surfaces the reason token its table states, and a
  configuration failing several conditions reports the first in the table's stated order
- An entry's `policy` and `workflow` pointers take their built-in defaults rather than an
  orchestrator-level value, there being none for either (Section 5.3.7)
- Two repositories whose Ways of Working differ run under one operator policy config that names
  neither repository's policy machine, host-side hooks, transitions, or branch-name pattern: two
  `repository` entries, each pointing at its own `repo.policy.toml`
- Secret-provider resolution works for tracker auth; `$VAR` resolution works for non-secret path
  values only
- `~` path expansion works
- `codex.command` is preserved as a shell command string
- State and label normalization is `Lowercase Normalization` (Section 4.2): the Unicode full
  lowercase mapping, so `İ` (U+0130) yields `i` followed by U+0307, with a result that does not
  depend on the host's locale and no Unicode normalization form applied
- Per-state concurrency override map normalizes state names (`Normalized Issue State`, Section 4.2)
  and ignores invalid values (`Daemon Conformance`)
- Prompt template renders `issue` and `attempt` (`Daemon Conformance`)
- Prompt rendering fails `template_render_error` on unknown variables (strict mode)
  (`Daemon Conformance`)
- The error class names the condition, not the stage that detected it: an unknown filter is
  `template_render_error` even where the template engine resolves filter names while parsing, and
  `template_parse_error` is reported only for a body that is not well-formed template syntax
  (`Daemon Conformance`)
- A map iterates in ascending key order by Unicode code point (Section 12.2), each entry a
  two-element key/value pair with the key first, and a list iterates in list order
  (`Daemon Conformance`)
- A first-run `attempt` renders as the empty string rather than failing rendering (`Daemon
  Conformance`)
- A null issue field renders as the empty string (Section 12.2) (`Daemon Conformance`)
- A member of the `issue` object outside Section 4.1.1's field set fails `template_render_error`,
  while a `metadata` key the adapter did not supply renders as the empty string (`Daemon
  Conformance`)
- A `timestamp` field renders as RFC 3339 in UTC (Section 12.2) (`Daemon Conformance`)
- A `WORKFLOW.md` using a construct outside the REQUIRED minimal subset (Section 5.4) is not
  required to render on every implementation

### 17.2 Workspace Manager and Safety

These checks are `Broker Core Conformance`, except the bullets marked `VCS Engine`, which a
deployment satisfies by using a conforming engine rather than by implementing them here.

- Deterministic workspace path per issue identifier
- The per-issue workspace path is repository-qualified for a single-repository instance as well as a
  multi-repository one, the repository component being the `Repository Key` unsanitized (Sections
  4.2, 9.1)
- Missing workspace directory is created
- Existing workspace directory is reused where it is a created workspace (Section 9.2)
- Existing non-directory path at workspace location is handled safely (replace or fail per
  implementation policy)
- OPTIONAL workspace population/synchronization errors are surfaced
- `after_create` hook runs only when the directory is created, including recreating an uncreated
  one; both configured halves run, host-side first, and a failure or timeout in either is fatal to
  workspace creation with the half that has not run left unrun
- A workspace whose `after_create` failed is recreated: with an `after_create` half that fails once
  and then passes, the next attempt discards the directory, derives a fresh tree, and runs both
  halves again; no `before_remove` half runs on the discard (Sections 9.2, 9.4)
- A workspace whose creation was cut short by the process ending is recreated: with the service
  killed while an `after_create` half runs and then restarted, the next dispatch for the issue runs
  `after_create` again (Section 9.2)
- A completion record left behind is not taken for a new directory's: with a created workspace's
  directory deleted outside Symphony and the next `after_create` failing, the attempt after that
  still runs `after_create` (Section 9.2)
- No agent session starts against an uncreated directory, and a completion record is not writable
  from the sandbox: an in-sandbox `after_create` half that tries to write it and then fails leaves
  the directory uncreated (Sections 9.2, 9.6)
- `before_run` hook runs before each attempt; both configured halves run, host-side first, and a
  failure or timeout in either aborts the current attempt with the half that has not run left unrun
- `after_run` hook runs after each attempt; both configured halves run, in-sandbox first, and
  failure/timeouts in either are logged and ignored. The in-sandbox half runs in the attempt's
  sandbox after the agent session is released, so it is reached rather than skipped (Sections 9.4,
  10.7, 16.6)
- `before_remove` hook runs on cleanup and failures/timeouts are ignored; at both removal paths —
  the startup sweep and reconciliation teardown — the host-side half runs and the in-sandbox half is
  skipped and logged, no run context existing at either (Sections 8.6, 9.4, 16.3); a removal path
  that finds an uncreated directory discards it and runs neither half (Section 9.2)
- A workspace hook's shell sources no startup file ahead of the script, in either half: with `HOME`
  holding a profile the test controls and `BASH_ENV` naming a file the test controls, each of which
  would export a marker variable, a host-side half and an in-sandbox half each observe neither
  marker (Section 9.4)
- An agent-authored bound reaches neither half: with `hooks.workspace.timeout_ms` set to `1` in the
  workspace's `WORKFLOW.md`, both halves still run under the policy source's bound, so the host-side
  `after_run` half runs to completion rather than being timed out into the failure Section 9.4 logs
  and ignores (Sections 5.3.4, 15.4)
- Workspace path sanitization and root containment invariants are enforced before agent launch
- Agent launch uses the per-issue workspace path as cwd and rejects out-of-root paths
- Agent launch wraps the session in the configured sandbox (strict profile by default)
- The agent's environment is composed rather than inherited: a variable naming a location outside the
  run's workspace — a build output directory, a cache root, an interpreter path — present in the
  orchestrator's environment does not reach the agent unless the deployment named it, and a run
  needing such a location gets one inside its own workspace (Sections 9.1, 9.6)
- The per-run broker socket is mounted into the sandbox and bound to one run; without it the broker
  is unreachable
- A sandbox, per-run broker socket, or secret-isolation boundary that cannot be instantiated for a
  run on the orchestrator's own host leaves the run refused rather than started unconfined, is
  classified `agent_session_failures`, and takes the per-worker backoff retry rather than being
  parked — a misconfigured local profile converging on a failed run an operator can read rather
  than holding the issue indefinitely (Sections 9.6, 14.1, 14.2)
- Secret-bearing environment variables are scrubbed before the sandbox starts
- VCS-managed workspaces are working trees derived from a shared per-repo object store, and two
  trees derived from one store see the same objects
- The shared per-repo object store is obtained through the VCS engine, host-side and with
  credentials the agent never sees, before any per-issue working tree is derived from it; a second
  provisioning of a repository already present refreshes it rather than obtaining it again
- The broker's verb set contains no provisioning verb, so the agent cannot reach provisioning
  (Sections 9.7, 9.9)
- The broker's `pr` verb carries no base, so the agent cannot name a pull-request target: the base
  is the resolved target Symphony supplies, and the constraint holds by the argument's absence
  rather than by a refusal the broker performs (Sections 9.7, 9.10, 10.8)
- A tool the workspace depends on is usable from a freshly provisioned workspace with no step the
  agent takes first; no agent session starts against a workspace whose working-tree derivation did
  not complete; and a provisioning run the host's storage could not complete leaves no partially
  written store or tree presented as usable, is classified `repository_provisioning_failures`, and
  is retried repo-scoped rather than per worker (Sections 9.7, 14.2, 16.5)
- A backend that cannot share storage across working trees reports it when the invocation is
  validated rather than at first use (`VCS Engine`)
- The agent does local git including commit; Symphony obtains repositories and realizes
  push/back-merge and pull-request/review writes through the VCS engine and its forge plugin (Sections
  9.7–9.10)
- The work branch is Symphony-derived from `scope.branch_pattern` (`symphony/<identifier>`) and the
  push refspec is pinned to it (`VCS Engine`)
- Back-merge is attempted at run start and postponed on conflict; conflict resolution is required
  only on push-reject; the merge commit a back-merge writes carries `vcs.author` rather than a
  host-derived identity (`VCS Engine`)
- One pull request per issue is created then updated; the base is the repository's base branch
  (`repo.policy.toml`), and the title/body are composed (Section 9.10) (`VCS Engine`)
- The engine's forge plugin owns pull-request and review writes and advertises a capability
  descriptor; review-thread writes (post/reply/resolve) are OPTIONAL and capability-gated
  (`VCS Engine`)
- Configuration trust sourcing (Section 15.4): an agent worktree edit to a host-side hook does not
  change host-side behavior (it is read from `vcs.policy_branch`), an in-sandbox `before:commit`
  change is honored, and a repo-internal integrity value never enters the sandbox
- `repo.policy.toml` is read once at the start of a unit of work and not watched; a change to the
  policy source mid-run does not alter that run, and takes effect for the next (Section 6.2)
- All four unusable-policy conditions are classified as `engine_invocation_failures`, skip that
  repository's dispatches, and are retried with a documented per-repository backoff rather than
  every tick; each is logged with the reason naming its cause; a policy that was loaded and can no
  longer be read stays in force for runs already under way while new work is refused, and one never
  loaded has no fallback (Sections 14.1, 14.2)
- An operator config whose `vcs.policy_branch` equals the resolved pull-request target is refused
  before any operation runs, not at `create_pr` after a work branch has been published; an issue
  naming the policy branch as its target is refused before the run starts whether or not
  `vcs.base_branch_allowed` is configured, logged on every occurrence, and — where the tracker
  adapter supports the capability — commented once per (issue, target); it is not transitioned, and
  stays a candidate that correcting its target makes dispatchable again (Sections 9.7, 9.10)
- The policy branch resolves to the copy the configured remote holds; a local branch of the same
  name in the checkout does not change which host-side Way of Working runs (Section 9.7)
- Each configuration artifact is read from exactly one revision: `repo.policy.toml` from the policy
  source, `WORKFLOW.md` from the working tree the run acts in (Section 5.1), which is where an
  in-sandbox hook half's declaration is read from — derived before the `after_create` halves run
  (Section 9.2). A hook's execution context follows the artifact declaring it, and no hook declares
  one. An agent edit to the `before:commit` gate's unit in `WORKFLOW.md`
  changes what the gate does; the `[policy]` edge invoking it is read from the policy source, so the
  agent cannot change whether it runs (Section 15.4)
- A host-side hook declaring a unit at a path the agent can also write runs the policy branch's copy
  and not the working tree's, and does so with a working directory outside the workspace; it still
  reads the workspace it is given, so a host-side scan over agent-written content works. An
  in-sandbox hook continues to resolve its unit from the working tree and to run with the workspace
  as its working directory (Section 15.4)
- The policy branch is not reachable by the agent through either route (Section 15.4): a brokered
  push naming it is refused by the scope guard, and an issue's pull request merging to the resolved
  target leaves the host-side Way of Working unchanged, because the merge does not reach the policy
  branch. A configuration naming the policy branch as a pull-request target is refused (Section
  9.10)
- The pull-request target resolves issue, then `vcs.base_branch`, then `repo.policy.toml`, most
  specific winning; a per-issue target outside `vcs.base_branch_allowed` is refused before the run
  starts and no work branch is created; a `vcs.base_branch_allowed` entry matches the whole branch
  name, so `main` does not admit a per-issue target `release/main` and `release/*` does not admit
  `release/1.2/hotfix`, and Symphony and the engine refuse the same targets for one bound; a
  configured empty `vcs.base_branch_allowed` refuses every per-issue target, while an unset one
  refuses none but `vcs.policy_branch`; where no source supplies one, an operation needing a target
  is refused while commit, push and provisioning are unaffected (Section 9.7)
- The action-policy machine (Section 9.12): an `op:#class` edge catches an unnamed operation reason,
  an unmatched operation outcome is fail-safe (parked, not silently dropped), and an unmatched
  lifecycle position runs nothing while the operation proceeds; a repository binds `await_checks:*`
  and `pull:*` through the same ladder it binds `merge:*`, and a policy naming a `provision:*` trigger
  is refused (`VCS Engine`)
- Message formulation (Section 9.10): the squash message is `transform(PR)` via `pr_to_squash` at
  `before:merge` (title verbatim, body laundered); the PR title is strict-scanned while the PR body
  retains tracker keys; the commit message passes `before:commit`/`scan-content`; the default PR body
  is auto-composed from ticket + closed task list + commit subjects and agent prose replaces it
  (`VCS Engine`)
- Deployment topologies (Sections 3.4, 9.12): the Broker Core secret-isolation invariant holds in the
  `daemon` and `interactive-agent` topologies; the same `repo.policy.toml` yields the same operation
  flow through `ship` (interactive) and the daemon; `escalate` binds to an agent task under the daemon
  and to a human return interactively

### 17.3 Issue Tracker Client

These checks split by surface: the broker-mediated write surface (Section 11.5) is `Broker Core
Conformance`, because a Way of Working performs `set_state` in any topology that runs one; the read
surface (Section 11.1) is `Daemon Conformance`, because it exists to find and reconcile work.

- At least the `linear` and `forgejo` tracker adapters implement the read and write operations
- Tracker writes (`add_comment`, `set_state`, `link_pull_request`) are performed by the broker with
  agent-supplied content
- Writes are gated by a static adapter capability descriptor (reads REQUIRED); an unsupported write
  surfaces `tracker_unsupported_operation` and is never silently no-oped; non-empty
  `tracker.transitions` without the `set_state` capability is a preflight configuration error
- A `none`-mode tracker adapter dispatches without `tracker.api_key`; a `secret`-mode adapter
  requires it at preflight (Section 6.3)
- Tracker transitions follow a deterministic policy graph (`tracker.transitions`) keyed on milestone
  signals and observed run outcomes; an unmatched trigger transitions nothing, while an `on` value
  outside the Section 11.6 vocabulary and a duplicate `(from, on)` are both configuration errors
  caught at preflight (Section 6.3)
- `set_state` is idempotent (already-in-target succeeds without re-applying a transition), fails
  `tracker_state_unreachable` for an unreachable target, and `tracker_state_conflict` on a
  concurrent state change
- `add_comment` is not idempotent: an adapter does not re-send a comment write whose outcome it
  could not determine (a transport timeout, a connection lost after sending), and a caller keeping a
  key for at most one comment keeps it through such an outcome (Section 11.8)
- Candidate issue fetch uses active states and project slug
- Linear query uses the specified project filter field (`slugId`)
- Empty `fetch_issues_by_states([])` returns empty without API call
- Candidate enumeration is complete across pages and preserves order; a silently partial result is
  non-conformant and a broken enumeration surfaces `tracker_pagination_error`
- Blockers are normalized from Linear inverse relations of type `blocks`; `blocked_by`/`branch_name`
  are tracker-dependent, and an empty `blocked_by` applies no blocker gating
- Labels are normalized with `Lowercase Normalization` (Section 4.2)
- `metadata` carries adapter-defined provider-specific fields the flat model does not capture
- Issue state refresh by ID returns the complete normalized record (Section 4.1.1) for every id it
  resolves; a record carrying only what reconciliation reads is non-conformant, the same record
  being what the next continuation turn's prompt renders from (Sections 11.1, 11.2, 16.6)
- Issue state refresh query uses GraphQL ID typing (`[ID!]`) as specified in Section 11.2
- Error mapping covers transport failures, unsuccessful status, backend-reported errors, and
  malformed payloads (the transport-neutral categories of Section 11.4); the four REQUIRED
  spellings checked above are reported under those names, and the remaining categories here are
  RECOMMENDED and checked as behavior only

### 17.4 Orchestrator Dispatch, Reconciliation, and Retry

These checks are `Daemon Conformance`.

- One instance can manage multiple repositories; each issue routes to exactly one repository via the
  policy mapping
- A tracker shared by several repositories is polled once per cycle and its issues are routed
- Routing evaluates the mapping over the normalized record's own fields (Section 4.1.1) rather than
  over the raw tracker payload, so an issue whose tracker spelling differs only in case routes the
  same way
- An issue two repositories' rules both match is not routed and not dispatched, and the condition is
  reported
- A `repository` entry with no `routing` matches every issue, so a single-repository instance routes
  without a mapping; two entries that both configure none leave every issue matched by more than one
  repository, not routed and reported (Sections 5.3.7, 8.7)
- A routing mapping keyed on a record field the selected tracker adapter does not populate is
  refused at dispatch preflight rather than routing nothing quietly
- Workspace and concurrency identity are keyed by (repository, issue)
- Dispatch sort order is priority then oldest creation time
- `Todo` issue with non-terminal blockers is not eligible
- `Todo` issue with terminal blockers is eligible
- An issue whose `assignees` do not contain a configured `tracker.assignee` is not eligible, and an
  issue whose `assignees` contain it is
- A null `tracker.assignee` does not gate: an issue with no `assignees` at all is eligible on the
  remaining conditions
- A configured `tracker.assignee` against an adapter whose descriptor does not declare that it
  populates `assignees` fails dispatch preflight rather than silently matching no issue
- An id in `running` for which the issue-state refresh returns no record leaves that run untouched —
  worker, entry, claim and retry state unchanged — and is reconciled again on the next tick, rather
  than being stopped as a revocation
- Active-state issue refresh updates running entry state where the run's standing conditions still
  hold, and does not update it where they do not
- A label in `tracker.required_labels` removed while a run is in flight is observed on the
  issue-state refresh and stops that run: the worker is terminated, the claim released, no retry
  armed, and the workspace left in place
- The configured `tracker.assignee` removed from an issue's `assignees` while a run is in flight
  stops that run with the same disposition
- A routing mapping edited so it no longer selects the `repository` the run's entry recorded —
  including an edit after which the issue routes nowhere, or to more than one repository — stops
  that run with the same disposition, the mapping being re-evaluated live under the reloaded config
  rather than read back from the entry (Sections 6.2, 8.7)
- A stop for a standing-condition loss names the condition that failed in the operator-visible
  report, the terminal and non-active stops beside it needing none. The report carries
  `standing_condition_lost` with the reason naming which condition failed — `required_labels`,
  `assignee` or `routing` — and carries no Section 14.1 failure class, so an operator filtering the
  record can tell it from a fault (Sections 8.5, 14.1, 14.2)
- An issue the mapping matches to more than one repository is not dispatched and is reported as
  `routing_ambiguous`, naming every repository matched — all three where three match — and carrying
  no Section 14.1 failure class. It takes no claim and no retry entry, and dispatches on the first
  tick after a label edit removes the overlap (Sections 8.7, 13.1, 14.2)
- The `routing_ambiguous` report follows the record and not the instance: an instance with no free
  dispatch slot still reports an ambiguous issue no condition over the record holds back, and an
  ambiguous issue missing a `tracker.required_labels` label, or a `Todo` issue with a non-terminal
  blocker, is not reported (Section 8.7)
- A retry timer fire for an issue that has become ambiguous reports `routing_ambiguous`, dispatches
  nothing and leaves the issue released (Sections 8.7, 16.7)
- Non-active state stops running agent without workspace cleanup
- Terminal state stops running agent and cleans workspace
- Reconciliation with no running issues is a no-op
- Normal worker exit schedules a short continuation retry (attempt 1)
- Abnormal worker exit increments retries with 10s-based exponential backoff
- A retry timer fire whose `generation` does not match the current retry entry's is discarded
  without dispatching, and leaves that entry and its armed timer in place; a fire arriving when the
  issue has no retry entry is likewise a no-op
- A worker-lifecycle message whose `run_id` does not match the current running entry's is discarded
  without accounting and without scheduling a retry, and leaves that entry and its worker in place;
  the check covers an agent update as well as an exit, a late update otherwise refreshing
  `last_timestamp` for the run that replaced it
- A `merge:checks_pending` dispatches the engine's `await_checks` with the configured bounds rather
  than a Symphony-side poll loop; `await_checks:still_pending` and `await_checks:budget_floor` park
  the issue rather than entering the Section 8.4 backoff or failing the run; `await_checks:no_checks`
  continues the flow rather than parking, a pull request the forge reports no required checks for
  being mergeable; `await_checks:checks_failed` is returned to the agent's `request-merge` with the
  reason code that verb returns for `merge:checks_failed`, and the run continues rather than
  failing; and `await_checks:ok`
  does not bypass the merge's own head condition or the pull-request identity re-verification
  (Sections 8.11, 9.10)
- An issue whose per-issue target is corrected after its pull request was opened is parked at the
  next run's start as `pr_identity_mismatch`: the back-merge refuses as `integrate:base_mismatch`,
  the work branch carries no commit of the new target, and the agent does not start. A
  `push:base_mismatch`, `create_pr:base_mismatch` or `integrate:base_mismatch` reached later in a
  run, through the agent's `push`, `pr` or `back-merge` verb, parks the issue the same way, and the
  verb returns `pr_identity_mismatch` rather than the engine's token. None of the three enters the
  Section 8.4 backoff or fails the run (Sections 9.8, 9.10, 14.2)
- A back-merge result other than `integrate:ok`, `integrate:up_to_date`, the conflict and
  `integrate:base_mismatch` — for example `integrate:failed` from an undetermined pull-request
  state, `integrate:rate_limited` or `integrate:forge_unavailable` — ends the attempt before the
  agent starts, with the reason surfaced and a backoff retry scheduled (Sections 9.8, 9.12, 16.6)
- The forge budget snapshot each engine invocation reported is recorded against the run and
  repository, under the forge's own bucket names, and is not summed into the token-usage record or a
  provider quota snapshot (Sections 8.11, 13.5)
- A retry timer fire evaluates every condition of Section 8.2 before dispatching: an issue that lost
  a `tracker.required_labels` label, lost the configured `tracker.assignee`, or gained a
  non-terminal blocker while in `Todo` during its backoff is not dispatched by the fire, and is left
  unclaimed rather than armed for another retry — a later poll tick dispatches it at a fresh attempt
  once it is eligible again
- A retry timer fire tests both concurrency limits: a fire for an issue whose tracked state is
  already at `max_concurrent_agents_by_state` requeues with `no available orchestrator slots` rather
  than dispatching, even where the global limit has headroom
- A repository provisioning failure raised by a dispatch a retry timer fire started leaves the issue
  unclaimed, so a later tick retries it (Section 14.2), rather than leaving a claim no site removes
- An engine invocation that produced no usable result is disposed of by its own class rather than by
  the repository that discovered it (Sections 14.1, 14.2, 16.5): in an instance managing two
  repositories that both require an engine, an unavailable or non-conforming engine suppresses new
  dispatches for every repository requiring one rather than only for the one whose dispatch found
  it, while a provisioning failure the engine ran and reported suppresses only the affected
  repository and leaves the second dispatching. The two halves are asserted together, because either
  alone is satisfied by an implementation that collapses both classes onto one scope
- An engine invocation failure raised inside a run — the engine unavailable, non-conforming, or
  reporting that the policy did not run — ends that attempt without arming a per-worker backoff
  retry: the running entry is removed, the claim released, and the issue left for a later tick,
  rather than being retried on the schedule `agent.max_retry_backoff_ms` bounds (Sections 8.5, 14.2,
  16.6, 16.7)
- Retry backoff cap uses configured `agent.max_retry_backoff_ms`
- Retry queue entries include attempt, due time, identifier, and error
- Stall detection kills stalled sessions and schedules retry
- A stalled run schedules exactly one retry, not a second from the exit its termination causes
- A run stopped because its issue reached a terminal or non-active state, or because one of its
  standing conditions no longer holds, schedules no retry, and its claim is released without waiting
  for a backoff to elapse — an issue closed and reopened while its worker was running is dispatched
  again as soon as it is a candidate, with no restart
- A repeatedly failing worker spawn escalates its backoff toward `agent.max_retry_backoff_ms` rather
  than restarting at the first attempt every `polling.interval_ms`, the retry it arms holding the
  claim that keeps the next tick from re-dispatching the issue underneath it
- A dispatched run occupies one concurrency slot from dispatch, through its `Provisioning` phase,
  until it ends, so a slow node acquire does not admit a second dispatch of the same headroom
- An issue that is claimed and queued for retry occupies no slot: a `max_concurrent_agents: 1`
  deployment with one issue in backoff still dispatches a different eligible issue
- Slot exhaustion requeues retries with explicit error reason
- A repository provisioning failure returned by the engine (`repository_provisioning_failures`)
  skips that repository's dispatches for the tick and is retried on a later tick, leaving other
  repositories and running workers untouched; it is not converted to a per-worker backoff retry, and
  no worker is spawned for the skipped repository
- A persistent repository authentication/credential or invalid-store-path failure follows the
  documented `Implementation-defined` park-vs-retry policy
- A below-`version_floor` refusal or a usage/configuration engine result (`Engine Invocation
  Failures`) skips that repository's dispatches for the tick and is retried on a later tick, leaving
  other repositories and running workers untouched; it is not converted to a per-worker backoff
- If a snapshot API is implemented, it returns running rows, retry rows, token totals, and rate
  limits
- If a snapshot API is implemented, timeout/unavailable cases are surfaced
- A per-repository backoff is keyed by the repository: a repository backed off after an unusable
  policy does not suppress dispatch for any other repository, and its own backoff survives across
  ticks rather than being re-evaluated from scratch each one
- Every Orchestrator Runtime State field has a documented recovery class (`Reconstructable` /
  `Ephemeral` / `Cached external signal` / `Durable`, Section 14.3)
- If a `Durable` or `Cached external signal` extension is implemented with a store, restart restores
  its state before enforcement, `UNKNOWN` is never represented as `0`, and the last-known-good value
  survives a restart
- If a `Cached external signal` extension is implemented with no store, the field starts `UNKNOWN`
  after a restart, `UNKNOWN` is never represented as `0`, and with no out-of-band refresh path
  configured the dispatch gate clamps to one run in flight until a reading arrives rather than
  pausing dispatch or releasing the whole `max_concurrent_agents` limit
- If token budget guards are implemented, a per-session/per-issue cap aborts and requeues only that
  issue while a global cap pauses new dispatch without terminating running workers
- If token budget guards are implemented, a `token_budget_exceeded` outcome is parked rather than
  retried via backoff and fires the `token_budget_exceeded` trigger in place of `run_failed`
  (Section 11.6), the durable counter is re-seeded idempotently on restart, and the soft
  warning fires once
- If provider quota backpressure is implemented, a bucket at or above `dispatch_pause_percent`
  pauses new dispatch only, leaving running workers and reconciliation untouched, with implicit
  resume
- If provider quota backpressure is implemented, the quota snapshot is normalized across providers,
  `UNKNOWN` is never represented as `0`, last-known-good survives a failed refresh and — where a
  store backs it — a restart, and the `UNKNOWN` policy (fail-open vs fail-closed; unsupported vs
  blocked) is honored
- If a remote node-scheduler is implemented (Section 9.11), a local (`compute.kind=local`) executor is
  behaviorally identical to the in-process worker, and dispatch to a remote executor moves the issue
  through the `Provisioning` state without blocking the poll tick
- If a remote node-scheduler is implemented, a node-provisioning failure skips the affected dispatch
  scope and retries on a later tick (not a per-worker backoff), while an executor bring-up or
  boundary-instantiation failure is fail-closed (the run does not proceed credential-exposed)
- If a remote node-scheduler is implemented, an in-flight remote run reattaches via `lookup_by_run_id`
  after an orchestrator restart or a moved node, the reattached entry carries the `repository` the
  run registry recorded so reconciliation's routing test has a run-side value to compare against,
  and the buffered event stream replays with no gap in token accounting
- If a remote node-scheduler is implemented, git/forge writes originate only from the executor, a
  terminal issue stops a connected run via the forwarded signal and a disconnected run via the
  executor's pre-finalize re-check, a standing-condition loss is forwarded over the seam the same
  way, and `signal_done` is emitted on completion and on terminal/cancel and on a
  standing-condition stop
- If a remote node-scheduler is implemented, secret delivery to the executor is direct and mutually
  authenticated with the scheduler off the secret path, and a below-floor executor protocol version is
  refused fail-closed at bring-up
- If autonomous task management is implemented (Section 8.10), tasks seed from the ticket where the
  adapter declares `fetch_structured_tasks` and otherwise from a planning turn; `tasks:all_closed`
  runs `ship`; `need-help` parks the run and notifies
- If autonomous task management is implemented, write-through materializes the task list into the
  tracker (default on where the capability exists) and a restart reconstructs it; with write-through
  off or no capability a restart resumes from the `Durable` task list; a mid-planning crash does not
  duplicate tasks (idempotent on task `id`)

### 17.5 Coding-Agent Adapters

These checks are `Broker Core Conformance`: the executor composes the agent runner and the per-run
broker, and an `interactive-agent` deployment drives an agent session with no daemon.

- At least the `codex` and `claude_code` adapters implement the neutral runner contract
- Agent and effort are selected from policy (`default_agent`/`default_effort`); `agent_by_label`
  overrides per issue, and `effort` is passed through as the agent's native value
- `run_turn` threads an opaque `continuation_ref` (first turn full prompt; continuation turns
  guidance); there is no separate session-start operation
- `cancel` stops an in-flight turn, and is accepted against an in-flight **first** turn with no
  `continuation_ref`, that turn having none; a clean interrupt-then-drain leaves the turn resumable
  and otherwise the turn fails, reported through that turn's own `run_turn` return rather than by
  `cancel`; `release` frees warm resources at run end and likewise takes no `continuation_ref` where
  the run ended before a turn returned one (Sections 10.6, 10.7, 16.6)
- A turn whose agent process is killed and exits `0` having emitted no terminal signal **fails the
  attempt** rather than completing it, so unfinished work does not advance toward a merge; no turn
  outcome is derived from exit status alone, in either direction; and a workspace hook terminated by
  a signal is treated as failed, so a killed `after_create` is fatal to workspace creation as a
  failing one is (Sections 9.4, 10.6, 10.7)
- Each adapter advertises a capability descriptor (`resume` mode, native step cap, accepted
  `effort` values)
- Emitted usage is normalized to the neutral token-usage record (`input_tokens`, `output_tokens`,
  `total_tokens`)
- Free-text event payloads are redacted of the run's resolved secret values before the event is
  emitted upstream
- An adapter encapsulates one (agent, transport) pairing; no non-native agent impersonates another's
  protocol
- Launch command uses workspace cwd and invokes `codex.command` through a **non-login** shell
  (`bash -c`, Section 10.1): a profile file that writes to stdout does not reach the protocol stream
  the adapter parses, and a profile file that assigns a location-bearing variable does not reach the
  agent, the composed set being what the run receives (Sections 9.6, 10.4)
- The app-server protocol version the adapter targets is documented, and session startup composes
  and sends the startup exchange that version requires before the first turn (Sections 10, 10.2)
- Client identity/capability payloads are composed where the targeted version requires them, and are
  validated against that version's published schema where one is published; the implementation
  documents which schema, or that none is published (Sections 10, 19)
- Policy-related startup payloads use the implementation's documented approval/sandbox settings
- Thread and turn identities exposed by the targeted protocol are extracted and used to emit
  `session_started`
- Request/response read timeout is enforced
- Turn timeout is enforced
- The transport framing the adapter targets is documented, and framed messages of that shape
  round-trip — including one split across reads and one arriving coalesced with the next
  (Sections 10, 10.1)
- For stdio-based transports, diagnostic stderr handling is kept separate from the protocol stream
- Command/file-change approvals are handled according to the implementation's documented policy
- Unsupported dynamic tool calls are rejected without stalling the session
- User input requests are handled according to the implementation's documented policy and do not
  stall indefinitely
- Usage and rate-limit telemetry exposed by the targeted protocol is extracted
- The approval, user-input-required, usage and rate-limit signals the adapter recognizes are
  documented, and each is dispatched to its documented handling (Sections 10, 10.5, 13.5)
- The `symphony` broker CLI is reachable from the sandbox over the per-run socket and is unreachable
  without it
- Brokered operations return structured results with stable reason codes
- A `scope_denied` result fails the run rather than being retried around: every later request from
  the run gets the same result and writes nothing, a turn in flight is cancelled and no later turn
  starts, and the attempt releases the session and runs both `after_run` halves before the worker
  fails; a `scope_denied` met between turns, or after the last turn during the teardown, fails the
  run too and does not reach a normal exit (Sections 10.8, 16.6)
- Privileged operations are not exposed as in-protocol client-side tools

### 17.6 Observability

These checks are `Core Conformance`: structured logging and its sinks serve both layer profiles.

- Validation failures are operator-visible
- Structured logging includes issue/session context fields
- Logging sink failures do not crash orchestration
- Token/rate-limit aggregation remains correct across repeated agent updates
- A retried attempt carries the `origin_run_id` of the attempt whose failure produced it, and a
  first attempt carries its own, so a retry sequence groups on one value and the field is never null
  (Sections 8.4, 13.1)
- A call that reached the code host carries `credential_scope`, naming the scope and no part of the
  credential (Sections 13.1, 15.3)
- If cross-session budget aggregation is implemented, it is keyed by credential scope, sums no
  buckets across scopes, and attributes no difference between readings as Symphony's consumption
  (Section 13.5)
- A secret value echoed back in agent free text appears in no observability surface — log sinks,
  snapshot or status surface, or the OPTIONAL HTTP API — having been redacted where it was captured
- The documented redaction mechanism is not weaker than the known-value floor: pattern matching
  supplements exact replacement of the run's resolved secret values rather than replacing it
- If a human-readable status surface is implemented, it is driven from orchestrator state and does
  not affect correctness
- If humanized event summaries are implemented, they cover key wrapper/agent event classes without
  changing orchestrator behavior
- If a per-execution usage ledger is implemented, appends are idempotent under retries, reconnects,
  and the end-of-session snapshot via high-water-mark summarization per `(issue_identifier,
  session_id)`
- If a per-execution usage ledger is implemented, write failures are logged without crashing
  orchestration and reads skip truncated/malformed/unrecognized-`schema_version` lines

### 17.7 CLI and Host Lifecycle

These checks are `Daemon Conformance`: they describe the long-running host process.

- Where the process runs in the workspace it acts in (Section 5.1), the CLI accepts a positional
  workflow path argument (`path-to-WORKFLOW.md`), uses `./WORKFLOW.md` when none is provided, and
  errors on a nonexistent explicit path or a missing default. A daemon resolves each repository's
  workflow file from that run's own working tree instead and takes no such argument
- CLI surfaces startup failure cleanly
- CLI exits with success when application starts and shuts down normally
- CLI exits nonzero when startup fails or the host process exits abnormally

### 17.8 Real Integration Profile (RECOMMENDED)

These checks are RECOMMENDED for production readiness and MAY be skipped in CI when credentials,
network access, or external service permissions are unavailable.

- A real tracker smoke test can be run with valid credentials supplied by `LINEAR_API_KEY` or a
  documented local bootstrap mechanism (for example `~/.linear_api_key`).
- Real integration tests SHOULD use isolated test identifiers/workspaces and clean up tracker
  artifacts when practical.
- A skipped real-integration test SHOULD be reported as skipped, not silently treated as passed.
- If a real-integration profile is explicitly enabled in CI or release validation, failures SHOULD
  fail that job.

### 17.9 Concurrency Stress (RECOMMENDED)

These checks need a live forge and genuine concurrency, and carry the `Concurrency Stress` profile
(Section 17). They MAY be skipped on the same terms as Section 17.8, and a skipped check SHOULD be
reported as skipped rather than treated as passed.

- Several sessions run concurrently against one repository and one pull request; every mutating
  forge write either applies to the pull-request identity its session established or is refused with
  `pr_identity_mismatch`, and no session's title or body is replaced by another's (Section 9.10)
- A refused write is not retried into a second overwrite: the run surfaces the refusal rather than
  re-reading and writing again (Sections 8.4, 9.10)
- The same guard holds without concurrency: a pull request retargeted to a different base, or closed,
  between two runs of one issue is refused on the second run's write rather than written to
- Concurrent sessions against one repository each report their forge budget, and the reported
  buckets are attributable per session rather than summed into one figure (Sections 9.7, 13.5)

## 18. Implementation Checklist (Definition of Done)

Use the same validation profiles as Section 17:

- Section 18.1 = `Core Conformance`, grouped by the layer profile each item belongs to
- Section 18.2 = `Extension Conformance`
- Section 18.3 = `Real Integration Profile` and `Concurrency Stress`

### 18.1 REQUIRED for Conformance

The items below are grouped by the layer that owns them (Section 3.4). An implementation satisfies
the groups its topology composes: `interactive-agent` satisfies Sections 18.1.1, 18.1.2 and 18.1.4;
`daemon` adds Section 18.1.3.

#### 18.1.1 Both Layer Profiles

Required of every conforming implementation, whichever profiles its topology claims.

- Enabler-not-enforcer layering (Section 3.4): the Broker Core (secret isolation + scope) is the only
  enforced guarantee and is independently conformant — satisfiable for a single agent session in a
  workspace that already exists; the autonomous daemon is an OPTIONAL layer, while a conforming VCS
  engine is REQUIRED wherever a repository is obtained, maintained, or written to remotely
  (Section 18.1.4); the `daemon`, `interactive-agent`, and `engine-direct` topologies compose them
- Typed config layer with defaults, secret-provider resolution, and `$` expansion for non-secret
  paths
- Three configuration artifacts (Section 5): operator policy config, repository-owned
  `repo.policy.toml` (Way of Working; host-side sections policy-branch-sourced, pointer
  `repository.<name>.policy`), and repository-owned `WORKFLOW.md` (in-sandbox, read from the working
  tree the run acts in, pointer `repository.<name>.workflow`). The operator policy config is watched
  and reloaded with last-known-good on invalid reload; the two repository-owned artifacts are not
  watched and are read once at the start of each unit of work (Sections 5.1, 6.2). The workflow
  validation error classes (Section 5.5) are REQUIRED spellings, and any class defined beyond them
  is documented and takes the one dispatch gating behavior — failing the affected run attempt
- Structured logs with `issue_id`, `issue_identifier`, `session_id`, `origin_run_id` (a retry
  carries its origin's; a first attempt carries its own), and `credential_scope` on any call that
  reached the code host
- Operator-visible observability (structured logs; OPTIONAL snapshot/status surface)
- A published Conformance Statement (Section 19) recording the claimed profiles and topology, the
  OPTIONAL extensions shipped, the engine and agent-runner floors, every `Implementation-defined`
  resolution, the recovery class of each Orchestrator Runtime State field and of any state held
  beyond them (Section 14.3), and the trust and safety posture

#### 18.1.2 Broker Core Conformance

Required wherever a coding agent runs — the `daemon` and `interactive-agent` topologies
(Section 3.4).

- Workspace manager with sanitized per-issue workspaces
- Workspace lifecycle hooks at two trust levels sourced by trust (host-side hooks in
  `repo.policy.toml` from the policy branch; `WORKFLOW.md` hooks in the sandbox from the worktree,
  Section 15.4), with a host-side hook's unit resolved from the policy branch and its working
  directory outside the workspace, so the trust its declaration carries reaches the program it runs
- Both halves of a lifecycle point execute (Section 9.4): setup points run host-side first and
  teardown points in-sandbox first, a fatal half leaves the other unrun, and a workspace-removal
  path runs the host-side half alone for a created workspace because no run context exists there
  (Sections 8.6, 16.3)
- A workspace is created only once its `after_create` halves complete, and an uncreated directory is
  discarded and recreated rather than reused, whatever ended its creation (Section 9.2). The
  completion record is held by the party holding the workspace, outside anything the sandbox can
  write; it is written atomically or as a bare marker and is durable before an agent session
  starts; it is cleared durably before the directory is created and before the directory on
  removal; and a discard runs no `before_remove` half (Sections 9.2, 9.4)
- Both halves of a lifecycle point run in a shell that sources no startup file ahead of the script:
  not a login shell, and with `BASH_ENV` kept from a `bash -c` shell (Section 9.4)
- Hook timeout config (`hooks.workspace.timeout_ms`, default `60000`), read from the policy source
  and bounding both halves; a value in `WORKFLOW.md` is not honored (Sections 5.3.4, 15.4)
- Neutral agent runner contract with at least the `codex` and `claude_code` adapters (Codex
  app-server JSON line protocol as the worked example), each adapter's targeted protocol version and
  transport framing documented along with the published schema its composed payloads are validated
  against, or that none is published (Sections 10, 19)
- Turn-centric contract: `run_turn` threads an opaque `continuation_ref` (no separate start),
  `cancel` does interrupt-then-drain and `release` frees warm resources — both taking the
  `continuation_ref` as OPTIONAL, one turn being in flight at a time — with resumable-or-failed
  reported through the cancelled turn's own `run_turn` return; adapters emit the neutral event
  vocabulary and token-usage record (`input_tokens`, `output_tokens`, `total_tokens`) and advertise
  a capability descriptor (resume mode, native step cap, accepted effort); one adapter per (agent,
  transport) with no protocol impersonation
- Turn success is evidenced rather than inferred: a turn is reported successful only where the
  adapter observed the protocol's terminal success signal, a process's exit status is never read as
  a turn outcome, an adapter never reports success because a backgrounded process did not report a
  failure, and a workspace hook terminated by a signal is failed (Sections 9.4, 10.6, 10.7)
- A tool the workspace depends on is usable from a provisioned workspace with no step the agent
  takes first — so a workspace-dependency tool is not distributed as a submodule — and no agent
  session starts against a workspace whose working-tree derivation has not completed (Sections 9.7,
  16.5)
- Repository provisioning runs through the VCS engine (Section 9.7), host-side and credentialed,
  before any per-issue working tree is derived from the store, and exposes no provisioning verb to
  the agent; a provisioning failure is classified from the engine's typed result as
  `repository_provisioning_failures` and recovered repo-scoped (skip the repository's dispatches,
  retry on a later tick) rather than as a per-worker failure
- Privileged Operation Broker (`symphony` CLI) over a per-run socket, with authorization scope and
  structured results (`scope_denied` fails the run wherever in the attempt it arises, the broker
  performing no later request from it); the verb set carries no provisioning verb and
  the `pr` verb carries no base, so neither provisioning nor a pull-request target is reachable from
  the sandbox (Sections 9.7, 10.8)
- Per-run agent sandbox with a configurable profile (strict default), secret-bearing env scrubbed
  before start, and the broker socket as the only privileged channel; a boundary that cannot be
  instantiated fails the run closed rather than starting it unconfined, classified
  `agent_session_failures` on the orchestrator's own host (Sections 9.6, 14.1)
- The agent's environment is composed rather than inherited: no variable naming a location outside
  the run's workspace reaches it undeclared, and such a location resolves inside the workspace
  (Section 9.6)
- Outward credentials MAY be scoped per repository, written as
  `repository.<name>.vcs.git_credential`, an implementation supports that configuration, and a
  call's `credential_scope` is in the record (Sections 5.3.7, 8.7, 13.1, 15.3)
- The secret model splits outward credentials (broker-mediated, never in the sandbox) from
  repo-internal integrity values (repo-owned host-side hook environment; Section 15.3)
- Text captured from a subprocess (agent messages, host-side hook output) is redacted of the run's
  resolved secret values where it enters the process, so no orchestrator state, log sink,
  transcript, or status/API surface holds the raw value; the mechanism is documented and its
  known-value floor is supplemented, never replaced, by pattern matching (Section 15.3)
- The Execution Layer is realized by one execution process (the executor) per run behind an
  always-present orchestrator↔executor seam; local execution is its in-process transport, and the
  executor instantiates the sandbox, per-run broker socket, and credential-less agent wherever it runs
- Codex adapter launch command config (`codex.command`, default `codex app-server`)
- Tracker adapter (`linear`, `forgejo`) with reads and writes; Symphony-driven lifecycle via a
  repository-owned transition graph (`tracker.transitions` in `repo.policy.toml`, a `set_state`
  binding in the action-policy machine) keyed on agent milestone signals and observed run outcomes;
  each adapter advertises a static write-capability descriptor and an unsupported write surfaces
  `tracker_unsupported_operation`, a REQUIRED spelling (Section 11.4), rather than a silent no-op
- `set_state` is idempotent and surfaces `tracker_state_unreachable` / `tracker_state_conflict`,
  REQUIRED spellings (Section 11.4), rather than silently succeeding; a transition failure is
  logged and does not fail the run; `add_comment` is not idempotent, and a comment write whose
  outcome could not be determined is not re-sent (Section 11.8)
- Tracker adapters declare an auth mode (`secret` | `none`); `api_key`/`endpoint` and the secret
  provider apply only to `secret`-mode, and a `none`-mode local adapter keeps its store host-side

#### 18.1.3 Daemon Conformance

Required of the `daemon` topology only.

- Each repository's `WORKFLOW.md` is resolved within that run's own working tree, at
  `repository.<name>.workflow` (Sections 5.1, 5.3.7), and never at a host location outside a working
  tree
- `WORKFLOW.md` loader with YAML front matter + prompt body split
- Polling orchestrator with single-authority mutable state
- Issue tracker client with candidate fetch + state refresh + terminal fetch
- Agent and effort selected from policy (`default_agent`/`default_effort`) with `agent_by_label`
  per-issue overrides
- `fetch_candidate_issues` enumerates the complete matching set (adapter paginates internally) and
  `fetch_issue_states_by_ids` returns the complete normalized record for every id it resolves; a
  silent partial result is non-conformant in either (Sections 4.1.1, 11.1, 11.2)
- Candidate eligibility evaluated over the normalized record and the resolved configuration: every
  label in `tracker.required_labels` present, and the issue assigned to a configured
  `tracker.assignee`, both compared under `Lowercase Normalization`; a null configured assignee does
  not gate (Sections 4.2, 8.2). Both conditions are standing: they apply for as long as the run is
  in flight, not only at dispatch (Sections 5.3.1, 8.5)
- Dispatch preflight refuses a configured `tracker.assignee` on a tracker adapter whose capability
  descriptor does not declare that it populates `assignees`, surfacing `assignee_capability_unmet`
  (Sections 6.3, 11.7)
- Dispatch preflight surfaces the reason token Section 6.3's table states for each of its fourteen
  conditions, and reports the first in the table's stated order where a configuration fails several
- Dispatch preflight refuses an absent or empty `vcs.policy_branch` under the default
  `vcs.policy_source` with `missing_vcs_field`, applies the same absent-or-empty rule to every
  required `vcs` field, and does not require the key under `target_branch` (Sections 6.3, 9.7)
- Dispatch preflight refuses a `vcs.policy_source` the implementation does not support with
  `unsupported_policy_source`, ahead of the required-`vcs`-fields check, and never reads a misspelt
  value as the default (Sections 6.3, 15.4)
- Multiple repositories per instance, enumerated in `repository` with a key an entry does not carry
  resolving from the orchestrator level leaf by leaf (Section 5.3.7), and each entry pointing at its
  own `repo.policy.toml` and `WORKFLOW.md`; issue→repo routing from the entries' own `routing` rules
  and one shared tracker polled once per cycle; workspace/concurrency keyed by (repository, issue)
- The routing mapping is evaluated over the normalized record's own fields (`project`, `team`,
  `labels`, `assignees`, `state`) rather than over a raw tracker payload, and an issue more than one
  repository's rule claims is left unrouted and reported as `routing_ambiguous`, naming every
  repository matched, for an issue no condition over the record holds back, whatever the instance's
  load, and with no Section 14.1 failure class (Sections 4.1.1, 8.7, 14.2)
- Strict prompt rendering with `issue` and `attempt` variables: the REQUIRED minimal template
  subset with no portable filters (Section 5.4); a bound null value rendering as the empty string;
  a closed `issue` member set failing `template_render_error` whatever stage the engine resolves
  the unknown name at (Section 5.5); and map iteration in ascending key order with a two-element
  key/value entry (Section 12.2)
- Exponential retry queue with continuation retries after normal exit; a retry timer fire is
  matched to its arming by `generation` and discarded when it does not match, so a cancelled timer
  that fired anyway cannot collapse a backoff (Section 8.4)
- Both dispatch sites evaluate Section 8.2's conditions whole — a retry timer fire no less than a
  poll tick — so an issue that stopped satisfying one during its backoff is not re-dispatched, and
  both concurrency limits are tested at each rather than the global one alone (Sections 8.2, 8.3,
  16.7)
- Every worker-lifecycle message decided against the current running entry's `run_id` before it is
  accounted, so a run the orchestrator replaced cannot consume the entry that replaced it
  (Sections 4.1.5, 8.5)
- Configurable retry backoff cap (`agent.max_retry_backoff_ms`, default 5m)
- Concurrency headroom computed from the `running` map alone: a claim with no running entry — an
  issue queued for retry — is not counted against it (Sections 4.1.8, 8.3)
- The claim has one lifetime: taken at dispatch or at retry arming, released where the run it was
  held for ends without a retry taking it over, and released by a retry timer fire together with the
  entry it consumes — only a re-arm or a dispatch takes it back (Sections 7.1, 8.4, 8.5)
- Reconciliation that stops runs on terminal/non-active tracker states and on a standing-condition
  loss — a required label removed, the configured assignee unassigned, or the mapping no longer
  routing the issue to the run's recorded `repository` — owning the removal and
  runtime accounting for the runs it terminates so a worker exit it caused queues no retry
  (Sections 8.2, 8.5, 8.7)
- Every Orchestrator Runtime State field is assigned and documented as a recovery class
  (`Reconstructable` / `Ephemeral` / `Cached external signal` / `Durable`, Section 14.3), as is any
  state Core behavior requires beyond the fields Section 4.1.8 enumerates
- Workspace cleanup for terminal issues (startup sweep + active transition)

#### 18.1.4 VCS Engine

A conforming VCS engine is REQUIRED of any deployment that obtains or maintains a repository, or
that performs a remote VCS or forge operation — provisioning, push, back-merge, pull-request
creation, or merge. A deployment that performs none of them needs no engine. The engine's own
obligations are those of the engine contract and its specification (Section 3.4); the items below
are what this specification requires of a deployment that uses one, not a restatement of the
engine's checklist.

- A VCS engine (Section 3.4) whose plugin layer (`github`, `forgejo`) realizes provisioning,
  push/back-merge and the forge operations; a `scope.branch_pattern`-derived work branch and
  configurable authorship
- The code-host selection, its access parameters and extension bag, the credential pair, the remote,
  and `vcs.local_vcs` are operator config supplied to the engine per invocation (`vcs.*`, Sections
  5, 9.7); `repo.policy.toml` carries none of them. The store and working-tree locations are
  supplied the same way, per invocation, since Symphony owns the host layout and the engine
  materializes it
- `vcs.policy_source` selects where host-side Way of Working is read from, defaulting to
  `policy_branch`. Under that mode `vcs.policy_branch` is operator config with no default, resolves
  to the copy the configured remote holds, and is never a pull-request target — enforced by refusing
  a configuration in which it equals the resolved target, and by excluding it from permitted
  per-issue targets whatever `vcs.base_branch_allowed` lists. Where the implementation supports
  `target_branch` (Section 15.4), under that mode neither the requirement nor those two refusals
  apply, and Section 15.4 states what the mode gives up; the pull-request target resolves from the
  issue, then `vcs.base_branch`, then `repo.policy.toml` under the default mode, while under
  `target_branch` the third source drops out and a target from one of the first two is REQUIRED,
  being what says where the Way of Working is read from (Sections 9.7, 9.10, 15.4)
- The engine's forge plugin owns one-PR-per-issue with composed title/body and OPTIONAL review-thread
  writes (post/reply/resolve), advertising a static forge-capability descriptor
- Every mutating forge write carries the pull-request identity the run established rather than the
  work branch, re-verifies it immediately before writing — the pull request exists, carries this
  run's work branch as its head, targets the resolved base — and refuses on a mismatch with
  `pr_identity_mismatch` rather than retrying into a second overwrite (Section 9.10)
- A pull request targeting a base other than the resolved target refused by the engine ahead of
  the back-merge, the push and `create_pr` alike, and the issue parked as `pr_identity_mismatch`
  rather than retried or failed, a brokered verb that met the refusal returning
  `pr_identity_mismatch` as its reason code (Sections 9.8, 9.10, 14.2)
- The agent started past the back-merge only on `integrate:ok`, `integrate:up_to_date` or the
  conflict, any other result ending the attempt with a backoff retry (Sections 9.8, 16.6)
- A `merge:checks_pending` is met by dispatching the engine's bounded `await_checks` rather than a
  poll loop of Symphony's own, its exhausted and budget-floored outcomes park the issue, its failed
  outcome is returned to the agent as `merge:checks_failed` is, and its success does not license an
  unconditioned merge; the forge budget snapshot each engine invocation
  reports is recorded per run and repository under the forge's own bucket names, summed into nothing
  (Sections 8.11, 9.10, 13.5)
- The action-policy machine (Section 9.12): `(trigger) → (action)` with the `#class` fallback over the
  two engine-produced trigger kinds, an unmatched operation outcome fail-safe, an unmatched lifecycle
  position a no-op, and abstract `escalate` bound per front-end. `tracker.transitions`, a table
  Symphony reads rather than the executor, is matched by Symphony against its own trigger vocabulary
  (Section 11.6); so are `[tasks]` and `[driver]` where the implementation ships the OPTIONAL
  autonomous task management extension (Section 8.10), which is daemon-only
- Message formulation (Sections 9.8–9.10): commit authored + `scan-content`; PR composed
  (auto-compose default, agent prose overrides) with strict-title / relaxed-body scans; squash
  mechanically transformed via `pr_to_squash` at `before:merge`
- The deployment declares a `version_floor` for the engine, and classifies a below-floor refusal, an
  unavailable or non-conforming engine, and a usage/configuration result in which the policy did not
  run as `engine_invocation_failures`. Section 14.2 gives that class two scopes rather than one: the
  repository-declared causes — the floor and the operation flow, both stated in that repository's
  `repo.policy.toml` — are recovered repo-scoped, while an unavailable or non-conforming engine
  suppresses dispatch for every repository that requires one, no repository's policy being
  executable. An invocation failure raised inside a run takes the same class's recovery rather than
  the per-worker backoff its exit site would otherwise arm (Sections 16.6, 16.7)

### 18.2 RECOMMENDED Extensions (Not REQUIRED for Conformance)

Each extension below extends the layer profile named in its own section: the HTTP server, token
budget guards, provider quota backpressure, the forge budget guard, cross-session budget
aggregation, the node-scheduler, and autonomous task management extend `Daemon Conformance`; the
per-execution usage ledger extends `Broker Core Conformance`.

- HTTP server extension (Section 13.8) honors CLI `--port` over `server.port`, uses a safe default
  bind host, and exposes the baseline endpoints/error semantics in Section 13.8 if shipped. It owns
  the `server.*` namespace in the **operator policy config**: binding a host port is a deployment
  concern with a host-side effect serving instance-wide state, which a repository-owned, in-sandbox
  artifact MUST NOT carry (Sections 5, 15.4) — the placement stated for `observability.*` below.
- Durable state across restarts is governed by the recovery-class taxonomy (Section 14.3): the retry
  queue stays `Ephemeral` (backoff restarts after a restart), and durably persisting session
  accounting is the `Durable` class an OPTIONAL budgeting extension provides rather than a core
  requirement.
- Per-execution usage ledger extension (Section 13.6): an append-only, durable record of token usage
  keyed by `(issue_identifier, session_id)` and summarized by high-water mark, doubling as the
  RECOMMENDED realization of the `Durable` recovery class (Section 14.3).
- Token budget guards extension (Section 8.8): per-session / per-issue / global token caps with
  distinct exhaustion semantics (abort-and-requeue vs pause-dispatch), a parked
  `token_budget_exceeded` category and the transition trigger of the same name it owns (Section
  11.6), durable idempotent counters, and a deferred cost/currency layer.
- Provider quota backpressure extension (Section 8.9): a normalized provider-quota snapshot (class
  `Cached external signal`) fed in-band or by an OPTIONAL poller, with a dispatch-only pause above a
  threshold, implicit resume, and a configurable fail-open/closed policy on `UNKNOWN`.
- Cross-session budget aggregation extension (Section 13.5): the recorded per-run snapshots
  aggregated per bucket and keyed by credential scope, with no summing across scopes and no
  difference between readings attributed as Symphony's consumption. Recording the per-run snapshot
  is Core; only the aggregation is optional.
- Forge budget guard extension (Section 8.11): a pre-emptive check before a **mutating** forge call
  against an operator-named bucket floor, plus a one-shot warn threshold, with a stopped run parked
  rather than failed. Only the guard is OPTIONAL — **recording** the snapshot the engine already
  reports is Core, and needs none of the extension's configuration.
- Node-scheduler / remote-execution extension (Section 9.11): a remote executor carries the
  secret-isolation boundary (sandbox, per-run broker socket, credential-less agent) to its node,
  receives secrets over a directly mutually-authenticated channel with the node-scheduler off the
  secret path, runs the turn loop and commits tracker writes itself while the orchestrator reconciles,
  and is acquired through a four-verb adapter (`request_node`, `node_ready`, `lookup_by_run_id`,
  `signal_done`) with a `Provisioning` state, the `node_provisioning_failures` /
  `executor_bring_up_failures` classes
  (Section 14.1), placement-opaque concurrency (Section 8.3), and a `Durable` remote-mode run registry
  for reattach (Section 14.4). Owns the `compute.*` config namespace.
- Autonomous task management extension (Section 8.10): a daemon-only task model with computed
  completion (`tasks:all_closed` runs `ship`), credential-free broker task verbs
  (`add`/`split`/`close`/`need-help`/`update`), write-through materialization into the tracker
  (default on where the adapter declares `write_structured_task`; seeding and reconstruction read
  through `fetch_structured_tasks`), and the task list classified
  `Reconstructable` / `Durable` (never `Ephemeral` by default). Owns `[tasks]` / `[driver]` in
  `repo.policy.toml`, which Symphony, not the executor, matches against its own trigger vocabulary
  (Section 11.6).
- Observability settings (Section 13) own the `observability.*` config namespace: the log sink
  (Section 13.2), a human-readable status surface (Section 13.4), humanized event summaries (Section
  13.7), and the usage ledger's storage location and retention (`observability.ledger.*`, Section
  13.6) are configured there where an implementation makes them configurable. The namespace belongs
  to the operator policy config, not `WORKFLOW.md`: these are deployment concerns with host-side
  effects, and a repository-owned, in-sandbox artifact MUST NOT carry them (Sections 5, 15.4). This
  specification names the namespace, not the fields — sinks and surfaces are implementation-defined
  (Sections 13.2, 13.4), so an implementation defines what it needs under `observability.*` and
  documents it with the extension (Section 5.3) and in its Conformance Statement (Section 19).

### 18.3 Operational Validation Before Production (RECOMMENDED)

- Run the `Real Integration Profile` from Section 17.8 with valid credentials and network access.
- Verify hook execution and workflow path resolution on the target host OS/shell environment.
- If the OPTIONAL HTTP server is shipped, verify the configured port behavior and loopback/default
  bind expectations on the target environment.

## 19. Conformance Statement

A conforming implementation MUST publish a Conformance Statement: a single document recording the
choices this specification leaves to the implementation, so a consumer, auditor, or peer
implementation can determine what the implementation does without reading its source. It is the home
for the "MUST document" obligations dispersed through this specification, gathering those choices in
one place rather than restating their requirements.

The Statement MUST record:

- The layer profiles claimed and the deployment topology provided, by the names Section 3.4 and the
  Section 17 validation profiles define (`Broker Core Conformance`, `Daemon Conformance`;
  `engine-direct`, `interactive-agent`, `daemon`).
- The OPTIONAL extensions shipped and the configuration namespace each owns (Section 18.2).
- The engine `version_floor` the deployment declares (Section 18.1.4) and the agent-runner protocol
  floor the implementation advertises at bring-up (Section 10).
- A resolution for every `Implementation-defined` behavior and every other "MUST document"
  obligation in this specification, including: the identifiers a tracker adapter publishes in
  `assignees`, `project` and `team` (Section 4.1.1); the template constructs a `WORKFLOW.md` may use
  beyond the REQUIRED minimal subset and the filters the implementation offers (Section 5.4); the
  agent sandbox profile, the effective egress policy, and the composed environment set an agent
  receives (Section 9.6); whether the deployment scopes outward credentials per repository (Section
  15.3); the carrier by which an issue names its pull-request target, where a deployment admits one
  (Section 9.7); how the process identity `run_id` composes from is derived (Section 16.1); the
  bounds handed to the engine's bounded check wait and the forge budget guard's enablement (Sections
  8.11, 9.10); the approval, sandbox, operator-confirmation, and user-input-required policy (Section
  10.5); the protocol version and transport framing each agent adapter targets, and the published
  schema, if any, its composed payloads are validated against (Section 10) — distinct from the
  executor protocol floor above, which is the orchestrator↔executor seam's; the tracker adapter's
  result-limit and `metadata` choices (Section 11); the tracker error
  categories defined beyond Section 11.4's set and the agent-runner error categories defined beyond
  Section 10.6's (Sections 10.6, 11.4); the log sink or sinks and what happens when one of them
  fails (Section 13.2); the human-readable status surface, if any, the presentation of rate-limit
  data, and — where the aggregation extension is shipped — the sink it aggregates into and how long
  that data is retained (Sections 13.4, 13.5); the park-vs-retry disposition of
  `repository_provisioning_failures` and `engine_invocation_failures` (Section 14.2); the
  durable-store degradation when no store is configured, and the degradation when no store backs a
  `Cached external signal` field (Section 14.3); the secret-redaction mechanism and substituted
  marker for captured subprocess text (Section 15.3); how it is established that no route beyond the
  two this specification closes can write the policy branch, and how a host-side hook's unit is
  resolved (Section 15.4); and the host-side object-store path (Section 16.5).
- The recovery class assigned to each Orchestrator Runtime State field (Section 4.1.8), to any state
  an OPTIONAL extension introduces, and to any state Core behavior requires beyond the fields
  Section 4.1.8 enumerates, and the reset consequence of each field classified `Ephemeral`
  (Section 14.3).
- The trust and safety posture (Sections 1, 9.6, 15).

The Statement's format is `Implementation-defined`. `CONFORMANCE-STATEMENT-TEMPLATE.md` in the
specification repository is the RECOMMENDED shape: it enumerates each obligation above as a row an
implementation fills.
