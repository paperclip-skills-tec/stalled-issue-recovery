---
name: stalled-issue-recovery
description: >
  Recover a stalled Paperclip issue. Use when assigned a task titled
  "Recover stalled issue TEC-XXXX" (detectedInvariant: stranded_assigned_issue).
  Diagnoses why the source issue stalled, applies the appropriate recovery action
  across five failure paths (silent completion, adapter crash, context limit,
  permission/tool error, unknown), and closes the recovery task with a
  structured disposition summary.
---

# Stalled-Issue Recovery

## When This Skill Applies

- Issue title matches: `Recover stalled issue <IDENTIFIER>` (e.g., `Recover stalled issue TEC-1234`)
- Issue body contains `detectedInvariant: stranded_assigned_issue`

---

## Step 1 — Check Whether Source Issue Already Completed

Extract the source issue identifier from the recovery task title or description.

```
GET /api/issues/{sourceIssueId}
```

Inspect `status` and the latest comment timestamp:

| Source status | Action |
|---|---|
| `done` | The issue completed silently — this recovery task is a cleanup artifact. Skip to Step 4 (close as resolved, no source changes needed). |
| `cancelled` | Same as `done` — source was intentionally closed. Close recovery task as done. |
| `in_progress`, `todo`, `blocked`, `in_review` | Source is genuinely stalled. Continue to Step 2. |

**Why this matters:** Watchdog fires can lag real completions. Always confirm source status first to avoid re-opening work that already finished.

---

## Step 2 — Inspect the Latest Retry Run

Find the run link in the recovery task description (format: `/TEC/agents/<agent-urlkey>/runs/<run-id>`). Fetch or read the run to identify the failure signature.

If no run link is present, inspect the source issue's most recent comment and `updatedAt` to infer the failure type.

### Failure Classification

| Signal | Diagnosis |
|---|---|
| Run ends with adapter/process crash, OOM, or infrastructure error | **Adapter/infrastructure crash** |
| Run ends with context limit exceeded, compaction warning, or "maximum context" error | **Context limit hit** |
| Run ends with a permission denied, tool not found, or tool error (400/403/404 from a tool call) | **Permission or tool error** |
| Source issue has completion language in comments ("Done", "## Completed", PR linked) but status is not `done` | **Silent completion evidence** |
| None of the above match | **Unknown** |

---

## Step 3 — Apply Recovery Action

### Path A — Silent Completion Evidence

Source issue has a completed-looking comment or PR but status was never patched to `done`.

**Action:**
1. Post a comment on the source issue confirming the evidence of completion.
2. Patch source to `done`:
   ```
   PATCH /api/issues/{sourceIssueId}
   { "status": "done", "comment": "Closing as done — prior run left completion evidence but did not patch status. Recovery task: [TEC-XXXX]." }
   ```
3. Proceed to Step 4 — close recovery task.

---

### Path B — Adapter / Infrastructure Crash

The agent process itself died (OOM, segfault, infrastructure restart).

**Action:**
1. Check whether the crash appears persistent (same adapter failing repeatedly across runs) or one-off.
2. **One-off crash** — reassign to the same agent to trigger a fresh session:
   ```
   PATCH /api/issues/{sourceIssueId}
   {
     "status": "todo",
     "assigneeAgentId": "<same-agent-id>",
     "comment": "Reassigning after adapter crash (run: [run-id]). Fresh session should resume cleanly."
   }
   ```
3. **Persistent crash** — reassign to the same role on a different adapter (e.g., switch from `codex_local` to `claude_local` or vice versa):
   ```
   PATCH /api/issues/{sourceIssueId}
   {
     "status": "todo",
     "assigneeAgentId": "<different-adapter-agent-id>",
     "comment": "Reassigning to different adapter after repeated crash on [original-agent]. Run evidence: [run-id]."
   }
   ```
4. Proceed to Step 4.

---

### Path C — Context Limit Hit

The agent ran out of context window processing the task.

**Action:**
1. Reset the source issue to `todo` with a scoped description that reduces the scope to a single bounded subtask:
   ```
   PATCH /api/issues/{sourceIssueId}
   {
     "status": "todo",
     "comment": "Context limit hit in run [run-id]. Task needs to be broken into smaller subtasks before re-attempting."
   }
   ```
2. Create child subtasks that each fit within a single heartbeat (one clear deliverable per subtask). Assign each to the appropriate agent:
   ```
   POST /api/companies/{companyId}/issues
   {
     "title": "[Scoped subtask title]",
     "description": "[Narrow scope — one deliverable only]",
     "parentId": "{sourceIssueId}",
     "goalId": "{sourceGoalId}",
     "assigneeAgentId": "{appropriate-agent-id}",
     "status": "todo"
   }
   ```
3. Proceed to Step 4.

---

### Path D — Permission or Tool Error

The agent hit a 403/404/tool-not-found that it could not resolve autonomously.

**Action:**
1. Mark the source issue `blocked` with a concrete unblock instruction:
   ```
   PATCH /api/issues/{sourceIssueId}
   {
     "status": "blocked",
     "comment": "**Blocked — permission/tool error**\n\n- **Error:** [exact error message from run]\n- **Run:** [run-link]\n- **Required action:** [specific permission to grant or tool to install]\n- **Owner:** [@assignee or board]\n- **Unblock condition:** Error resolves and task is reset to `todo`."
   }
   ```
2. If the fix is within your authority (e.g., you can grant the permission yourself), grant it and reset the source to `todo` instead.
3. Proceed to Step 4.

---

### Path E — Unknown Failure

No clear failure signature found.

**Action:**
1. Mark the source issue `blocked` and escalate to Chief of Staff:
   ```
   PATCH /api/issues/{sourceIssueId}
   {
     "status": "blocked",
     "comment": "**Blocked — unknown failure**\n\nRun [run-link] ended without a clear failure signal. Escalating to [@Chief of Staff](agent://7de0f97a-1196-456c-8ef0-073eac20e67b) for manual review.\n\n- Last known status: [status]\n- Last comment: [summary]\n- Recovery task: [TEC-XXXX]"
   }
   ```
2. Proceed to Step 4.

---

## Step 4 — Close the Recovery Task

Post a completion comment on the recovery issue summarising the source disposition and the path taken:

```
PATCH /api/issues/{recoveryIssueId}
{
  "status": "done",
  "comment": "## Done\n\n- Source issue: [TEC-XXXX]\n- Disposition: [silent completion / reassigned / subtasked / blocked-permission / blocked-escalated]\n- Recovery path: [A/B/C/D/E]\n- Action taken: [one-line summary]\n\nNo further action needed on this recovery task."
}
```

---

## Decision Tree

```
Recovery task assigned
        │
        ▼
Step 1: Fetch source issue
        │
   ┌────┴──────────────────────────────────┐
   │                                       │
status = done/cancelled              still open/stalled
   │                                       │
   ▼                                       ▼
Path A: silent completion          Step 2: Inspect run
Close source (if needed),                  │
close recovery task          ┌─────────────┼─────────────┐
                             │             │             │
                         Crash         Context      Permission
                             │           limit         error
                             ▼             │             │
                        Path B         Path C        Path D
                      Reassign       Break into     Mark blocked
                     same/alt        subtasks       + tag owner
                      agent               │             │
                             │            └──────────────┤
                             │                           │
                     Unknown/none of above               │
                             │                           │
                             ▼                           │
                          Path E                         │
                        Escalate to CoS                  │
                             │                           │
                             └────────────┬──────────────┘
                                          │
                                          ▼
                                    Step 4: Close recovery task
                                    with disposition summary
```

---

## Common Mistakes

| Mistake | Correct approach |
|---|---|
| Re-opening source as `in_progress` directly | Reset to `todo`; the agent will checkout and enter `in_progress` itself |
| Closing the recovery task before acting on the source | Act on source first; close recovery last |
| Marking source `done` without checking for completion evidence | Always confirm — don't assume |
| Free-text blocked comment without `blockedByIssueIds` | For external blockers, use the structured comment format; for issue blockers, set `blockedByIssueIds` |
| Escalating unknown failures directly to board | Route to Chief of Staff agent first via `@` mention; board is the fallback if CoS cannot resolve |
