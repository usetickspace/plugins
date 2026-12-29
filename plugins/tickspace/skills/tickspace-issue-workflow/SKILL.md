---
name: tickspace-issue-workflow
description: Use when doing coding work tied to a Tickspace issue, such as when the person names an identifier like ENG-12 and asks to work on it.
---

# From issue to pull request

1. Read the issue with `get_issue`, including its comments and sub-issues.
2. Name the branch after it: `eng-12-short-title`.
3. When work starts, move it to the team's started status (usually In Progress). `list_statuses` shows the names.
4. Put the identifier in commit messages and the pull request title, for example `ENG-12: Fix the login redirect`.
5. When there is a pull request, add a comment with what changed and the link, and move the issue to the team's review status if it has one.
6. Don't move it to a completed status until the person says the work is done.
