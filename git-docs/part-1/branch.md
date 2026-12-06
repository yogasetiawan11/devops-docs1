## What is a Branch?

A branch in Git represents an independent line of development.

Internally, a branch is a lightweight pointer to the latest commit (branch tip). When new commits are created, the branch pointer simply moves forward to the new commit.

When a new branch is created, it points to the same commit as the branch it was created from. From that point onward, it evolves independently as new commits are added.

## Why Create a Branch?

In real-world projects, applications, and microservices, there is always a primary branch (commonly named main, master, trunk, release, etc.).

This branch represents the latest stable and production-ready state of the codebase. Since it contains working code, making direct changes to it is risky, as incomplete or untested changes can break the application.

For this reason, in most production environments, the primary branch is protected:

- Direct commits are not allowed
- Changes must go through a review process (Pull Request / Merge Request)

Instead of working directly on the primary branch, developers create separate branches (such as feature or bugfix branches) to implement changes in isolation.

## Command Usecases For Mantaining the Branches:
## Check Existing Branches

First, check which branches currently exist in the repository.
```sh
git branch
```

Example output:
```sh
* master
```

The * indicates the current branch you are working on.

## Create and Switch to a Feature Branch (Understanding HEAD)

When starting new work, developers usually create a feature branch.

Create and switch to a branch in one command:
```sh
git checkout -b feature/login
```

Verify the branches:
```sh
git branch
```

Example output:
```sh
* feature/login
  master
```

The * indicates the current branch.

## Add Work on the Feature Branch

Now we begin implementing the login feature, which is why we created the feature/login branch.

Create a new file and commit the change:
```sh
git checkout feature/login
echo "Login feature implementation started" > login.txt
git add login.txt
git commit -m "feat: implement login functionality"
```

When this commit is created, Git records a new snapshot of the project.

Conceptually the repository now looks like:

```sh
A --- B --- C   (master)
            \
             D   (feature/login)

```

Commit D represents the new change introduced by the login feature.

## Switch Back to the Master Branch

Switch back to the primary branch:
```sh
git checkout master
```
