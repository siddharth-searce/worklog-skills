---
name: sayonara
description: Use when the user says "sayonara" (or /sayonara) to close out a session or task - appends a work-log entry for the session to ~/worklog/WORKLOG.md, capturing summary, challenges, outcome, learnings, improvements, impact, JIRA ids, master-task grouping, and time spent including rework time.
---

# Sayonara — log the session

The user typed `sayonara`. One session = one task = one entry.

## Steps

1. Read the last ~30 lines of `~/worklog/WORKLOG.md` so the new entry matches the existing format and you don't duplicate today's heading.
2. Fill the template below **from this session's actual conversation**. Never invent work that didn't happen. If the session produced nothing loggable (a question, a lookup, an aborted task), say so and skip the write.
3. Resolve JIRA and master-task fields (below).
4. Show the drafted entry in the response and ask the user to confirm or correct — especially the two time numbers.
5. On confirmation, append it under today's `## YYYY-MM-DD` heading (create the heading if it's not there yet).

## Time fields

- **Time spent** — wall-clock on the task. Estimate from the session; mark `(est.)`.
- **Rework time** — of that total, how much went to fixing problems *we* created (wrong approach, bug I introduced, misread requirement, redone work). `0` is a valid and good answer. This number is the point of the tracker, so don't round it away.

## JIRA

If any issue key (`ABC-123`) came up in the session — mentioned by the user, in a branch name, a commit message, or a PR title — record it.

- Put every key touched in the `**Jira:**` field. Multiple keys, comma-separated.
- Best-effort: fetch the issue summary via the Atlassian MCP (`getJiraIssue`) so the entry reads `PROJ-1234 — Fix payroll rounding` instead of a bare key. If the MCP isn't connected or the fetch fails, log the bare key and move on. Never block the entry on it.
- Don't guess a key from context. No key mentioned → `**Jira:** —`.

## Master task (multi-session work)

One master task often spans several sessions. Group them with a `**Master:**` field so they roll up later.

- **Identifier:** the JIRA epic or parent key when there is one (`getJiraIssue` on the child returns its parent/epic). No JIRA → a stable kebab-case slug the user picks or you propose, e.g. `payroll-revamp`.
- **Session number:** `grep -c 'Master:.*<identifier>' ~/worklog/WORKLOG.md` — this entry is that count + 1.
- **Continuity:** before writing, read the previous entries for that master (`grep -n -A12 'Master:.*<identifier>'`). The new entry's Summary should say what moved *since* the last session, not restate the whole project.
- **Closing it out:** when the master task is actually done, add a final line to the entry: `**Master complete:** <total sessions>, <total time>, <one-line result>.` That line is what goes in the quarterly report; the individual sessions are the evidence behind it.
- Standalone one-session work → `**Master:** —`.

## Template

```markdown
### <Task title> — <time spent> (rework: <rework time>)

**Jira:** <KEY — summary, comma-separated, or —>
**Master:** <epic key or slug> (session N) — or —

**Summary:** what was asked and what got built/fixed/decided. 2-3 sentences.

**Challenges:** what actually got in the way. Concrete, not "it was complex".

**Outcome:** what exists now that didn't before. Files, decisions, shipped changes.

**Impact:** who/what this helps and how. If it's small, say small.

**Learned:**
- *You:* something the user learned or now knows about their system.
- *Claude:* something about this codebase/user's preferences that would have made this faster.

**Improved:** the concrete change to how we work next time. One line. Skip if nothing changed.
```

## Rules

- Honest over flattering. A session that went badly is the most valuable entry in the file — write it that way.
- No filler. An empty section gets `—`, not padding.
- If a learning is durable (user preference, project constraint), also save it to memory per the memory instructions.

## Offline work

If the user types `sayonara` with a description of work that did **not** happen in this session
(`sayonara: spent the morning debugging the payroll import with the backend team`), log that instead
of the session. Same template, but you know nothing beyond what they told you — so ask for the gaps
that matter (outcome, time, rework) in one batch rather than inventing them, and leave a section `—`
if they don't answer it. Mark the title with `[offline]`.

A `sayonara` with both a description and real session work gets two entries.

## Reporting

For a quarter/master rollup, the file is the database — grep it, don't maintain a second index:

- One master task, all sessions: `grep -n -A14 'Master:.*PROJ-1200' ~/worklog/WORKLOG.md`
- Everything touching an issue: `grep -n -B4 'PROJ-1234' ~/worklog/WORKLOG.md`
- A quarter: `sed -n '/## 2026-07/,/## 2026-10/p' ~/worklog/WORKLOG.md`
