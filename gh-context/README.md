<!-- Written by `npm run screenshots` in bb-plugins. Edit the stories there, not this file. -->

# GH Context

Each thread's pull request and issues above the composer, and pages for pull requests, reviews, issues, milestones, and a team dashboard.

Source: [`bb-plugin-gh-context`](https://github.com/danielbachhuber/bb-plugins/tree/main/bb-plugin-gh-context)

## Banner

### Default

![Default](banner--default.png)

### Comparison

![Comparison](banner--comparison.png)

### States

![States](banner--states.png)

### Review states

![Review states](banner--review-states.png)

### Reviewers

The pull request's reviewers, right after it: each avatar carries a badge for where that review stands. Hovering an avatar names the reviewer and their review.

![Reviewers](banner--reviewers.png)

## Dashboard

### Six weeks

Six weeks, the default: a chart per person in each section, busiest first, and the quiet tail folded into rows of counts.

![Six weeks](dashboard--six-weeks.png)

### Six weeks hovered

Hovering a week shows that week's counts for the person hovered.

![Six weeks hovered](dashboard--six-weeks-hovered.png)

### Three months

Three months, the longest preset, drawn by week.

![Three months](dashboard--three-months.png)

### Two weeks

Two weeks, drawn by day: the shortest preset.

![Two weeks](dashboard--two-weeks.png)

### Custom range

A range someone picked, which no preset covers: a quarter drawn by week, with the dates on the button.

![Custom range](dashboard--custom-range.png)

### First sync

The first sync, still reaching back two years; the charts fill in as pages arrive.

![First sync](dashboard--first-sync.png)

### Loading

While the first load is on its way: each section's heading, with a grey block where its numbers and charts go.

![Loading](dashboard--loading.png)

### No repository

Before a repository is set.

![No repository](dashboard--no-repository.png)

### Milestone page

A milestone's page, opened from its row: past due, with most of its open issues unheld and issues arriving faster than they close over the last six weeks. The strip shows where its issues stand, the chart how many were in it and closed since it was created.

![Milestone page](dashboard--milestone-page.png)

### Milestone page closed open

The same milestone with its closed issues opened under the open ones.

![Milestone page closed open](dashboard--milestone-page-closed-open.png)

### Milestone page missing

A milestone that closed since the last sync.

![Milestone page missing](dashboard--milestone-page-missing.png)

### Sync failed

A sync that failed, such as gh not being signed in.

![Sync failed](dashboard--sync-failed.png)

### Person page

One person's page, reached by clicking their name on the dashboard. A row per kind of activity comes first, a square per day of the six weeks, then the open issues assigned to them, each with a bar from opened to today.

![Person page](dashboard--person-page.png)

### Person page two weeks

Over two weeks there are few enough days to write each one's count in its square.

![Person page two weeks](dashboard--person-page-two-weeks.png)

### Person page three months

Over three months the squares narrow, and the dates under them name every other Monday.

![Person page three months](dashboard--person-page-three-months.png)

### Person page paged

A prolific author: their pull requests page 10 at a time.

![Person page paged](dashboard--person-page-paged.png)

### Person page authored filtered

Their pull requests narrowed to the merged ones, biggest first. The heading counts how many of the whole list are left.

![Person page authored filtered](dashboard--person-page-authored-filtered.png)

### Team page

A team's page has the same parts as a person's, adding up what its members did. Its members are listed under the title, each opening their own page; the lists name who on the team holds each issue, opened each pull request, or was asked for each review; and the last list is what waits on the team itself.

![Team page](dashboard--team-page.png)

### Person page quiet

Nobody is waiting on them, they hold no issues, and they have opened nothing this period.

![Person page quiet](dashboard--person-page-quiet.png)

### Stage page

One stage's page: how long it took, how long the queue has waited, what is in it, and each week.

![Stage page](dashboard--stage-page.png)

### Stage page clear

A stage with nothing waiting: the queue chart is empty and the list says so.

![Stage page clear](dashboard--stage-page-clear.png)

### Open pull requests

Every open pull request, oldest first, reached from the Pull requests heading.

![Open pull requests](dashboard--open-pull-requests.png)

### Open issues

Every open issue, reached from the Issues heading.

![Open issues](dashboard--open-issues.png)

### Open pull requests filtered

The toolbar narrowed to drafts nobody is assigned to: the count reads "of" every open one, and the line under the title says what is shown.

![Open pull requests filtered](dashboard--open-pull-requests-filtered.png)

### Open pull requests batch

Batch, from the toolbar: every row the filters match, on every page, to tick, copy, open, or start a main thread with a subthread for each.

![Open pull requests batch](dashboard--open-pull-requests-batch.png)

### Person page loading

A person's page while its first load is on its way: their name, each section's heading, and grey blocks where the charts and lists go.

![Person page loading](dashboard--person-page-loading.png)

### Stage page loading

A stage's page while it loads: grey blocks for its summary, its two charts, and the rows in it.

![Stage page loading](dashboard--stage-page-loading.png)

### Milestone page loading

A milestone's page while it loads: grey blocks for its summary, its history chart, and its open issues.

![Milestone page loading](dashboard--milestone-page-loading.png)

### Open pull requests loading

Every open pull request, while the list loads: a grey row for each one to come.

![Open pull requests loading](dashboard--open-pull-requests-loading.png)

## Issue list

### Baseline

Four issues assigned to you. The one with new comments, the one with a thread, and the ready one need you, open on the left; the backlog one is a single line on the right.

![Baseline](issue-list--baseline.png)

### Two boards

Project boards set to "Acme Board, Octocat's Board", two boards with different columns. Each row draws only the stages its own board has: the Acme row shows Backlog, Ready, In Progress, and In Review, and the Octocat rows show Todo and In Progress. The row on neither board shows the stages of the board it would be added to.

![Two boards](issue-list--two-boards.png)

### Rows

Every run the list can draw: new comments, stale, working, and to start under Needs you, then two issues on hold at its bottom, one with a note and one without; waiting on review, later, and blocked grouped by status beside them. Rows show a parent chip, sub-issue and task counts, a status the stages do not name, issues off the board, and "No project here" where nothing is checked out. Then the same list across two repositories, a thread being started with a timer running, and the panel without Harvest.

![Rows](issue-list--rows.png)

### States

The panel before the first listing arrives, with nothing assigned, and with nothing visible because the only repository with issues has no project on this machine.

![States](issue-list--states.png)

### Warnings

What the panel shows when something is wrong: a failed sweep above the last good rows, gh-context missing so no row can start a thread, and no board configured so every row shows its status as text in place of the picker.

![Warnings](issue-list--warnings.png)

### Comments drawer states

The drawer a row's comment count opens: the issue's latest comments, oldest first, with the ones that arrived since it was last seen marked new. Each is drawn as the Markdown it was written in, and one longer than three lines is cut there, with Show more under it. Then the drawer while it reads, when GitHub fails, and when the issue has more comments than the drawer reads.

![Comments drawer states](issue-list--comments-drawer-states.png)

### Long list

A long list: what needs you on the left, and a long backlog grouped on the right, with the issues off the board after it.

![Long list](issue-list--long-list.png)

## Milestones

### Milestones

Every open milestone in each repository checked out here, due soonest first, with the repositories that have none named at the end.

![Milestones](milestones--milestones.png)

### First sync

Before the first sync has finished.

![First sync](milestones--first-sync.png)

### Sync failed

A repository that could not be read on the last sync keeps the milestones read before, flagged beside its name.

![Sync failed](milestones--sync-failed.png)

### Milestone

A milestone's page, opened from its row: past due, with where each open issue stands and its history since it was created. Each issue row starts or opens a thread and copies its link; two already have a thread.

![Milestone](milestones--milestone.png)

### Milestone closed open

The same milestone with its closed issues opened under the open ones.

![Milestone closed open](milestones--milestone-closed-open.png)

### Milestone gone

A milestone that closed since the last sync.

![Milestone gone](milestones--milestone-gone.png)

## Dashboard person finder

### Focused

Focused with nothing typed: three teams, then the five most recently active people.

![Focused](dashboard-person-finder--focused.png)

### Typed

Typing narrows the list, names starting with the text first, teams before people.

![Typed](dashboard-person-finder--typed.png)

### Typed team

A team matches what was typed.

![Typed team](dashboard-person-finder--typed-team.png)

### On a persons page

On a person's page, their own name is marked.

![On a persons page](dashboard-person-finder--on-a-persons-page.png)

### No match

Nothing matches what was typed.

![No match](dashboard-person-finder--no-match.png)

## Pr list

### Baseline

A typical day. The one with a thread is pinned at the top; the rest follow newest first, each with a red banner naming what stops it or a green one when it can merge, and the one awaiting review closes to one line at the bottom. The one with a thread is stacked on the one ready to merge, so each has a chip: "1 of 2 · base" and "2 of 2 · on #512".

![Baseline](pr-list--baseline.png)

### Stacks

Stacked pull requests drawn together. Each stack with two or more pull requests in the list takes the place of its newest one, under a header with the stack's number and a dot for each of its pull requests, bottom first, purple once merged. Each pull request is one line, bottom of the stack first: its place, number, title, reviewers, checks, size, comments, and its actions as icons, with a note under its line. #512, alone from its stack here, stays an ordinary row.

![Stacks](pr-list--stacks.png)

### Rows

Every run the list can draw: needs you, ready to merge, working, drafts, and waiting, including one stale after six days with its reviewer. The one being worked on is on top and the waiting ones close to one line at the bottom, the stale one first, and the rest are newest first. Then every flag in the banner, the list across two repositories, a thread being started with a timer running, and the panel without Harvest.

![Rows](pr-list--rows.png)

### Comments drawer

The drawer a row's comment count opens. The review that requested changes comes first, then the threads still open, unanswered ones marked in red, then general comments. Resolved threads wait behind "1 resolved". Each entry opens on GitHub. Comments are drawn as the Markdown they were written in, and one longer than three lines is cut there, with Show more under it to read the rest in place. Then a long list, which opens on its newest 10 under "Show 37 earlier", the drawer while it reads, when GitHub fails, and with nothing open.

![Comments drawer](pr-list--comments-drawer.png)

### States

Loading, empty, and the notices the panel shows above and below its rows.

![States](pr-list--states.png)

### Long list

A long list: the open rows first, then every pull request waiting on a reviewer closed to one line at the bottom, newest first, with nothing folded.

![Long list](pr-list--long-list.png)

## Review list

### Baseline

A typical day. The one waited on too long, with its red banner, and the one with a thread at the top; then the fresh request, with two new comments.

![Baseline](review-list--baseline.png)

### Rows

Every run the list can draw: re-review, with its blue banner, waiting too long, and reviewing in Now; to review in Next; drafts in Later. Every row is open, with the timer at the bottom right. The thread re-review and the draft are layers of one stack, each with a chip saying where it sits and what it is built on. Then the list across two repositories, a thread being started with a timer running, and the panel without Harvest.

![Rows](review-list--rows.png)

### Comments drawer

The drawer a row's comment count opens, on a pull request you are reviewing. Your own threads stay in: the author's answer to one is marked unanswered, and one nobody has answered yet waits on a reply. Resolved threads wait behind "1 resolved". Then the drawer while it reads, and when GitHub fails.

![Comments drawer](review-list--comments-drawer.png)

### States

Loading, empty, and the notices the panel shows above and below its rows.

![States](review-list--states.png)

### Long list

A long list: the Now and Next rows at the top, then the first five Later rows, with the rest folded into "N more".

![Long list](review-list--long-list.png)

### Batch

Batch, beside the summary squares, opens this dialog. Ticking a request shows the prompt its review will start with, in a column to edit before starting; clicking another ticked title shows its prompt instead.

![Batch](review-list--batch.png)

## Dashboard velocity section

### Folded

The quiet people are rows of counts: a line under a tenth of the scale has no shape to read.

![Folded](dashboard-velocity-section--folded.png)

### Show all

Show all draws everyone, on the same scale, however flat that leaves them.

![Show all](dashboard-velocity-section--show-all.png)

### Empty

Nobody opened anything in the period.

![Empty](dashboard-velocity-section--empty.png)
