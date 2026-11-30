# Day 30: Reset Git Repository

## Task Description
Reset the Git repository history to retain only the following two commits:
- initial commit
- add data.txt file

Pushed the updated commit history to the remote repository.

## Commands Used
```bash
git log --oneline
git reset --hard <commit-hash>
git status
git push origin <branch-name> --force
```

## Screenshots
1. Git commit history
2. Git push success

## Learning Outcome
Learned how to reset Git commit history using `git reset --hard` and update remote repository history using `git push --force`.


