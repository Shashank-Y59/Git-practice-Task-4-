# Git Command Practice

This repository provides a simple place to practice Git commands and common version-control workflows.

## Initial Setup

Configure Git with your name and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
```

## Create or Clone a Repository

Create a new local repository:

```bash
git init
```

Clone an existing repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

## Check Repository Status

```bash
git status
git log --oneline --graph --decorate --all
git diff
git diff --staged
```

## Add and Commit Changes

```bash
git add <filename>
git add .
git commit -m "Add a clear description of the change"
```

Review staged changes before committing:

```bash
git diff --staged
```

## Branching

```bash
git branch
git branch <branch-name>
git switch <branch-name>
git switch -c <branch-name>
git branch -d <branch-name>
```

## Merge Branches

Switch to the branch that should receive the changes, then merge:

```bash
git switch main
git merge <branch-name>
```

If Git reports a merge conflict:

1. Open the conflicting files and resolve the conflict markers.
2. Add the resolved files.
3. Finish the merge by creating the merge commit.

```bash
git add <resolved-file>
git commit
```

## Work with a Remote Repository

```bash
git remote -v
git remote add origin <repository-url>
git push -u origin main
git pull origin main
git fetch origin
git push origin <branch-name>
```

## Undo Changes

Unstage a file while keeping its changes:

```bash
git restore --staged <filename>
```

Discard changes in a working-tree file:

```bash
git restore <filename>
```

Revert a commit by creating a new commit:

```bash
git revert <commit-id>
```

Temporarily move uncommitted changes aside:

```bash
git stash
git stash list
git stash pop
git stash drop
```

> Warning: Rewriting history with `git reset --hard` or `git rebase` can delete or replace commits. Use them carefully and avoid rewriting shared branch history.

## Useful Commands

```bash
git show <commit-id>
git blame <filename>
git reflog
git clean -n
```

`git clean -n` previews untracked files that would be removed. Add `-f` only when you are sure they can be deleted.

## Recommended Practice Workflow

1. Create a new branch for each task.

   ```bash
   git switch -c feature/my-task
   ```

2. Make a small change and check it.

   ```bash
   git status
   git diff
   ```

3. Stage and commit the change.

   ```bash
   git add .
   git commit -m "Implement my task"
   ```

4. Push the branch and open a pull request.

   ```bash
   git push -u origin feature/my-task
   ```

5. After review and approval, merge the pull request.
6. Update the local main branch and delete the completed branch.

   ```bash
   git switch main
   git pull origin main
   git branch -d feature/my-task
   ```

## Best Practices

- Commit small, focused changes.
- Write clear commit messages.
- Pull or rebase regularly to keep your branch current.
- Never commit passwords, API keys, or other secrets.
- Review `git diff` and `git diff --staged` before committing.
- Do not force-push to shared branches.