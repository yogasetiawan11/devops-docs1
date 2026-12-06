## The Diffrence Between Git Fetch and Pull 

In a real-world setup, this flow is not one-directional. Other developers will also be pushing changes, which means your local repository can become **out of sync with the remote**.

To handle this, Git provides the `git fetch` command.

When you run `git fetch`, Git connects to the remote repository and **downloads new commits and updates**, but importantly, it **does not modify your current working branch or files**. Instead, it updates **remote-tracking branches**, such as `origin/main`.

> By default, `git fetch` updates all remote-tracking branches configured for that remote (e.g., `origin/main`, `origin/dev`), not just the current branch.

This creates a clear separation:

* your **local branch (`main`)** → what you are currently working on
* **remote-tracking branch (`origin/main`)** → latest known state of the remote

After a fetch, these two can differ, and that difference allows you to **inspect changes before applying them**.


This is the key distinction:

* `git fetch` → download changes only
* `git pull` → download + apply (merge) changes

You should think of `git fetch` as a **safe, non-intrusive way to observe what has changed on the remote** before deciding what to do next.

---

### What Happens During `git pull`

When you run:

~~~bash
git pull
~~~

Git performs two steps:

**1. The Fetch Step**

By default, `git pull` first runs `git fetch` under the hood.

In most standard configurations, this updates **all remote-tracking branches** for that remote (e.g., `origin/main`, `origin/dev`), not just the current branch.

**2. The Merge/Rebase Step**

After fetching, Git integrates changes into the **currently checked-out branch**.

* If using default behavior → performs a **merge**
* If configured (`pull.rebase=true`) → performs a **rebase**

This step applies changes from the upstream branch (e.g., `origin/main`) into your local branch (`main`).
