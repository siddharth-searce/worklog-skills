---
name: delivery-ledger
description: Use when the user wants to show a stretch of their work to someone else — a manager review, quarter or sprint wrap-up, promo or self-review packet, brag doc, "what did I ship", "something I can share with my manager", "turn my worklog into an artifact" — the record lives in ~/worklog/WORKLOG.md, and they want a shareable page rather than an answer in chat.
---

# Delivery ledger — the read side of the worklog

`sayonara` writes the log. This builds the page someone else reads: one published Artifact
covering a window of work.

**Core principle:** the manager already knows what shipped. The page leads with *what changed in
how the work gets done* — problems that cost real time, practices adopted, what the team can pick
up — and the delivery record sits below as the evidence behind those claims. A page that only
lists output is a diary.

**Not** for rolling numbers up into chat (grep the log — see the Reporting section of the
`sayonara` skill), or a window holding fewer than about three entries.

## Ask before building

The log records what was done, never what it was worth. Put all five to the user in one batch:

| Ask | Why it cannot be guessed |
|---|---|
| Which window, and which slice | The log mixes slices under its own `#` headers (e.g. `# Product work` vs `# Personal / R&D projects`). Publishing the wrong one to a manager is unrecoverable. Entries written going forward carry no slice header at all, so slice those by the employer or project each names, and state on the page what you included and excluded |
| Any before/after time baseline | Nothing in the log measures duration against a past equivalent |
| Whether team-facing work was adopted | The log records built-and-shared, not picked-up |
| How explicitly to name AI tooling as the method | Depends on the manager; only the user knows. Unanswered, name it — the practices read as unattributed process otherwise |
| What has since gone live, and how it has behaved | The log stops at the merge, so a production record is never in it |

**No baseline means no speed-up claimed.** Write what the window contained at the log's own
granularity, plus one line saying no before-and-after exists. Never convert that into a percentage
or a multiple.

**Adoption is a status, not a claim.** Write "ready to use, uptake not confirmed" unless the user
names who picked it up.

**Report a production record in the user's own words.** "No issues reported since go-live" is not
"zero incidents", "zero bugs" or "zero rollbacks" — those assert a tracking system the user did
not claim. Do not upgrade it, in the headline least of all.

**If the answer on tooling is "don't name it"**, drop the method strip and write the practices as
process discipline. The practices stand on their own; only the attribution changes.

## Required sections

Six, in this order down the page.

| Section | What it holds |
|---|---|
| Masthead | Who, the window, a standfirst pivoting from output to method, and a **headline naming no feature** — a claim the whole window earns, stated flat, two beats at most ("Everything shipped. Nothing reported since."). That claim is the `<h1>`; the `<title>` separately names the page for the tab and gallery, and the two are not the same string. Headline figures live here too |
| Growth lead | Four blocks: problems that cost real time (*symptom → what it actually was → what changed*), practices now followed with the evidence that produced each, what the method bought, and what the team can pick up. Name the tooling that is the method, unless the user asked you not to |
| Effort board | Evidence. One row per workstream — an entry heading is one row, and entries whose `**Master:**` names the same epic key or slug stem merge into one (`EV-13408-bulk-request-selection` and `EV-13408 (cleanup track)` are one row); a merged row takes the epic's name and keeps each entry's own dates as its own segment — showing **when** it ran on a real date scale and **how much** it took, ordered by effort, with a status pill per row and rework marked on the timeline |
| Per-stream entries | Summary · the hard part · what exists now (commits, branches, Jira), each carrying its status. **Weight them:** full entries down the effort order until they cover roughly 85-90% of the window's hours, five at most; every remaining stream is one glimpse line. Ties on hours break by start date. Equal detail for a 100-hour epic and a 4-hour cleanup is what makes a page read as undifferentiated |
| Open items | Each loose end, with what would unblock it and who owns that — including anything built for the team but never announced |
| Rework + method | Rework the user created and then fixed, named plainly, plus how every number was derived |

**Status** is a per-row attribute, not a section: shipped / in production / merged / ready to hand
over / parked / awaiting decision. No Outcome field contains those words — you are mapping its prose
onto them, so pick the one that would survive the user reading it. A production status the user
reports supersedes the mapped one, for the streams they say it covers and no others.

At five or more streams, add filters (by kind of work, rework-only) and an export: pass
`capabilities: {downloads: true}` **on the Artifact call** (not in the markup) and offer Markdown
and CSV of whatever the filter shows, with a clipboard fallback for when `claude.use("downloads")`
resolves `null`, and branch on `declined` and `rate_limited` separately or a refused save fails
silently. Load `artifact-capabilities` before writing that code.

Mine the growth lead from `Challenges`, `Summary`, `Outcome` and the rework notes — `Improved` and
`Notable rework` appear in only a couple of entries, so most practices have to be recognised across
entries rather than lifted from a field. Of `Learned`'s two halves, the `*Claude:*` half is written
*about* the user, so restate it only where it is genuinely their practice. Blocks two and three
take what the window holds — three real practices beat six padded ones — but all four blocks stay.

## Numbers

Sum the per-entry figures, then **cross-check against any total the log states itself**. A stated
window total usually spans every slice — subtract the others before reconciling, or you will invent
a discrepancy and then explain it. A residual inside the estimates' own tilde is not a discrepancy:
show both figures and the subtraction, and adjust nothing to close it.

Jira keys repeat across entries: an epic's keys reappear under its cleanup or QA track. Take the
distinct union — issues touched, not mentions. Mark any inferred figure as inferred **on the page**
— a tag beside the number plus one line in the method note — not just in your reply. Where one
stream's count does not exist, publish the total as a floor (`33+`); never round it up silently.

Rework is the credibility feature. Never round it away, never move it to a footnote.

## Design

Load `artifact-design` first (and `artifact-diagramming` if the motif becomes a diagram), then take
the visual motif from the work's own domain — the mechanism the user actually built, its states, its
units.

- The evidence must be legible in the first frame: no `opacity: 0` behind an IntersectionObserver.
- Define both themes at token level in `:root`. The viewer picks.
- Skip Inter / Space Grotesk, gradient headlines, blur orbs, cursor spotlights.

Three structural choices that make the page work:

- **Drive the evidence half from data.** A `streams[]` array — one object per workstream, keyed
  `id, name, kicker, cat, tier, status, tone, hours, sessions, jira, dates, segs, rework, tags,
  lede, risk, win, rw, glimpse` — plus `openItems[]` keyed `t, d, ask, who`. Use those names; two
  ledgers built a month apart should diff. Render the board, the entries and the open items from those and the filters and the export
  fall out for free. The growth lead stays hand-written prose; it is argument, not data.
- **Draw rework on the board**, as a marker at the end of the stream's last segment. It is the one
  number the page trusts the reader with, so it belongs in the picture and not only in the prose.
  A reconstructed window has named rework episodes but no hours — then the marker carries the
  episode count, and the method note says the hours were never measured.
- **Make the motif a working diagram** of the mechanism that stream actually shipped — its real
  states, in their real order — rather than an abstract graphic.

Derive the timeline scale from the window itself — day count, month ticks, the effort maximum — so
nothing is hardcoded to one period. Label both window ends, and suppress any month tick landing
within a few days of either, or the labels collide.

## Publishing

Write the HTML to a file, then call the Artifact tool with a `favicon` (required on a first publish),
a `description`, and a stable `<title>` that names the page rather than describing it. Hand the URL
back. An HTML file on disk is not a delivered ledger.
