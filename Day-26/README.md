# Day 26: Git Remote Setup

## Task Overview
Today's task focused on configuring a new Git remote repository and pushing changes to it.

## Objectives
- Configure a new Git remote named `dev_ecommerce`.
- Copy `index.html` into the working repository.
- Stage and commit changes on the `master` branch.
- Push changes to the new remote repository.

## Commands Used

```bash
git remote add dev_ecommerce /opt/xfusioncorp_ecommerce.git

git remote -v

cp /tmp/index.html .

git status

git add index.html

git commit -m "Add index.html"

git push dev_ecommerce master
```

## Key Learnings
- Understanding Git remotes.
- Adding and verifying remote repositories.
- Staging and committing files.
- Pushing changes to a remote repository.

## Screenshot

![Day 26 Screenshot](Picture/Screenshots/Screenshot%20From%202026-11-26%2021-38-26.png)

**Day 26 Completed!** 🚀

