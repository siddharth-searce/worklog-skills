# worklog-skills

Two Claude Code skills that turn day-to-day sessions into a record you can actually show someone.

| Skill | What it does |
|---|---|
| **`sayonara`** | Type `sayonara` at the end of a session and it appends one entry to `~/worklog/WORKLOG.md` — summary, challenges, outcome, impact, what each side learned, Jira keys, master-task grouping, time spent, and **rework time**. Drafts it from the real conversation and makes you confirm the numbers before writing. |
| **`delivery-ledger`** | Turns a window of that log into a published page for a manager: what changed in how the work gets done up front, the delivery record below as evidence, filters and Markdown/CSV export. |

They are a pair. `sayonara` writes the log; `delivery-ledger` reads it. Installing the second
without the first gives you a reader with nothing to read.

## Install

```bash
git clone <this-repo> && cd worklog-skills
mkdir -p ~/.claude/skills
cp -r skills/sayonara skills/delivery-ledger ~/.claude/skills/
mkdir -p ~/worklog && cp templates/WORKLOG.md ~/worklog/WORKLOG.md
```

Then add the reminder to `~/.claude/CLAUDE.md` and edit the Jira prefixes — **[full setup, with the
things worth knowing first →](SETUP.md)**.

If you use the `skills` CLI, `npx skills add <owner>/worklog-skills@sayonara` may resolve this
layout directly; the copy above always works.

## The one idea worth stealing

Log **rework** — of the time a task took, how much went to fixing problems you created. Wrong
approach, misread requirement, bug you introduced, work redone. It is the only number in the file
that costs something to admit, which is why it is the one that makes the rest credible. A manager
reading a page that owns its rework believes the parts that went well.

It also has to be captured live. Everything else in an entry can be reconstructed later from
commits and tickets; rework cannot. You will remember the work and forget the redoing of it.

## Layout

```
skills/sayonara/SKILL.md              the logging ritual
skills/delivery-ledger/SKILL.md       the page spec
templates/WORKLOG.md                  empty log to copy to ~/worklog/
SETUP.md                              step-by-step, any machine, any user
```

## Adapting it

Both skills carry assumptions you should change rather than inherit:

- **Jira prefixes** — `sayonara` should match your team's real project keys, not a generic
  `ABC-123` pattern that also catches test-case and document IDs.
- **`delivery-ledger` describes a structure, not a stylesheet.** It tells you to drive the evidence
  half from data arrays, draw rework on the timeline, and build the motif from the mechanism your
  own work shipped. The visual direction is yours to invent — that is the point.
- **Log location** — `~/worklog/WORKLOG.md` is hardcoded in both skills. Change it in both if you
  move it.
