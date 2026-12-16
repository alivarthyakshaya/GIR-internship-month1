#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 5 – Git Fundamentals: Understanding the Four Stages

## Overview

This session focused on the fundamentals of Git and how version control helps developers manage changes in their projects.

The main focus was understanding the four stages of Git: Working Directory, Staging Area, Local Repository and Remote Repository.

The practical workflow involved creating a repository, adding files, tracking changes, committing them and uploading the project to GitHub.

## Objectives

- Understand the purpose of version control.
- Learn the basic concepts of Git.
- Identify the four stages of Git.
- Initialize and manage a local repository.
- Stage and commit project changes.
- Connect a local repository to GitHub.
- Push committed changes to a remote repository.

## 1. Understanding Version Control

Version control is a method of maintaining and tracking changes made to files in a project.

It helps developers manage different versions of their work and provides a record of modifications over time.

<img width="1192" height="567" alt="Screenshot 2026-12-16 144308" src="https://github.com/user-attachments/assets/de8cee1c-8a6c-43d5-869a-318446be5f6c" />


### Importance of Version Control

- **Change History:** Keeps track of modifications made to project files.
- **Backup and Recovery:** Helps restore previously committed versions.
- **Team Collaboration:** Allows multiple developers to work on a shared project.
- **Organization:** Maintains a structured history of development activities.
- **Accountability:** Commit records help identify the changes made by contributors.

## 2. Introduction to Git

Git is a free and open-source Distributed Version Control System (DVCS).

It records changes made to files and stores them as commits in a repository. Developers can maintain their work locally and share it with others through remote platforms such as GitHub.

### Important Features of Git

- Tracks changes in source code.
- Maintains project history.
- Supports offline development.
- Allows developers to create branches.
- Helps combine contributions from multiple developers.
- Supports communication between local and remote repositories.

## 3. The Four Stages of Git

Git follows a workflow in which changes move through four main stages before they are shared with others.

<img width="697" height="433" alt="Screenshot 2026-12-16 202159" src="https://github.com/user-attachments/assets/0f4516eb-bb23-4381-9702-ffd96c2feb4a" />


### Stage 1 – Working Directory

The working directory is the folder where the project files are stored.

Whenever a file is created, edited or deleted, the modification initially appears in the working directory.

**Command:**

```bash
git status
```

This command displays the current repository status and identifies modified, untracked and staged files.

### Stage 2 – Staging Area

The staging area is an intermediate location where changes are selected before creating a commit.

The `git add` command is used to move changes from the working directory into the staging area.

**To stage a particular file:**

```bash
git add filename
```

**To stage all changes:**

```bash
git add .
```

To verify the staged files:

```bash
git status
```

Only the changes added to the staging area will be included in the next commit.

### Stage 3 – Local Repository

After staging the required files, the changes can be saved in the local repository using a commit.

A commit acts as a checkpoint in the project's development history.

**Command:**

```bash
git commit -m "Initial project commit"
```

The message should briefly describe the changes included in the commit.

To view the saved commit history:

```bash
git log --oneline
```

This displays the commits in a compact format.

### Stage 4 – Remote Repository

A remote repository is a version of the project hosted on an external platform such as GitHub.

It allows developers to upload their local commits and share their project with others.

**Command:**

```bash
git push origin main
```

This uploads the commits from the local `main` branch to the remote repository named `origin`.

### Summary of the Four Stages

| Stage | Description | Command |
|---|---|---|
| Working Directory | Create and modify project files. | `git status` |
| Staging Area | Select changes for the next commit. | `git add .` |
| Local Repository | Save changes as commits. | `git commit -m "message"` |
| Remote Repository | Upload commits to GitHub. | `git push origin main` |

## 4. Practical – Creating and Uploading a Git Repository

The following steps demonstrate how a project can be created locally and uploaded to GitHub.

### Step 1 – Create a Project Folder

Create a new folder named `git-demo` and navigate into it.

```bash
mkdir git-demo
cd git-demo
```

### Step 2 – Initialize the Repository

Initialize Git inside the project folder.

```bash
git init
```

This creates a local Git repository and generates a hidden `.git` directory to maintain repository information and history.

### Step 3 – Add Project Files

Create a README file as an example.

```bash
echo "# Git Demo Project" > README.md
```

The file is now present in the working directory.

### Step 4 – Check Repository Status

```bash
git status
```

Git displays the newly created file as an untracked file because it has not yet been added to the staging area.


### Step 5 – Move Files to the Staging Area

```bash
git add .
```

Check the status again:

```bash
git status
```

The file should now appear under changes to be committed.

### Step 6 – Commit the Changes

```bash
git commit -m "Initial commit"
```

This saves the staged files in the local repository.


### Step 7 – Connect to GitHub

Create a new repository on GitHub and copy its repository URL.

Connect the local repository to GitHub using:

```bash
git remote add origin <repository-url>
```

Replace `<repository-url>` with the actual URL of your GitHub repository.

To check the remote connection:

```bash
git remote -v
```

This displays the configured remote repository addresses.

### Step 8 – Push the Project to GitHub

If the current branch is named `main`, execute:

```bash
git push -u origin main
```

If the branch has a different name, rename it before pushing:

```bash
git branch -M main
git push -u origin main
```

The `-u` option establishes an upstream tracking relationship for future pushes.

### Step 9 – Verify the Uploaded Files

Use the following commands to check the repository:

```bash
git status
git log --oneline
git remote -v
```

Finally, open the GitHub repository and verify that the project files and commit history are visible.

## 5. Git Commands – Quick Reference

| Command | Function |
|---|---|
| `git init` | Initializes a Git repository. |
| `git status` | Displays the current repository status. |
| `git add filename` | Adds a selected file to staging. |
| `git add .` | Stages all changes. |
| `git commit -m "message"` | Saves staged changes locally. |
| `git log` | Displays commit history. |
| `git log --oneline` | Shows compact commit history. |
| `git remote -v` | Displays remote repository details. |
| `git remote add origin URL` | Connects a remote repository. |
| `git push origin main` | Uploads local commits to GitHub. |
| `git pull` | Fetches and integrates remote changes. |
| `git clone URL` | Copies a remote repository locally. |

## 6. Important Git Terminology

- **Version Control:** A method of recording and managing file changes.
- **Repository:** A location containing project files and their Git history.
- **Working Directory:** The folder where project modifications take place.
- **Staging Area:** The area where changes are selected before committing.
- **Commit:** A saved checkpoint representing staged changes.
- **Remote Repository:** A repository hosted on an online platform.
- **Origin:** The commonly used default name for a remote repository.
- **Main:** The primary branch used in this practical.
- **Push:** Transfers local commits to a remote repository.
- **Pull:** Retrieves and integrates changes from a remote repository.

## 7. Practical Implementation

The practical implementation screenshots will be added here after completing the activities.

The following operations will be documented:

1. Creating the `git-demo` project folder.
2. Initializing the Git repository using `git init`.
3. Creating and adding project files.
4. Checking the working directory using `git status`.
5. Moving files into the staging area using `git add`.

<img width="985" height="1067" alt="image" src="https://github.com/user-attachments/assets/84ae9c4e-8d68-46c3-bedc-031da551cf81" />

<img width="1146" height="867" alt="image" src="https://github.com/user-attachments/assets/f20e37ef-aa0d-471f-941b-1d7f8336a8e5" />

6. Committing changes to the local repository.
7. Viewing commit history using `git log`.

<img width="1130" height="676" alt="image" src="https://github.com/user-attachments/assets/56ecf2dc-356f-47ae-9c86-fbadef700609" />

8. Connecting the local repository to GitHub.
9. Checking the remote URL using `git remote -v`.
10. Pushing the project to GitHub using `git push origin main`.
11. Verifying the uploaded files on GitHub.

<img width="1388" height="678" alt="image" src="https://github.com/user-attachments/assets/21b17c2b-4063-4696-94f1-8fbb52ac6aa7" />


## 8. Conclusion

Git provides an effective way to track project modifications and maintain different versions of files. Understanding its four stages helps explain how changes move from the working directory to the staging area, local repository and finally to a remote repository. The practical exercise demonstrated how to initialize a repository, commit project files and upload them to GitHub. These fundamentals are useful for managing code and collaborating on software development projects.
