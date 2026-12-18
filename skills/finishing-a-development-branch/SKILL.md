---
name: finishing-a-development-branch
description: Commit and integrate a finished change according to its branch, opening a PR from a feature branch or committing on the default branch. Use whenever a coding task is done, after a plan is verified, or when asked to finish a branch, commit, open its PR, merge it, or leave the work ready for handoff.
---

# Finishing a development branch

Read the user's requested outcome, current git status, branch or detached HEAD,
upstream, and worktree list. Establish the intended target from the PR, plan, or repo
configuration; resolve ambiguity before merging into a guessed branch.
Apply [verification-before-completion](../verification-before-completion/SKILL.md)
to the current changes. Report failures and unverified requirements honestly; a draft
PR may describe incomplete work, but it must not present it as ready to merge.

Finishing a coding task authorizes the integration its branch calls for. Do not ask
the user to choose again merely because implementation has finished. An explicit
instruction from the user, such as leaving the changes uncommitted or merging them,
overrides the defaults below.

- **Feature branch:** commit, push, and open a PR. Inspect the existing branch and PR
  state first; when the branch already has an open PR, push to it rather than opening
  another. Commit only the intended files, push to the branch's upstream (setting it on
  the first push), follow the repo's PR template, and verify the returned PR's head and
  base. When verification failed or requirements remain unmet, open the PR as a draft
  and say what is missing. Report the PR URL and checks. With no remote configured,
  commit and report that nothing could be pushed.
- **Default branch** (`main`, or whatever the repo's default is): commit, then ask
  whether to push. Do not push or open a PR without that answer.
- **Detached HEAD:** create a named branch at HEAD and treat it as a feature branch.
  Preserve host workspace ownership.
- **Merge requested:** merging is never a default. When asked, verify the exact source
  and target, preserve unrelated work, use the repo's supported merge workflow, and
  validate the integrated result. A rejected push or merge is a reason to inspect the
  new state, not to force it.

Finishing never includes cleanup: removing the worktree, deleting the local or remote
branch, or dropping stashes. Keep the worktree and branch for PR iteration. Do cleanup
only when the user asks for it, and only with verified provenance; a directory named
`worktrees` does not establish who owns it. Preserve host-managed workspaces by
default. Before removing anything, inspect modified and untracked files and establish
where the work is retained. A refused removal is a blocker to cleanup, not permission
to retry with force. Never discard work as a side effect of reporting the task
complete.
