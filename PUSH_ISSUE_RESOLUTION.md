# GitHub Push Protection Resolution

## What happened

GitHub rejected a push to `main` with `GH013` because secret scanning found a
Google Cloud API key in commit `c33e7e6`, in
`Day-12-SDK-LLM-Models-calling.ipynb`. The notebook was subsequently edited to
remove or replace the key, but the original commit was still part of the
unpushed history. A later commit that fixes a file does not erase the earlier
version of that file from Git history, so GitHub continued to block the push.

The key must be treated as compromised. Revoke it in Google Cloud/AI Studio
and use a replacement loaded from an environment variable or another secret
store. Do not put keys in notebook source or outputs, and do not use GitHub's
secret-scanning bypass as a substitute for removing the secret.

## Files involved

- `Day-12-SDK-LLM-Models-calling.ipynb` — contained the flagged key; its
  key-bearing version was removed from the unpushed commit and the notebook
  was restored to the safe prior repository version.
- `databases/mySQL_LLM/README.md`
- `databases/mySQL_LLM/app.py`
- `databases/mySQL_LLM/frontend.html`
- `databases/mySQL_LLM/test.ipynb`

  These four SQL/LLM project files were introduced or updated by commits that
  were part of the same rejected push. They were kept when the history was
  rewritten and were successfully pushed afterward.
- `Day-12-SDK-LLM-Models-calling.before-restore.ipynb` — temporary local
  backup created during troubleshooting. It was untracked and removed; do not
  add it because it could contain the old key.

## Resolution performed

1. Checked the working tree and confirmed the SQL/LLM files were tracked and
   included in commits ahead of `origin/main`, rather than ignored.
2. Stashed the pending notebook rollback so it would not be lost during the
   history rewrite.
3. Started an interactive rebase of the unpublished commits and stopped at
   `c33e7e6`.
4. Replaced the notebook in that commit with the version from its parent, then
   amended the commit. This removed the exposed value from the version
   introduced by that commit while keeping its other project files.
5. Skipped the now-empty later key-removal commit and replayed the remaining
   commits. The SQL/LLM project changes remained in the resulting history.
6. Reapplied and committed the notebook rollback, verified the updated local
   branch, and pushed it. GitHub accepted the push.
7. Removed the temporary untracked backup. The push left `main` synced with
   `origin/main`.

The notebook had a separate local modification after the push. Check
`git status` before making further changes; the documentation task does not
include or overwrite that notebook edit.

## Git commands used

Commands were run from the `FDE-Pyton-practice` repository root. Replace the
example paths if running them elsewhere.

### Inspect status, tracking, and outgoing commits

```powershell
git status --short --branch
git check-ignore -v -- "databases/mySQL_LLM/test.ipynb" "databases/mySQL_LLM/README.md" "databases/mySQL_LLM/app.py" "databases/mySQL_LLM/frontend.html"
git ls-files --error-unmatch -- "databases/mySQL_LLM/test.ipynb" "databases/mySQL_LLM/README.md" "databases/mySQL_LLM/app.py" "databases/mySQL_LLM/frontend.html"
git log --oneline --decorate origin/main..HEAD
git log --reverse --format="%h %ad %s" --date=local origin/main..HEAD
git diff --name-status origin/main..HEAD -- "databases/mySQL_LLM/test.ipynb" "databases/mySQL_LLM/README.md" "databases/mySQL_LLM/app.py" "databases/mySQL_LLM/frontend.html"
git show --format="%h %s" --stat --oneline c33e7e6
git diff-tree --no-commit-id --name-status -r c33e7e6
git diff --cached --stat
```

`git check-ignore` printed no ignored paths; `git ls-files` confirmed the four
project files were tracked. The outgoing commit listing showed why the files
were not visible on GitHub yet: the entire push had been rejected.

### Rewrite the unpublished history

```powershell
git stash push -m "preserve notebook rollback while cleaning blocked commits" -- "Day-12-SDK-LLM-Models-calling.ipynb"
git rebase -i origin/main
```

In the interactive rebase todo list, change `pick` to `edit` for `c33e7e6`,
then save and close the editor. When the rebase stops at that commit:

```powershell
git restore --source=HEAD^ --staged --worktree -- "Day-12-SDK-LLM-Models-calling.ipynb"
git diff --cached --quiet HEAD^ -- "Day-12-SDK-LLM-Models-calling.ipynb"
git status --short
git commit --amend --no-edit
git rebase --continue
git stash list --format="%gd %s" -3
```

`git diff --cached --quiet` returns exit code 1 when the staged notebook
differs from its parent, which is expected here: the amended commit needs to
record that replacement.

The later key-removal commit became empty because its change was already
included in the amended history. Git reported that it could not apply the
empty commit; skip only that redundant commit, then continue:

```powershell
git rebase --skip
```

Reapply the saved notebook change and commit it if it is still needed:

```powershell
git stash pop "stash@{0}"
git add -- "Day-12-SDK-LLM-Models-calling.ipynb"
git commit -m "Restore SDK LLM notebook to safe prior version"
```

Finally, check the outgoing changes and push:

```powershell
git status --short --branch
git log --oneline origin/main..HEAD
git diff --name-status origin/main..HEAD -- "databases/mySQL_LLM/test.ipynb" "databases/mySQL_LLM/README.md" "databases/mySQL_LLM/app.py" "databases/mySQL_LLM/frontend.html"
git push
```

The temporary backup was removed with this PowerShell command (not a Git
command):

```powershell
Remove-Item -LiteralPath "Day-12-SDK-LLM-Models-calling.before-restore.ipynb"
```

## Important notes

- Rewriting commits with rebase changes their IDs. This was appropriate because
  the rejected commits had not been accepted by the remote.
- Do not use `git push --force` as a fix for secret scanning. It does not
  remove a secret from a commit and can overwrite other people's remote work.
- If a similar secret was already pushed to a remote, follow the repository's
  history-cleanup process as well as revoking the credential.
