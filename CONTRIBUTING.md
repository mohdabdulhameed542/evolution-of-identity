# Contributing

## Milestones

A primary source must confirm both the event and its date. Use the precision the source supports: `YYYY`, `YYYY-MM`, or `YYYY-MM-DD`. Do not take a launch date from a page's last-updated stamp. Leave out milestones the source does not date.

In [timeline.md](timeline.md), add one Mermaid event under the matching year and one row in the table. Keep events and rows in the same order. Use `Year : Milestone` for the first event in a year and `: Milestone` for each additional event. Do not put colons in event text.

Use the table format `| Date | Milestone | Why it mattered | Source |`. Explain why the milestone mattered in at most 12 words. Use exactly one primary-source link per row. If two milestones need different sources, give them separate rows.

## Checks

From the repository root, run:

```sh
lychee --no-progress --accept 200,429 './**/*.md'
markdownlint-cli2 '**/*.md'
```

Both checks run in CI. A passing link check says nothing about whether a claim is right, so read the cited page and preview the Mermaid diagram before opening a pull request.

## Pull requests

Keep each change focused. State what changed, where the source confirms it, and which checks passed.
