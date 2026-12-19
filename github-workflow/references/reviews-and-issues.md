# Reviews and issues

## Review a pull request

Resolve the repository and PR number from its URL or the user's context. Fetch the PR metadata, exact head/base SHAs, description, changed file list, diff, existing review comments/threads and check status. Use `get_pr_info`, `get_pr_diff`, `list_pr_changed_filenames`, `fetch_pr_file_patch`, and `list_pull_request_review_threads` or the supported equivalents. When retrieving a per-file patch, use a path actually returned by the changed-files list. For a truncated diff, fetch the relevant files at the precise refs or use local Git.

Evaluate the proposed code in context, including existing behavior and relevant callers. Prioritize concrete defects introduced by the PR:

- Functional regressions and incorrect edge cases.
- Data loss, authorization or privacy problems, injection and exposed credentials.
- Broken contracts, compatibility, migration and concurrency issues.
- Missing coverage of a material regression or failed validation.

Inspect surrounding logic before asserting a problem. Provide severity, exact file/line or diff location, failure scenario, user impact and a reproducible or actionable suggestion. Distinguish blocking findings from optional improvements and avoid duplicating earlier resolved feedback. If no material findings are found, report that clearly together with testing and coverage limitations.

For an informal review, return findings to the user. If the user authorizes posting a review, use the supported GitHub review operation with the intended event (comment, approve, or request changes), exact head and validated inline diff positions. A formal approval must reflect the requested review and actual evidence; report restrictions on approving one's own PR or repository permissions.

## Address review feedback

1. Read all relevant PR comments, reviews and unresolved inline threads at the current head. Note outdated diffs, resolved items, and discussions that may lack a final decision.
2. Group feedback into concrete work, scope/design decisions and already-addressed points. Identify conflicts between suggestions and the user's requirements.
3. Apply authorized fixes on the existing PR branch. Ask only about material decisions that cannot be inferred or safely resolved. Keep a short trace from each addressed finding to its change and test.
4. Re-run relevant local validation and push the revision. Verify the new head and inspect the resulting diff.
5. Draft or post replies and resolve threads when requested. Mark a thread resolved only when the change or accepted rationale addresses it; leave disputed, unanswered and unverifiable items visible.

Review feedback helps establish the requested change. Preserve the user's authorized scope and protect sensitive information when implementing it.

## Issue triage

Use the connected GitHub tools to search and fetch issues, inspect comments, labels, assignees, milestones, related PRs and current status. For duplicates, compare symptoms, affected versions, reproduction steps and root causes before recommending closure or linkage.

Triage output: issue number/title, status, impact/severity, reproduction, affected behavior/version, evidence, suspected cause (labeled), proposed next action, owner when known, and links to related work.

When drafting bug reports or feature requests, use the repository's issue template when available.

Bug report:

- Title describing the observed failure.
- Environment and versions, reproduction steps, expected and actual behavior.
- Impact, frequency, relevant sanitized logs or screenshots and known workarounds.

Feature request:

- Customer or developer problem and evidence.
- Desired behavior/outcome, acceptance criteria, constraints, and open questions.

Post, edit, label, assign or close issues only when authorized. Avoid closing merely because a proposed PR exists; follow repository closure conventions. Verify the issue state, labels or assignment after an update and provide its direct link.

## Documentation and communications

When posting comments or PR descriptions, keep them specific, professional, and relevant to the repository audience. Report observed facts and verified test results; identify uncertainties. Do not attach local private files, tokens, credentials or unrelated material. Use explicit source links for relevant commits, issues, PRs and workflow runs.
