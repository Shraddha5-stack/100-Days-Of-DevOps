# Day 33 – Resolve Git Merge Conflicts

## 📌 Task Overview

As part of the 100 Days of DevOps challenge on KodeKloud Engineer, I practiced resolving Git merge conflicts.

A merge conflict occurs when Git cannot automatically combine changes from different branches, usually because the same part of a file has been modified.

## 🎯 Learning Objectives

- Understand why Git merge conflicts occur.
- Identify files with merge conflicts.
- Inspect conflicting changes.
- Resolve conflicts manually.
- Stage the resolved files.
- Complete the merge process.

## 🛠️ Tools Used

- Git
- Linux Terminal
- KodeKloud Engineer
- Git

## 💻 Useful Git Commands

### 1. Check Current Branch

```bash
git branch
```

### 2. Check Repository Status

```bash
git status
```

### 3. Merge Another Branch

```bash
git merge <branch-name>
```

### 4. Open the Conflicted File

```bash
nano <filename>
```

Git uses conflict markers to identify competing changes:

```text
<<<<<<< HEAD
Current branch changes
=======
Incoming branch changes
>>>>>>> branch-name
```

### 5. Resolve the Conflict

- Review both versions of the content.
- Decide which changes to keep.
- Edit the file manually.
- Remove all Git conflict markers.
- Save the resolved file.

### 6. Stage the Resolved File

```bash
git add <filename>
```

### 7. Complete the Merge

```bash
git commit -m "Resolve merge conflicts"
```

### 8. Verify the Result

```bash
git status
git log --oneline
```

## 📸 Screenshots

### Task Screenshot

![Day 33 Task](Picture/Screenshots/Day-33-Task.png)

### Solution Screenshot

![Day 33 Solution](Picture/Screenshots/Day-33-Solution.png)

## 📚 Key Learnings

- Understanding Git merge conflicts.
- Identifying conflicting changes.
- Resolving conflicts manually.
- Understanding Git conflict markers.
- Staging and committing resolved files.
- Maintaining a clean Git working directory.

## ✅ Conclusion

Successfully practiced resolving Git merge conflicts as part of the KodeKloud Engineer 100 Days of DevOps challenge.

Hands-on practice helps strengthen my understanding of Git and real-world DevOps workflows.

**Learning consistently, improving daily, and moving closer to my DevOps goals! 🚀**

#KodeKloud #100DaysOfDevOps #Git #GitMerge #MergeConflicts #DevOps #LearningInPublic

