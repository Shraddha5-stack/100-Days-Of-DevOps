# Day 32: Git Rebase

## Task Description
The task was to rebase the `feature` branch with the `master` branch without losing any existing changes and without creating an additional merge commit.

## Solution
Successfully rebased the feature branch onto the master branch and pushed the updated branch to the remote repository.

## Commands Used

```bash
cd /usr/src/kodekloudrepos/ecommerce
git branch
git status
git checkout feature
git rebase master
git push origin feature --force-with-lease
```

## Key Learnings
- Understanding Git rebase.
- Difference between Git merge and rebase.
- Updating feature branches with master.
- Maintaining a clean commit history.
- Pushing rebased changes to a remote repository.

## Screenshots
- 01-git-rebase-task.png
- 02-git-rebase-solution.png


