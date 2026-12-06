### Pull Requests and the Problem They Solve

A Pull Request is a mechanism through which a developer proposes changes from one branch to another, most commonly:

> `feature branch` → `main`

Here, `main` represents a **stable line of development**, a branch that is expected to always remain in a releasable state. Because of this, changes are not applied to it directly.

Instead, a developer creates a separate branch, makes changes in isolation, pushes that branch to the remote, and requests that those changes be reviewed and merged. This introduces a controlled entry point for all changes.

Without this model:

* changes go directly into `main`
* issues are discovered after integration
* debugging becomes reactive

With Pull Requests:

* changes are **reviewed before merging**
* issues are caught early
* the main branch remains stable
* collaboration becomes structured

This is the shift:

> we move from **pushing code** to **proposing and validating changes before they enter the system**

> **Note:** Git itself does **not have Pull Requests**. Pull Requests are provided by platforms like GitHub, GitLab, and Bitbucket. Git only understands branches and commits. A Pull Request is a **platform-level abstraction** built on top of branch comparison, diffs, and merges.


### How PR Approval Works in Practice

A Pull Request is not merged immediately. It must first be **approved**, and this typically happens in two ways depending on the system and team practices.

**1) Automated approval (CI-driven)**

A CI pipeline or automation runs checks on the proposed changes, such as:

* build validation
* tests
* linting or policy checks
* infrastructure validation

If all checks pass (green), the system allows the PR to be merged. If any check fails (red), the merge is blocked.

Here, approval is based on whether the change satisfies the **defined technical conditions**.

---

**2) Manual approval (human review)**

A reviewer examines the changes and approves the PR.

* could be a single approver or multiple
* reviewers are notified when a PR is raised
* approval is given after validating logic, design, and impact

Even in systems with strong automation, a manual approval step is often retained for **critical or production-impacting changes**.

