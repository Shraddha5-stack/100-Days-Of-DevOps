# Day 28: Git Cherry-Pick

## 📌 Task Overview

Today's KodeKloud challenge focused on using Git Cherry-Pick to merge a specific commit from one branch into another without merging the entire branch.

## 🎯 Objectives

- Work with `master` and `feature` branches.
- Identify a specific commit from the feature branch.
- Find the commit with the message `Update info.txt`.
- Apply that commit to the master branch using Git Cherry-Pick.
- Push the updated master branch to the remote repository.

## 🛠️ Commands Used

### 1. Navigate to the repository

```bash
cd /usr/src/kodekloudrepos/apps
```

### 2. Check branches

```bash
git branch
```

### 3. Check feature branch commit history

```bash
git log feature --oneline
```

### 4. Switch to master

```bash
git checkout master
```

### 5. Cherry-pick the required commit

```bash
git cherry-pick <commit-hash>
```

### 6. Verify commit history

```bash
git log --oneline
```

### 7. Push changes

```bash
git push origin master
```

## 📚 Key Learnings

- Understanding Git Cherry-Pick.
- Applying a specific commit from another branch.
- Difference between Git Merge and Git Cherry-Pick.
- Maintaining a clean Git history.
- Pushing changes to a remote repository.

## 📸 Screenshots

### Task Screenshot

![Day 28 Task](Picture/Screenshots/Day-28-Task.png)

### Solution Screenshot

![Day 28 Solution](Picture/Screenshots/Day-28-Solution.png)

---

**Day 28 Completed!** 🚀

Learning by doing, improving every day, and building my DevOps skills one task at a time.

