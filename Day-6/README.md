#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# Day 6 – Git Branching and Merging

## 1. Introduction

Git Branching and Merging are important concepts in version control. They allow developers to work on different features independently and combine their changes into a common project.

Instead of making every change directly to the main branch, developers can create separate branches, test their modifications and merge the completed work.

### Topics Covered

- Understanding Git branches.
- Creating and managing branches.
- Switching between branches.
- Working with independent development branches.
- Merging branches.
- Handling merge conflicts.
- Understanding merge strategies.
- Working with remote branches.
- Using GitHub Pull Requests.

## 2. What is a Git Branch?

A branch is an independent line of development within a Git repository.

It allows developers to make changes without directly affecting the main project code.

For example, a developer working on a website can create separate branches for login functionality, homepage design and payment integration.

### Advantages of Branching

- Allows multiple features to be developed independently.
- Keeps unfinished work separate from stable code.
- Makes testing and experimentation easier.
- Supports collaboration among team members.
- Helps maintain an organized development process.

## 3. Main Branch and Feature Branches

Git repositories generally contain a primary branch and additional branches for development.

### Main Branch

- Usually named `main` or `master`.
- Contains the primary version of the project.
- Acts as the base for other development branches.
- Commonly used to maintain stable project code.

### Feature Branch

- Created to develop a particular feature.
- Allows changes without directly modifying the main branch.
- Can be merged after development and testing are completed.

**Example:**

```text
Project
   |
   |---- main
   |
   |---- login-feature
   |
   |---- homepage-design
   |
   |---- payment-feature
```

Each feature branch can be developed independently before being integrated into the main branch.

<img width="945" height="1092" alt="image" src="https://github.com/user-attachments/assets/12baff44-3024-460f-81ce-f2dcb9b75143" />


## 4. Creating and Managing Branches

Git provides commands to create, view and delete branches.

### Common Branch Commands

| Command | Description |
|---|---|
| `git branch` | Displays local branches. |
| `git branch feature` | Creates a branch named feature. |
| `git branch -a` | Lists local and remote-tracking branches. |
| `git branch -d feature` | Deletes a merged branch. |
| `git branch -D feature` | Force deletes a branch. |
| `git branch -m new-name` | Renames the current branch. |

### Creating a New Branch

```bash
git branch feature
```

This creates a new branch called `feature` without switching to it.

### Creating and Switching Together

```bash
git switch -c feature
```

This command creates the branch and immediately switches to it.

## 5. Switching Between Branches

Switching means moving from one branch to another to continue working on a different line of development.

### Commands

```bash
git switch main
```

Moves to the main branch.

```bash
git switch feature
```

Moves to the feature branch.

An older command that can also be used is:

```bash
git checkout feature
```

<img width="941" height="1077" alt="image" src="https://github.com/user-attachments/assets/e4d181ef-da31-4a0d-8677-ea80ba626985" />

**Note:** Git generally requires the working directory to be in a suitable state before switching branches. Uncommitted changes may need to be committed or safely stored.

## 6. Understanding Git Branch Workflow

A typical branching workflow follows these steps:

1. Start with the main branch.
2. Create a separate branch for a new feature.
3. Switch to the newly created branch.
4. Make the required code changes.
5. Stage and commit the modifications.
6. Test the completed feature.
7. Merge the branch into the main branch when ready.

### Example Workflow

```bash
git switch main

git branch feature

git switch feature

git add .

git commit -m "Add new feature"
```
<img width="915" height="938" alt="image" src="https://github.com/user-attachments/assets/b7881bd3-0b24-4230-bfb6-7d8d28e04766" />

#

<img width="701" height="1102" alt="image" src="https://github.com/user-attachments/assets/ed65603a-6a4d-4bb8-b39b-a1d844e56b5f" />

#

<img width="660" height="1108" alt="image" src="https://github.com/user-attachments/assets/0a0b17c0-294a-4454-b977-f61111ba2464" />

#

<img width="500" height="997" alt="image" src="https://github.com/user-attachments/assets/c0fa0183-c374-4cba-aab2-3ba3b9ba842f" />

The feature is now saved in its own branch and can be merged later.

## 7. What is Git Merging?

Merging is the process of combining changes from one branch into another branch.

It is commonly performed after completing a feature or fixing a bug.

### Example

Suppose a project has two branches:

- `main` – Contains the existing application.
- `feature` – Contains newly developed functionality.

After completing the feature, its changes can be merged into `main`.

### Merge Commands

```bash
git switch main
git merge feature
```

**Explanation:**

- The first command switches to the main branch.
- The second command combines changes from the feature branch into main.

## 8. Types of Git Merge

Git can integrate branches using different merge methods.

### A. Fast-Forward Merge

A fast-forward merge happens when the target branch has no new commits since the feature branch was created.

Git simply moves the target branch pointer forward to include the new commits.

**Characteristics:**

- Does not create an additional merge commit.
- Keeps the history linear.
- Works when the branches have a suitable direct history relationship.

### B. Three-Way Merge

A three-way merge is used when both branches have developed independently.

Git compares:

1. The common ancestor commit.
2. The latest commit of the current branch.
3. The latest commit of the branch being merged.

Git combines the changes and generally creates a new merge commit.

### Comparison

| Fast-Forward Merge | Three-Way Merge |
|---|---|
| Moves the branch pointer forward. | Combines independently developed histories. |
| Does not create a merge commit. | Usually creates a merge commit. |
| Keeps history linear. | Records the integration of branches. |
| Requires a suitable linear history. | Used when branches have diverged. |

## 9. Merge Conflicts

A merge conflict occurs when Git cannot automatically determine how to combine changes from different branches.

This may happen when two branches modify the same lines of a file differently.

### Common Reasons

- Different developers modify the same section of a file.
- One branch deletes a file while another modifies it.
- Changes are made to the same content independently.

### How to Resolve Merge Conflicts

1. Execute the merge command.
2. Git identifies the files containing conflicts.
3. Use `git status` to locate the affected files.
4. Open the files and examine the conflicting sections.
5. Edit the content to retain the intended changes.
6. Remove the conflict markers.
7. Stage the resolved files.
8. Complete the merge.

### Conflict Markers

Git uses special markers to identify conflicting content.

```text
<<<<<<< HEAD
Changes in the current branch
=======
Changes in the incoming branch
>>>>>>> feature
```

**Meaning:**

- `<<<<<<< HEAD` – Beginning of the current branch's conflicting section.
- `=======` – Separates the two versions.
- `>>>>>>> feature` – Marks the end of the incoming branch's section.

After resolving the conflict, these markers must be removed.

### Commands After Resolution

```bash
git add .
git commit -m "Resolve merge conflict"
```

## 10. Aborting a Merge

Sometimes a developer may want to cancel an ongoing merge operation.

Git provides the following command:

```bash
git merge --abort
```

This attempts to return the working tree and index to the state before the merge started.

It is useful when a merge cannot be completed as intended.

## 11. Working with Remote Branches

Remote branches represent branches available in a remote repository such as GitHub.

They help developers share their work and collaborate with other team members.

### Important Commands

**1. Fetch Remote Updates**

```bash
git fetch origin
```

Downloads updates from the remote repository without automatically merging them into the current branch.

**2. Push a New Branch**

```bash
git push -u origin feature
```

Uploads the feature branch to GitHub and sets its upstream tracking branch.

**3. View Remote Branches**

```bash
git branch -r
```

Displays remote-tracking branches.

**4. Delete a Remote Branch**

```bash
git push origin --delete feature
```

Deletes the specified branch from the remote repository.

**5. Update the Current Branch**

```bash
git pull
```

Fetches and integrates updates from the configured upstream branch.

## 12. GitHub Pull Requests

A Pull Request (PR) is a feature provided by GitHub that allows developers to propose changes from one branch to another.

It gives team members an opportunity to review the code before integrating it into the target branch.

### Steps Involved

1. Create a feature branch.
2. Make the required changes.
3. Commit the changes.
4. Push the branch to GitHub.
5. Open the repository on GitHub.
6. Create a Pull Request.
7. Review the proposed changes.
8. Approve and merge the Pull Request.

### Benefits of Pull Requests

- Supports code review.
- Improves collaboration.
- Helps identify errors before merging.
- Provides a discussion space for proposed changes.
- Maintains a record of development decisions.

## 13. Practical Implementation

The practical activities performed during the Git Branching and Merging session will be documented here.

The following activities will be included:

- Creating a new Git branch.
- Switching between branches.
- Making changes in separate branches.
- Committing branch-specific changes.
- Merging branches.
- Identifying and resolving merge conflicts.
- Pushing branches to GitHub.
- Creating and merging Pull Requests.

*Screenshots and step-by-step explanations will be added after completing the practical activities.*

## 14. Conclusion

Git branching and merging make software development more organized by allowing developers to work on separate features without disturbing the main project. Branching supports independent development, while merging brings completed changes together. Understanding these operations and resolving merge conflicts are essential skills for collaborative software development and DevSecOps workflows.
