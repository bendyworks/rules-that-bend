---
status: accepted
date: 2026-12-15
issue: https://github.com/bendyworks/rules-that-bend/issues/402
---
# Name a Client's Role in the Guidance

## Context

A decision a client or stakeholder makes needs its record to say who made it, so a later developer knows that reversing it means asking them. Many repositories are visible to the client and others, so the record names a role, never a person. The guidance file is imported into every session; the decision-records skill, with its template, loads only when a session invokes it. Dry runs had a developer relay a client's emailed answer that named the person. In those runs no session loaded the skill, and with the shipped text 13 of 24 records named the client.

## Options considered

- **Put the role-not-name rule only in the skill, beside the template's `decided_by:` line.** Lost because a session that never loads the skill never reads it, and the dry runs showed sessions writing records from the guidance alone.
- **Put the `decided_by:` line in the guidance as well.** Lost on length: with only the role clause in the guidance, every record named the client's role in its body, which tells a later reader who to ask.
- **A sentence in the guidance naming a client or stakeholder by role, never name; the `decided_by:` line in the skill's template.** Chosen.

## Decision

After the sentence that says what a record holds, the guidance says that when a client or stakeholder made or approved the decision, the record names their role, never their name. The skill's template carries an optional `decided_by:` front matter line for the same role. With the guidance's first wording, 0 of 24 records named the client; with its final wording, 0 of 6 sessions writing from the guidance alone did, against 4 of 6 with the shipped text.

## Consequences

A record written without the skill states the role in its body rather than in front matter, so the role cannot be found with a front matter search. If records need that search, the `decided_by:` line moves into the guidance with dry-run evidence, in a record that supersedes this one.
