<!-- Written by `npm run screenshots` in bb-plugins. Edit the stories there, not this file. -->

# bb-plugins-screenshots

A picture of every story in [bb-plugins](https://github.com/danielbachhuber/bb-plugins),
taken when each plugin is released. The images live here so bb-plugins keeps a
small history while the visual history is still available.

## The plugins and shared packages

| Plugin | What it does | Screenshots |
| --- | --- | --- |
| [Automation Palette](automation-palette/README.md) | Run any bb automation from the quick palette, without opening the Automations page. | 3 stories |
| [component-library](component-library/README.md) | UI that several plugins draw the same way, starting with the sync status in a page's title bar. | 24 stories |
| [Contributor Dashboard](contributor-dashboard/README.md) | A dashboard of how people contribute to one GitHub repository, from a local mirror of its pull requests, reviews, issues and releases. | 37 stories |
| [Dev Bar](dev-bar/README.md) | A status bar that starts, stops, and restarts a checkout's dev services, and stops them when its last thread is archived or deleted. | 11 stories |
| [Diff Comment](diff-comment/README.md) | Leave review comments on a thread's diff and ask the agent about each one, with the pull request's review comments on the same lines. | 10 stories |
| [Diff Viewed Enhanced](diff-viewed/README.md) | Counts the files you've checked Viewed in bb's changes panel, syncs them with GitHub, and keeps them folded when you expand all. | 4 stories |
| [GitHub Context](gh-context/README.md) | Replaces bb's composer banner with the thread's pull request, its stack and reviewers, linked issues, its changes, and a Harvest timer. | 5 stories |
| [Impromptu UI](impromptu-ui/README.md) | Turns your agent's walls of text into interfaces you can click. | 75 stories |
| [Issue Sweep](issue-sweep/README.md) | Open GitHub issues assigned to you, split into what needs you and everything else grouped by board status, with local notes, an On hold box that sinks an issue to the bottom, new comment counts, and the comments a click away. | 7 stories |
| [Markdown Editor](markdown-editor/README.md) | Edit markdown files in the tab bb opens them in, preview the result, and save with Cmd+S without overwriting an agent's edits. | 7 stories |
| [Milestone Sweep](milestone-sweep/README.md) | Every open GitHub milestone in the repositories checked out here: how far along each is, and where each of its issues stands. | 6 stories |
| [Now](now/README.md) | One list of what needs doing now, from Todoist and your Gmail inbox, with GitHub notifications gathered per pull request or issue, showing each pull request's reviewers, and Google Docs comments per document. | 11 stories |
| [Plugin Shelf](plugin-shelf/README.md) | Lists the plugins in your bb-plugins checkout as published and current, published with commits not yet released (with those commits), or personal, with each published plugin's install count, on a My plugins page in bb's Plugins screen, with a button on each to start a thread on it and one to publish an update where one is due. | 4 stories |
| [PR Sweep](pr-sweep/README.md) | Open pull requests you authored in one list, newest first with in-progress ones on top and those waiting on others closed to one line at the bottom, with local notes, new comment counts, review comments a click away, a Dismiss for failing checks you cannot fix, and stacked pull requests grouped by stack. | 6 stories |
| [Presentations](presentations/README.md) | Give a talk from a bb thread. | 7 stories |
| [Review Sweep](review-sweep/README.md) | Open pull requests waiting on a review from you in one list, ordered Now, Next, and Later by what needs you, oldest request first, with local notes, new comment counts, comments a click away, and stacked pull requests grouped by stack, a Snooze that sinks a request to one line until a day you pick, plus Batch to start reviews for several at once. | 6 stories |
| [Super Diff](super-diff/README.md) | Group a thread's diff by concern in the Diff tab, with an explanation for each group and notes under the lines that need them. | 17 stories |
| [Super Diff v1](super-diff-v1/README.md) | Review a branch one concern at a time. | 18 stories |
| [sweep-ui](sweep-ui/README.md) | The list Issue Sweep, PR Sweep, and Review Sweep draw each tab with: summary squares, rows ordered Now, Next, and Later, and a stage track. | 3 stories |
| [Thread Commander](thread-commander/README.md) | Every thread on one page, sorted by what needs you, with the focused thread open as a live chat you can answer. | 2 stories |
| [Thread Overview](thread-overview/README.md) | A band under each thread's header saying what the thread is for, what has been done so far, and which step it is on, written by the agent as it works and edited by you in place. | 1 story |
| [Tokenomics](tokenomics/README.md) | See what threads cost in tokens and time, each thread's goal, turns against forecasts, if limits last, and be asked before costly turns. | 43 stories |
| [Weekly Review](weekly-review/README.md) | One page of what you actually did this week, gathered at 7am and 1pm on weekdays, sorted into workstreams by rules you refine, and set against the priorities in last week's entry, to write the journal entry from. | 8 stories |

Each directory is a plugin or a shared package, named for the first part of
its story titles. Its README describes it and shows each story, in the light
theme, under a heading for the part it draws. Each commit message starts with
the bb-plugins commit it was taken from and links to it.

To see how a story changed, look at the history of its file:

```sh
git log -p --follow review-sweep/review-list--baseline.png
```

Nothing here is edited by hand. `npm run screenshots` in bb-plugins writes
every image and README, and removes the images of stories that no longer
exist. A plugin's description comes from its `bb.description`, and a
story's caption from the doc comment above it. Its changes are committed only
after each changed file has been checked for private information, as
AGENTS.md describes.
