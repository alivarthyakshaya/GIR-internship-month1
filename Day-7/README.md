#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 7 – Working with Git Remote Repositories and Collaboration

## 1. Introduction

Git collaboration allows multiple developers to work on a shared project and exchange code changes through remote repositories such as GitHub.

Git provides commands to download updates, upload commits, synchronize branches and combine changes made by different developers.

#

<img width="762" height="1087" alt="Screenshot 2026-12-16 221646" src="https://github.com/user-attachments/assets/4fc11c04-7e7f-40a2-8d77-18c66e581fac" />


## 2. Connecting a Local Repository to GitHub

A local repository is stored on your computer, whereas a remote repository is hosted on platforms such as GitHub.

Git uses the remote name `origin` commonly to identify the main remote repository.

### Commands to manage remote repositories

```bash
git remote
git remote -v
git remote add origin <repository-url>
```

- `git remote` – Displays configured remote names.
- `git remote -v` – Displays remote repository URLs.
- `git remote add` – Adds a remote repository connection.

#

<img width="780" height="1071" alt="Screenshot 2026-12-16 221700" src="https://github.com/user-attachments/assets/a573967c-e646-4830-9289-6d93fc04752f" />


## 3. Downloading Updates with Git Fetch

Git Fetch downloads the latest commits and branch information from the remote repository without automatically integrating them into the current branch.

```bash
git fetch origin
```

To view remote branches:

```bash
git branch -r
```

To inspect the commit history:

```bash
git log --oneline --graph --all
```

Fetch is useful when we want to check the latest remote changes before applying them to our local project.

#

<img width="770" height="1072" alt="Screenshot 2026-12-16 221713" src="https://github.com/user-attachments/assets/d57ae401-dbdd-4d70-bb74-9dd1e9a977a2" />


## 4. Synchronizing Changes Using Git Pull

Git Pull downloads changes from the remote repository and integrates them into the currently selected local branch.

```bash
git pull origin main
```

Before pulling changes, switch to the required branch:

```bash
git switch main
git pull origin main
```

### Fetch and Pull Comparison

| Git Fetch | Git Pull |
|---|---|
| Downloads remote updates. | Downloads and integrates remote updates. |
| Does not update the current branch with those changes. | Updates the current branch when changes are integrated. |
| Allows inspection before integration. | Combines downloading and integration. |

**Remember:** Fetch is used to download and inspect changes, whereas Pull is used to download and integrate them.

#

<img width="982" height="970" alt="Screenshot 2026-12-16 223849" src="https://github.com/user-attachments/assets/bd18255e-f0b8-4207-9832-e8a34e1ccaf5" />


## 5. Uploading Changes Using Git Push

Git Push uploads committed local changes to a remote repository.

Before pushing, add and commit the modified files:

```bash
git add .
git commit -m "Update project files"
```

Push the commits to the remote main branch:

```bash
git push origin main
```

To publish a newly created branch:

```bash
git push -u origin feature
```

The `-u` option establishes an upstream tracking connection for the branch.

#
<img width="847" height="685" alt="Screenshot 2026-12-16 223503" src="https://github.com/user-attachments/assets/c831a271-469b-45b3-a92a-523b56c8ba5f" />

#
<img width="797" height="636" alt="Screenshot 2026-12-16 223514" src="https://github.com/user-attachments/assets/b10adeb4-27bf-41cd-911a-13cb4d64bc2b" />


## 6. Pull Requests in GitHub

A Pull Request (PR) is a GitHub feature that allows developers to propose changes from one branch into another.

It provides an opportunity to review code, discuss modifications and approve changes before merging them.

### Procedure for creating a Pull Request

1. Create a separate feature branch.
2. Make the required modifications.
3. Stage and commit the changes.
4. Push the feature branch to GitHub.
5. Open the repository on GitHub.
6. Navigate to the Pull Requests section.
7. Select **New Pull Request**.
8. Choose the source and destination branches.
9. Review the proposed changes.
10. Create the Pull Request and merge it after the required review.

Example branch creation:

```bash
git switch -c feature-update
```

After making changes:

```bash
git add .
git commit -m "Add feature updates"
git push -u origin feature-update
```

A Pull Request is different from the `git pull` command. A PR is used for reviewing and proposing code changes on GitHub.

<img width="1835" height="1030" alt="Screenshot 2026-12-16 224537" src="https://github.com/user-attachments/assets/dcb7727a-a86c-4716-b031-fc3c9e6c81ca" />
#
<img width="1910" height="1198" alt="Screenshot 2026-12-16 224231" src="https://github.com/user-attachments/assets/685585a4-3ebd-4dc8-a23c-b42c6551f69c" />
#
<img width="1908" height="1138" alt="Screenshot 2026-12-16 224518" src="https://github.com/user-attachments/assets/3fa1ad4a-f405-4047-bd5d-48d875a8a030" />


## 7. Combining Changes with Git Merge

Git Merge combines the changes of one branch into another branch.

The branch currently checked out is the destination branch.

Example: merging `dev` into `main`.

```bash
git switch main
git merge dev
```

### Types of Merge Strategies

**1. Fast-Forward Merge**

- Occurs when the destination branch has not developed separate commits.
- Git moves the branch pointer forward to the latest commit.
- A separate merge commit is not required.

**2. ORT Merge Strategy**

- ORT stands for *Ostensibly Recursive's Twin*.
- It is the default merge strategy for ordinary two-branch merges in modern Git.
- It combines changes when branches have diverged.
- A merge commit is generally created when a fast-forward is not possible.

## 8. Creating and Managing Branches

Branches allow developers to work on separate features without directly modifying the main branch.

Create a new branch:

```bash
git branch feature
```

Create and switch to a branch:

```bash
git switch -c feature
```

View available local branches:

```bash
git branch
```

Switch between branches:

```bash
git switch main
```

Delete a branch after merging:

```bash
git branch -d feature
```

## 9. Git Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes made in different branches.

### Common reasons for conflicts

- Different branches modify the same lines of a file.
- Developers make incompatible changes to the same section.
- Git cannot determine which version should be retained.

### Conflict Markers

Git identifies conflicting sections using special markers:

```text
<<<<<<< HEAD
Changes in the current branch
=======
Changes from the incoming branch
>>>>>>> feature
```

| Marker | Meaning |
|---|---|
| `<<<<<<<` | Beginning of the current branch changes |
| `=======` | Separates the two versions |
| `>>>>>>>` | End of the incoming branch changes |

<img width="1912" height="1178" alt="Screenshot 2026-12-16 223923" src="https://github.com/user-attachments/assets/613f1dc5-d7cd-4344-9b41-3960991f4107" />
#
<img width="1386" height="787" alt="Screenshot 2026-12-16 224102" src="https://github.com/user-attachments/assets/05f3c198-9220-4660-bd4d-dfa80ba22129" />


## 10. Resolving Merge Conflicts Using VS Code

Merge conflicts can be resolved manually with an editor such as Visual Studio Code.

### Resolution procedure

1. Execute `git status` to identify conflicted files.
2. Open the affected file in VS Code.
3. Examine the changes from both branches.
4. Select the required content or combine both versions.
5. Remove the conflict markers.
6. Save the modified file.
7. Stage the resolved file.
8. Complete the merge commit.

Commands:

```bash
git status
git add greetings.txt
git status
git commit -m "Resolve merge conflict"
```

If a merge needs to be cancelled before completion, use:

```bash
git merge --abort
```

<img width="720" height="920" alt="Screenshot 2026-12-16 221727" src="https://github.com/user-attachments/assets/5f3cddbf-2023-4a1a-9693-ec8cf68ddfd1" />


## 11. Practical Implementation

The practical session involved working with a Git repository named `git-demo`. Different branches were used to demonstrate merging, remote operations and conflict resolution.

### Step 1: Check Repository and Remote Details

- Opened the Git demo project.
- Checked the current branch and repository status.
- Verified the remote repository connection.

```bash
git status
git branch
git remote -v
```

### Step 2: Work with the Development Branch

- Switched to the main branch.
- Updated the local repository.
- Created and switched to the `dev` branch.
- Added changes and committed them.

```bash
git switch main
git pull origin main
git switch -c dev
git add .
git commit -m "Add development changes"
```

### Step 3: Push the Development Branch

- Uploaded the development branch to GitHub.
- Verified the remote branch.

```bash
git push -u origin dev
```

### Step 4: Perform Fetch and Pull Operations

- Downloaded the latest remote updates.
- Inspected the available remote branches.
- Pulled the latest changes into the main branch.

```bash
git fetch origin
git branch -r
git switch main
git pull origin main
```

### Step 5: Merge Development into Main

- Merged the `dev` branch into `main`.
- Observed the merge output.
- Checked the repository status and commit history.

```bash
git merge dev
git status
git log --oneline --graph --all
```

### Step 6: Create a Feature Branch

- Created a separate branch for feature development.
- Added new files and modified the project.
- Committed the changes in the feature branch.

### Step 7: Observe the ORT Merge

- Merged changes from the feature branch.
- Observed Git's ORT merge strategy in the terminal.
- Verified the resulting commit history.

### Step 8: Create Branch A and Branch B

- Created two branches named `branch-A` and `branch-B`.
- Used the same starting version of the project.
- Prepared both branches for conflict demonstration.

### Step 9: Generate a Merge Conflict

- Modified the same file, `greetings.txt`, in both branches.
- Made different changes to the same section.
- Attempted to merge the branches.
- Observed the conflict reported by Git.

### Step 10: Resolve the Conflict

- Opened the conflicted file in VS Code.
- Compared the changes from both branches.
- Selected and combined the required content.
- Removed the conflict markers.
- Saved and staged the resolved file.
- Completed the merge.

### Step 11: Verify Changes on GitHub

- Pushed the updated branch to the remote repository.
- Opened the GitHub repository.
- Checked the updated files and branch information.
- Verified the final changes.

## 12. Conclusion

This session covered the use of Git for collaboration through remote repositories. I practised connecting local and remote repositories, fetching updates, pulling changes and pushing commits to GitHub. I also understood how Pull Requests support code review and how different branches can be combined using merge operations.

The practical exercises helped me understand Fast-Forward and ORT merging, branch management and resolving merge conflicts using Visual Studio Code.
