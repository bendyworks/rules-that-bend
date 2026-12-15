---
status: accepted
date: 2026-12-14
issue: https://github.com/bendyworks/rules-that-bend/issues/400
---
# Name Decision Records by Date

## Context

Each decision record is one file under `docs/decisions/`, and its name has to be chosen when the record is written, on a story's branch. The maintainer runs several checkouts of a project at once, each on its own branch, so two records can be written on the same day on branches that do not see each other.

## Options considered

- **A sequence number, `0007-title-slug.md`.** The common convention, used by MADR and adr-tools. Lost because two branches written in parallel each take the next number, and the second to merge has to be renumbered along with every reference to it.
- **The tracker issue's key, `rtb-400-title-slug.md`.** Lost because one issue can settle several decisions, and work with no issue has no key.
- **The date the record was written, `2026-12-14-title-slug.md`.** Chosen.

## Decision

Records are named `YYYY-MM-DD-title-slug.md`. A date needs no counter, two records collide only if they share a date and a title, and the folder listing still reads oldest first.

## Consequences

A record has no short number to cite in conversation; it is cited by its file name. Records written on the same day sort by title rather than by the order they were written.
