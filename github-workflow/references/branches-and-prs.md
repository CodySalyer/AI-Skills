# Branch and pull request workflow

## Select the appropriate editing path

Use the connected GitHub tools for remote-first operations, such as reading repository files, creating branches, small text/documentation edits and opening PRs. For multi-file code changes that need builds, repository-wide searches, formatting, or local tests, prefer an existing authorized checkout or an isolated worktree. Use the host's supported worktree management workflow when creating one.

Confirm the repository, current and intended base branch, base commit, current remote changes, existing user edits and applicable instructions. An already-open PR addressing the same task should normally receive related revisions on its existing branch.

## Remote-first changes using the connector

1. Confirm the authenticated account (`get_user_login`), target repository and default branch (`get_repo`). Inspect existing branch/PR state and read relevant files at the chosen ref.
2. Create a descriptive topic branch from the latest intended base using `create_branch`. If the branch already exists, inspect its purpose and state before using it; use another branch name if unrelated.
3. For a new text file, use `create_file`. For an existing file, fetch its current contents and blob SHA, then use `update_file` with that SHA and the explicit topic branch. Update only the requested files.
4. For an atomic multi-file change, read the branch head commit and its tree SHA. Generate new blobs or inline tree content as supported; create a tree using the existing base tree to preserve every other path; create a commit with the current head as parent; advance the topic branch using `update_ref` with the expected previous head and without force. Re-read the head if another change races the update.
5. Verify the branch contents and compare its head with the base. Use `compare_commits`, file reads or the PR diff as appropriate. Ensure the changed path list matches the task.

Never omit the explicit branch in a remote write when the requested workflow is branch-based. A default-branch write changes the live base directly. Do not initialize a new tree from scratch if preserving an existing repository.

## Local editing and optional CLI workflow

Check the working tree, branch and upstream first. Inspect the actual remote URL without displaying embedded credentials. Typical non-mutating checks:

```bash
git status --short --branch
git branch --show-current
git fetch origin
git log -1 --oneline origin/main
git diff
git diff --cached
```

Adapt `origin` and `main` to the verified repository. Fetching updates remote-tracking refs; it does not change the working tree. When appropriate, create a topic branch from the intended remote base in a checkout that can safely be switched.

```bash
git switch -c feature/descriptive-name origin/main
```

Apply focused edits. Preserve existing uncommitted work, stage explicit paths, inspect the staged diff, and run the relevant local tests or validations. Avoid broad staging of unrelated changes. Commit with a descriptive message and push the topic branch using the repository's authorized authentication.

If using `gh`, check `gh auth status` and `gh api user --jq .login` without printing tokens. Verify the repository and branch. The CLI does not need to be installed for connector-based workflows. The Git CLI and GitHub CLI can have credentials different from the connected GitHub tools.

Useful CLI commands when appropriate:

```bash
gh pr list --repo OWNER/REPO --head feature/descriptive-name
gh pr view PR_NUMBER --repo OWNER/REPO
gh pr diff PR_NUMBER --repo OWNER/REPO
```

For publishing via the connector, use `create_pull_request` with explicit base and head. The equivalent authenticated CLI operation is `gh pr create` with an explicit repository, base, head, title and body file. Avoid guessing a fork, target or default branch.

## Pull request readiness

Before opening a PR, verify the diff is the requested scope and validation results are recorded. Check for an existing PR with the same base and head to avoid duplication. Respect any repository PR template and draft preference.

Suggested PR body:

- Summary: the user intent and material changes.
- Validation: tests/checks actually run, outcomes, and any meaningful gaps.
- Review notes: important tradeoffs, migration concerns, dependencies or changes to permissions/network behavior when relevant.

Use a ready-for-review PR when the change is complete and the user wants review. Use a draft when the work is intentionally incomplete or the user requests one. After creation, retrieve PR metadata and diff, confirm base/head and status, and share or attach the direct URL. A mergeability value can be temporarily indeterminate while GitHub computes it. Re-read before relying on it.

## Synchronizing branches and resolving conflicts

- Inspect current head, base, remote tracking state and PR mergeability. Preserve the checkout's existing changes. Fetch the latest refs and determine why the branch is behind or diverged.
- Use the repository's established merge or rebase strategy. A normal merge from the base onto the topic branch is often appropriate for an already-shared branch. Rebasing a published branch can rewrite history; use it only with the necessary authorization.
- Inspect conflict paths and understand both changes before resolving them. Preserve intended behavior from the base and the requested feature. Avoid blanket choices of ours/theirs without checking the semantics.
- Resolve each file, inspect the complete resulting diff, run targeted tests and complete the merge/rebase. If the user must choose between incompatible requirements, state the concrete conflict and continue independent work.
- Push normally where possible. If a history rewrite is expressly authorized, verify latest remote head and use lease-protected force push as appropriate.
- Re-read the PR after pushing and confirm the revised SHA, mergeability, existing reviews, and check status.

## Merging

For `CodySalyer/AI-Skills`, leave the PR open for Cody unless he explicitly requests a merge. When authorized to merge a PR in an applicable repository, re-read the exact PR head, status, mergeability, required checks/reviews, and allowed merge methods. Use the requested or repository-standard method, include the expected head SHA where supported, and verify the resulting merged state. Respect policies if the user has asked for a direct merge but required approvals or checks remain blocked.
