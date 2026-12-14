# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.2] - 2026-12-14

### Removed

- Stop injecting the producer check into ordinary prompts in Claude, Codex,
  and OpenCode. Keep the worker envelope and invalid-contract reminders.

## [1.3.1] - 2026-12-14

### Fixed

- Require a Code4Fun join reply that confirms the quest, persona, and XP
  before assigning a move. Record confirmed joins and rejoins in the event log.

## [1.3.0] - 2026-12-14

### Added

- Bundle Code4Fun as a separate skill with a Game Master, side quests,
  campaigns, peer consultation, and an append-only record of scoring decisions.
  Brief every room on the game and send feedback when its score changes.

## [1.2.0] - 2026-12-10

### Changed

- Make Basic Memory the entry point for resumable handoffs without duplicating
  the event log. Require evidence at the actual boundary and use a fresh
  reviewer for unclear or recurring failures.
- Bundle Roundtable as an optional playbook, surface a decision meter in Status,
  and document bounded System One choices and private credential setup.

## [1.1.2] - 2026-10-30

### Changed

- Favor small, independently useful Hive slices and ready work without
  fragmenting coherent changes, occupying validation capacity, or inventing
  busywork. Batch expensive gates under the existing verification policy.
- Attach worktree write ownership to active claims, including integration,
  with explicit owner, checkout, base, branch and edit scope in existing fields.
- Preserve blocked claims and unfinished work until safe explicit release;
  clarify that read-only review and evidence hashes do not grant write access.

## [1.1.1] - 2026-10-30

### Fixed

- Scope verification to affected behavior during implementation and repair,
  preserving required broad integration and release gates.
- Let independent reviewers reuse traceable execution evidence without
  repeating expensive suites solely because the reviewer changed.
- Require explicit provenance, scope/freshness checks and truthful execution
  attribution; keep project-specific fresh-run requirements authoritative.

## [1.1.0] - 2026-10-30

### Added
- Opt-in Hive Mode with worker proposals and claims, isolated parallel writers,
  peer review eligibility, and explicit native-review fallback decisions.
- A portable, read-only JSON evidence helper for required fields, task/result
  identity matching, and SHA-256 receipts without a Crowded dependency.

### Changed
- Bound review to acceptance and affected risks; let reviewers write their own
  evidence artifacts and preserve Hive claims in status and handovers.

## [1.0.1] - 2026-10-29

### Fixed

- Normalize CRLF Markdown reads in contract tests so Windows checkouts extract
  code examples and frontmatter correctly; cover CRLF worker prompts explicitly.

## [1.0.0] - 2026-10-29

### Breaking

- Require protocol/event v4. Existing projects must explicitly preserve old logs
  and carry unresolved work into a fresh log after confirming no work is in flight.
  See `docs/migrate-to-v4-prompt.md` for an operator migration prompt.

### Changed

- Replace classification ceremony with original intent and adaptive direct or
  runnable-draft routes, including independent challenge and final validation.
- Use protocol/event v4 only, with explicit logical task and dispatch-stage IDs;
  older active projects need explicit carryover without rewriting history.
- Preserve finding resolutions and intent alignment across review rounds.
- Promote scoped evidence-backed memory and recurring lessons into useful context,
  capabilities, or executable checks; target System One at expensive exploration.
- Align Status, Housekeeping, Audit, Trello, and shorter vendor reminders with
  the current contract and outcome-based metrics.

## [0.29.0] - 2026-10-15

### Changed

- Check effective room settings after controls and preserve validation results
  by stage and code revision.
- Recover required Headroom-compressed evidence through its retrieval endpoint.
- Focus worker System One calls on context selection and investigation, and
  distinguish skipped work from advice-followed savings.
- Keep checkpoints focused on meaningful state changes and actionable handovers.

## [0.28.0] - 2026-10-09

### Changed

- Require every System One call to name expensive work it can eliminate and to
  report whether that work was actually avoided.
- Port the OpenCode adapter to the OpenCode 2 plugin definition and prompt hook.

## [0.27.0] - 2026-10-09

### Added

- Add optional System One provider discovery, shadow-mode decision receipts,
  and derived effectiveness metrics without a runtime dependency.

## [0.26.0] - 2026-09-28

### Added

- Add role-specific System 1 decision contracts for producer routing and worker
  execution, with explicit System 2 escalation triggers.

## [0.25.0] - 2026-09-18

### Added

- Add optional evidence-backed invariants to task verification contracts.

### Changed

- Require a Basic Memory availability check and targeted search before every
  task is classified, assigned, dispatched, or started.

## [0.24.0] - 2026-08-28

### Added

- Derive optional workflow-health rates and median elapsed cycle time in
  Code4Me Status from existing lifecycle events without new telemetry, storage,
  or model rankings.

## [0.23.0] - 2026-08-28

### Added

- Add an optional verification contract that carries exact project commands and
  observable evidence through implementation and independent validation without
  creating new project artifacts.

## [0.22.0] - 2026-08-25

### Added

- Select Crowded rooms from user-configured capabilities, model capacity, and
  relative cost while preserving cross-vendor validation and compatibility with
  older rosters.
- Add `assigned_role` to task envelopes and dispatch events.
- Add role-aware worker contract reinforcement and producer self-check nudges to
  the existing Claude, Codex, and OpenCode adapters.

## [0.21.1] - 2026-08-24

### Changed

- Keep the producer's main context orchestration-only when a Crowded room or
  native subagent can perform engineering work or independent validation.
- Make inline producer validation the final eligible fallback after fresh
  Crowded, native, and recycled contexts are unavailable.

## [0.21.0] - 2026-08-24

### Added

- Add the Code4Me Technical English profile, based on ASD-STE100, for technical
  and operational communication across users and agents while preserving exact
  technical literals.

## [0.20.1] - 2026-08-20

### Fixed

- Normalize Markdown fixture line endings in tests so CRLF Windows checkouts
  exercise the same contracts as Linux and macOS.

## [0.20.0] - 2026-08-20

### Added

- Add one-shot Crowd Mode for adaptive cross-vendor waves over the live
  Crowded roster while reusing existing tasks, envelopes, and checkpoints.

### Changed

- Allow an explicit Crowd Mode producer to dispatch a complete planned wave
  before checkpointing and yielding, without permitting active waiting.

## [0.19.0] - 2026-08-19

### Changed

- Make producers delegate implementation to an eligible Crowded room or native
  subagent before self-implementing, with recorded reasons for fallback.
- Prefer validator vendors distinct from the implementer and record degraded
  coverage when standard work cannot use a cross-vendor route.

## [0.18.0] - 2026-08-19

### Added

- Allow gitignored `.code4me/trello.json` files to carry Trello credentials,
  with environment variables retaining precedence.
- Add a cross-platform Node launcher that loads local credentials before
  starting the pinned Trello MCP server.

### Changed

- Route the Crowded MCP recipe through the Code4Me launcher while preserving
  the existing direct environment-variable setup.

## [0.17.0] - 2026-08-19

### Added

- Add optional two-way Trello synchronization with one card per logical task,
  human Ready intake, agent-created proposals, correlated lifecycle events, and
  read-only Status reporting.
- Document a pinned Node-based Crowded MCP recipe that works without Bun or
  platform-specific shell wrappers on macOS and Windows.
- Add a required-tool MCP handshake and CI matrix for Linux, macOS, and Windows.

### Changed

- Keep Code4Me validation authoritative when board state is edited manually;
  moving a card to Done cannot complete an unvalidated task.

## [0.16.0] - 2026-08-17

### Added

- Let the producer propose an inspectable provisional quality bar when the user
  has not supplied one, without making routine work wait for approval.
- Compare the actual artifact by direct, blind A/B, metric, or acceptance
  evidence and return one highest-leverage quality gap for bounded repair.

### Changed

- Freeze quality bars during validation and preserve the existing one-repair,
  one-revalidation limit instead of introducing an open-ended refinement loop.

## [0.15.0] - 2026-08-12

### Added

- Let Housekeeping rotate oversized, fully closed event logs into hashed
  immutable archives while leaving one self-contained active checkpoint.
- Add evidence-backed Basic Memory health audits and explicit, provenance-safe
  consolidation.

### Changed

- Keep normal Status and resume work on the bounded active log, consulting
  archives only for requested history or integrity checks.
- Let Codex discover `.codex-plugin/hooks.json` conventionally instead of using
  the unsupported manifest `hooks` field.

## [0.14.0] - 2026-08-10

### Added

- Carry an explicit source-comment policy and deferred work in task envelopes.
- Give v3 envelopes distinct milestone, logical-task, and dispatch-stage IDs
  while preserving v2 event-log compatibility.

### Changed

- Split milestones into multiple tasks only for independently valuable or
  validatable slices.
- Reject project-management bookkeeping introduced in source comments.
- Require observable Basic Memory search/read evidence and explicit empty or
  unavailable outcomes for non-trivial work.

## [0.13.0] - 2026-08-03

### Added

- Carry relevant root and scoped `AGENTS.md` / `CLAUDE.md` files into task
  context without taking ownership of project instructions.
- Select compact language and platform references from the task's actual paths,
  manifests, or deployment target.
- Recommend architect, researcher, security-reviewer, and QA specialists only
  for bounded task needs, with a recorded reason.

### Changed

- Require incoming workers to read supplied project and conditional context
  references before planning.

## [0.12.2] - 2026-08-02

### Fixed

- Preserve the existing `asynchronous` delivery value for Crowded v2 envelopes
  while keeping native subagent delivery explicitly managed and joined.

## [0.12.1] - 2026-08-02

### Fixed

- Limit passive waiting to accepted Crowded Doorbell sends and require producers
  to join host-native subagents and collect their results.

## [0.12.0] - 2026-08-02

### Added

- Let Housekeeping append one structured handover checkpoint and promote only
  validated durable lessons to Basic Memory.

### Changed

- Make Code4Me and Status consume the latest handover before work resumes and
  report repository drift instead of presenting stale state as current.

## [0.11.0] - 2026-08-02

### Added

- Mark every cross-room envelope as a mandatory Code4Me work order and require
  truthful toolbox evidence in completed results.

### Changed

- Strengthen Claude, Codex, and OpenCode incoming-envelope adapters to require
  the installed Code4Me workflow or return blocked when it is unavailable.
- End producer and worker turns after Doorbell sends instead of polling or
  launching background waiters that prevent queued PTY delivery.

## [0.10.0] - 2026-08-01

### Added

- Add lightweight milestones, independently validatable tasks, temporary task
  teams, and compact append-only checkpoints.
- Select a fast, balanced, or deep model tier and suitable effort for each task
  role, applying exact vendor models only from reviewed mappings.
- Add lean optional design and independent-validation checklists.

### Changed

- Require independent validation for every engineering change, with one bounded
  repair and revalidation before blocking.
- Reduce task weights to light, standard, and critical; weights now control
  validation rigor rather than fixed teams or documentation.
- Derive Status and Housekeeping from lifecycle events and the latest checkpoint
  instead of requiring copied trackers, handoff manifests, or template trees.

## [0.9.0] - 2026-08-01

### Added

- Run up to two blind audit passes across distinct normalized Crowded vendors,
  then synthesize findings with vendor agreement provenance.

### Changed

- Always use an eligible Crowded peer for audits and label degraded
  single-vendor or unknown coverage honestly.
- Reserve fresh-context recycling for independence, never vendor diversity.

## [0.8.0] - 2026-08-01

### Added

- Add a read-only `code4me-audit` skill for ranked, evidence-backed bugs,
  security, performance, maintainability, and test-gap findings.
- Reuse bounded Code4Me orchestration to verify serious audit findings without
  applying fixes.

## [0.7.0] - 2026-08-01

### Added

- Recycle the completed worker as a fresh-context verifier when no independent
  Crowded room is available and that room explicitly allows control.

### Changed

- Persist the accepted work result before any context clear, require an applied
  control response, and rediscover readiness before verification dispatch.

## [0.6.0] - 2026-08-01

### Added

- Add an optional independent verification stage with a shared parent task ID,
  fresh roster discovery, and correlated work and verification events.

### Changed

- Bound orchestration to direct work, one worker, or one worker plus one
  verifier; repair findings remain the producer's responsibility.

## [0.5.0] - 2026-08-01

### Added

- Discover Crowded's authenticated live roster before dispatch and select only
  a ready raw peer with a numeric `room-N` identity.

### Changed

- Prefer a suitable existing Crowded room over a host-native worker, while
  retaining native workers and direct execution as graceful fallbacks.

## [0.4.0] - 2026-07-31

### Added

- Add Basic Memory search, envelope references, durable candidate write-back,
  and a small first-use memory map contract for non-trivial tasks.
- Add question-shaped routing for Basic Memory, CodeGraph, CCC, Context Mode,
  and narrow native reads.
- Add advisory incoming-envelope and broad-source hooks for Claude and Codex,
  plus the incoming-envelope nudge for OpenCode.

### Changed

- Extend dispatch and result events with memory status, references, candidates,
  and persisted Basic Memory references.

## [0.3.0] - 2026-07-31

### Added

- Add the read-only `code4me-housekeeping` skill for task closure, worktree
  scope, check evidence, release consistency, and commit readiness.

## [0.2.0] - 2026-07-31

### Added

- Add the read-only `code4me-status` skill for awaiting tasks, recent results,
  and event-log issues.

### Changed

- Mark delegated task envelopes `delegation: forbidden` so workers execute the
  assigned task instead of redispatching it.

## [0.1.0] - 2026-07-31

### Added

- Add the minimal Code4Me plugin with one-worker task dispatch, correlated
  results, and the append-only `.code4me/events.jsonl` audit trail.
