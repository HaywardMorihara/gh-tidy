# Github CLI Extension: Tidy

[Github CLI Extension](https://docs.github.com/en/github-cli/github-cli/creating-github-cli-extensions) for tidying your Git workspace!

![gh tidy demo](./gh-tidy-demo.gif)

`gh tidy` does several things:
* Checks out master/main and pulls the latest from remote origin
* Runs 'git gc' to clean up unnecessary files & optimize your local repo
* Checks your local branches for ones that show as merged to master, and asks for your permission to delete them
* Checks your local branches for ones that have their corresponding pull requests merged, and asks for your permission to delete them
* Offers to remove landed worktrees and their branches.
* If flagged, rebases all your local branches to the latest master

## Installation
```sh
gh extension install HaywardMorihara/gh-tidy
```

## Updating
```sh
gh extension upgrade HaywardMorihara/gh-tidy
```

## Usage
Simply run
```sh
gh tidy
```
and it will checkout master/main, pull the latest, and clean up branches for you (with your permission, of course).

If your repo doesn't _have_ a master/main branch, you can specify your trunk branch with the `--trunk <branchname>` parameter

### Worktree cleanup

`gh tidy` offers to remove a worktree if its branch tip is in trunk or matches
the head of a merged pull request. It lists any uncommitted changes and asks
whether to discard them without a backup. Branch deletion has a separate prompt.
Trunk and branches in retained worktrees stay protected.

Cleanup skips detached worktrees and unverified tips. A missing locked worktree
requires interactive confirmation. Removing a worktree deletes ignored files such
as `.env`, even in automatic mode.

### Non-interactive use

Use `gh tidy --auto-delete-merged` or set `GH_TIDY_AUTO_DELETE_MERGED=true` for
unattended cleanup. Otherwise, prompts are skipped when stdin has no terminal.

Automatic cleanup saves staged, unstaged, and untracked files before removing a
dirty worktree. If the backup fails, the worktree stays. Backups exclude ignored
files and persist until you delete them. Use the ref printed during cleanup.

```sh
git for-each-ref --format='%(refname)' refs/gh-tidy/leftovers
git stash apply --index <ref>   # Restore files and staging in a clean worktree
git update-ref -d <ref>         # Delete the backup
```

## Troubleshooting
If you get an error such as:
```sh
failed to run extension: fork/exec <USER_PATH>/.local/share/gh/extensions/gh-tidy/gh-tidy: permission denied
```
then try:
```sh
gh extension upgrade HaywardMorihara/gh-tidy
```

This was the result of file permissions being ignored by Git. I fixed this in the repo with:
```sh
git config core.fileMode true
```
See [here](https://stackoverflow.com/questions/1580596/how-do-i-make-git-ignore-file-mode-chmod-changes) for more details.
