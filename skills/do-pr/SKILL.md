---
name: do-pr
description: >-
  Prepare and create a pull request, or write only a local PR description.
  Use when the user invokes do-pr, asks to prepare a pull request with a
  separate approval before commit, push, and PR creation, or wants a PR
  body saved as PR.md without git operations.
disable-model-invocation: true
---

# Do PR

Two workflows. The first reply only asks which one to run. Do not inspect the repo, run git, or edit files until the user selects one.

| Workflow | Result |
| --- | --- |
| Create PR | Changes → approval → commit → approval → push → approval → create PR → approval |
| Local PR body only | Analyze changes → generate PR description → save `PR.md` |

Choosing **Create PR** does not approve the commit, the push, or `gh pr create`. Each of those waits for its own explicit approval. Approval of one step does not approve the next.

## 1. Ask for the workflow

Ask whether the user wants to:

- Create and publish a PR.
- Generate only the PR body locally.

Use AskQuestion when it is available. Otherwise ask in the reply. Stop until the user selects an option.

Options, verbatim:

1. **Create PR** — Prepare changes, commit, push, and create a Pull Request.
2. **Local PR body only** — Generate a Pull Request description as a local Markdown file without performing any Git operations.

## Repository conventions

Inspect the repository before generating a branch name, commit message, or PR content. Reuse established conventions. Do not introduce a new convention when one already exists. If a convention cannot be identified, ask the user or propose one sensible default and say that no repo convention was found.

Read, closer and more specific first:

1. `.cursor/rules` that mention branches, commits, or pull requests
2. `AGENTS.md`, `CLAUDE.md`
3. `CONTRIBUTING.md`
4. PR template: `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `PULL_REQUEST_TEMPLATE.md`, or `.github/PULL_REQUEST_TEMPLATE/`

Also use recent commit subjects (`git log --oneline -15`) and, when `gh` works, merged PR titles (`gh pr list --state merged --limit 10`) as soft signals for this repo only.

| Signal | What to take |
| --- | --- |
| Branch pattern | Documented format, prefixes, ticket placement. If none, do not invent one; ask. |
| Commit messages | Repeat the existing subject style. If none, propose one imperative sentence. |
| PR title | Documented pattern, else the dominant commit / merged-PR style. If none, propose `<type>: <imperative description>`, say no title rule was found, and ask before creating the PR. |
| PR body | Template headings and order. If none, the default template below. |

Ignore docs outside this git root.

## Create PR

Copy this checklist and keep it updated:

```
- [ ] Workflow selected: Create PR
- [ ] Repository inspected
- [ ] Prepare step settled (edits approved, or none needed)
- [ ] Commit shown and approved
- [ ] Commit verified with git status
- [ ] Push shown and approved
- [ ] Push verified
- [ ] PR title, body, base, and head approved
- [ ] PR URL returned from gh
```

### Step 1: Inspect the repository

Understand the current Git state. Identify the current branch and the target base branch. Review staged and unstaged changes. Identify branch-name and commit-message conventions. Look for a PR template.

From the git root, run in parallel:

```bash
git status
git branch --show-current
git rev-parse --abbrev-ref @{upstream} 2>/dev/null || true
git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || true
git remote -v
git log --oneline -15
git diff
git diff --cached
```

Base branch: the repo's default (`origin/HEAD`), else the documented default. If that is ambiguous, ask. Do not assume `main`.

Review commits and the diff against the base:

```bash
git merge-base HEAD <base>
git log --oneline <base>...HEAD
git diff --stat <base>...HEAD
git diff <base>...HEAD
```

If this is not a git repository, stop and say so.

If the current branch **is** the base branch, stop before any commit or push. Show the branch, the convention (or that none was found), and ask for a branch name. Create that branch only after the user approves the name.

If the repo documents a branch pattern and the current branch does not match, stop. Show the current name and the expected pattern. Do not rename, commit, push, or open the PR until the user agrees on a fix. If the repo documents no branch pattern, do not invent one; say so and ask before committing.

If the repo requires a ticket or issue id and it appears in neither the branch name nor the chat, ask for it before committing.

### Step 2: Prepare changes

Review the changes and decide whether additional modifications are needed. Make only changes necessary to prepare the PR. Do not modify unrelated files. Do not refactor, restyle, or expand scope.

If edits are needed: present the proposed changes (files and what will change) and request approval before editing. After approval, make only the approved edits.

If the user rejects the edits, leave the files unchanged and continue to Step 3 with the current changes.

If no edits are needed, say so and continue to Step 3. Do not invent a change so there is something to approve.

### Step 3: Commit changes

Suggest a commit message that follows the repo's commit conventions. Show the files and the diff that will be included, and list any dirty files you will leave unstaged.

Refresh before the proposal:

```bash
git status
git diff
git diff --cached
git log --oneline -15
```

Ask for explicit approval before creating the commit. Wait even if the user already chose Create PR.

- Stage only the approved files. Do not use `git add -A` when unrelated changes are present.
- If you cannot tell which changes belong in the PR, ask. Preserve every unrelated change.
- Do not commit secrets (`.env`, credentials, keys). If the user still wants those files committed, warn and wait for a second explicit yes.
- Do not create an empty commit. If the worktree is clean and commits are already ahead of the base, say no new commit is needed and continue to Step 4.
- If there is nothing to commit and the branch is not ahead of the base, stop and say so.

After approval:

```bash
git add -- <approved paths>
git commit -m "$(cat <<'EOF'
<message>

EOF
)"
git status
```

Do not amend. Do not pass `--no-verify` or `--no-gpg-sign`. Do not update git config. Report failure if the commit or `git status` does not show the new commit. Never claim the commit succeeded without that check.

### Step 4: Push changes

Identify the remote and the branch to update. Show the exact push command, then ask for explicit approval before pushing.

- No upstream: `git push -u <remote> HEAD`
- Upstream already set: `git push`

Do not force-push. Do not push to the base branch unless the user explicitly approved that push. After the push, run `git status` and confirm the upstream is set. If the push fails, report the error and stop. Do not open a PR.

### Step 5: Create Pull Request

Generate the PR title and description from the actual diff and commits. Follow the PR template when one exists:

- Keep the template's headings and order.
- Remove HTML comments.
- Check a checklist item only when it is true for this change.
- Do not claim tests or verification that did not run in this session.

If no template exists, use this default and say that no template was found:

```markdown
## Summary

<why this change exists>

## Changes

<what a reviewer needs: behavior, approach, migrations, flags>

## Test plan

- [ ] <command or click-through, with the outcome if it was run>
- [ ] Not verified: <what was not checked>
```

Writing rules:

- Summary is why. Changes are the few details a reviewer needs (new tables, endpoints, flags, migration notes). No file-by-file inventory.
- Direct and concrete. Do not write "this PR", "comprehensive", "robust", "seamless", "leverage", "delve", or "it's worth noting". No emoji headings.
- Do not write "fully tested" or "all tests pass" unless those commands ran in this session.
- Always include `## Test plan`, even if the template lacks one. List the commands run with their outcome, click-through steps for user-visible changes, and what was **not** verified.
- Add **one** mermaid diagram inside the Changes section only when the diff is a cross-service flow, state machine, or schema relationship that the file list does not make obvious. Skip it for copy, config, dependency bumps, and single-function fixes.

Anti-example to avoid:

```markdown
## Summary

This PR comprehensively improves robustness by leveraging a seamless retry strategy.

## Changes

- Updated `worker.py`
- Updated tests
- Fully tested everything
```

Instead, state the reason in the Summary, name the approach and any migration in Changes, and put the exact command and its result under Test plan.

Present the final PR title, body, base branch, and head branch. Ask for explicit approval before creating the PR. Create it only after that approval:

```bash
gh pr create --base "<base>" --head "<head>" --title "<title>" --body "$(cat <<'EOF'
<body>
EOF
)"
```

Return the PR URL from the `gh` output. If `gh` fails, report the error and do not invent a URL.

## Local PR body only

Inspect the repository and the current changes. Identify the target base branch where possible. Review the changes to understand their purpose and impact. Generate a PR title and description. Follow the repository's PR template when one exists. Use the same writing rules and default template as Step 5.

Save this file at the repository root as `PR.md`:

```markdown
# <PR title>

<body>
```

If `PR.md` already exists, ask before overwriting it. On "no", stop without writing.

Rules for this workflow:

- Do not create commits.
- Do not push changes.
- Do not create a remote PR.
- Do not modify existing project files other than creating `PR.md`.
- Git commands stay read-only: status, diff, log, branch. No `add`, `commit`, `push`, `checkout`, `switch`, `reset`, `rebase`, `merge`, or `gh pr create`.

Checklist:

```
- [ ] Workflow selected: Local PR body only
- [ ] Changes inspected; base branch named or uncertainty stated
- [ ] Title and body follow the template, or the default when none exists
- [ ] Existing PR.md overwrite was approved, if the file was already there
- [ ] PR.md written; no commit, push, or remote PR
```

## Safety

- Never run a destructive or externally visible git operation without explicit approval of that operation.
- Never force-push, amend, or overwrite existing work without explicit approval of that specific action.
- Preserve unrelated user changes.
- State unexpected repository states plainly: detached HEAD, no remote, diverged upstream, merge conflicts, missing `gh` auth, secrets in the diff.
- Never claim an operation succeeded unless its result was verified (`git status` after commit and push; the `gh` URL after PR creation).
- Use whatever remote and auth `gh` already has for this repo. Do not set or name an account, org, or host.
