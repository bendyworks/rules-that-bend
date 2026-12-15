---
status: accepted
date: 2026-12-14
issue: https://github.com/bendyworks/rules-that-bend/issues/400
---
# Check for Records Before the Pull Request

## Context

A story settles decisions throughout its life: in planning, mid-story, in answers to the gauntlet, and in pull request review. Something has to check that each decision worth a record got one, and a record is reviewed best in the pull request whose code it explains.

## Options considered

- **Check in finished-issue-housekeeping, after the story ships.** Lost because by then the pull request has merged, so a missed record needs a pull request of its own, reviewed apart from the code it explains.
- **No check: rely on the session writing each record as the decision is settled.** Lost because a decision settled in passing is the easiest one to miss.
- **Check before the ship tail's suite run, which comes before the draft pull request opens, and write a record for a decision settled in review before the merge.** Chosen.

## Decision

The work-issue skill checks the decisions each layer's work shaped against the bar before the ship tail's suite run, so the suite and the gauntlet read the records written by then, and a decision settled in review, including one that reverses an earlier record, gets its record in the same pull request before it merges.

## Consequences

Every record arrives with its code. Housekeeping does not look for missed records; a decision made after the merge belongs to whatever work it shapes next.
