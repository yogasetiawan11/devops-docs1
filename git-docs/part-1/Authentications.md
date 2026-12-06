
# Authentication Methods for Git CLI

When interacting with a remote repository via the Git CLI, authentication is performed using one of two primary mechanisms. These are not separate from the CLI, but the underlying protocols used by Git to securely communicate with remote systems.
## 1. SSH (Typically for Humans)
SSH is based on a public-private key pair, where your machine is registered with the remote system using a public key, and authentication is performed using the corresponding private key.

  -  Authentication model: Asymmetric key-based challenge-response authentication, where the server verifies possession of the private key without it ever being transmitted over the network
  -  User type: Developers and DevOps engineers working interactively, typically mapped to individual user identities on platforms like GitHub
  -  Developer experience: Seamless, no repeated prompts due to SSH agent caching; supports high-frequency operations like push, pull, fetch without re-authentication overhead
   - Security: Strong cryptographic guarantees with no shared secrets; resistant to phishing, credential replay, and man-in-the-middle attacks when host verification is enforced
  -  Access model: Keys are associated with a user account, not just a machine; access is implicitly tied to repository permissions granted to that user
   - Agent support: SSH agents (ssh-agent) securely hold decrypted keys in memory, enabling reuse without exposing private keys or repeatedly entering passphrases
   - Enterprise controls: Keys can be centrally audited, rotated, and revoked; organizations often enforce policies around key types, expiration, and usage

Best Practices (Industry):

 -  Use passphrase-protected SSH keys to protect against local key theft
 -  Prefer modern algorithms (e.g., ed25519 over RSA) for stronger security and performance
 -  Avoid sharing keys across users or systems to maintain accountability
 -  Regularly rotate and remove unused keys to reduce attack surface
 -  Enforce host key verification to prevent MITM attacks
-   Use hardware-backed keys (e.g., security tokens) in high-security environments

## 2. Tokens (Typically for Systems)

Tokens are generated credentials used in place of passwords, designed for controlled, auditable, and programmatic access over HTTPS.

 - Authentication model: Bearer token-based authentication where each request includes a token, and possession of the token is sufficient for access (no additional proof required)
 - User type: CI/CD pipelines, automation tools, scripts, integrations, and non-interactive systems; may represent either a user or a service identity
 - Access control: Fine-grained and explicitly scoped permissions (repository-level, organization-level, or action-specific such as read, write, admin)
 - Security: Can be short-lived, rotated, and revoked; reduces reliance on long-lived static credentials and limits blast radius on compromise
 - Auditability: Every action performed using a token is logged and can be traced back to the issuing identity or system, enabling compliance and monitoring
 - Transport: Works over HTTPS (port 443), making it compatible with restricted networks, proxies, and enterprise firewall policies

Types of Tokens (Common in Industry):

- Personal Access Tokens (PAT)
- Fine-grained tokens (repo-scoped with explicit permissions)
- Service account tokens (non-human identities for automation)
- Short-lived tokens via OIDC federation (modern best practice, issued dynamically at runtime)

Best Practices (Industry):

- Prefer short-lived and dynamically generated tokens over long-lived static credentials
- Follow least privilege principle by granting only the minimum required permissions
- Never hardcode tokens in code, scripts, or repositories
- Store in secure systems (secrets managers, vaults, CI/CD secret stores)
- Rotate frequently and monitor usage for anomalies
- Mask tokens in logs and outputs to prevent accidental exposure

How SSH and Tokens Are Used in Practice

In real-world environments, the choice between SSH and tokens is not fixed. It depends on organizational policies, scale, and security requirements.

In real-world environments, the choice between SSH and tokens is influenced less by developer preference and more by organizational security policies, identity integration, and scalability requirements.

    Developers may use HTTPS with tokens instead of SSH in environments where authentication is integrated with central identity providers (IdPs). In such setups (common in GitHub and GitLab), access is governed by SSO, MFA, and conditional access policies, making token-based authentication easier to enforce, audit, and centrally control than SSH keys.

    While CI/CD systems can use SSH via deploy keys, this approach has both advantages and limitations:

    Advantages:
        Scoped to a single repository, reducing blast radius if compromised
        Simple to configure for isolated automation use cases

    Limitations:
        Limited to repository-level access (no fine-grained, action-level permissions)
        Not tied to a user or centralized identity, making auditing and ownership less clear
        Do not integrate naturally with centralized identity providers (IdPs)
        Often lack strong protection mechanisms (e.g., passphrase usage is uncommon in automation)
        Difficult to manage, rotate, and scale across multiple repositories and pipelines


## Step 1: Generate SSH Keys & Connect to GitHub
> **Reference:** For a complete step-by-step guide, refer to the official GitHub documentation:
> [https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=mac](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=mac)

Before our local machine can push code to GitHub, we must establish **trust between our machine and GitHub**. This trust ensures that when our machine attempts to perform operations like `git push` or `git pull`, GitHub can verify that the request is coming from an authorized source.

This trust is established using **SSH keys**.

---

### Generate SSH Key

Run:

~~~bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/yogaw_github_ed25519
~~~

This command generates a **public-private key pair**.

* The **private key** remains on your machine and must never be shared.
* The **public key** is added to GitHub, allowing GitHub to recognize your machine.

Let us understand the flags:

* **`-t ed25519`**
  Specifies the type of key to generate. Ed25519 is a modern, secure, and recommended algorithm.

* **`-C`**
  Adds a comment to the key. This is simply metadata used for identification and is not limited to email addresses. In practice, developers use their email so platforms like GitHub can associate the key with their account.

* **`-f`**
  Specifies the file name and location of the key. This becomes especially important when managing multiple keys.

> **Note:** The value passed with `-C` does not play any role in authentication. It is only used for identification.

---


### Add Key to SSH Agent

In the previous step, we generated an SSH key, which is stored as a **private key file on our system**.
However, SSH does not always know **which key to use** for authentication with a remote like GitHub, especially when multiple private keys exist on the same machine.

By default, SSH can:

* use keys from the **SSH agent (memory)**
* fall back to **default identity files on disk** (e.g., `~/.ssh/id_ed25519`, `id_rsa`)

This creates two practical challenges:

* SSH may try **multiple keys sequentially**, leading to ambiguity
* Passphrase-protected keys would require **repeated manual entry**

---

To solve this, SSH uses a background process called the **SSH agent**, which loads private keys into memory and makes them available to SSH clients during authentication.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/cwvj_github_ed25519
```

* **`ssh-agent`** → Starts a background process that manages keys
* **`ssh-add`** → Loads your private key into the agent for use during authentication

---

#### Verify Loaded Keys

```bash
ssh-add -l
```

* Lists all keys currently loaded in the SSH agent
* Confirms whether your key is **available for authentication**

Example output:

```text
256 SHA256:abc123... ~/.ssh/yogaw_github_ed25519 (ED25519)
```

If no keys are loaded:

```text
The agent has no identities.
```

→ This means your key is **not currently in memory**, and you need to run `ssh-add` again

### What Actually Happens During Authentication

When you run:

```bash
git push
```

Git establishes an SSH connection to:

```bash
git@github.com
```

During this process:

1. SSH first checks if an **SSH agent** is running
2. If present, it tries **keys loaded in the agent**
3. If needed, it may also try **default identity files from disk**
4. The server checks if any presented key matches a registered user
5. If a match is found, authentication succeeds

> **Important:** SSH does **not send the private key**. It uses it to **sign a challenge**, proving identity.

---

Without the SSH agent:

* authentication can still work
* but SSH may:

  * prompt repeatedly for passphrase
  * try multiple keys sequentially
  * hit server-side limits (too many failed attempts)

---

**Remove Key from SSH Agent (if needed)**

```bash
# Option 1: Remove specific key
ssh-add -d ~/.ssh/cwvj_github_ed25519

# Option 2: Remove all loaded keys
ssh-add -D
```

---

### Managing SSH Keys in Real-World Setups

At this point, your SSH setup works correctly for basic usage.
However, as soon as you move beyond a single repository or a single account, two common problems begin to surface.

---

#### 1. Keys are not persistent

The SSH agent stores keys **only in memory**, not on disk.

This means:

* when your system restarts, the agent process is reset
* all previously loaded keys are removed from memory
* your private key still exists on disk (`~/.ssh/...`), but is no longer actively used

As a result, even if your repository was working earlier, authentication may fail after a reboot until you manually run:

```bash
ssh-add ~/.ssh/cwvj_github_ed25519
```

---

### 2. Multiple keys create ambiguity

In real-world environments, it is common to have **multiple SSH keys**, for example:

* separate keys for personal and work GitHub accounts
* different keys across machines
* project-specific or organization-specific keys

A common pattern is:

> **one identity (account) → one SSH key**

---

Now consider:

```bash
git@github.com:CloudWithVarJosh/cwvj-git-practice.git
git@github.com:acme-corp/payment-service.git
```

If both accounts are configured on the same machine, SSH must decide:

> **Which private key should be used for this connection?**

---

By default, SSH behaves as follows:

> It tries keys from the SSH agent first, and may also try default identity files from disk until a match is found

---

#### Why this becomes a problem

Even though SSH tries keys sequentially, this introduces real issues:

* authentication becomes slower (multiple attempts)
* order of keys affects behavior (agent order + default identities)
* servers may reject connections after too many failed attempts
* debugging becomes difficult in multi-account setups

---

What we want instead is:

> **deterministic key selection** → a specific key is always used for a specific connection

---

> **Note:**
> By default, SSH may try multiple keys (agent + default files), which can cause ambiguity.
> Using `IdentitiesOnly yes` ensures only explicitly configured keys are used.

---

#### Solution: SSH Configuration

To address both persistence and ambiguity, we use:

```bash
~/.ssh/config
```

This file allows us to define **explicit rules for how SSH selects keys**.

---

Before writing config:

```bash
git@github.com
```

* `github.com` → remote host
* `git` → SSH user (not your GitHub username)

Your identity is determined by the **SSH key presented**, not the username.

---

#### What SSH Config Solves

* **Key selection** → correct key always used
* **Reduced ambiguity** → no trial-and-error
* **Better UX** → optional auto-loading into agent

> SSH config does not persist keys, but ensures **correct key selection**

---

#### Example: Single Account Setup

```bash
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/cwvj_github_ed25519
  AddKeysToAgent yes
```

---

#### Example: Multiple Accounts

```bash
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/personal_ed25519

Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/work_ed25519
```

---

Update remotes:

```bash
git@github-personal:CloudWithVarJosh/cwvj-git-practice.git
git@github-work:acme-corp/payment-service.git
```


> SSH keys establish **identity**, Git platforms enforce **authorization**, and SSH config ensures the **correct identity is used consistently**.

---


