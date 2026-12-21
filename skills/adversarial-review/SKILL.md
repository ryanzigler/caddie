---
name: adversarial-review
description: Get a read-only challenge review from the other vendor's model, Claude for Codex work and Codex for Claude work, through T3 Code's delegate_task, or review another agent's worktree yourself.
disable-model-invocation: true
argument-hint: '[--worktree <path>] [--base <ref>] [--scope auto|working-tree|branch] [focus ...]'
---

In Codex, first read [the host adapter](../../references/codex.md).
In OpenCode, first read [the host adapter](../../references/opencode.md).

# Adversarial review

A challenge review that tries to break confidence in a change, run by a model from a
different vendor than the one that wrote it. The review itself lives in
[references/review-brief.md](references/review-brief.md); this file pins the target and
picks the reviewer.

Raw arguments: `$ARGUMENTS`

## 1. Pin the target

Parse the arguments. Flags come first; everything after them is the **focus** text.

- `--worktree <path>`: the checkout to review. Default to your working directory. Prefix
  every git command with `git -C <path>`.
- `--base <ref>`: the branch the work merges into. Default to the remote's default branch
  (`git symbolic-ref --short refs/remotes/origin/HEAD`), then `main`, then `master`.
- `--scope`:
  - `auto` (default): everything changed since the merge-base with the base: committed
    branch changes plus staged, unstaged, and untracked files.
  - `working-tree`: uncommitted changes against `HEAD` only, untracked files included.
  - `branch`: committed changes from the merge-base to `HEAD` only.

Confirm the path is a git checkout, then record its absolute toplevel, branch, `HEAD` SHA,
base ref, merge-base SHA, and `git status --short --untracked-files=all`. If the scope is
empty, report that with these facts and stop. If the checkout is on the base branch itself,
say so, since `auto` then reduces to the working tree.

## 2. Pick the reviewer

The reviewer is always the vendor that did not write the change.

**`--worktree` names a checkout other than your own.** You are reviewing another agent's
work, typically Claude Code opened on a Codex worktree. Follow the brief yourself, then
close with a fenced block the user can paste into the author's thread: address it to the
author agent, name the reviewed `HEAD` SHA, list each finding compactly, and ask the
author to verify each against the code, fix what holds, and push back on what does not.

**Otherwise you are reviewing your own work**, and a different vendor reviews it:

1. Load T3 Code's `orchestrator_capabilities` and `delegate_task` tools, through tool
   search if they are deferred. When they are unavailable, go to step 4.
2. Call `orchestrator_capabilities`. Choose a provider whose `driverKind` differs from
   yours (`codex` when you are Claude, `claudeAgent` when you are Codex) and whose
   `canRunCrossProviderChildTask` is true. Choose its newest deep-tier model (Opus for
   Claude, Sol for Codex) and set its reasoning-effort option to `high`. When no such
   provider is available, say which one is missing and stop.
3. Call `delegate_task` with `role: "review"`, `isolation: "shared"` so the reviewer sees
   your uncommitted edits, and a `task` that carries everything, since the child gets no
   history: the full text of [the brief](references/review-brief.md), the pinned facts
   from step 1, the focus text, and the change's intent in two or three sentences. Follow
   the `next` instruction it returns to collect the result. When it arrives, present the
   report as the reviewer wrote it.
4. Without T3 Code, hand the review to the user:
   - In Claude Code, tell them to run
     `/codex:adversarial-review --wait --base <base> <focus>`. Only a human can invoke it.
   - In Codex, tell them to open Claude Code in `<toplevel>` and run
     `/caddie:adversarial-review --worktree <toplevel> --base <base> <focus>`.

   Then stop: a review by the model that wrote the change is not adversarial.

## 3. After the report

The review is the deliverable. Act on its findings only when the user asks, and then
follow [address-review](../address-review/SKILL.md): verify each finding against the code,
fix what holds, and push back on what does not.
