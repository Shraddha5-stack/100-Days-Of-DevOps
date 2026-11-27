# Day 27: Revert the Latest Git Commit

## Task Overview
Today's challenge was to revert the latest commit in an existing Git repository while preserving the previous commit history.

## Objectives
- Navigate to the existing Git repository.
- Inspect the Git commit history.
- Identify the latest commit and the previous `initial commit`.
- Revert the latest commit.
- Set the new commit message to `revert media`.
- Verify the updated commit history.

## Commands Used

```bash
# Check repository status
git status

# View commit history
git log --oneline -5

# Revert the latest commit
git revert HEAD --no-edit

# Set the required commit message
git commit --amend -m "revert media"

# Verify commit history
git log --oneline -5

# Check repository status
git status
```

## Key Learnings
- Understanding `git revert`.
- Reverting the latest commit safely.
- Preserving Git commit history.
- Understanding the difference between `git revert` and `git reset`.
- Verifying commit messages and repository status.

## Screenshots

### Screenshot 1
![Git Revert](Picture/Screenshots/Screenshot%20From%202026-11-27%2013-05-46.png)

### Screenshot 2
![Git Verification](Picture/Screenshots/Screenshot%20From%202026-11-27%2013-16-15.png)

**Day 27 Completed!** 🚀

