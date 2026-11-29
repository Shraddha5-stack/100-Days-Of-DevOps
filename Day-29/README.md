# Day 29 – Git Pull Request (PR) Workflow

## 📌 Task Overview

As part of the 100 Days of DevOps challenge on KodeKloud, I practiced the Git Pull Request (PR) workflow using Gitea.

The objective was to merge Max's story branch into the `master` branch through a Pull Request instead of pushing changes directly to `master`.

## 🎯 Objectives

- Connect to the storage server using SSH.
- Inspect the existing Git repository.
- Review branches, commits, and author information.
- Create a Pull Request in Gitea.
- Add Tom as a reviewer.
- Review and approve the Pull Request using Tom's account.
- Merge the approved Pull Request into `master`.

## 🛠️ Environment Details

- Platform: KodeKloud
- Git Hosting: Gitea
- Server: Storage Server (`ststor01`)
- Repository: `story-blog`
- Source Branch: `story/fox-and-grapes`
- Target Branch: `master`
- PR Title: `Added fox-and-grapes story`
- Reviewer: Tom

## 💻 Steps Performed

### 1. Connect to Storage Server

```bash
ssh max@ststor01
```

### 2. Navigate to Repository

```bash
cd ~/story-blog
```

### 3. Inspect Repository Files

```bash
ls -la
```

### 4. Check Git Status

```bash
git status
```

### 5. Review Commit History

```bash
git log --oneline
```

### 6. Create Pull Request

Opened the Gitea UI and created a Pull Request with:

- Title: `Added fox-and-grapes story`
- Source branch: `story/fox-and-grapes`
- Target branch: `master`

### 7. Add Reviewer

Added Tom as a reviewer to the newly created Pull Request.

### 8. Review and Merge

Logged in to Gitea using Tom's account, reviewed and approved the Pull Request, and merged it into `master`.

## 📸 Screenshots

### Task Instructions – Part 1
![Day 29 Task 1](Picture/Screenshots/Day-29-Task-1.png)

### Task Instructions – Part 2
![Day 29 Task 2](Picture/Screenshots/Day-29-Task-2.png)

### Terminal Solution
![Day 29 Solution](Picture/Screenshots/Day-29-Solution.png)

## 📚 Key Learnings

- Understanding the Git Pull Request workflow.
- Creating Pull Requests through Gitea.
- Adding reviewers to Pull Requests.
- Reviewing and approving code changes.
- Merging approved changes into the master branch.
- Understanding why direct pushes to the master branch should be restricted.

## ✅ Conclusion

Successfully practiced the Pull Request workflow using Git and Gitea on KodeKloud.

**Learning by doing, one day at a time! 🚀**

#100DaysOfDevOps #KodeKloud #Git #GitHub #Gitea #PullRequest #DevOps #LearningInPublic

