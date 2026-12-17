

## 1. Introduction to Git

Git is a **Version Control System (VCS)** used to track changes in files and manage source code.

It helps developers:
- Track changes made to files.
- Understand who made changes and when.
- Restore previous versions of code.
- Work together without overwriting each other's work.
- Maintain a history of project development.

### Version Control System (VCS)

A Version Control System records changes made to files over time.

For example, imagine we are developing a calculator application.

- Version 1: Addition functionality.
- Version 2: Subtraction functionality.
- Version 3: Multiplication functionality.

If something goes wrong in Version 3, we can refer to the previous versions and understand what changed.

### Centralized vs Distributed Version Control

**Centralized Version Control System (CVCS)**

- A central server stores the main repository.
- Developers connect to that central server to access the project history.
- If the central server becomes unavailable, developers may not be able to access the repository history.

**Distributed Version Control System (DVCS)**

- Every developer gets a complete copy of the repository, including its history.
- Developers can work locally without continuously connecting to the central server.
- Changes can later be shared with the remote repository.

**Git is a Distributed Version Control System (DVCS).**

GitHub is a cloud-based platform where we can host Git repositories and collaborate with other developers.

---

## 2. Creating a Git Repository

We can create a repository in two ways.

### Method 1: Create a repository using GitHub

1. Open GitHub.
2. Click **New Repository**.
3. Enter the repository name.
4. Add a description (optional).
5. Choose Public or Private.
6. Click **Create Repository**.

### Method 2: Create a repository using the command line

First, create a project directory and move inside it.

```bash
mkdir git-demo
cd git-demo
```

Initialize Git:

```bash
git init
```

`git init` initializes a new Git repository in the current directory.

It creates a hidden `.git` directory that stores Git repository information.

---

## 3. Understanding the `.git` Directory

After running `git init`, check the directory contents:

```bash
ls -a
```

Or:

```bash
ls -ltr -a
```

You will see a hidden directory named:

```text
.git
```

The `.git` directory is the core of the local Git repository.

It stores information such as:
- Commit history.
- Branch information.
- Repository configuration.
- References and other internal Git data.

**Important:** Do not manually delete or modify the `.git` directory unless you intentionally want to remove the repository's Git tracking information.

Git hooks can also be used to run scripts before or after certain Git operations. For example, a pre-commit hook can help detect accidentally staged secrets before a commit.

---

## 4. Git Status and Staging

Let's create a sample file:

```bash
touch calculator.sh
```

Check the repository status:

```bash
git status
```

Git shows the file as **Untracked** because Git knows the file exists but is not yet tracking it.

### Add a file to the staging area

```bash
git add calculator.sh
```

This stages the file for the next commit.

Check the status again:

```bash
git status
```

The file is now listed under changes to be committed.

### Understanding `git diff`

Suppose we add some content to `calculator.sh`.

Before staging the changes, run:

```bash
git diff
```

This displays the differences between the working directory and the staging area.

It helps us review what we changed before staging it.

### Stage all changes

```bash
git add .
```

This stages all changes in the current directory and its subdirectories, subject to Git ignore rules.

To stage only one file:

```bash
git add calculator.sh
```

**Remember:**

- `git add` moves changes into the staging area.
- `git commit` saves the staged changes as a commit.

---

## 5. Committing Changes

After staging the file, create a commit:

```bash
git commit -m "my first commit"
```

A commit is a snapshot of the staged changes in the repository.

The `-m` option allows us to provide a commit message.

### View commit history

```bash
git log
```

This displays information such as:
- Commit ID (hash).
- Author.
- Date.
- Commit message.

For a shorter history:

```bash
git log --oneline
```

### Why are commits important?

Commits help us:
- Track the development history.
- Identify who made a change.
- Understand why a change was made through commit messages.
- Compare different versions of the project.

A good commit message should briefly describe the change.

Example:

```bash
git commit -m "Add multiplication functionality"
```

---

## 6. Pushing Changes to a Remote Repository

A local repository is stored on our computer.

A remote repository is hosted on a platform such as GitHub.

To send local commits to GitHub, we use:

```bash
git push
```

However, Git needs to know which remote repository it should push to.

### Check configured remote repositories

```bash
git remote -v
```

If a remote is configured, Git displays its URL.

### Add a remote repository

If we initialized the repository locally, we need to connect it to GitHub:

```bash
git remote add origin <GitHub-repository-URL>
```

Here:
- `remote add` adds a remote repository.
- `origin` is the commonly used name for the remote.
- The URL identifies the GitHub repository.

Verify it:

```bash
git remote -v
```

### Push the local branch to GitHub

For the first push:

```bash
git push -u origin main
```

Here:
- `push` sends commits to the remote repository.
- `origin` is the remote name.
- `main` is the branch name.
- `-u` sets the upstream tracking relationship.

After setting the upstream, we can normally use:

```bash
git push
```

---

## 7. Cloning a Repository

Cloning means downloading a remote Git repository to our local machine.

```bash
git clone <repository-URL>
```

Example:

```bash
git clone https://github.com/username/project.git
```

After cloning, move into the project directory:

```bash
cd project
```

Check the remote:

```bash
git remote -v
```

Unlike `git init`, cloning automatically configures the remote repository.

### HTTPS and SSH cloning

GitHub provides different ways to clone a repository.

**HTTPS**

Copy the HTTPS URL from the GitHub repository's Code button.

```bash
git clone https://github.com/username/project.git
```

GitHub HTTPS authentication does not accept your normal account password for Git operations. Use the supported authentication flow, such as Git Credential Manager or a Personal Access Token when required.

**SSH**

SSH uses a public and private key pair to authenticate with GitHub.

Generate an SSH key:

```bash
ssh-keygen -t rsa
```

The key files are normally stored inside:

```text
~/.ssh/
```

For example:

```text
id_rsa
id_rsa.pub
```

- `id_rsa` is the private key.
- `id_rsa.pub` is the public key.

Display the public key:

```bash
cat ~/.ssh/id_rsa.pub
```

Copy the public key and add it to GitHub:

1. Open GitHub Settings.
2. Select **SSH and GPG keys**.
3. Click **New SSH key**.
4. Paste the public key.
5. Save it.

**Important:** Never share your private key. Only the public key should be added to GitHub.

Once SSH authentication is configured, clone using the SSH URL.

```bash
git clone git@github.com:username/project.git
```

---

## 8. Clone vs Fork

These are two different operations.

### Clone

Clone downloads a repository to your local computer.

```bash
git clone <repository-URL>
```

It gives you a local copy of the repository.

### Fork

Fork creates a separate GitHub-hosted copy of someone else's repository under your own GitHub account.

For example:

- Original repository belongs to Developer A.
- Developer B forks it.
- Developer B now has an independent copy under their account.

Changes made in the original repository do not automatically appear in the fork.

**Simple difference:**

- Clone = Copy a repository to your local computer.
- Fork = Create your own GitHub copy of another repository.

---

## 9. Git Branching

A branch allows developers to work on different features independently.

The main branch is generally used for the primary project code.

Instead of directly changing the main branch, developers create feature branches.

For example:

```text
main
 |
 |---- division
 |
 |---- multiplication
 |
 |---- percentage
```

Each feature can be developed separately.

### List branches

```bash
git branch
```

This displays local branches.

### Create and switch to a new branch

```bash
git checkout -b division
```

This creates a new branch called `division` and switches to it.

### Switch to another branch

```bash
git checkout main
```

This switches to the main branch.

### View another branch's history

```bash
git log division
```

This displays the commit history of the `division` branch without switching to it.

### Why do we use branches?

- Developers can work on separate features.
- Unfinished work does not directly affect the main branch.
- Different developers can work in parallel.
- Changes can be reviewed before integration.

---

## 10. Cherry-Picking

Cherry-picking means taking one specific commit from another branch and applying it to the current branch.

Suppose a feature branch contains several commits, but we need only one particular change.

First, inspect the branch history:

```bash
git log division --oneline
```

Copy the required commit ID.

Switch to the branch where you want that change:

```bash
git checkout main
```

Apply the selected commit:

```bash
git cherry-pick <commit-ID>
```

Git applies the changes introduced by that commit to the current branch and creates a new commit.

### When is cherry-picking useful?

- When we need one specific commit from another branch.
- When we do not want to merge the entire feature branch.
- When we need to move a small fix between branches.

Cherry-picking is useful for individual commits, but it can become inconvenient when we need many commits from another branch.

---

## 11. Merge vs Rebase vs Cherry-Pick

There are three common ways to bring changes from one branch into another:

1. Merge
2. Rebase
3. Cherry-pick

### A. Merge

Merge integrates changes from one branch into another branch.

Example:

```bash
git checkout main
git merge division
```

This brings the changes from the `division` branch into `main`.

If the branches have diverged, Git may create a merge commit to join their histories.

A merge preserves the original branch history.

### B. Rebase

Rebase takes commits from one branch and replays them on top of another base commit.

Example:

```bash
git checkout feature
git rebase main
```

This replays the feature branch commits on top of the latest `main` branch.

Rebase creates new commit IDs for the replayed commits.

It produces a more linear commit history.

### C. Cherry-Pick

Cherry-pick applies one selected commit from another branch.

```bash
git cherry-pick <commit-ID>
```

### Merge vs Rebase – Our Numbers Example

Let's use our practical example with even and odd numbers.

We start with a main branch.

```text
             main
              |
         Initial commit
```

#### Example 1: Even Numbers – Normal Merge

Create a feature branch:

```bash
git checkout -b even-numbers
```

Add three commits:

```text
Commit 1: Add 2
Commit 2: Add 4
Commit 3: Add 6
```

The history looks like this:

```text
main
  |
  M1
   \
    E1 -- E2 -- E3
           even-numbers
```

Now raise a Pull Request from `even-numbers` to `main`.

After approval, select **Create a merge commit** / **Merge pull request** on GitHub.

The history becomes:

```text
             E1 -- E2 -- E3
            /              \
M1 ------------------------- M2
                              main
```

Here:
- `E1`, `E2`, and `E3` are the original even-number commits.
- `M2` is the merge commit.
- The branch history is preserved.

**Roman Telugu explanation:**

Even numbers branch lo 2, 4, 6 ki separate commits chesam. PR approve ayyaka normal merge chesthe, Git aa branch history ni preserve chestundi. Branch histories ni connect cheyadaniki merge commit create avvachu.

#### Example 2: Odd Numbers – Rebase and Merge

Create another feature branch from the updated main:

```bash
git checkout main
git pull origin main
git checkout -b odd-numbers
```

Add three commits:

```text
Commit 1: Add 1
Commit 2: Add 3
Commit 3: Add 5
```

The feature branch has:

```text
main
 |
 M1 -- M2
        \
         O1 -- O2 -- O3
                  odd-numbers
```

Now raise a Pull Request from `odd-numbers` to `main`.

After approval, select **Rebase and merge** on GitHub.

GitHub replays the odd-number changes on top of the latest main history.

The resulting main history looks like:

```text
M1 -- M2 -- O1' -- O2' -- O3'
                            main
```

Here:
- `O1`, `O2`, and `O3` are the original feature branch commits.
- `O1'`, `O2'`, and `O3'` represent the new commits created by rebase and merge.
- The new commits have different commit IDs.
- The resulting history is linear.

**Roman Telugu explanation:**

Odd numbers branch lo 1, 3, 5 ki commits chesam. PR approve ayyaka Rebase and Merge select chesthe, aa commits ni main branch latest commit paina malli apply chestundi. Anduke new commit IDs create avuthayi. Merge commit lekunda straight-line history vastundi.

### Final Difference

| Merge | Rebase |
|---|---|
| Preserves branch history | Replays commits on a new base |
| May create a merge commit | Does not create a merge commit for the rebase operation |
| Can show a branching history | Creates a linear history |
| Original commits remain part of the merged history | Replayed commits receive new IDs |

**Important points:**

- Merge and rebase both integrate changes.
- A merge does not always create a merge commit. A fast-forward merge is possible.
- Rebase does not mean changes are lost.
- Rebase rewrites commit history by creating new commits.
- Avoid rebasing commits that other developers are already depending on unless the team agrees.

### Interview Answer

**What is the difference between Git Merge and Git Rebase?**

Merge combines changes from one branch into another and preserves the branch history. When branches have diverged, it can create a merge commit.

Rebase moves or replays commits onto a new base commit, resulting in a linear history. Replayed commits receive new commit IDs.

---

## 12. Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

For example:
- Developer A changes a particular line in a file.
- Developer B changes the same line differently.
- Git cannot decide which change should be kept.

We need to resolve the conflict manually.

### How to resolve a merge conflict

1. Run the merge or rebase operation.
2. Git identifies the conflicting files.
3. Open the conflicting file.
4. Discuss with the relevant developers if necessary.
5. Edit the file and keep the correct content.
6. Remove the conflict markers.
7. Save the file.

Conflict markers look like:

```text
<<<<<<< HEAD
Your current branch changes
=======
Incoming branch changes
>>>>>>> feature
```

Remove the markers and keep the intended final content.

### If the conflict happened during a merge

Stage the resolved file:

```bash
git add <file-name>
```

Complete the merge:

```bash
git commit
```

### If the conflict happened during a rebase

Stage the resolved file:

```bash
git add <file-name>
```

Continue the rebase:

```bash
git rebase --continue
```

If you want to cancel an ongoing rebase:

```bash
git rebase --abort
```

**Remember:** A merge conflict is not necessarily an error in the code. It means Git needs help deciding how to combine changes.

---

## 13. GitHub Collaborators

In a team, multiple developers may need access to the same repository.

The repository owner can invite other GitHub users as collaborators.

### Add a collaborator

1. Open the GitHub repository.
2. Go to **Settings**.
3. Open **Collaborators** or **Collaborators and teams**.
4. Click **Add people**.
5. Search for the GitHub username.
6. Send the invitation.
7. The invited person must accept it.

Once access is granted, the collaborator can work with the repository according to their permissions.

### Example

- Harsha owns the repository.
- Vardhan is added as a collaborator.
- Harsha works on a feature branch.
- Vardhan reviews the Pull Request.
- Vardhan can approve the changes if the repository permissions and review rules allow it.

---

## 14. Pull Requests (PR)

A Pull Request is a request to merge changes from one branch into another branch.

For example:

```text
feature-branch  --->  main
```

A developer completes a feature on a separate branch and raises a Pull Request to request that the changes be reviewed and integrated into the main branch.

### Why do we use Pull Requests?

- Code review before merging.
- Team collaboration.
- Discussion about code changes.
- Identifying bugs before integration.
- Maintaining code quality.

### Steps to create a Pull Request

First, create a feature branch:

```bash
git checkout -b feature-login
```

Make changes to the project.

Stage and commit:

```bash
git add .
git commit -m "Add login functionality"
```

Push the feature branch:

```bash
git push -u origin feature-login
```

Now open GitHub.

1. Open the repository.
2. Select **Pull requests**.
3. Click **New pull request**.
4. Select the base branch as `main`.
5. Select the compare branch as `feature-login`.
6. Review the changes.
7. Add a title and description.
8. Click **Create pull request**.

The Pull Request is now ready for review.

### Base vs Compare

- **Base:** The branch where we want to bring the changes.
- **Compare:** The branch that contains our changes.

Example:

```text
Base:    main
Compare: feature-login
```

This means we want to merge `feature-login` into `main`.

---

## 15. Reviewing and Approving a Pull Request

After a developer raises a Pull Request, another team member can review it.

For example:

- Harsha creates a feature branch and raises a PR.
- Vardhan reviews the PR.
- Vardhan checks the code changes.
- If everything looks good, Vardhan approves it.

### Review options

GitHub provides review options such as:

- **Comment:** Give feedback without approving or requesting changes.
- **Approve:** Confirm that the changes look good.
- **Request changes:** Ask the developer to fix something before merging.

### Handling review comments

If the reviewer requests changes:

1. The developer reads the review comments.
2. Makes the required changes on the same feature branch.
3. Stages the changes.
4. Creates another commit.
5. Pushes the updates to GitHub.

Commands:

```bash
git add .
git commit -m "Fix review comments"
git push
```

The existing Pull Request automatically updates with the new commits.

The reviewer can check the updated changes and approve the PR.

**Important:** Approval does not automatically merge the PR. The repository's merge rules and permissions still apply.

---

## 16. Merging a Pull Request

Once the PR is reviewed and approved, an authorized person can merge it.

GitHub commonly provides these merge strategies:

### 1. Create a merge commit

- Preserves the branch history.
- Can create a merge commit.
- This is the method we used in our even-numbers example.

### 2. Squash and merge

- Combines all the feature branch commits into one commit on the base branch.
- Keeps the main branch history simpler.
- The original individual commits are not preserved as separate commits on the base branch.

### 3. Rebase and merge

- Replays the feature branch commits on top of the base branch.
- Creates new commit IDs for the replayed commits.
- Produces a linear history.
- This is the method we used in our odd-numbers example.

After selecting the required method, click the merge button and confirm.

The Pull Request is now merged.

---

## 17. Updating the Local Main Branch

After the Pull Request is merged on GitHub, our local repository may still have the old main branch history.

We need to update it.

First, switch to main:

```bash
git checkout main
```

Pull the latest changes:

```bash
git pull origin main
```

Now our local main branch has the latest changes from GitHub.

### Complete Team Workflow

```text
1. Clone the repository
        |
2. Create a feature branch
        |
3. Make code changes
        |
4. git add
        |
5. git commit
        |
6. git push
        |
7. Create Pull Request on GitHub
        |
8. Another developer reviews the PR
        |
9. Approval or requested changes
        |
10. Merge the Pull Request
        |
11. Update local main using git pull
```

---

## 18. Important Git Commands – Quick Revision

| Command | Purpose |
|---|---|
| `git init` | Initialize a new Git repository |
| `git status` | Check repository status |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changes in the current directory |
| `git diff` | See unstaged changes |
| `git commit -m "message"` | Create a commit |
| `git log` | View commit history |
| `git log --oneline` | View compact commit history |
| `git push` | Push commits to remote |
| `git remote -v` | View configured remotes |
| `git remote add origin <URL>` | Add a remote repository |
| `git clone <URL>` | Clone a remote repository |
| `git branch` | List local branches |
| `git checkout -b <branch>` | Create and switch to a branch |
| `git checkout <branch>` | Switch branches |
| `git merge <branch>` | Merge another branch into the current branch |
| `git rebase <branch>` | Rebase the current branch onto another branch |
| `git cherry-pick <commit-ID>` | Apply a specific commit |
| `git rebase --continue` | Continue a rebase after resolving conflicts |
| `git rebase --abort` | Cancel an ongoing rebase |
| `git pull origin main` | Pull latest changes from remote main |

---

## 19. Interview Questions – Quick Practice

**1. What is Git?**

Git is a distributed version control system used to track changes in source code and collaborate with other developers.

**2. What is the difference between Git and GitHub?**

Git is a version control system. GitHub is a cloud-based platform for hosting Git repositories and collaborating with developers.

**3. What is the difference between centralized and distributed version control?**

In centralized version control, the main repository is stored on a central server. In distributed version control, every developer has a complete copy of the repository and its history.

**4. What is the `.git` directory?**

It is a hidden directory created by Git that stores repository metadata, commits, branches, configuration, and other internal information.

**5. What is staging?**

Staging means selecting changes that should be included in the next commit using `git add`.

**6. What is a commit?**

A commit is a snapshot of the staged changes in the repository.

**7. What is the difference between clone and fork?**

Clone downloads a repository to a local machine. Fork creates an independent GitHub-hosted copy under another user's account.

**8. Why do we use branches?**

Branches allow developers to work on different features independently without directly affecting the main branch.

**9. What is cherry-picking?**

Cherry-picking applies a specific commit from another branch to the current branch.

**10. What is a Pull Request?**

A Pull Request is a request to review and merge changes from one branch into another.

**11. Why do we review Pull Requests?**

To check code quality, identify bugs, discuss changes, and make sure the code is ready before merging.

**12. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically combine changes, often because different branches modify the same part of a file.

**13. What is the difference between merge and rebase?**

Merge combines branch histories and can create a merge commit. Rebase replays commits on a new base and creates a linear history.

**14. What happens after a Pull Request is merged?**

The changes become part of the base branch. Developers should update their local main branch using `git pull origin main`.

