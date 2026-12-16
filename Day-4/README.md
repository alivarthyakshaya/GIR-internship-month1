#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# Day 4 – Git Fundamentals

## 1. Introduction and Learning Objectives

The objective of this session is to understand Git, GitHub and the basic concepts of version control. Git helps developers track project changes, maintain different versions of files and collaborate efficiently.

Topics covered:

- Introduction to Version Control Systems.
- Understanding Git and GitHub.
- Installing and configuring Git.
- Creating and managing repositories.
- Basic Git commands.
- Staging and committing changes.
- Working with branches.
- Merging branches.
- Connecting local and remote repositories.
- Understanding GitHub collaboration.

## 2. Understanding Version Control

Version Control is a system used to record and manage changes made to files over time.

It allows developers to maintain different versions of a project and return to an earlier version whenever required.

<img width="1192" height="567" alt="image" src="https://github.com/user-attachments/assets/706cfdae-b95e-407e-831b-f1767b6e4722" />


### Why is Version Control Important?

- **Change Tracking:** Records modifications made to project files.
- **Version Management:** Maintains the history of a project.
- **Collaboration:** Allows multiple developers to work on the same project.
- **Recovery:** Helps restore previous versions when mistakes occur.
- **Accountability:** Helps identify who made particular changes.

### Types of Version Control Systems

| Type | Description |
|---|---|
| Local Version Control | Stores file versions on the local computer. |
| Centralized Version Control | Maintains a central server containing project versions. |
| Distributed Version Control | Provides each developer with a local copy of the repository and its history. |

Git is an example of a Distributed Version Control System (DVCS).

## 3. Git and GitHub

Although Git and GitHub are commonly used together, they serve different purposes.

### Git

Git is a free and open-source distributed version control system used to track changes in source code.

It allows developers to:
- Maintain project history.
- Create branches.
- Compare file changes.
- Revert unwanted modifications.
- Work on projects offline.

### GitHub

GitHub is a cloud-based platform used to host Git repositories.

It provides features such as:
- Repository hosting.
- Team collaboration.
- Pull requests.
- Issue tracking.
- Code reviews.
- Project management.

### Difference Between Git and GitHub

| Git | GitHub |
|---|---|
| A version control tool. | A cloud-based hosting platform. |
| Works locally on a computer. | Provides online repository hosting. |
| Tracks changes in files. | Helps share and collaborate on projects. |
| Uses commands such as `commit` and `branch`. | Provides features such as pull requests and issues. |

## 4. Installing and Configuring Git

Git must be installed before using Git commands.

After installation, users should configure their identity so that Git can associate commits with the correct author.

### Basic Configuration Commands

```bash
git --version
```
Displays the installed Git version.

```bash
git config --global user.name "Your Name"
```
Sets the username for Git commits.

```bash
git config --global user.email "your-email@example.com"
```
Sets the email address associated with commits.

```bash
git config --list
```
Displays the current Git configuration.

**Note:** The global configuration applies to all repositories for the current user unless overridden by repository-specific settings.

## 5. Git Repository

A repository (repo) is a storage location where project files and their version history are maintained.

Git repositories are of two types:

- **Local Repository:** Stored on the user's computer.
- **Remote Repository:** Hosted on an online platform such as GitHub.

### Creating a Repository

A new repository can be initialized using:

```bash
git init
```

This command initializes Git tracking in the current directory and creates a hidden `.git` folder.

The `.git` directory stores the repository's configuration, objects and version history.

### Checking Repository Status

```bash
git status
```

Displays the current state of the working directory and staging area.

## 6. Basic Git Commands

Git provides several commands to manage files and track project changes.

| Command | Purpose |
|---|---|
| `git init` | Creates a new Git repository. |
| `git status` | Shows the current repository status. |
| `git add filename` | Adds a specific file to the staging area. |
| `git add .` | Stages all changes in the current directory. |
| `git commit -m "message"` | Saves staged changes as a commit. |
| `git log` | Displays commit history. |
| `git diff` | Shows unstaged changes. |
| `git clone URL` | Creates a local copy of a remote repository. |
| `git branch` | Lists local branches. |
| `git checkout branch-name` | Switches to another branch. |
| `git push` | Uploads local commits to a remote repository. |
| `git pull` | Fetches and integrates remote changes. |

## 7. Understanding the Git Workflow

Git follows a basic workflow when changes are made to a project.

The workflow mainly consists of three areas:

### A. Working Directory

This is the folder where project files are created, modified or deleted.

### B. Staging Area

The staging area contains changes selected for the next commit.

The `git add` command moves changes into this area.

### C. Local Repository

The local repository stores committed changes and maintains the project's history.

The `git commit` command records the staged changes.

### Basic Workflow

```bash
git init
git add .
git commit -m "Initial commit"
```

**Workflow Explanation:**

1. Create or modify files in the working directory.
2. Use `git add` to select changes.
3. Use `git commit` to save the changes.
4. Continue making changes and create additional commits when required.

## 8. Git Commits and History

A commit is a saved snapshot of the staged changes in a Git repository.

Each commit contains information such as:

- Commit ID (hash).
- Author information.
- Date and time.
- Commit message.
- Reference to its parent commit.

### Common Commit Commands

```bash
git commit -m "Add project files"
```
Creates a commit with a descriptive message.

```bash
git log
```
Displays detailed commit history.

```bash
git log --oneline
```
Displays commit history in a compact format.

```bash
git show
```
Displays information about a particular commit.

Writing meaningful commit messages makes it easier to understand the changes made throughout a project.

## 9. Branching in Git

A branch is an independent line of development within a repository.

Branches allow developers to work on new features or fix bugs without directly modifying the main development branch.

### Advantages of Branching

- Supports parallel development.
- Keeps new features separate from existing code.
- Makes experimentation safer.
- Simplifies collaboration among developers.

### Common Branch Commands

```bash
git branch
```
Displays the available local branches.

```bash
git branch feature
```
Creates a new branch named `feature`.

```bash
git switch feature
```
Switches to the specified branch.

```bash
git switch -c new-feature
```
Creates a new branch and switches to it.

```bash
git branch -d feature
```
Deletes a merged local branch.

## 10. Merging Branches

Merging is the process of combining changes from one branch into another.

For example, after completing work on a feature branch, its changes can be merged into the main branch.

### Basic Merge Process

```bash
git switch main
git merge feature
```

**Explanation:**

1. Switch to the branch that should receive the changes.
2. Execute the merge command.
3. Git combines the changes from the specified branch.
4. Verify the merged files and commit history.

### Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes from different branches.

This commonly happens when different branches modify the same part of a file.

**Steps to Resolve a Merge Conflict:**

1. Identify the files containing conflicts.
2. Open the affected files.
3. Review the conflicting changes.
4. Edit the file to keep the intended content.
5. Stage the resolved files using `git add`.
6. Complete the merge by creating a commit if required.

## 11. Working with Remote Repositories

A remote repository is a version of the project hosted on an online platform such as GitHub.

It allows developers to share code and synchronize changes between local and remote repositories.

### Common Remote Commands

**1. Adding a Remote Repository**

```bash
git remote add origin <repository-url>
```

Connects the local repository to a remote repository named `origin`.

**2. Viewing Remote Connections**

```bash
git remote -v
```

Displays the configured remote repository URLs.

**3. Pushing Changes**

```bash
git push origin main
```

Uploads local commits from the main branch to the remote repository.

**4. Pulling Changes**

```bash
git pull origin main
```

Fetches changes from the remote main branch and integrates them into the current branch.

**5. Fetching Changes**

```bash
git fetch origin
```

Downloads updates from the remote repository without automatically merging them into the current branch.

## 12. Cloning a Repository

Cloning is the process of creating a local copy of an existing remote repository.

It downloads the project files and repository history to the local computer.

### Command

```bash
git clone <repository-url>
```

### Benefits of Cloning

- Provides access to existing project files.
- Allows developers to work on a local copy.
- Helps contribute to shared projects.
- Maintains the repository's commit history.

## 13. Git Ignore

The `.gitignore` file specifies files and directories that Git should ignore.

These files will not be included in Git's normal untracked-file listings or staged automatically.

### Common Examples

```gitignore
# Environment files
.env

# Python cache
__pycache__/

# Log files
*.log

# Dependency folders
node_modules/

# Temporary files
*.tmp
```

### Importance of .gitignore

- Prevents unnecessary files from being tracked.
- Keeps repositories organized.
- Helps avoid uploading sensitive configuration files.
- Reduces unwanted files in the repository.

**Important:** Adding a file to `.gitignore` does not automatically stop tracking it if it has already been committed.

## 14. Practical Implementation

The practical activities performed during the Git Fundamentals session will be documented here.

The following activities will be included:

- Installing and configuring Git.
- Creating a local repository.
- Initializing Git using `git init`.
- Adding and committing files.
- Viewing commit history.
- Creating and switching branches.
- Merging branches.
- Connecting a local repository to GitHub.
- Pushing changes to a remote repository.

*Screenshots and practical explanations will be added after completing the activities.*

## 15. Conclusion

Git is an essential tool in software development because it helps maintain project history, manage changes and support collaboration. GitHub extends these capabilities by providing an online platform for hosting and sharing repositories. Understanding Git commands, commits, branches and remote repositories provides a strong foundation for working with collaborative development and DevSecOps workflows.
