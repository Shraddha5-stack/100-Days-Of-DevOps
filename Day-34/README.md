# Day 34: Git Hook

## Task Overview

The Nautilus application development team wanted to automate release tagging whenever changes were pushed to the `master` branch of their Git repository.

The task was to configure a **post-update Git hook** in the bare repository `/opt/media.git`.

## Objectives

- Merge the `feature` branch into the `master` branch.
- Create a `post-update` hook in the Git repository.
- Configure the hook to create a release tag whenever changes are pushed to the `master` branch.
- Use the release tag naming convention: `release-YYYY-MM-DD`.
- Test the hook and create the release tag for the current date.
- Push the changes to the remote repository.

## Git Hook Used: post-update

A `post-update` hook is a server-side Git hook that runs after references have been updated in a repository.

It can be used to automate tasks such as release tagging after updates to a branch.

## Release Tag Format

```text
release-YYYY-MM-DD
```

Example:

```text
release-2026-12-05
```

## Repository Details

| Detail | Value |
|---|---|
| Repository | `/opt/media.git` |
| Working Directory | `/usr/src/kodekloudrepos` |
| User | `natasha` |
| Target Branch | `master` |
| Feature Branch | `feature` |
| Hook | `post-update` |

## Key Learnings

- Understanding Git hooks and their purpose.
- Learning about server-side Git hooks.
- Understanding how the `post-update` hook works.
- Automating release tag creation.
- Working with bare Git repositories.
- Testing hooks and pushing changes.

## Screenshots

### Task Screenshot

![Day 34 Task](Picture/Screenshots/Day-34-Task.png)

### Solution Screenshot

![Day 34 Solution](Picture/Screenshots/Day-34-Solution.png)

## Conclusion

Successfully completed Day 34 of the 100 Days of DevOps challenge by configuring and testing a Git `post-update` hook to automate release tagging.

**One task at a time, one step closer to becoming a DevOps Engineer!** 🚀


