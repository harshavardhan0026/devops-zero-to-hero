

# Day 09 - Git & GitHub Part 2

## 1. What is Git?

**Git** is a Distributed Version Control System (DVCS).

Git helps developers track changes in files, maintain project history, collaborate with team members, and return to previous versions when needed.

**Roman Telugu:** Git anedi mana project lo files ki jarige changes anni track chestundi. Evaru, eppudu, emi changes chesaro history lo store chestundi.

## 2. Version Control vs Distributed Version Control

### Version Control System (VCS)

A system that tracks changes made to files over time.

### Distributed Version Control System (DVCS)

Every developer has a complete copy of the repository and its history on their local machine.

**Git is a Distributed Version Control System.**

**Roman Telugu:** DVCS lo prati developer daggara complete repository history local ga untundi. Internet lekapoyina local commits cheyochu.

## 3. Git Repository

A repository is a place where Git tracks and stores project files and their history.

- Local Repository: Repository on our computer.
- Remote Repository: Repository hosted on platforms like GitHub.

**Roman Telugu:** Local repository mana laptop lo untundi. Remote repository GitHub lo untundi. Push chesthe local commits remote ki velthayi.

## 4. Git Lifecycle

Git has four important stages:

1. Working Directory
2. Staging Area
3. Local Repository
4. Remote Repository

### Important Commands

```
git status
git add filename
git commit -m "commit message"
git push
```

**Explanation:**

- `git status` – Checks the current status of files.
- `git add` – Moves changes to the staging area.
- `git commit` – Saves staged changes in local repository.
- `git push` – Sends local commits to remote repository.

**Roman Telugu:** First file lo changes chestham. Tarvata `git add` tho staging area ki move chestham. `git commit` tho local repository lo save chestham. `git push` tho GitHub ki pampistham.

## 5. Connecting Local Repository to GitHub

First, create a repository on GitHub.

Then connect your local repository:

```
git remote add origin <repository-url>
```

Check remote:

```
git remote -v
```

Push your code:

```
git push -u origin main
```

- `origin` – Default name commonly used for remote repository.
- `main` – Branch name.
- `-u` – Sets upstream tracking for future pushes.

## 6. Git Branches

A branch is an independent line of development.

Branches allow developers to work on different features without directly changing the main branch.

### Common Branch Types

**1. Main/Master Branch**

The primary branch of the project. It usually contains stable code.

**2. Feature Branch**

Used to develop new features.

Example:

```
git switch -c feature-login
```

**3. Release Branch**

Used to prepare a version of the application for release.

**4. Hotfix Branch**

Used to fix urgent problems in production.

### Branch Commands

```
git branch
git branch -a
git switch -c feature-name
git switch main
git push -u origin feature-name
```

**Roman Telugu:** Main branch ni direct ga modify cheyakunda, feature kosam separate branch create chestham. Work complete ayyaka Pull Request dwara main loki merge chestham.

## 7. Git Stash

`git stash` temporarily saves uncommitted changes without creating a commit.

Example:

```
git stash
git stash list
git stash apply
git stash pop
```

- `git stash` – Temporarily saves changes.
- `git stash list` – Shows saved stashes.
- `git stash apply` – Applies saved changes but keeps stash entry.
- `git stash pop` – Applies changes and removes the stash entry.

**Roman Telugu:** Oka task chesthunappudu sudden ga vere task vachind anukundham. Current changes commit cheyakunda temporary ga pakkana petti, vere branch ki switch avvachu. Daaniki stash use chestham.

## 8. Git Fetch, Pull and Push

### Git Fetch

```
git fetch origin
```

Downloads updates from the remote repository but does not automatically merge them into the current branch.

### Git Pull

```
git pull origin main
```

Fetches remote updates and integrates them into the current branch.

### Git Push

```
git push origin main
```

Uploads local commits to the remote repository.

**Roman Telugu:**

- Fetch – Remote lo unna updates download chestundi, current branch lo automatic ga merge cheyyadu.
- Pull – Remote updates download chesi current branch lo integrate chestundi.
- Push – Mana local commits ni remote ki pampisthundi.

## 9. Important Team Rules

Before starting new work:

```
git switch main
git pull origin main
git switch -c feature-name
```

Before pushing:

```
git status
git add .
git commit -m "Meaningful commit message"
git push -u origin feature-name
```

**Remember:**

- Always pull the latest changes before starting new work.
- Work on feature branches instead of directly changing main.
- Use meaningful commit messages.
- Review changes before pushing.

## 10. Pull Request (PR)

A Pull Request is a request to merge changes from one branch into another branch.

Example:

`feature-login` → `main`

### Pull Request Workflow

1. Create a feature branch.
2. Make code changes.
3. Add and commit changes.
4. Push feature branch to GitHub.
5. Open GitHub repository.
6. Click Compare & Pull Request.
7. Select the correct base and compare branches.
8. Add PR title and description.
9. Submit the Pull Request.
10. Collaborator reviews the changes.
11. Collaborator can comment, request changes, or approve.
12. After approval, merge the PR.
13. Update your local main branch.

**Roman Telugu:** Developer tana feature branch lo work complete chesthadu. GitHub lo main branch loki changes merge cheyyamani request chesthadu. Daanine Pull Request antaru. Vere team member review chesi approve chestharu. Tarvata merge chestharu.

## 11. Adding Collaborators in GitHub

Repository owner can add collaborators:

1. Open GitHub repository.
2. Go to Settings.
3. Select Collaborators (or Collaborators and teams).
4. Click Add people.
5. Enter GitHub username.
6. Send invitation.
7. Collaborator accepts invitation.

After accepting, the collaborator can access the repository according to the permissions granted.

## 12. Git Merge

Merge combines changes from one branch into another branch.

Example:

```
git switch main
git merge feature-login
```

### Normal Merge

When two branches have diverged, Git may create an additional merge commit to combine their histories.

Example:

```
          A---B---C  feature
         /         \
Initial---D---------M  main
```

- A, B, C – Feature commits.
- D – Another commit on main.
- M – Merge commit.

**Roman Telugu:** Merge lo feature branch history ni main tho combine chestham. Diverged histories unte extra merge commit create avvachu. Branch development history graph lo visible ga untundi.

Note: If a branch can be fast-forwarded, Git may merge it without creating an extra merge commit.

## 13. Git Rebase

Rebase moves or replays commits on top of another base commit.

Example:

```
git switch feature-login
git rebase main
```

Before rebase:

```
      A---B  feature
     /
----M---C    main
```

After rebase:

```
----M---C---A'---B'  feature
```

A' and B' are new commits with different commit IDs.

**Roman Telugu:** Rebase ante feature branch commits ni latest main branch paina replay cheyyadam. Daani valla history linear ga kanipisthundi. Original commits ki badhulu new commit IDs create avvachu.

## 14. GitHub Merge Options

GitHub provides three common options when merging a Pull Request.

### 1. Create a Merge Commit

- Combines the branches.
- Creates a merge commit when histories have diverged.
- Preserves branch history in the commit graph.

### 2. Squash and Merge

- Combines all PR commits into one new commit.
- Keeps main history simpler.
- Individual PR commits are not retained as separate commits on main.

### 3. Rebase and Merge

- Replays individual PR commits onto the base branch.
- Creates new commit IDs.
- Does not create an additional merge commit.
- Produces a linear history.

## 15. Merge vs Rebase

| Merge                                      | Rebase                                |
| ------------------------------------------ | ------------------------------------- |
| Combines branch histories                  | Replays commits onto another base     |
| May create a merge commit                  | Does not create an extra merge commit |
| Can preserve branch topology               | Produces linear history               |
| Original feature commits remain in history | Replayed commits get new IDs          |

### Practical Example

**Normal Merge:**

```
main:     Initial -------- Merge Commit
                       \ /
feature:                 2 --- 4 --- 6
```

**Rebase and Merge:**

```
main: Initial --- 1 --- 3 --- 5
```

In Rebase and Merge, the individual feature changes are preserved as separate commits, but their commit IDs can change.

**Important:** Rebase does not mean losing commits. It creates new commits by replaying the changes.

## 16. Git Log Commands

```
git log
git log --oneline
git log --graph --oneline --all
git log --oneline --decorate
git status
git branch -a
```

- `git log` – Shows commit history.
- `git log --oneline` – Shows short commit history.
- `git log --graph --oneline --all` – Shows branch history graph.
- `git log --decorate` – Shows branch and tag references.

## 17. Daily Git Workflow

```
# Update main branch
git switch main
git pull origin main

# Create feature branch
git switch -c feature-name

# Make changes and check status
git status

# Stage and commit
git add .
git commit -m "Add new feature"

# Push feature branch
git push -u origin feature-name
```

After this, create a Pull Request on GitHub, get it reviewed and approved, and merge it.

After merging:

```
git switch main
git pull origin main
```

## 18. Quick Command Reference

| Command                   | Purpose                     |
| ------------------------- | --------------------------- |
| `git init`                | Initialize repository       |
| `git clone URL`           | Clone repository            |
| `git status`              | Check working tree          |
| `git add .`               | Stage changes               |
| `git commit -m "message"` | Commit changes              |
| `git push`                | Push commits                |
| `git pull`                | Fetch and integrate updates |
| `git fetch`               | Download remote updates     |
| `git branch`              | List branches               |
| `git switch branch`       | Switch branches             |
| `git switch -c branch`    | Create and switch branch    |
| `git merge branch`        | Merge a branch              |
| `git rebase branch`       | Rebase onto a branch        |
| `git stash`               | Temporarily save changes    |
| `git log --oneline`       | View short history          |

## 19. Final Points to Remember

1. Git is a Distributed Version Control System.
2. Git tracks changes and maintains project history.
3. `git add` stages changes.
4. `git commit` saves changes locally.
5. `git push` sends commits to the remote repository.
6. Branches allow independent development.
7. Pull Requests help teams review changes.
8. Merge combines branch histories.
9. Rebase replays commits and creates a linear history.
10. Always synchronize with main before starting new work.

**Day 09 Completed - Git & GitHub Part 2**

