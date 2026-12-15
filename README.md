# Rules That Bend

Working agreements, engineering guidance, and skills for developing with
[Claude Code](https://code.claude.com), from
[Bendyworks](https://bendyworks.com). They grew out of many sessions of
day-to-day work with Claude across many projects.

Every rule here bends: each guidance file is a shared default, and your
project's own rules win wherever the two disagree. Take what fits: import a
single guidance file, copy one skill, or install the whole plugin.

It all keeps evolving. It works for us, but expect rough edges --
issues and pull requests are welcome (see [CONTRIBUTING](CONTRIBUTING.md)).

This repository was formerly `bendyworks/claude-skills`. GitHub
redirects the old name here only while no other repository takes it, so
that name stays retired.

## Install

The skills install as a Claude Code plugin. From inside Claude Code:

```
/plugin marketplace add bendyworks/rules-that-bend
/plugin install bendyworks@bendyworks
```

The repository name is only where the marketplace is fetched from: the
marketplace and its plugin both register as `bendyworks`, which is the
name you type from then on. Installed skills are namespaced: invoke them
as `/bendyworks:<skill>`, e.g. `/bendyworks:gauntlet`. Claude also
triggers them automatically when a task matches a skill's description.

To pick up updates later:

```
/plugin marketplace update bendyworks
```

If you added the marketplace under its former name, everything keeps
working through GitHub's redirect. To point it at the new name instead,
remove it and install again:

```
/plugin marketplace remove bendyworks
/plugin marketplace add bendyworks/rules-that-bend
/plugin install bendyworks@bendyworks
```

## Skills

| Skill | What it does |
| --- | --- |
| `gauntlet` | Harden the quality of a branch that already accomplishes your goal and you now want to improve. This is a Rails-oriented multi-front quality pass on a feature branch whose specs and lint already pass. True superset of Anthropic's built-in /code-review skill. Includes: code review, then parallel audits (idioms, test quality, validation bypass, security), consolidated into one punch list, a fresh-eyes bug hunt on the result, and a second code review that reads the run's own fixes together. Clear-cut findings get fixed without stopping; a finding for a case that cannot happen yet, or a nit or refactor in code the branch did not touch, is listed and left unfixed; the judgment calls come back to you as one batch of questions. |
| `work-issue` | Work a story from pickup to cleanup: interview, research, propose a plan, challenge it from a fresh perspective, record it, work the to-dos test-first through the full suite, the gauntlet, and a draft pull request, and finish after ship. Whatever the session waits on you for (a review and merge, an answer, a client's or stakeholder's reply you will relay) gets a to-do of its own in the task list, named for you, and is ticked as soon as it is done. The task list reads in the order the work will happen: work added along the way goes where it runs, not at the bottom. An issue that already has an unfinished plan is handed to `resume-work` instead of being planned again. Each decision a story settles that meets the bar in `decision-records` gets a record in the pull request whose work it shaped. On a project that keeps a changelog, each story's entry is written with `changelog`; a project that has not said whether it keeps one is asked once. On GitHub Issues it marks the issue `in progress` when a session picks it up, where the repository has that label and the project has not declined it (it offers to create a missing one), so parallel sessions can see which issues are taken. Where the project has priority labels, an issue it drafts shows one proposed priority with a reason and is filed once you confirm it, and an issue nobody has judged gets a proposal when a session picks it up. Renamed from `plan-issue`: invoke `/bendyworks:work-issue` where you used `/bendyworks:plan-issue`. A project's own copy at `.claude/skills/plan-issue/` moves to `.claude/skills/work-issue/`, the path this skill checks before deferring to a project's copy, and its `name:` changes to `work-issue` so the `/` menu shows the new name. |
| `finished-issue-housekeeping` | Post-ship cleanup once a story is merged and deployed (just merged, on a project in Deploy-on-Merge Mode or for a change production never loads): finalize the plan file, move the issue to Done (on GitHub, close it and remove its `in progress` label), prune branches, save the story's lessons as rules or skills, tidy memory and task lists, run an approval-gated permission-prompt sweep that can propose additions to the project's `.claude/settings.json`, and commit the files the pass wrote: to the default branch where the project declares that, otherwise on a draft pull request. It reports the trend in your open items through `review-open-items`, without waiting on any fix it offers. The pass ends on one sentence saying whether the session is safe to leave, with each reason when it is not. On GitHub Issues, where the project has priority labels (or, for an issue bound for another repository, where that repository does), an issue the pass files is shown first with one proposed priority and a reason, and is filed once you confirm it. Where the project itself has priority labels, the pass also counts its open issues waiting for a priority, and when one was opened more than a week ago or more than five are waiting it offers a table of proposed labels for the oldest ten. |
| `review-open-items` | See how your open pull requests and tracker issues on a project are trending, and what to close next. Records the counts on every run and reports the change since the last snapshot and the first. On a review, at most weekly in a housekeeping pass or whenever you ask, it sorts stale items by evidence, finds tracker records that disagree with the work they track, and offers the fixes for one approval. Works with GitHub Issues, Linear, or Shortcut, and a project can pause the suggestions with a dated line. |
| `pause-work` | Pause an unfinished story when a session is running out of context. Writes dated resume notes into the story's plan file: what is pushed and what is only local, each decision with its reason, each check already run, each test failing on purpose, and what is waiting on you. Ends by naming the one skill to invoke in a fresh session, with no prompt to copy. |
| `resume-work` | Carry on an unfinished story in a fresh session. Reads the plan and its resume notes, checks them against the branch, the remote, and the pull requests, and says where they disagree. Stops when a pull request has merged or closed since the notes were written (except a merge your open to-dos were waiting for: each of them is then done, and it ticks them), the remote branch holds commits the checkout lacks, or the story's branch is missing or not checked out. Otherwise it rebuilds the task list under the plan's numbers, says what is waiting on you and gives each item a to-do of yours, and starts the next to-do unless it is waiting on you. Also works when the last session ended without pausing. |
| `architecture-survey` | Identify the biggest improvement opportunities in your application - prioritizing the largest and most daunting pain points you've been paying a large maintenance tax on already. Domain-first architectural-simplification survey of a mature codebase, producing a ranked, tracker-ready refactoring backlog. Can create an epic of fixes in your story tracker of choice. On GitHub Issues, where the project has priority labels, the issues it creates are shown first, each with one proposed priority and a reason, and are created once you confirm them. |
| `changelog` | Give a web app's users a page, behind its sign-in, listing every story that reached production by month: a category (New, Improved, Fixed, Maintenance) shown in color with its word, a short blurb, the tracker ID, and the date it deployed. Each entry is a file written in the story's own pull request; the deploy that carries it copies it into a table with that deploy's date. Maintenance work shows by default, and each user can hide it. Sets up the page, writes each story's entry, and backfills the last three months for one approval. Rails-first. |
| `decision-records` | Keep a project's decisions in the repository: one short file per decision under `docs/decisions/`, with the options weighed and why the others lost (and, for a decision a client or stakeholder made or approved, their role in a `decided_by:` line), written when the decision is settled on the branch it shaped and reviewed in its pull request. A reversal is a new record that supersedes the old one, and a search mode finds the records before anyone proposes a rejected option again. `work-issue` uses it in every story; a project declines with one sentence in its CLAUDE.md or a rules file. Pair it with the `decision-records.md` guidance: without it, a session wrote no record unless asked. |
| `markdown-to-pdf` | Convert Markdown files to clean, print-styled PDFs. |
| `change-highlights` | Show a client what a change does to something they rely on, in a before/after PDF per recipient that leads with the fix they care about, including one that only affects future records. Refuses to write a PDF whose text names another tenant on its deny list, lists every image to check by eye, and has a fresh reader check the copy before you see it. Capture templates are Rails-first. |
| `linear` | Read and write Linear issues via a bundled CLI (create, comment, search, transition) instead of raw GraphQL. Requires Ruby and a `LINEAR_API_TOKEN` env var. |
| `dependabot-batch` | Triage, verify, merge and deploy a batch of open Dependabot PRs. Asks once per project whether it may run unattended; routine bumps then ship without asking, and the rest are left for a person. |
| `bug-cluster-ledger` | Mine a time window of tracker issues and cluster them upward to root causes per subsystem, with prevention analysis. Used by architecture-survey. |
| `app-wind-down` | Wind down a hosted app safely and reversibly: caretaker mode first, then hibernation to ~$0 with full restore assets. |
| `parallel-checkouts` | Run several full clones of one project side by side, each with its own dev server and full test suite running at the same time as the others. Prepares a project once (its database names, Redis databases, and pinned ports, or its Compose project and published ports, follow a per-checkout identity), then adds, removes, or moves checkouts and shares Claude Code's project memory between them. Rails-first; covers projects whose Postgres and Redis run natively or in Docker Compose. |
| `targeted-specs` | Run just the specs a feature branch plausibly affects instead of the full local suite, leaning on CI for the full run. Escalates to "this branch needs a full run" when blast-radius files are touched, announces the subset for your veto, and never subsets lint. Rails/RSpec-first. |

## Engineering guidance

Beyond skills, [`guidance/`](guidance/README.md) holds team-neutral
engineering guidance files -- test-driven development discipline,
commit-message style, pull-request practices, and more -- that you can
import into your own CLAUDE.md, copy into a project's
`.claude/rules/`, or fork outright. Every file defers to your project's own rules on
conflict. See [guidance/README.md](guidance/README.md) for setup,
overriding, and troubleshooting.

## Requirements

- Claude Code with plugin support.
- Claude Opus or Claude Sonnet as the session's model. The skills and
  guidance are written for those two and dry-run on them. Nothing here
  is tested on a smaller model.
- A GitHub-hosted repository and the GitHub CLI (`gh`), installed and
  authenticated. Everything that reads pull requests or GitHub issues
  goes through `gh`: the commands the skills and guidance give a
  session and `gh-issue-sync`. `targeted-specs` uses it only as a
  fallback when resolving a repo's default branch. A
  GitHub Enterprise host counts, since `gh` reaches it through its own
  host setting, though stacked pull requests may not be enabled there.
  Linear and Shortcut are supported as issue trackers, and a project
  tracked there still needs GitHub for its pull requests. A repository
  hosted anywhere else is not supported;
  [CONTRIBUTING.md](CONTRIBUTING.md#github-is-required) says what
  supporting one would take.
- The bundled CLIs (`linear`, `gh-issue-sync` used by `work-issue`
  and `finished-issue-housekeeping` on GitHub-tracked repos,
  `stale-branches`, `open-items`, and `dependabot-merge`) require Ruby 3.x on your PATH (macOS and Linux; on
  Windows use WSL). The `linear` CLI also needs a `LINEAR_API_TOKEN`
  environment variable; `gh-issue-sync` delegates auth to `gh`.
- `open-items` keeps a dated history of your open pull request and
  issue counts, one file per repository under
  `$XDG_STATE_HOME/bendyworks/open-items` (`~/.local/state` when that
  is unset or not an absolute path), so no file goes in the project or
  in git. `review-open-items` uses it, and the tool reads and writes
  no other file.
- `stale-branches` reports which local branches have already landed on
  the default branch, and deletes them with `--delete`. It needs git
  2.38 or newer for `merge-tree --write-tree`, the check that
  recognizes a squash-merged branch, and refuses to run on older git
  rather than reporting verdicts it could not reach. It decides from
  the repository alone and reads no pull request: a branch whose merge
  conflicts is kept as an unanswered question, and a branch whose work
  has landed is marked DELETE while a pull request for it is open.
- `gauntlet` is tuned for Ruby on Rails projects (RSpec, RuboCop, Pundit).
  It runs elsewhere, but its audit prompts are Rails-flavored. It would be easy to re-focus a forked copy if you wish.
- `markdown-to-pdf` needs a Chromium-based browser or wkhtmltopdf, plus a
  markdown converter (kramdown gem, pandoc, or python-markdown).
- `change-highlights` needs Ruby 2.6 or newer (the macOS system Ruby works)
  and a Chromium-based browser (Chrome, Chromium, Brave, or Edge).

## Plans and gauntlet records live in `.work/`

The skills keep plans in `.work/plans/` and gauntlet records in
`.work/gauntlets/`. Claude Code puts every write to a `.claude/` directory
behind a prompt no permission rule can answer, and a session waiting on it
cannot run unattended. A write to `.work/` follows the session's permission
mode and allow rules. The directory
ignores itself through a `.work/.gitignore` holding `*`, which the skill
that creates it writes.

**To commit plans and keep gauntlet records out,** commit a
`.work/.gitignore` holding these lines, then stage the plans you mean to
publish. A plan can name private work, and a pushed one stays in history,
so check the repository's visibility and read each plan first. In such a
project each secondary checkout gets its plans through git: delete its `.work`
link, its `.work` line in `.git/info/exclude`, and any grant below.

```gitignore
/*
!/.gitignore
!/plans/
```

**To move a project that keeps them under `.claude/`,** which the skills
still read until you do, run this in its primary checkout. Run these with no
Claude Code session open in the project's checkouts. A running session can
still write to the old paths, which recreates a file there and splits a plan
in two. The commands overwrite
nothing: a name already in `.work/` stays under `.claude/` and `rmdir`
reports the directory, so compare the two files and keep one. A project
that commits its plans writes the lines above first, and runs `git mv
.claude/plans/<file> .work/plans/` for each committed file, with no `-n`, which
means a dry run to `git mv`:

```bash
mkdir -p .work/plans .work/gauntlets
[ -e .work/.gitignore ] || printf '*\n' > .work/.gitignore
mv -n .claude/plans/* .work/plans/; rmdir .claude/plans
mv -n .claude/gauntlets/* .work/gauntlets/; rmdir .claude/gauntlets
```

Leave no symlink behind in `.claude/`: a write through one still prompts.
Remove any permission rule naming the old paths.

A project that commits its plans is done here. In each other project's
secondary checkouts from the `parallel-checkouts` skill, a skill may already
have made a real `.work/`. Move its plans and records into the
primary's `.work/` by hand, comparing any file with the same name, and delete
it. Then run this, with the primary's directory name in the link:

```bash
rm -f .claude/plans .claude/gauntlets
[ -e .work ] || ln -s ../<primary>/.work .work
```

In its `.git/info/exclude`, replace the `.claude/plans` and
`.claude/gauntlets` lines with `.work`.

A write through the link resolves outside the checkout, so Claude Code
refuses it until your user-level `~/.claude/settings.json` names the
primary's `.work`. With this entry, a session in any project on the machine
can read that directory with no prompt, plans that name private work
included, and can write there wherever its permission mode approves edits:

```json
{ "permissions": { "additionalDirectories": ["<absolute primary path>/.work"] } }
```

## Upgrading Rails?

For Rails and Ruby upgrade work we use and recommend the excellent skills
from OmbuLabs / FastRuby.io (`rails-upgrade`, `dual-boot`,
`rails-load-defaults`):

```
/plugin marketplace add ombulabs/claude-skills
```

We deliberately don't republish those here -- install them from the source.
We have our own wrapping functionality that we need to separate out cleanly before publishing here.

## License

[MIT](LICENSE)
