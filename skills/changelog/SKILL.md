---
name: changelog
description: Keep a changelog a project's own users can read -- a page inside the app, behind its sign-in, listing every story that reached production by month, each with a category, a short blurb, its tracker ID and the date it deployed. Three modes -- set up (build the page, its table, and the deploy step that fills it), entry (write the entry for the story in hand), and backfill (draft entries for work already shipped, for one approval). Rails-first. Use when the user says "set up the changelog", "write the changelog entry", "backfill the changelog", "add this to the changelog", or invokes the changelog skill. work-issue (bundled in this plugin) runs the entry mode in every story on a project that keeps a changelog.
---

# Changelog

A client finds out what changed in their app by stumbling on it or by asking. This skill gives them a page that answers "what got done in November?" in one link: every story that reached production, maintenance work included, grouped by month. Each entry is a small file written in the story's own pull request, so it is reviewed with the code, and the deploy that carries the file copies it into a table with that deploy's date.

## The declaration

A project says whether it keeps a changelog in its checked-in CLAUDE.md, with one of these sentences:

> This project keeps a changelog: each story's entry goes in `changelog/`.

> This project does not keep a changelog.

Read the answer every time, never from conversation: the default branch on the remote after a fetch (`git grep -l -e "keeps a changelog" -e "does not keep a changelog" <remote>/<default branch> -- "*CLAUDE.md"`), else an open pull request that adds one of the sentences to a CLAUDE.md that has neither, else the branch's own files. A project that says neither is asked once, by work-issue at pickup. Either answer is recorded at once by a pull request that adds only its sentence, cut from the default branch in a separate worktree, so later pickups and parallel sessions read it. A yes covers the story in hand too, though its branch does not hold the sentence yet. The set-up mode follows as a story of its own; entries written in the meantime wait in `changelog/` for the table.

## Entries

One file per story, `changelog/<key>.md`. The key is the story's tracker ID as the tracker writes it (`ABC-123`; on GitHub Issues the project's declared issue key, else `issue-123`). Work with no issue gets a dated key: Dependabot work is `dependabot-<deploy date>`. The copy step matches on the key, so it never changes once the entry has deployed. A later story on an issue whose `changelog/<key>.md` is already on the default branch, such as a follow-up plan, gets a key of its own, `<key>-2` (then `-3`), so the first entry keeps its text and date.

```markdown
---
category: New
headline: Email a copy of any invoice
---
An invoice's page has a Send Copy button that emails the invoice as a PDF to any address you enter. Before this, a copy had to be downloaded and attached by hand.
```

- **Category:** exactly one of `New` (something the user could not do before), `Improved` (something they could do, now better), `Fixed` (something that did not work as it should), `Maintenance` (upgrades, dependency updates, security patches, internal tooling and tests: work a user would not see).
- **Headline:** what the reader can now do or rely on.
- **Blurb:** one or two sentences. What changed for the reader and, where it is not plain, why. No class names, no file names.
- **No customer, tenant or person is named.** Every signed-in user reads the page, and on many apps that includes the client's own customers. "A customer asked for this" is fine; their name is not.
- **No date** in a story's own entry: the deploy supplies it. Only a file written after its work deployed (backfill, Dependabot, entries written before set-up) carries `deployed: YYYY-MM-DD`, the date of the production deploy that carried it.

**Reading deploy dates.** On Heroku, `heroku releases -a <production app> --json -n 1000` lists each release with the commit it deployed in its description ("Deploy 9f1c2ab"); without `-n` it lists only the latest 15. A pipeline promotion's description names the release it promoted from another app ("Promote inventory-staging v91"): read that app's list the same way (`heroku releases -a inventory-staging --json -n 1000`), following promotions back to a release that names a commit. Any other release whose description names no commit, such as a rollback or a config change, deployed no new work: skip it. A release's time is UTC: its date is the date in the changelog's time zone: the app's `config.time_zone`, or, where the app leaves that at UTC, the zone the developer names for its users, kept in the changelog code. The copy step and the page use the same zone. Work was deployed by the oldest release whose commit contains the work's merge commit (`git merge-base --is-ancestor <merge> <release commit>`). Never run `heroku releases:info`, which prints the app's config vars. Elsewhere, read the host's deploy log or ask. Where the release list does not reach back far enough, use the merge date and say so where the developer will see it.

## Pick the mode

- **set up** -- the project declares a changelog and has no page yet.
- **entry** -- a story is in hand on a project that keeps a changelog (work-issue's Changelog section), or "write the changelog entry".
- **backfill** -- set-up is merged or its pull request is open, and the developer wants entries for work shipped before the page.

## Mode: set up

**First, the project must have a web app with a sign-in.** A gem, a command-line tool, a plugin or a static site has nowhere to show the page: say so, build nothing, and offer to change the declaration to the "does not keep" sentence through the same one-sentence pull request.

Otherwise, build these as one story with its own pull request, in the app's own idiom: its sign-in filter, layout, CSS framework and spec style.

1. **A `change_logs` table:** `key` (string, unique index), `category`, `headline`, `blurb`, `deployed_at` (datetime). A model with the four categories as an enum or an inclusion validation.
2. **A copy step, run on every deploy after migrations** (on Heroku, append `&& bundle exec rails changelog:load` to the Procfile's `release:` line, and where there is no such line, ask how the app runs its migrations before adding one; elsewhere, the host's per-deploy step). It reads every file in `changelog/` and, by key:
   - a new key is inserted with `deployed_at` from the file's `deployed:` date, loaded with `permitted_classes: [Date]` (YAML reads a valid date as a `Date`, and leaves an impossible one such as `2026-02-30` a string, which `Date.iso8601` refuses where `in_time_zone` would move it to March), and taken as midnight in the changelog's time zone, not midnight UTC, which shows as the day before in the Americas, or the current time when it has none;
   - a known key gets its category, headline and blurb updated, and its `deployed_at` kept;
   - a row whose file is gone is deleted.
   Staging and production run it on their own deploys, so each records its own date.
   A spec loads every file in `changelog/` the way the copy step does and fails on front matter that does not parse, a missing headline or blurb, an unknown category, or a `deployed:` that does not load as a `Date`, so a bad file fails the pull request's checks rather than the release, which would stop the deploy.
3. **Dates for entry files that already exist:** write each one's `deployed:` date from the release list in this pull request, so they do not all take the set-up deploy's date. Do it again just before this pull request merges, for entries that arrived since. A file whose work has not reached production yet gets no date: its own deploy supplies one.
4. **The page,** at `/changelog`, behind the app's existing sign-in and open to every signed-in user: no role check. Nothing in the app links to it.
   - Months and dates in the changelog's time zone, months newest first, each headed with its count ("November 2026: 14 changes"). A month with no entries does not appear. With no entries at all, one line says so.
   - Each entry: a category label showing its word on a color (the app's badge style: New green, Improved blue, Fixed amber, Maintenance grey), the headline, the blurb, the key as plain text with no link, and the deploy date.
   - `?month=YYYY-MM` shows that month alone. `?maintenance=show|hide` shows or hides Maintenance entries for that view. Any other value of either is ignored, never an error.
   - The counts, the months shown and the no-entries line all follow the entries shown: hiding Maintenance drops them from each count, and a month left with none does not appear.
5. **The maintenance choice, saved per user:** a boolean column on the model users sign in as (`shows_maintenance_changes`, default true, not null), so Maintenance entries show until the user hides them. One control on the page saves the choice and redirects to the page with the matching parameter. With no `maintenance` parameter, the saved choice applies; a link that carries one shows that view and leaves the reader's saved choice alone.

**Four behaviors are kept on purpose, and a later reader would take each for a bug.** Give each a spec pinning it and a comment at the code saying it is intended and why:

- the key shows as plain text with no link (most of the app's users cannot open the tracker);
- nothing in the app links to the page (it is shared by link for now);
- a link's `maintenance` parameter leaves the saved choice alone (a link someone sends shows what they meant without changing the reader's setting);
- staging and production show different dates for one entry (each records its own deploy).

When the set-up pull request is open, offer the backfill mode.

## Mode: entry

1. **Write the story's file** as Entries says, in the story's branch, so it rides in the story's pull request.
2. **Write Dependabot entries.** List the Dependabot pull requests merged to the default branch (`gh pr list --state merged --base <default branch> --author app/dependabot --limit 1000 --json number,title,mergeCommit`; without `--limit` it returns 30), and drop every number a `covers:` line in `changelog/` already lists. Group the rest by the production deploy that carried each one, skipping any not deployed yet: a later story picks them up. Keep only deploys on or after the changelog's first day: the earliest `deployed:` date in `changelog/`, or, with none, the day the first file was added there (`git log --reverse --diff-filter=A --format=%cs -- changelog/`, first line), or today for the first entry. For each deploy date, write one Maintenance entry, `changelog/dependabot-<date>.md`, with that `deployed:` date, and a `covers:` line listing its pull request numbers (`covers: [207, 210]`). When that file exists, add the pull requests its `covers:` line lacks and update its count and blurb. The entry has a headline like "Updated 3 libraries", and a blurb naming what the updates were for (security patches, a framework update) rather than listing every library. Two deploys on one day share one entry, and the copy step ignores `covers:`.
3. Commit the files with the story's work.

## Mode: backfill

1. **The window** runs from three months before today to today, unless the developer names another start date. Say which window you are using.
2. **Find what shipped in it** without an entry: stories whose merged pull requests reached production in the window (the tracker ID from each branch name or pull request title), and Dependabot deploys as the entry mode groups them, from the window's start. Show the Dependabot entries as one block, kept or dropped whole: one dropped alone would be drafted again by the next story, so a developer who wants fewer moves the window's start instead. A key with a file is done, except for its pull requests merged after that file was added: each is either the same story's late fix or a later story, and the history cannot say which. Draft each such group as `<key>-2` (then `-3`), and say beside it that the developer decides whether it is a story of its own, belongs in the existing entry, or needs none.
3. **Draft every entry, with its `deployed:` date, and show them all at once** as one list for the developer to approve or edit. Write no file before that answer.
4. **Write the approved files** on a branch of their own and open one pull request for them.
