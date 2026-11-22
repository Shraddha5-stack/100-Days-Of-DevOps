# Day 24 – Create a New Git Branch

## 📌 Task Description

In this task, I worked on the Storage Server in the Stratos Datacenter.

The objective was to create a new Git branch named `xfusioncorp_games` from the existing `master` branch in the repository located at:

`/usr/src/kodekloudrepos/games`

**Requirement:** Create the new branch without modifying any application code.

## 🛠️ Steps Performed

### 1. Connect to the Storage Server

```bash
ssh natasha@ststor01
```

### 2. Navigate to the Git Repository

```bash
cd /usr/src/kodekloudrepos/games
```

### 3. Check Existing Branches

```bash
git -c safe.directory=/usr/src/kodekloudrepos/games branch
```

Initially, the repository contained these branches:

- `kodekloud_games`
- `master`

### 4. Create a New Branch from Master

```bash
sudo git -C /usr/src/kodekloudrepos/games branch xfusioncorp_games master
```

The command successfully created the new branch.

### 5. Verify Branch Creation

```bash
sudo git -C /usr/src/kodekloudrepos/games branch
```

**Output:**

```text
* kodekloud_games
  master
  xfusioncorp_games
```

The new branch `xfusioncorp_games` was successfully created.

### 6. Verify Commit Hash

```bash
sudo git -C /usr/src/kodekloudrepos/games rev-parse master
```

Output:

```text
9e45c3ad4938625f3c24006c05a3e0dba93c8c1b
```

To confirm that both branches point to the same commit, run:

```bash
sudo git -C /usr/src/kodekloudrepos/games rev-parse xfusioncorp_games
```

Both commands should return the same commit hash.

## 📸 Screenshots

### Task Screenshot
![Task Screenshot](Screenshots/task.png)

### Solution Screenshot
![Solution Screenshot](Screenshots/solution.png)

## 📚 Key Concepts Learned

| Git Command | Purpose |
|---|---|
| `git branch` | Lists existing branches |
| `git branch <new-branch> <source-branch>` | Creates a new branch from an existing branch |
| `git rev-parse` | Displays the commit hash of a branch |
| `sudo` | Executes a command with elevated privileges |
| `git -C <path>` | Runs Git commands in a specified repository |

### Important Learning

- A Git branch is a separate pointer to a commit.
- Creating a branch from `master` does not duplicate the entire repository.
- Both branches initially point to the same commit.
- Branches allow developers to work on different features independently.
- Repository permissions matter when performing Git operations.

## ✅ Task Status

**Successfully Completed!**

Created the `xfusioncorp_games` branch from `master` without modifying application code.

---

**#100DaysOfDevOps | #KodeKloud | #Linux | #Git | #DevOps**

