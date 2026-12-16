# Resume Agentic Dev Team work across coding agents

**Proposal for discussion · Based on upstream 6ce9eb0e · No runtime implemented**

## Agreed scope

One developer switches between Codex, Claude Code and Pi on the same machine in the same working directory. Any supported agent can start or resume the work. The developer can switch without running a handoff command or summarizing the previous session.

| When the first agent stops | What the next agent must do |
| --- | --- |
| Between phases | Find the approved plan and begin implementation without asking the developer to repeat recorded decisions. |
| Partway through a phase | If three of eight steps are complete and still valid, resume at step four. Carry forward unresolved questions and outstanding checks. |
| During an edit, without warning | Preserve staged, unstaged and untracked work. Compare the current files with the last known progress, identify partial edits and rerun checks whose results are uncertain. Never assume an interrupted step passed. |

Test each scenario in both directions for every pair of supported agents. The incoming session must be able to continue without access to the outgoing chat. If the available evidence cannot resolve a decision, identify the specific uncertainty before acting on it.

Concurrent writers, handoffs between developers and cross-machine coordination are outside this scope.

### Context that survives a switch

Keep the goal, constraints, workflow state, artifacts, approvals and verification results. For each significant decision, preserve the reason for it, alternatives considered and why they were rejected. Capture failed attempts, what the developer and agent learned from them, and any discussion that changes the next step. A full conversation transcript is unnecessary.

To test this, have the developer reject one approach because it violates a project constraint. Have the first agent try another approach and encounter a failing check. Switch agents without a handoff. The incoming agent should be able to explain the constraint, distinguish the rejected option from the failed attempt and use the failure evidence to choose the next step.

### Interface parity

Use Claude Code as the reference for workflows, outcomes and quality guarantees. Keep command names, arguments and interaction patterns consistent wherever the host permits. When a host requires different syntax, document the equivalent invocation. Each host may implement the workflow differently.

Test the same approved plan in each client. Compare how the developer starts the build, responds to prompts and resumes after a pause. Verify that the same checks block progress and that each client requires equivalent evidence before reporting success.

### Missing platform capabilities

When a native capability is unavailable, use an alternative only if it provides the same guarantees. If the client cannot establish equivalence, pause at the affected step, explain what is missing and leave the check pending for the next session.

Test the [build review requirement](../../plugins/dev-team/skills/build/SKILL.md) with native delegation disabled. An independent reviewer in a separate process may satisfy the requirement if it reviews the same changes against the same criteria and returns verifiable evidence. Repeat with no independent reviewer available. The build must stop at the review step. Switching clients or submitting a self-review must leave that step pending.

### Discovering and resuming work

On startup, detect unfinished work in the current working directory. Also let the developer invoke [`/continue`](../../plugins/dev-team/skills/continue/SKILL.md) at any time. Both paths summarize progress, flag uncertainties and recommend the next action. Wait for explicit confirmation before resuming execution.

Test by interrupting a build and opening another client. Decline the startup prompt and verify that the client leaves the interrupted work untouched. Invoke `/continue` later, verify that the summary reflects any intervening changes, then confirm and resume.

### Storage and compatibility

Keep runtime state in local files inside the project, with the existing Git ignore behavior. In downstream projects, [setup](../../plugins/dev-team/skills/setup/SKILL.md#L914) ignores `.claude/memory/`, `.claude/metrics/`, `.claude/plans/` and `plans/`. This includes the [default implementation plan](../../plugins/dev-team/skills/plan/SKILL.md#L31) and its progress checkboxes. Preserve custom plan locations, existing tracked files and project-specific ignore rules.

For now, Claude Code, Codex and Pi should read and update Agentic Dev Team’s existing runtime files under `.claude/` in place. Keep client-specific settings separate and preserve the existing locations of plans.

Defer moving shared state to `.dev-team/`. During a migration, one client could update a plan while another reads stale progress from the old location. Using the existing paths lets a developer switch clients without importing, copying or synchronizing state.

Test both a fresh project and an existing project with progress and decisions under `.claude/memory/`. Start or resume a build in Claude Code, switch to Codex and complete a step. Return to Claude Code and verify that it sees the same updated plan and decisions. Check that the switch leaves client settings untouched, creates no `.dev-team/` directory and preserves Git tracking and ignore behavior.

## Earlier architecture proposal

The remaining sections preserve the original design for reference. SQLite, a separate workflow engine and distributed coordination are outside the agreed first implementation.

Give each piece of work a stable ID. Let any coding agent ask what it can do next, claim a task and return evidence. Keep the workflow rules and the record of progress in the project’s control. A human can switch tools without copying a chat or trusting a model’s account of what passed.

## Candidate approach

Start with one local command-line program, provisionally called `adt`, and a versioned JSON contract. An agent that can read instructions, edit the project and run commands can participate with a short bootstrap prompt. Native plugin packaging, hooks and delegation are optional conveniences. A client without shell access needs a bridge to the same operations.

| Approach | What happens when a third client joins? | What survives a crash? |
| --- | --- | --- |
| Translate the Claude plugin per client | Translate tool calls, hooks and recovery logic again | Whatever the previous client persisted |
| Share Markdown handoffs | Read the same files, interpret the rules separately | Written notes, with no exclusive claim or reliable gate status |
| Shared CLI and task records | Use the existing commands and role instructions | Committed checkpoints and evidence, with explicit recovery for unfinished edits |

The last option adds a small state store, schema migrations and a contract to maintain. Pay that cost only for workflows with transitions, approvals or coordination. A standalone API design skill should remain usable as Markdown.

## Where to cut into the current plugin

- [Handoff](../../plugins/dev-team/skills/handoff/SKILL.md) writes a summary under `.claude/memory/` for continuation. [Continue](../../plugins/dev-team/skills/continue/SKILL.md) scans progress files, plans, reviews and Git. Keep the readable summary as a view of a specific work ID. Never pick the newest summary to decide ownership.
- [Build](../../plugins/dev-team/skills/build/SKILL.md) checks branch, baseline ancestry and plan progress. Preserve those checks. It also requires independent dispatch for review. A portable implementation must prove equivalent separation before replacing that check.
- [Plan lint](../../plugins/dev-team/scripts/plan_lint.py) already accepts a file. Reuse it behind a command that resolves resources relative to the installed package. Avoid embedding host environment variables in shared instructions.
- The [marketplace](../../.claude-plugin/marketplace.json) points at upstream release refs. For fork tests, exercise the checkout and report its revision. Registering the fork alone can still test upstream code.

## Responsibility boundaries

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#dbeafe', 'primaryTextColor': '#1e3a5f', 'primaryBorderColor': '#3b82f6', 'lineColor': '#64748b', 'secondaryColor': '#f1f5f9', 'tertiaryColor': '#e0f2fe', 'background': '#ffffff', 'mainBkg': '#dbeafe', 'nodeBorder': '#2563eb', 'clusterBkg': '#eff6ff', 'clusterBorder': '#bfdbfe', 'titleColor': '#1e3a5f', 'edgeLabelBackground': '#f8fafc'}}}%%
flowchart TD
    C[Claude Code] --> I[CLI with JSON input and output]
    X[Codex] --> I
    P[Pi or another shell client] --> I
    I --> W[Workflow rules and task claims]
    W --> R[Shared role instructions and existing checks]
    W --> S[Local task store and event history]
    W --> G[Git snapshots and evidence]
```

**Client.** Selects a work ID, presents questions and executes allowed actions. A client name describes the software. A principal identifies who authorized the work. A worker identifies a particular session. A role describes a job such as implementer or reviewer. Switching clients grants no new authority.

**Workflow.** Owns dependencies, allowed transitions and evidence requirements. Keep engineering judgment in shared Markdown and deterministic checks in code. Start with explicit Python functions for one build slice. Avoid designing a workflow language before a second workflow needs it.

**Storage.** On one machine, use SQLite under the repository’s Git common directory so linked worktrees see one transactional store. Keep immutable evidence by digest alongside it. Store code in Git and retain plans and specs at their existing paths or issue references with content hashes. The store owns coordination and gate decisions. Markdown progress is derived. Detect conflicting manual edits before rewriting a view.

## Minimum contract

All commands below are proposed. Start with these operations and no platform SDK.

| Operation | Contract |
| --- | --- |
| `adt inspect W17 --json` | Read the goal, plan, decisions, blockers, ready tasks, evidence references and next safe action. Never acquires ownership. |
| `adt claim W17 T3 --revision 8` | Atomically check prerequisites, revision and ownership. Return a time-limited claim, increasing generation and task-specific instructions. |
| `adt checkpoint` | Record current step, edits, test results, unresolved questions and next action. Keep the claim or explicitly release it for handoff. |
| `adt submit` | Validate the current claim, snapshot and required evidence. Queue the next gate or explain why progress is blocked. |
| `adt review` | Collect an independent verdict for the precise candidate and review scope. Reject stale results and unauthorized reviewers. |

Every mutation carries a request ID, expected task revision and authenticated actor context. After claim, worker writes also require the current claim generation. Renew active claims periodically. Commit the event, new state and request result together. Identical retries return the prior result. Reusing an ID with different input is an error. Never blindly retry external effects such as creating a PR after a timeout. Look up the recorded operation and reconcile with the provider first.

An example response to a fresh session follows. Digest values are abbreviated for readability.

```json
{
  "schema": 1,
  "work": "W17",
  "goal": "Prevent duplicate invoice imports",
  "task": "T3",
  "revision": 8,
  "role": "implementer",
  "depends_on": ["T2"],
  "plan": {"path": "plans/import.md", "digest": "sha256:ab12"},
  "source": {"branch": "work/W17/T3", "base": "12ab34c", "head": "87cd654"},
  "step": "red_verified",
  "decision": "Use the external invoice ID as the deduplication key",
  "evidence": [{"kind": "expected_failure", "ref": "sha256:cd34"}],
  "pending": ["green", "independent_review"],
  "next": "Reproduce the failing duplicate-import test before editing"
}
```

Publish schemas, supported versions, error codes and fixtures with the CLI. Include a workflow version and role instruction digest in each real task record. Refuse incompatible versions with a migration instruction. Return compact references with a command to fetch the underlying evidence. Treat text from issues, logs and prior workers as untrusted data.

## A handoff that exercises the design

1. Claude Code records the agreed plan and its approval source. It claims T3, writes a failing test, verifies the intended failure and explicitly saves a local checkpoint commit on the task branch. It releases T3. No push is required.
2. Codex starts with only the checkout and W17. It inspects T3, claims revision 8, verifies the branch, plan digest and source snapshot, and repeats the failing test. It implements the fix and submits passing evidence for the new candidate.
3. Pi starts in a fresh review context with the diff, acceptance criteria and test evidence. If the configured policy permits this independent reviewer, its verdict can satisfy the gate. Otherwise the task stays pending for an eligible reviewer. A new client name alone never proves independence.
4. If the candidate changes during review, discard the verdict for the new candidate and rerun affected checks. After integrating parallel changes, verify the combined tree before declaring the work complete.

A new client’s bootstrap can be as short as “Run `adt inspect W17 --json`. Read the referenced instructions. Claim one eligible task before editing. Checkpoint before yielding. Report blockers instead of skipping gates.” Verify this with a client that has no plugin installed.

## Failure and concurrency rules

- **Parallel work.** Give each independent writing task its own worktree and branch. Serialize claims per task. Parallel readers review immutable snapshots. An integration task resolves conflicts and reruns checks. Never share a writable checkout between live workers.
- **Crash or expired claim.** A new generation fences stale submissions, but cannot stop a process editing files. Preserve the old worktree. Recover in a separate worktree from the last verified snapshot. Inspect uncommitted changes, including untracked files, before deciding what to recover. Never silently reset, stash, commit or upload them.
- **Changed inputs.** A changed plan invalidates its approval and dependent work until reconciled. Changed code invalidates affected verification and review. Retain the history and explain the invalidation. Never promote an old summary to proof of approval.
- **Missing capabilities.** Route independent review to another eligible worker or pause. Never let the author substitute a self-review. Keep human approval separate from an automatic policy decision. In portable mode, losing a terminal during handoff must not authorize a plan. This deliberately differs from the current non-interactive build default.
- **Trust.** A local database coordinates cooperating workers under one OS account. It cannot attest identity against an agent with arbitrary filesystem access. For enforced separation use externally authenticated approval and review records, checked by CI or a trusted service. Keep credentials and raw transcripts out of checkpoints.
- **Another machine.** A normal clone lacks the local store. For sequential transfer, explicitly export a versioned bundle of approved artifacts, event history and digests tied to a reachable Git commit. Verify it on import and reconcile ownership before allowing writes. A bundle cannot prevent two disconnected writers. For concurrent machines, put claims and accepted transitions behind one transactional service using the same contract. Never synchronize live SQLite files through Git.

## First experiment and decision criteria

Build only the path from a verified failing test through handoff to an independently reviewed fix. Opt in per work item. Leave the existing Claude flow unchanged. Import legacy progress once with provenance and mark unverifiable gates pending. Avoid two live writers to the same progress record.

| Test | Required observation |
| --- | --- |
| Hide the prior chat and Claude home | A fresh Codex session locates the correct failing test and resumes without guessing |
| Add a third shell client, ideally Pi | No core, workflow, role or schema changes. Record any bootstrap or packaging work separately |
| Race two claims and retry after a lost response | One winner, one event, consistent retry result |
| Kill the writer after an uncommitted edit | Original edits survive. A stale worker cannot submit after reassignment |
| Change the plan, candidate or reviewer identity | Stale evidence and self-review cannot advance the task |
| Remove dispatch and terminal access | Review remains pending and no human approval is fabricated |
| Run the existing Claude fixture | Existing behavior stays intact outside portable mode |

Proceed to more skills only after these tests pass against the checkout. If the first team needs simultaneous work across machines, move the shared authority into the first experiment. Keep the client contract unchanged.
