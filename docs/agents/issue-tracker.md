# GitHub Issues

Use `gh` from this checkout for issues and specs in `radenpioneer/sanci`.

- Publish with `gh issue create --title "..." --body-file -`.
- Fetch with `gh issue view <number> --comments`.
- List with `gh issue list --state open --json number,title,body,labels,comments`.
- Comment with `gh issue comment <number> --body "..."`.
- Change labels with `gh issue edit <number> --add-label "..."` or `--remove-label "..."`.
- Close with `gh issue close <number> --comment "..."`.

**PRs as a request surface: no.**

## Wayfinding

Keep notes, decisions and open questions in one `wayfinder:map` issue.
Link child issues as sub-issues. If unavailable, list them in the map
and add `Part of #<map>` to each child. Label each `wayfinder:<type>`
using research, prototype, grilling or task.

Use GitHub issue dependencies for blockers. If unavailable, record
`Blocked by: #<number>` in the child. All blockers must be closed.

Pick the first open, unassigned, unblocked child in map order.
Claim it with `gh issue edit <number> --add-assignee @me` before work.
Comment with the answer, close the issue and add a summary and link
to the map’s decisions.
