---
name: decision-records
description: Keep a project's decision records -- one short Markdown file per decision under docs/decisions/, saying the options weighed and why the others lost, written on the branch whose work the decision shaped and reviewed in its pull request. Three modes -- write (a record for a decision just settled), supersede (a new record that reverses an old one), and find (search the records before proposing a change). Use when a choice with weighed alternatives is settled while working, or when the user says "record this decision", "write an ADR", "write a decision record", "supersede that decision", "why did we decide", or invokes the decision-records skill. work-issue (bundled in this plugin) uses it in every story.
---

# Decision Records

The options a team weighed, and why the others lost, are the part of a decision the code cannot show. This skill keeps them in the repository: one file per decision, written when the decision is settled, on the branch whose work it shaped.

**A project keeps records unless its checked-in CLAUDE.md, or a rules file every session loads, says "This project does not keep decision records."** Read that from the project's files, never from conversation. A project that declines gets no record and no offer of one.

## The bar

Record a decision when sound alternatives were weighed and at least one of these holds: undoing it later would take more than one small change; a later reader would likely take the result for a mistake, or propose an option that was turned down; or the developer, a client, or a stakeholder chose against what the session or the team recommended. A choice with one workable option needs no record; a comment explaining the code does not stand in for one, since it does not keep the options turned down. A behavior kept on purpose gets its spec and comment, as the test-driven development and code-comments guidance say, and a record as well when it meets this bar.

## Mode: write

1. **When the folder has no `README.md`, write it first** (below), in the same commit as the record.
2. **Name the file `docs/decisions/YYYY-MM-DD-title-slug.md`,** with today's date and a slug of the title. Dates need no counter, so branches in parallel never take the same name. The title states the decision, not the question: "Invoice Numbers Restart Each Year", not "Invoice Numbering".
3. **Write it from what was said, and invent nothing.** An option nobody raised is not added, and a reason nobody gave is not supplied. When the reason an option lost was never said, ask for it in the same line that reports the record.

   ```markdown
   ---
   status: accepted
   date: 2026-12-14
   issue: https://github.com/acme/billing/issues/42
   decided_by: the client's operations lead
   ---
   # Invoice Numbers Restart Each Year

   ## Context
   What forced a choice, in two to four sentences.

   ## Options considered
   - **One sequence across all years.** Lost because ...
   - **Random identifiers.** Lost because ...
   - **A sequence per year, prefixed with the year.** Chosen.

   ## Decision
   What was chosen, and the reason that decided it.

   ## Consequences
   What follows: what gets easier, what gets harder, what would reopen it.
   ```

   `issue:` is the tracker issue's URL, or its ID where the project's text uses IDs; leave the line out for work with no issue. `decided_by:` is for a decision a client or stakeholder made, so a later reader knows that reversing it means asking them: it names their role, never their name, since the client and others can often read the repository. Leave it out for a decision the team made on its own; for a team recommendation that a client or stakeholder approved, the line names their role. When the role was never given, ask the developer for it, and never guess one or use the name; commit the record once they answer. Never name a private plan file, a session, or a person's chat.
4. **Commit it with the work it shaped, or on its own commit on that branch, and say so in one line** naming the file. Where the story has a plan, add the file to the plan's list of records.

## Mode: supersede

A record is never rewritten to say something else. Write the new decision as a new record whose front matter adds `supersedes: <old file name>`, and whose Context says what changed. In the old record, change only `status: superseded` and add `superseded_by: <new file name>`. Both edits go in one commit.

**When the old record says a client or stakeholder made or approved the decision, in its `decided_by:` line or its text, the reversal is theirs to agree to.** Before committing the change or writing the new record, tell the developer the old record names that role, and ask whether the person in that role has agreed. Write the new record once the developer says they have, naming the role in its `decided_by:` line.

## Mode: find

Before proposing a change to code a record covers, or when someone asks why the code is shaped a way, search the records:

```bash
ls docs/decisions/2*.md                                    # every record, oldest first
grep -il '<term>' docs/decisions/2*.md                     # records that mention a term
grep -L '^status: superseded' docs/decisions/2*.md         # records still in force
git log --diff-filter=A --format='%h %s' -- docs/decisions/<file>   # the commit, and so the pull request, that added one
```

With no dated record yet, these commands report no matching files (zsh: `no matches found`): the project has no records to search.

A record in force that turns down the option about to be proposed is quoted to the developer before the proposal, with the record's file name.

## The folder's README

```markdown
# Decisions

One file per decision this project settled, with the options weighed and why the others lost. Files are named by the date they were written, so the listing reads oldest first.

- Records still in force: `grep -L '^status: superseded' docs/decisions/2*.md`
- Records about a subject: `grep -il '<term>' docs/decisions/2*.md`
- The pull request that added one: `git log --diff-filter=A -- docs/decisions/<file>`

A record is never rewritten to say something else: a reversal is a new record whose `supersedes:` line names the old one, and the old record changes only its front matter, to `status: superseded` with a `superseded_by:` line naming the new one, so either record leads to the other.
```
