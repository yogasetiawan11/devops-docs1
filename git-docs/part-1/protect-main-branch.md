## Protect the `main` Branch Using Rulesets (Production Setup)

So far, we were directly pushing changes to `main`. In real-world systems, this is **not allowed**.

`main` represents the **stable line of development**, a branch expected to always remain **releasable**. Any direct, unreviewed change can break builds, deployments, or impact other developers. As systems grow, relying on discipline is not enough, enforcement is required.

> **Note:** In our case, we protect `main` because it is the primary branch. In real systems, any branch representing a **stable or release line** (`main`, `develop`, `release/*`) can be protected using rulesets.

To enforce this, GitHub provides **rulesets**, which define how branches can be modified.

## Implement The Ruleset
Navigate to:

* **Settings → Rules → Rulesets → New ruleset**


**Configure the ruleset**

Define:

* **Ruleset name** → `protect-main`
* **Target branches** → `main`

This tells GitHub:

> “Apply these rules whenever someone tries to modify `main`”


Under rules, enable:

* **Require a pull request before merging**
* **Require approvals** (at least 1)
* **Block force pushes**
* (optional) **Require status checks to pass**

These controls enforce:

* no direct commits to `main`
* all changes must go through a **Pull Request**
* changes must be **reviewed and approved**

