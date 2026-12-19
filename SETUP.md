# Setting up work-log recording

Works on any machine, for any user, with Claude Code installed. Takes about two minutes.

## 1. Create the log

```bash
mkdir -p ~/worklog
curl -fsSL <raw-url-of-this-repo>/templates/WORKLOG.md -o ~/worklog/WORKLOG.md
# or, from a clone:  cp templates/WORKLOG.md ~/worklog/WORKLOG.md
```

Open it and put your own name in the first line. Nothing else needs editing.

Keep the file outside any project repo. It spans every project you work on, and it is a personal
record — you do not want it in a shared history.

## 2. Install the skills

```bash
mkdir -p ~/.claude/skills
cp -r skills/sayonara       ~/.claude/skills/
cp -r skills/delivery-ledger ~/.claude/skills/   # optional, see step 5
```

`~/.claude/skills/` is per-user, so this covers every project on the machine. For one project only,
use that project's `.claude/skills/` instead. Codex, Copilot CLI and Gemini CLI also read
`~/.agents/skills/`.

Restart Claude Code (or start a new session) and the skills are live.

## 3. Make the habit discoverable

Add to `~/.claude/CLAUDE.md` — this is what reminds the model the ritual exists:

```markdown
## Closing a session

See the `sayonara` skill. Typing `sayonara` logs the session to `~/worklog/WORKLOG.md`.
```

## 4. Use it

- **End of a session:** type `sayonara`. It drafts an entry from the actual conversation, shows it
  to you, and asks you to confirm or correct it — **especially the two time numbers** — before
  anything is written.
- **Work that happened away from Claude:** `sayonara: spent the morning debugging the payroll
  import with the backend team`. It logs that instead, marked `[offline]`, and asks for the gaps
  rather than inventing them.
- **Both in one session:** you get two entries.
- **Nothing loggable** (a question, a lookup, an aborted task): it says so and writes nothing.

The field that makes the log worth keeping is **rework** — of the time spent, how much went to
fixing problems you or the model created. `0` is a good answer. Don't round it away; it is the only
number in the file that costs anything to admit, which is exactly why it is the credible one.

## 5. Optional: the shareable page

`delivery-ledger` turns a window of the log into a published page for a manager — growth and
practices up front, the delivery record below as evidence. Ask for it in plain language: *"turn the
last quarter of my worklog into something I can share with my manager."* It will ask which window
and which slice before building anything.

## 6. Optional: Jira issue titles

If the Atlassian MCP server is connected, entries read `PROJ-1234 — Fix payroll rounding` instead of
a bare key. Without it, bare keys are logged and nothing blocks. No setup required either way.

## Things worth knowing before you start

- **Narrow the Jira key pattern to your real project prefixes.** A generic `ABC-123` pattern also
  matches document and test-case IDs (`TC-`, `DOC-`, `SPEC-`) and will pollute the Jira field. Edit
  the JIRA section of `skills/sayonara/SKILL.md` to list the prefixes your team actually uses.
- **Time is active time, not wall clock.** A session resumed across days looks enormous in raw
  duration. Estimate hands-on time with idle gaps excluded, and mark it `(est.)`.
- **Log live, don't reconstruct.** Entries written at the end of a session are accurate; entries
  reconstructed weeks later are estimates, and rework in particular cannot be recovered after the
  fact — you will only remember the work, not the redoing of it.
- **Group multi-session work with `Master:`** — an epic key when there is one, otherwise a stable
  kebab-case slug. That field is what makes a quarterly rollup possible.

## Reading it back

The file is the database. Grep it, don't build a second index:

```bash
grep -n -A14 'Master:.*PROJ-1200' ~/worklog/WORKLOG.md   # one master task, all sessions
grep -n -B4 'PROJ-1234' ~/worklog/WORKLOG.md             # everything touching an issue
sed -n '/## 2026-07/,/## 2026-10/p' ~/worklog/WORKLOG.md  # a quarter
```
