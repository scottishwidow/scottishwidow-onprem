# Issue tracker: GitHub

The issues and specs of this repository are GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for a body with more than one line.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`. Add `--label` and `--state` filters as necessary.
- **Make an issue a sub-issue of a parent**:
  - With `gh` 2.94 or later: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` after you create the child.
  - With an older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`. Use the database ID. See **Get the database ID**.
  - Without sub-issues: put `Part of #<parent>` at the top of the child body.
- **Blocking**: use the native issue dependencies of GitHub. They are the canonical record, and the GitHub UI shows them.
  - With `gh` 2.94 or later: `gh issue create --blocked-by <n>,<n> ...`, or `gh issue edit <child> --add-blocked-by <blocker>`.
  - With an older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`. Use the database ID of the blocker. See **Get the database ID**.
  - Without dependencies: put a `Blocked by: #<n>, #<n>` line at the top of the child body.
  - A ticket is unblocked when all its blockers are closed.
- **Get the database ID**: `gh api repos/<owner>/<repo>/issues/<n> --jq .id`. This ID is not the `#number` and not the `node_id`.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`. The result counts open blockers only. The value 0 means that work can start. `gh issue view <n> --json blockedBy` also lists closed blockers. To count only the open blockers, add `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`.
- **Add or remove labels**: `gh issue edit <number> --add-label "..."` or `--remove-label "..."`.
- **Close**: first post the reason with `gh issue comment <number> --body "..."`. Then run `gh issue close <number>`. On an issue that is already closed, `gh issue close --comment` does not post the comment, but it still exits with 0.

`gh` gets the repository from `git remote -v` when it runs inside a clone.

File issues only in the repository of the user. Never file an issue in an upstream repository that the user does not own. In a fork, `gh` can select the upstream parent. Before the first `gh issue create` of a session, run `gh repo view --json nameWithOwner`. If the result is not the repository of the user, ask the user.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repository treats external PRs as feature requests. `/triage` reads this flag.)_

If the flag is `yes`, PRs go through the same labels and states as issues. Use the `gh pr` commands:

- **Read a PR**: `gh pr view <number>`, then `gh pr view <number> --comments`, then `gh pr diff <number>` for the diff. Without a TTY, `--comments` prints only the comments and not the body.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment, label, or close**: `gh pr comment`, `gh pr edit --add-label` or `--remove-label`, and `gh pr close`.

Issues and PRs use the same numbers on GitHub. Thus `#42` can be an issue or a PR. Run `gh pr view 42` first. If that fails, run `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read the issue as in **Read an issue**.

## Wayfinding operations

The `/wayfinder` skill uses these operations. The **map** is one issue. Its **child** issues are the tickets.

- **Map**: one issue with the label `wayfinder:map`. Its body has the sections Notes, Decisions-so-far, and Fog. Create it with `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue that is a GitHub sub-issue of the map. See **Make an issue a sub-issue of a parent**. If sub-issues are not available, add the child to a task list in the map body, and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>`, where `<type>` is `research`, `prototype`, `grilling`, or `task`. When a developer claims the ticket, assign it to that developer.
- **Blocking**: see **Blocking** in [Conventions](#conventions).
- **Frontier query**: list the open children of the map with `gh issue list --state open`, for the sub-issues or the task list of the map only. Remove each child that has an assignee or an open blocker. See **Count open blockers**, or look for an open issue in the `Blocked by` line. The first child in map order is the next ticket.
- **Claim**: `gh issue edit <n> --add-assignee @me`. This is the first write of the session.
- **Resolve**: run `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`. Then add a short summary and a link to the Decisions-so-far section of the map.
