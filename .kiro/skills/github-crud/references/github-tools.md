# GitHub tools (github-mcp-server)

Source: https://github.com/github/github-mcp-server#tools
Availability is controlled by `GITHUB_TOOLSETS` / `GITHUB_TOOLS` in
`mcp/github.mcp.json` (default: all toolsets). Tools marked **[WRITE]** modify
state on GitHub. Each entry lists the closest `gh` CLI fallback.

## context

- `get_me` – Get my user profile — `gh api user`
- `get_teams` – Get teams — `gh api /user/teams`
- `get_team_members` – Get team members — `gh api /orgs/{org}/teams/{team}/members`

## pull_requests

- `pull_request_read` – Get details/diff/files/status for a single PR — `gh pr view`, `gh pr diff`, `gh pr checks`
- `list_pull_requests` – List pull requests — `gh pr list`
- `search_pull_requests` – Search pull requests — `gh search prs`
- `create_pull_request` – **[WRITE]** Open new pull request — `gh pr create`
- `update_pull_request` – **[WRITE]** Edit pull request (title, body, state) — `gh pr edit`
- `update_pull_request_branch` – **[WRITE]** Update PR branch with base — `gh pr update-branch`
- `merge_pull_request` – **[WRITE]** Merge pull request — `gh pr merge`
- `pull_request_review_write` – **[WRITE]** Create, submit, or delete a PR review — `gh pr review`
- `add_comment_to_pending_review` – **[WRITE]** Add inline comment to pending review — (no direct `gh` equivalent; use `gh api`)
- `add_reply_to_pull_request_comment` – **[WRITE]** Reply to a PR review comment — `gh api` on the comment thread

## issues

- `issue_read` – Get issue details — `gh issue view`
- `list_issues` – List issues — `gh issue list`
- `search_issues` – Search issues — `gh search issues`
- `list_issue_types` – List available issue types — `gh api`
- `list_issue_fields` – List issue fields — `gh api`
- `get_label` – Get a repository label — `gh label list`
- `issue_write` – **[WRITE]** Create or update issue — `gh issue create`, `gh issue edit`, `gh issue close`
- `add_issue_comment` – **[WRITE]** Comment on issue or PR — `gh issue comment`, `gh pr comment`
- `sub_issue_write` – **[WRITE]** Change sub-issue — `gh api`

## repos

- `get_file_contents` – Get file or directory contents — `gh api` / local `git`
- `list_commits` – List commits — `git log` / `gh api`
- `get_commit` – Get commit details — `git show` / `gh api`
- `search_commits` – Search commits — `gh search commits`
- `list_branches` – List branches — `git branch -r` / `gh api`
- `list_tags` / `get_tag` – List/get tags — `git tag`
- `list_releases` / `get_latest_release` / `get_release_by_tag` – Releases — `gh release list`, `gh release view`
- `list_repository_collaborators` – List collaborators — `gh api`
- `search_code` – Search code — `gh search code`
- `search_repositories` – Search repositories — `gh search repos`
- `create_branch` – **[WRITE]** Create branch — `git checkout -b` + `git push -u`
- `create_or_update_file` – **[WRITE]** Create or update a file via API — prefer local `git` commit + push
- `delete_file` – **[WRITE]** Delete a file via API — prefer local `git`
- `push_files` – **[WRITE]** Push multiple files — prefer local `git`
- `create_repository` – **[WRITE]** Create repository — `gh repo create`
- `fork_repository` – **[WRITE]** Fork repository — `gh repo fork`

Prefer local `git` (stage/commit/push) over the API file tools when working in a
checked-out repo — local commits keep authorship, hooks, and history normal.

## actions

- `actions_list` – List workflows / runs in a repository — `gh run list`, `gh workflow list`
- `actions_get` – Get workflow, run, job, or artifact details — `gh run view`
- `get_job_logs` – Get workflow job logs — `gh run view --log`
- `actions_run_trigger` – **[WRITE]** Trigger / re-run / cancel workflow runs — `gh workflow run`, `gh run rerun`, `gh run cancel`

## Other toolsets

Not covered here but available if enabled in `GITHUB_TOOLSETS`: `code_security`,
`discussions`, `gists`, `git` (low-level), `notifications`, `projects`,
`organizations`, `users`. See the tools reference linked above.
