---
name: github-crud
description: >
  Run the everyday GitHub development cycle well: write meaningful commits, open
  pull requests whose description summarizes the changes across the branch's
  commits, review PRs with inline comments and concrete suggestions, and handle
  branches, merges, issues, and CI checks. Use this whenever the user mentions
  commits, pull requests, PRs, code review, merging, branches, GitHub workflow,
  or asks to "tạo commit", "tạo PR", "review PR" — even if they don't say
  "GitHub" explicitly.
---

# GitHub CRUD (development cycle)

Work with GitHub via the `github` MCP server configured in `mcp/github.mcp.json`
(official github-mcp-server), falling back to the `gh` CLI when the MCP server
isn't available. Local git operations (staging, committing, branching) always use
plain `git` in Bash.

## Step 1: Check available functions first

1. If the GitHub MCP tools are deferred, load everything you need in ONE
   ToolSearch call, e.g.
   `ToolSearch("select:mcp__github__create_pull_request,mcp__github__pull_request_read")`,
   or discover by keyword (`ToolSearch("+github pull")`).
2. If the MCP server isn't configured or a tool is missing, check
   `mcp/github.mcp.json` — `GITHUB_TOOLSETS` / `GITHUB_TOOLS` may be filtering
   tools. Then fall back to the `gh` CLI (verify with `gh auth status`).
3. Tool catalog with `gh` equivalents: read `references/github-tools.md`.

## Meaningful commits

- One logical change per commit — don't mix a refactor with a feature. Split with
  selective staging (`git add <paths>`) when the working tree contains both.
- Read the repo's recent history first (`git log --oneline -15`) and match its
  convention and language. Default to conventional commits:
  `type(scope): summary` with types `feat`, `fix`, `refactor`, `docs`, `chore`, `test`.
- Subject line: imperative mood, ≤72 chars, says *why* not just *what*
  (`fix(auth): reject expired refresh tokens` beats `update auth.js`).
- Always inspect `git status` and `git diff` before committing so nothing
  unrelated or secret (tokens, .env files) slips in.
- If on the default branch, create a feature branch before committing.

## Create a pull request with a summary of the commits

The PR body must summarize the changes of the branch's commits (tóm tắt những
thay đổi của các commits) — reviewers should understand the branch without
reading every commit.

1. Gather the material: `git log --oneline <base>..HEAD` and
   `git diff <base>...HEAD --stat` (plus the full diff for anything surprising).
2. Write the body in the repo's language, grouping changes by theme — not one
   bullet per commit hash:

   ```markdown
   ## Summary
   - <theme 1: what changed and why, drawn from the commits touching it>
   - <theme 2: ...>

   ## Test plan
   - <how these changes were/should be verified>
   ```

3. Open it: MCP `create_pull_request` (or `gh pr create --title ... --body ...`).
   Use a draft PR when the work is early and feedback is the goal. Link related
   issues with `Fixes #123` so they auto-close on merge.

## Review a PR: comments and suggestions

1. Read before judging: `pull_request_read` for details/diff/files
   (or `gh pr diff` / `gh pr view`).
2. Anchor comments to the exact file and line they concern; explain *why* it
   matters, and propose rather than demand.
3. For concrete replacement code, use a GitHub suggestion block in the comment —
   the author can apply it in one click:

   ````markdown
   ```suggestion
   const timeout = config.timeoutMs ?? DEFAULT_TIMEOUT_MS;
   ```
   ````

4. Batch feedback into a single review instead of many notification-generating
   single comments: `pull_request_review_write` to create a pending review,
   `add_comment_to_pending_review` for each inline comment, then
   `pull_request_review_write` to submit (or `gh pr review --comment|--approve|--request-changes -b "..."`).
5. Reply to existing threads with `add_reply_to_pull_request_comment` so the
   discussion stays in one place.

## Basic development cycle

The loop the pieces above fit into:

1. **Sync**: update the default branch (`git checkout main && git pull`).
2. **Branch**: `git checkout -b <type>/<short-topic>`.
3. **Work + commit**: meaningful commits as above.
4. **Push**: `git push -u origin <branch>` — only when the user asked to push/PR.
5. **Open PR** with the commit summary; check CI (`actions_list` / `actions_get`
   / `get_job_logs`, or `gh run watch`).
6. **Respond to review**: push fix commits, reply to comments; re-request review.
7. **Stay current**: merge or rebase the base branch per the repo's convention
   when the PR falls behind (`update_pull_request_branch`).
8. **Merge** when approved and CI is green — `merge_pull_request` / `gh pr merge`,
   using the repo's preferred method (squash/merge/rebase). Then delete the
   branch and sync your local default branch.

Supporting operations: create/comment/close issues (`issue_write`,
`add_issue_comment`), search existing PRs/issues before filing duplicates
(`search_pull_requests`, `search_issues`).

## Reporting results

Report concrete identifiers back: commit SHA, branch name, PR number + URL, so
the user can verify on GitHub. Quote the exact error from the MCP server or `gh`
on failure. Never push, merge, or close someone's PR/issue unless the user asked
for that action.
