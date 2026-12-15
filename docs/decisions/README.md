# Decisions

One file per decision this project settled, with the options weighed and why the others lost. Files are named by the date they were written, so the listing reads oldest first.

- Records still in force: `grep -L '^status: superseded' docs/decisions/2*.md`
- Records about a subject: `grep -il '<term>' docs/decisions/2*.md`
- The pull request that added one: `git log --diff-filter=A -- docs/decisions/<file>`

A record is never rewritten to say something else: a reversal is a new record whose `supersedes:` line names the old one, and the old record changes only its front matter, to `status: superseded` with a `superseded_by:` line naming the new one, so either record leads to the other.
