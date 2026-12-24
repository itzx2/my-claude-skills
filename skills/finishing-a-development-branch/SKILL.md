---
name: finishing-a-development-branch
description: Decide how finished work gets integrated — merge locally, open a PR, or leave the branch — then execute that choice and clean up the workspace. Use once implementation is done and the suite is green, after /code-review.
---

# Finishing a Development Branch

The end of the implementation chain: `/implement` commits to the branch, `/code-review` judges what it committed, and this decides where the branch goes. Verify **green**, read the environment, put the choice to the user, execute it, clean up what this convention created.

## 1. Verify green

Run the project's full suite (`npm test` / `cargo test` / `pytest` / `go test ./...`) against the tree you are about to integrate. An earlier green run only proves the tree it ran on, and the menu in step 4 is a question about *this* one.

Red — report the failures and stop. The integration menu comes after a green suite.

## 2. Read the environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
WORKTREE_PATH=$(git rev-parse --show-toplevel)
printf 'GIT_DIR=%s\nGIT_COMMON=%s\nWORKTREE_PATH=%s\n' "$GIT_DIR" "$GIT_COMMON" "$WORKTREE_PATH"
```

Keep the printed `WORKTREE_PATH`: step 5 changes directory before step 6 needs it, and shell variables do not outlive the call.

In a worktree, also list what exists nowhere else:

```bash
git status --porcelain -uall --ignored=matching
```

Every line is work **never committed**: no branch holds it and git history cannot bring it back. Lines starting `!!` are ignored by git, and `git worktree remove` deletes those without refusing. Set aside the `!!` lines the project can rebuild — installed dependencies, build output, caches. Everything else counts, a `.env`, a local database and your notes included; when unsure, it counts.

The tests and the integration can go ahead, but while anything counts, the worktree stays until the user has decided about it (step 6).

| State | Menu | Cleanup |
| --- | --- | --- |
| `GIT_DIR` == `GIT_COMMON` (normal repo) | three options | nothing to clean |
| `GIT_DIR` != `GIT_COMMON`, named branch | three options | by provenance (step 6) |
| `GIT_DIR` != `GIT_COMMON`, detached HEAD | two options, no merge | externally managed — leave in place |

## 3. Fix the base

The **base** is whatever this work forked from — usually named in the plan, the conversation, or the branch's upstream. Confirm it before any merge; a merge into the wrong base is expensive to undo. When it is not already known, ask: "This branch split from `<best guess>` — is that right?"

## 4. Put the choice to the user

Integration is the user's decision. Present the menu and wait for an answer.

**Normal repo, or a named-branch worktree:**

```
Implementation complete. What would you like to do?

1. Merge back to <base> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)

Which option?
```

**Detached HEAD:**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)

Which option?
```

Present the menu as written. Throwing the work away is a separate path, reached only when the user asks for it in so many words — see *Discarding* below.

## 5. Execute the choice

### Option 1 — merge locally

Merge first and verify the result before removing anything:

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
git checkout <base>
git pull
git merge <feature-branch>
<test command>
```

A red merged result stops everything: leave the worktree and the branch in place and investigate. Nothing has been pushed, so the merge is local and recoverable.

Green merged result — clean up the workspace (step 6), then drop the branch:

```bash
git branch -d <feature-branch>
```

### Option 2 — push and open a PR

```bash
git push -u origin <feature-branch>
# from a detached HEAD, name the branch on the remote:
# git push origin HEAD:refs/heads/<new-branch>
```

Open the pull request against the base with the forge's own tooling — its CLI, or the creation URL most forges print on push — following the repo's PR template and conventions where it has them. Report the URL.

Keep the worktree: PR feedback gets fixed in it, and it stays until the work lands.

A rejected push means the remote moved while you worked. Investigate what landed; force-pushing is the user's explicit call, never yours.

### Option 3 — keep as-is

Report: "Keeping branch `<name>`. Worktree preserved at `<path>`."

## 6. Clean up the workspace

Runs for option 1 and for a confirmed discard. Options 2 and 3 preserve the worktree. Both callers have already moved to the main repo root — removal has to run from outside the worktree — and use the values captured in step 2.

**`GIT_DIR` == `GIT_COMMON`** — a normal repo, nothing to clean. Done.

**`WORKTREE_PATH` under `.worktrees/`, `worktrees/`, or the worktree directory your instructions name** — the `using-git-worktrees` convention created this, so cleanup belongs here. Look again for never-committed files first, with the path step 2 printed:

```bash
git -C "<WORKTREE_PATH>" status --porcelain -uall --ignored=matching
```

Nothing that counts — remove it:

```bash
git worktree remove "<WORKTREE_PATH>"
git worktree prune   # self-healing: clears stale registrations
```

Anything that counts, or removal refused with `contains modified or untracked files` — stop cleanup, leave the worktree, its files and its branch as they are, and ask:

```
I stopped before removing the worktree at <path>: these files were never
committed and exist nowhere else.

<file list>

1. Commit them to <branch>, then remove the worktree
2. Move them into <main repo root>, then remove the worktree
3. Delete them permanently, then remove the worktree
4. Leave the worktree as it is

Which?
```

Offer option 1 only where the commit will survive: leave it out when discarding, because the branch is deleted next, and for ignored files, which are often secrets. For option 2, a file that already exists at the destination keeps its place; give the moved one another name.

Only an answer about these files settles it; "clean up" or "remove the worktree" was said before the user saw the list. `--force`, `rm`, `git clean`, `git checkout`, `git restore` and `git stash` all delete the files or hide them, so each waits on option 3. No answer means option 4: finish the rest, and end with the file list and the question.

Carry out the choice, then carry on. A commit made for option 1 lands after the merge in step 5, so merge the branch again before dropping it.

**Any other path** — the host environment owns this workspace, so leave it where it is. Where the harness offers a workspace-exit tool (`ExitWorktree` and the like), use that instead.

## Discarding

Reached only when the user asks to throw the work away. Confirm first:

```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

The typed word `discard` is what authorises deletion. On anything else, treat the request as still open and ask what they meant. Once it arrives:

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

Clean up the workspace (step 6), then `git branch -D <feature-branch>`. The list above names commits, so never-committed files still go through step 6's question, with option 1 left out; while the worktree stays, so does the branch.

## Done when

- [ ] The full suite ran on the tree being integrated, and was green.
- [ ] The base is confirmed.
- [ ] The user picked from the menu, and that choice is executed.
- [ ] Cleanup matches the choice: worktree removed for option 1, preserved for options 2 and 3 and while never-committed files await an answer.
- [ ] Any URL or branch state the user needs is reported back.
