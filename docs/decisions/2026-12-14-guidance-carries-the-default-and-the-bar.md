---
status: accepted
date: 2026-12-14
issue: https://github.com/bendyworks/rules-that-bend/issues/400
---
# Guidance Carries the Default and the Bar

## Context

Records have to be written while the work happens, without anyone asking, so something has to be in every session's context. An imported guidance file is, but every imported line counts against the roughly 200 lines a session follows well. Dry runs on Opus and Sonnet compared a project that says nothing, a project whose CLAUDE.md says only that it keeps records in `docs/decisions/`, and projects importing drafts of the guidance, across four scenarios: options listed by the developer, a suggestion the developer overruled, a reversal of an existing record, and a story with a private plan file.

## Options considered

- **The skill alone, with nothing always loaded.** Lost because a session with nothing in its context wrote no record in 12 of 12 runs; a skill loads on what someone says, and nobody says "a decision was just made".
- **A full guidance file with the bar, superseding, and which way links point (about 35 lines).** Lost on length: the one-sentence declaration already superseded instead of rewriting (6 of 6) and never linked a plan file, so those rules only had to be in the skill.
- **A short guidance file with only what sessions did not do unasked: write the record by default, and name it by date.** Lost because the guidance is what a session without the plugin follows, and without the bar it asks for a record of every choice that weighed alternatives, more than the skill and the work-issue check ask for.
- **The short file plus the bar's three conditions in one clause.** Chosen.

## Decision

`guidance/decision-records.md` says to write a record without being asked when the bar's conditions hold, in a dated file with the options turned down and why, and how a project declines. The template, superseding, and link direction live in the decision-records skill, which loads when a record is written. Neither text makes an exception for a decision a code comment explains: with that exception in the guidance, one Sonnet run in six skipped the record of a suggestion the developer overruled and pointed to its comment instead, and without it all six wrote the record.

## Consequences

The always-on cost is the file's twenty-one lines, three of them the precedence note every guidance file carries. A rule that turns out to be needed in every session, because sessions get it wrong without it, moves from the skill into the guidance with dry-run evidence.
