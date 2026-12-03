# Framework Upgrades

> **Precedence:** this file is a shared default. If anything here
> conflicts with the project's own CLAUDE.md, rules files, or a team
> agreement, the project wins.

These rules cover upgrading a framework (Rails, Django, Spring), a
language runtime (Ruby, Node, Python), or a hosting platform (a
Heroku stack, a managed database version), from the plan through any
post-mortem. Read this file when that work starts; its version
thresholds also need a trigger of their own (see Keep versions
current). The examples are from Rails; the rules are not.

## The upgrade owns the breakage it causes

**An upgrade pull request is responsible for every failure the new
version causes in code that already existed, not only for the lines
it writes.** Upgrades rarely break the code they add. They break old
code whose behavior the new version changes, and a test suite that
stays green says nothing about the paths it never runs.

- **Before calling the upgrade ready, list the new version's breaking
  changes and search the whole project for each one.** That search
  list is the plan's main defense, so a pattern missing from it is a
  gap in the plan's sources (see the next two sections), not bad luck.
- **In a post-mortem, write "the upgrade did not catch a failure it
  was responsible for catching", never "the bug was already there".**
  The first framing leads to a better search list next time; the
  second leads nowhere.

## Read each component's changelog

**Read the changelog of each component the project uses, at the
target version, not only the release notes and the upgrade guide.**
Those summaries are curated: a breaking change can get one line in a
component's own changelog and, in the summaries, one line that is easy
to miss or none at all.

For Rails, read the `CHANGELOG.md` at the target version's tag for
actionpack, actionview, activerecord, activesupport and railties, and
for activejob, actionmailer, activestorage and actioncable where the
app uses them. Search each for "Remove", "Deprecate", "No longer",
"now raises", "now requires" and "Change", and add every hit that
could touch the project to its search list.

Other ecosystems work the same way: read each upstream package's
changelog, not its announcement post.

## Treat an upgrade skill as one input

**An upgrade skill is a starting point: check its version guide and
detection patterns against the changelogs above, and make sending its
gaps back upstream a numbered step in the plan.** A gap noticed
mid-upgrade and left for later is a gap the next upgrade hits again.

These rules were tested with [OmbuLabs' rails-upgrade
skill](https://github.com/ombulabs/claude-code_rails-upgrade-skill).
Install it as a plugin rather than copying it: a copied skill stays at
the version copied, with no notice when its source changes. To update
an installed one, refresh the marketplace's listing, update the
plugin, and restart Claude Code, which loads the new version only on
start:

```
claude plugin marketplace add ombulabs/claude-skills   # install, once
claude plugin install rails-upgrade@ombulabs-ai

claude plugin marketplace update ombulabs-ai           # update
claude plugin update rails-upgrade@ombulabs-ai
```

## A setting that turns a fallback into an error

**When a new default makes a fallback raise an error where it used to
carry on, find every call site of the operation it changes, not just
the resources it names.** Such a setting raises on every case the
fallback has been covering for, all at once, on the deploy that ships
it. For each one:

- Name the operation whose failure the setting changes, then list each
  place the code calls it. "Which resources exist" and "which call
  sites name a resource" are different questions with different
  answers. Turning off Rails' unknown asset fallback was once checked
  by confirming each asset file existed on disk, while production
  raised on a layout's stylesheet that was on disk but missing from
  the precompile list.
- A build step that processes a declared list (an asset precompile, a
  code generator) proves the list builds, never that the list is
  complete. Only something that runs the call sites (a spec that
  renders every layout, a search that resolves each reference) proves
  that.

## Smoke-test the paths no spec reaches

**Build the manual smoke checklist from the production paths the
suite does not run, not from the ones it already covers.** Login and
the main happy path are usually well specced. The failures come from
background jobs, uploads, PDF and image processing, mailers' rendered
output, third-party calls, anything that shells out to a binary, and
the deploy's release command (the step a deploy runs before serving
traffic).

List the app's entry points (routes, scheduled jobs, queues, the
release command) and mark each as covered end to end by a spec or
not. The uncovered ones are the checklist, each with exact steps and
test data:

> Weak: "Check PDF upload."
> Strong: "On staging, signed in as an admin, open any order with a
> refund, upload `spec/fixtures/sample.pdf`, open the stored document,
> and confirm it downloads with the watermark."

A path too painful to smoke-test by hand is a path that needs an
automated test.

## The release command and production builds

**The package updates an upgrade brings, any major version bump of a
library, and any update to the package that provides the release
command's task are checked against the release command, the step a
deploy runs before serving traffic (a Heroku release phase, a
pre-deploy migration job), and, where the project builds assets,
against a production-mode asset build, since the suite runs
neither.**

- **A package's declared framework support is not proof it works.**
  Read the source of the task the release command runs, at the
  candidate version. A Ruby migration gem once declared support for a
  Rails version while its release task called a method that version
  did not have: the suite and CI passed, and staging's release failed
  before running a migration.
- **Until a spec runs the release command's task, the staging release
  is its only test.** Name the staging release that ran the new
  dependencies in the description of the change that promotes them to
  production. Add a spec that runs the release task, whether the task
  is the app's own or comes from a package, in the pull request that
  brings the update.
- **Before a major version bump of a library other packages call,
  search every installed package for what its changelog removed.**
  Where the project builds assets, run a production-mode asset build,
  a second one with the first build's compiled manifest still on
  disk, and a production-mode asset lookup. The suite never has a
  compiled manifest on disk, and a removed option one package passes
  to another can fail only there.

## Check staging before smoke-testing on it

**Before using staging for the smoke checklist, confirm a known-good
path works there end to end.** Expired credentials, revoked keys, or
missing seed data make a real upgrade failure look like a staging
problem, and it gets dismissed. A broken staging is fixed or skipped,
never smoke-tested through. Without a working staging, run the release
command and then the checklist before the merge, against a
production-mode build on a developer's machine, using the development
database and each service's test credentials, never production's.

## Every search hit gets a spec

**For each hit from the breaking-change search, name an existing spec
that runs that exact path, or add one that does.** A spec for a
neighboring path does not count, and neither does "the suite passes
and coverage held". The upgrade is the moment a path is known to be
both unspecced and changed. A new spec for a path that still works on
the new version passes from its first run, so prove it fails the way
the test-driven development guidance does for a behavior kept on
purpose: add a line that makes the path do what the breaking change
describes (return the new value, apply the new default, raise the new
error), see the spec fail, then edit that line back out.

## Keep versions current

On projects where the team decides when to upgrade (not where a client
does), keep each layer close to current so no deadline set by someone
else decides when the work happens:

- **Language runtime:** never on an end-of-life version. Start the
  next move when the current version leaves active support (security
  fixes only for Ruby and Python, Maintenance LTS for Node). On Node,
  stay on even-numbered releases: an odd-numbered one never gets LTS.
- **Framework:** never on a release that no longer gets bug fixes, and
  at most one minor version behind the latest, counting across major
  versions. A version one behind that has left its bug-fix window
  fails the first test.
- **Hosting platform:** move to a new stack or managed-service version
  once it is generally available, well before the old one is
  deprecated.
- **Libraries:** work through dependency-update pull requests promptly,
  with merging left to whoever the team's merge rule names; leave
  no security alert open, and give any held-back library a tracker
  issue saying why.

**Upgrade one step at a time, each shipped to production and settled
before the next, and plan the chain backward from the nearest
end-of-life date** so it finishes months early. Put the step that
clears a deadline ahead of steps that do not need to come first. Once
a chain is under way, start the next step as soon as the previous one
has settled; a later deadline is the latest a step can land, not a
reason to wait. Whenever an upgrade is planned, compare every layer's
version with these thresholds and name what else is behind. Reading
this file only when an upgrade starts leaves a project that is behind
with nobody planning one unchecked, so give the check a trigger of its
own: a line in the always-loaded CLAUDE.md that sends story planning
to this section, or a monthly review.
