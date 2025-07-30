# Fork, Customize, and Sync

This guide shows you how to fork the Wexflow repository, make your own changes, and keep your version up to date with the official repository.



## Table of Contents

1. [Fork the Repository](#1-fork-the-repository)  
2. [Clone Your Fork](#2-clone-your-fork)  
3. [Add Upstream Remote](#3-add-upstream-remote)  
4. [Sync Your Main Branch](#4-sync-your-main-branch)  
5. [Create a Feature Branch](#5-create-a-feature-branch)  
6. [Keep Your Feature Branch in Sync](#6-keep-your-feature-branch-in-sync)  
7. [Creating a Pull Request](#7-creating-a-pull-request)



## 1. Fork the Repository

**Fork** the repository on GitHub:  
[https://github.com/aelassas/wexflow](https://github.com/aelassas/wexflow)

## 2. Clone Your Fork

**Clone** your fork:
```bash
git clone https://github.com/your-username/wexflow.git
cd wexflow
```

## 3. Add Upstream Remote

**Add the original repository as an upstream remote**:
```bash
git remote add upstream https://github.com/aelassas/wexflow.git
```

## 4. Sync Your Main Branch

**Fetch the latest changes** from the original repo and **merge** them into your `main` branch:
```bash
git fetch upstream
git checkout main
git merge upstream/main
```

## 5. Create a Feature Branch

Create a new branch for your custom changes:
```bash
git checkout -b my-custom-feature
```

If you're just making small quick changes, working directly on `main` might be simpler initially. But for ongoing customization or multiple features, branching is the safer, cleaner approach.

## 6. Keep Your Feature Branch in Sync

To keep your custom branch in sync with the latest upstream `main`, do this regularly:
```bash
# Fetch upstream changes
git fetch upstream

# Switch to your main branch and update it
git checkout main
git merge upstream/main

# Switch back to your custom branch
git checkout my-custom-feature

# Merge the updated main into your branch
git merge main
```

This way, your feature branch stays up to date with the official repository without losing your changes.

## 7. Creating a Pull Request

If you've made changes to your fork and want to contribute them back to the official repository:

1. **Push your branch to your GitHub fork:**
   ```bash
   git push origin my-custom-feature
   ```

2. Go to your fork on GitHub (e.g. `https://github.com/your-username/wexflow`) and you'll see a **"Compare & pull request"** button.

3. Click the button and create a pull request (PR) targeting the `main` branch of the original repository (`aelassas/wexflow`).

4. Include a clear title and description explaining what your PR changes or fixes.

Once submitted, your PR will be reviewed, and if everything looks good, it can be merged into the official repository.
