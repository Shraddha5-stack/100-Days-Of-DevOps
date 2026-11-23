# Day 25 – Git Branching, Merging and Pushing

## Objective
The Nautilus application development team requested changes to the ecommerce Git repository. The task was to create a new branch, add an HTML file, commit the changes, merge the branch into master, and push both branches to the remote repository.

## Environment
- **Server:** Storage Server (Stratos DC)
- **Repository:** `/usr/src/kodekloudrepos/ecommerce`
- **Remote repository:** `origin`
- **Source branch:** `master`
- **New branch:** `nautilus`
- **File:** `/tmp/index.html`

## Tasks Performed

1. Created a new branch named `nautilus` from `master`.
2. Switched to the `nautilus` branch.
3. Copied `/tmp/index.html` into the ecommerce repository.
4. Added the file to Git staging.
5. Committed the file in the `nautilus` branch.
6. Switched back to `master`.
7. Merged `nautilus` into `master`.
8. Pushed both `master` and `nautilus` branches to `origin`.

## Git Commands Used

```bash
# Create a new branch from master
git branch nautilus master

# Switch to the new branch
git checkout nautilus

# Copy the HTML file into the repository
cp /tmp/index.html .

# Stage the file
git add index.html

# Commit the changes
git commit -m "Add index.html"

# Switch to master
git checkout master

# Merge the new branch into master
git merge nautilus

# Push master to origin
git push origin master

# Push nautilus to origin
git push origin nautilus
```

## Screenshots

### Task Screenshot
![Day 25 Task](Screenshots/task.png)

### Solution Screenshot
![Day 25 Solution](Screenshots/solution.png)

## Key Learnings

- How to create a new Git branch from an existing branch.
- How to switch between branches.
- How to stage and commit files.
- How to merge feature branches into master.
- How to push local branches to a remote repository.

## Outcome

The `nautilus` branch was created from `master`, the `index.html` file was committed, and the changes were merged into `master`. Both branches were pushed to the remote repository.
