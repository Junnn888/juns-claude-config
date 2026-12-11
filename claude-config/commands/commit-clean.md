---
description: Find back-and-forth in the unpushed commits and, on the user's go, rebase them into a clean history with the same final code
argument-hint: "[base ref, when the repo has no remote]"
disable-model-invocation: true
allowed-tools: Bash(git log:*), Bash(git status:*), Bash(git show:*), Bash(git rev-list:*), Bash(git rev-parse:*), Bash(git remote:*)
---

Base: $ARGUMENTS

Tidy the commits that have not been pushed, so the history reads as the
decisions that stood and not the route to them. Only unpushed commits are
touched, because changing pushed ones would need a force push.

## Find

1. The range is `git rev-list HEAD --not --remotes`. If the repo has no remote
   and no base was given, ask for one and stop. If the range is empty, say so
   and stop.
2. If the range holds a merge commit, or `git status` shows changes to tracked
   files, say what has to happen first and stop.
3. Read each commit in the range, oldest first, with `git show`. Look for two
   kinds of back-and-forth only:
   - a commit that undoes an earlier one in the range: when together they
     change nothing, both are dropped; otherwise it folds into the earlier one;
   - a commit that reworks lines an earlier commit in the range wrote, in a
     different direction: it folds into the earlier one.
   Leave small follow-up fixes alone.

## Propose

Show the current commits, then the proposed list: each commit kept, dropped
or folded into another, with the message each resulting commit will carry in
the project's commit style. Say the final code will be checked to be
identical. If nothing qualifies, say so and stop. Then wait for the user's go;
change nothing before it.

## Rewrite, on the go

1. Note the current head hash.
2. Write the rebase todo to the session's scratchpad, oldest first: `pick`,
   `drop` or `fixup` per commit, and after each folded group whose message
   changes, `exec git commit --amend -m "<message>"`.
3. Run `GIT_SEQUENCE_EDITOR="cp <todo file>" git rebase -i <parent of the
   oldest commit in the range>`, or `--root` in place of the parent when the
   oldest commit has none. If it stops on a conflict, run `git rebase --abort`
   and report where it stopped.
4. Compare `git rev-parse <old head>^{tree}` with `git rev-parse HEAD^{tree}`.

Report the old and new commit lists, whether the trees match, and the
rollback: `git reset --hard <old head>`, which asks the user before it runs
and discards uncommitted changes. Never run the rollback unless the user asks.
Note that hashes quoted earlier in the session no longer exist on the branch.
