# Multiple GitHub Accounts on One Windows Machine (SSH Setup Guide)

**A complete, beginner-friendly guide to using a Personal GitHub account and a Company GitHub account on the same laptop — without logging in and out.**

| | |
|---|---|
| **Operating System** | Windows 11 |
| **Terminal** | Git Bash |
| **Authentication Method** | SSH |
| **Accounts Covered** | Personal GitHub + Company GitHub |
| **Audience** | Complete beginners — no prior Git or SSH knowledge required |

---

## Table of Contents

1. Introduction
2. Install Git
3. Generate SSH Keys
4. Verify Keys
5. Add Keys to GitHub
6. Create SSH Config
7. Test SSH
8. Git Configuration
9. Configure Personal Identity
10. Configure Company Repository
11. HTTPS vs SSH
12. Cloning Repositories
13. Creating a New Company Project
14. Working Daily
15. Switching Between Personal and Company
16. Common Mistakes
17. Troubleshooting
18. Best Practices
19. Summary (Cheat Sheet)
20. FAQ

---

## Chapter 1 – Introduction

### 1.1 Why developers use multiple GitHub accounts

Most developers eventually need two identities on GitHub:

- A **Personal account** — used for personal projects, learning, open source, and side projects.
- A **Company account** — used for work assigned by an employer or client, tied to a company email address.

Keeping these separate matters because companies often require that all work commits show a company email address (for legal, compliance, or audit reasons), while personal projects should show your personal identity. Mixing them up can cause embarrassing or even serious problems, such as a work commit showing your personal email, or a personal project accidentally being pushed with your company identity.

### 1.2 Problems with HTTPS authentication

Many beginners start with HTTPS because it feels simpler — you clone a repository using a link like `https://github.com/owner/repo.git`. However, HTTPS causes real pain once you have two accounts:

- GitHub only lets you stay logged into **one account's credentials** at a time inside Windows Credential Manager (unless you constantly overwrite them).
- Every time you switch accounts, you may be asked to log in again, or you accidentally push using the wrong account's cached credentials.
- Personal access tokens (PATs) expire and must be regenerated and re-entered.
- There is no clean way to say "use Account A for this folder, Account B for that folder" using HTTPS alone.

### 1.3 Benefits of SSH

SSH (Secure Shell) solves this problem completely. Instead of typing a username and password (or token) every time, your computer proves who you are using a **cryptographic key pair**. Each GitHub account can be linked to a *different* SSH key. Once set up:

- You never type a password or token again.
- Each folder/repository automatically uses the correct account, silently and instantly.
- There is no "logging in and out." Both accounts are always active at the same time.

### 1.4 Benefits of using SSH aliases

Normally, both your personal and company GitHub accounts live at the same address: `github.com`. SSH has no built-in way to know "use key A for this account and key B for that account" if both point to the same host name. The fix is an **SSH alias** — a nickname you create yourself (for example `github-personal` and `github-company`) that secretly points to `github.com` but tells SSH exactly which key to use. This is the single most important trick in this entire guide.

### 1.5 Real-world workflow

Once set up, a typical day looks like this:

1. You work on a personal side project in `D:\Projects\MyBlog`. You run `git push`. SSH quietly uses your personal key. GitHub sees your personal account.
2. You switch terminal windows to `D:\Work\CompanyApp`. You run `git push`. SSH quietly uses your company key. GitHub sees your company account.
3. You never typed a password, never logged out, and never had to think about which account was "active." Git figured it out automatically because of how the folder was configured.

### 1.6 Final architecture diagram

```text
                    Windows Laptop
                          │
        ┌─────────────────┴─────────────────┐
        │                                   │
 Personal GitHub                    Company GitHub
 Deepak8260                     DeepakMohanty-uGSOT
        │                                   │
 id_ed25519                  id_ed25519_company
        │                                   │
        └────────────── SSH Config ─────────┘
```

Read this diagram as: one laptop holds two separate private keys. Each key is registered with a different GitHub account. An SSH config file sits in the middle and decides which key to use for which alias.

> **Note:** Nothing in this guide requires you to uninstall or reset anything you already have. It is safe to follow from a completely fresh machine or from one that already has Git installed.

---

## Chapter 2 – Install Git

### 2.1 Download Git

Go to [git-scm.com](https://git-scm.com/download/win) and download the Windows installer. This also installs **Git Bash**, the terminal used throughout this guide.

### 2.2 Install Git

Run the downloaded `.exe` file. The default options offered by the installer are safe for beginners — you can click "Next" through the entire wizard. The important components (Git Bash, Git GUI, and the OpenSSH client) are included by default.

### 2.3 Verify installation

Open **Git Bash** (search for it in the Windows Start menu) and run:

```bash
git --version
ssh -V
```

**Expected output (versions may differ):**

```
git version 2.44.0.windows.1
OpenSSH_9.5p1, OpenSSL 3.1.4
```

> **Tip:** If either command says "command not found," close and reopen Git Bash, or restart your computer. This refreshes Windows' list of installed programs.

---

## Chapter 3 – Generate SSH Keys

### 3.1 What is SSH?

SSH (Secure Shell) is a method computers use to talk to each other securely over the internet. GitHub uses SSH as a way to confirm "this really is Deepak's computer" without ever transmitting a password.

### 3.2 What is a key pair?

Instead of a password, SSH uses two mathematically linked files called a **key pair**:

- **Private key** — stays on your computer forever. It is your secret proof of identity. **Never share this file with anyone, ever, under any circumstance.**
- **Public key** — safe to share. You upload this to GitHub. GitHub uses it to check that whoever is connecting owns the matching private key.

Think of the public key as a padlock you hand out to everyone, and the private key as the only key that opens it. Anyone can lock something with the padlock, but only you can unlock it.

### 3.3 Generate the personal key

In Git Bash, run:

```bash
ssh-keygen -t ed25519 -C "personal_email@example.com"
```

You will be asked a series of questions. Here is what each one means:

| Prompt | What it means | Recommended answer |
|---|---|---|
| `Enter file in which to save the key` | Where to save the key pair | Type `~/.ssh/id_ed25519` (see below) |
| `Enter passphrase` | An optional password that locks the private key itself | Beginners can press Enter for none; production setups should use one |
| `Enter same passphrase again` | Confirms the passphrase | Repeat what you typed above |

When asked for the filename, type exactly:

```
~/.ssh/id_ed25519
```

### 3.4 Generate the company key

Run the same command again, using your company email:

```bash
ssh-keygen -t ed25519 -C "company_email@example.com"
```

This time, when asked for the filename, type:

```
~/.ssh/id_ed25519_company
```

> **Warning:** If you save both keys with the exact same filename, the second one will overwrite the first, and you will lose access to whichever account was set up first. Always double-check the filename prompt.

> **Note on `-t ed25519`:** This tells `ssh-keygen` to use the Ed25519 algorithm, which is modern, fast, and recommended by GitHub over the older RSA algorithm.

---

## Chapter 4 – Verify Keys

Check that both key pairs now exist:

```bash
ls -la ~/.ssh
```

**Expected output:**

```
id_ed25519
id_ed25519.pub

id_ed25519_company
id_ed25519_company.pub
```

### What each file means

| File | Purpose |
|---|---|
| `id_ed25519` | Personal **private** key — never share |
| `id_ed25519.pub` | Personal **public** key — safe to upload to GitHub |
| `id_ed25519_company` | Company **private** key — never share |
| `id_ed25519_company.pub` | Company **public** key — safe to upload to GitHub |

> **Tip:** Any file *without* `.pub` is private. Any file *with* `.pub` is public and shareable.

---

## Chapter 5 – Add Keys to GitHub

### 5.1 Add the personal key

Copy the personal public key to your clipboard:

```bash
cat ~/.ssh/id_ed25519.pub
```

This prints one long line of text starting with `ssh-ed25519`. Select and copy the entire line.

Now, in your browser, log in to your **personal** GitHub account and navigate:

```
Settings
  ↓
SSH and GPG Keys
  ↓
New SSH Key
```

Paste the copied key into the "Key" field, give it a recognizable title (for example, "Personal Laptop"), and click **Add SSH key**.

### 5.2 Add the company key

Copy the company public key:

```bash
cat ~/.ssh/id_ed25519_company.pub
```

Log in to your **company** GitHub account (in a different browser profile or after logging out of the personal one) and repeat the same steps: **Settings → SSH and GPG Keys → New SSH Key**. Paste the company public key.

### 5.3 What GitHub actually stores

GitHub only stores your **public** key. It never sees, asks for, or stores your private key. When you later connect, GitHub sends a small challenge that only your matching private key can answer correctly — proving your identity without ever transmitting the key itself.

---

## Chapter 6 – Create SSH Config

The SSH config file is the "traffic controller" that decides which key to use for which alias. Create or open it with:

```bash
nano ~/.ssh/config
```

Paste in the following content:

```text
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host github-company
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_company
    IdentitiesOnly yes
```

Save and exit (in `nano`, press `Ctrl + O`, then `Enter`, then `Ctrl + X`).

### Line-by-line explanation

| Line | Meaning |
|---|---|
| `Host github-personal` | A nickname (alias) you invent. You will type this instead of `github.com` when connecting to your personal account. |
| `HostName github.com` | The real server address SSH should actually connect to. Both blocks use `github.com` because both accounts live on GitHub's servers. |
| `User git` | GitHub requires the SSH username to always be the literal word `git`, regardless of your actual GitHub username. |
| `IdentityFile ~/.ssh/id_ed25519` | Tells SSH exactly which private key file to use for this alias. |
| `IdentitiesOnly yes` | Forces SSH to use *only* the key listed above, instead of trying every key it can find. Without this line, SSH might accidentally try the wrong key first and get rejected. |
| `Host github-company` | The second alias, used for company work. |
| Remaining lines | Same meaning as above, but pointing to the company private key. |

> **Tip:** You can name the aliases anything you like (`work`, `home`, `client-a`) — GitHub never sees these names. They only exist locally on your computer.

---

## Chapter 7 – Test SSH

Test the personal alias:

```bash
ssh -T git@github-personal
```

**Expected output:**

```
Hi Deepak8260! You've successfully authenticated, but GitHub does not provide shell access.
```

Test the company alias:

```bash
ssh -T git@github-company
```

**Expected output:**

```
Hi DeepakMohanty-uGSOT! You've successfully authenticated, but GitHub does not provide shell access.
```

> **Note:** The first time you connect to a brand-new host, SSH will ask: `Are you sure you want to continue connecting (yes/no)?`. Type `yes` and press Enter. This confirms you trust GitHub's server identity, and SSH remembers this decision permanently in a file called `known_hosts` — which is exactly why this test is only ever needed **once per alias**. After that, SSH already trusts the connection and skips this question forever.

---

## Chapter 8 – Git Configuration

Git stores your identity (name and email) so that every commit you make is labeled with "who made this change." There are two levels of configuration:

| Command | Scope | Stored in |
|---|---|---|
| `git config --global` | Applies to **every** repository on your machine, unless overridden | `~/.gitconfig` |
| `git config` (no `--global`) | Applies only to the **current** repository | `.git/config` inside that repository |

### Precedence rule

Git always checks the **local** (`.git/config`) setting first. If a value exists there, it wins. If not, Git falls back to the **global** (`~/.gitconfig`) setting. This is the mechanism that makes multi-account setups possible: you set your personal identity globally, then override it locally inside each company repository.

---

## Chapter 9 – Configure Personal Identity

Set your global (default) identity to your personal details, since most of your machine's repositories will likely be personal:

```bash
git config --global user.name "Deepak Kumar Mohanty"
git config --global user.email "kd.codegeek@gmail.com"
```

This becomes the default identity for any new repository, unless that specific repository later overrides it (see Chapter 10). Setting the **global** identity to your personal one is safer than the reverse — it means you will never accidentally leak your company email into a random personal open-source contribution.

---

## Chapter 10 – Configure Company Repository

Inside each company project's folder, run (without `--global`):

```bash
git config user.name "Deepak Kumar Mohanty"
git config user.email "deepak.mohanty@upgradsot.com"
```

### Why no `--global`

Leaving out `--global` tells Git "only apply this inside the current repository." This writes the setting into that repository's own `.git/config` file, which — as covered in Chapter 8 — takes priority over the global setting. The result: this one folder now uses your company email for every commit, while every other folder on your machine still uses your personal email.

> **Warning:** This command must be run **from inside** the company repository folder (after `cd`-ing into it). Running it elsewhere either does nothing useful or accidentally edits the wrong repository.

---

## Chapter 11 – HTTPS vs SSH

| | HTTPS | SSH |
|---|---|---|
| Example URL | `https://github.com/owner/repo.git` | `git@github.com:owner/repo.git` |
| Login method | Username + Personal Access Token | Cryptographic key pair |
| Multi-account support | Painful — one credential cache at a time | Effortless — one key per account |
| Expires? | Tokens expire periodically | Keys do not expire |
| Recommended for this guide | No | **Yes** |

SSH is preferred here because it lets each folder silently and permanently "remember" which account it belongs to via the SSH alias, with zero repeated logins.

---

## Chapter 12 – Cloning Repositories

### Personal

```bash
git clone git@github-personal:Deepak8260/MyRepo.git
```

### Company

```bash
git clone git@github-company:CompanyName/MyRepo.git
```

### Why we replace `github.com` with our alias

When you view a repository on GitHub.com and copy its SSH URL, it will always look like:

```
git@github.com:owner/repo.git
```

GitHub has no idea you have multiple accounts — it always shows the generic `github.com` address. To make SSH pick the correct key, you manually swap out `github.com` for the alias you created in Chapter 6 (`github-personal` or `github-company`). Everything after the colon (the owner and repository name) stays exactly the same.

### How SSH aliases work internally

When you run a `git` command using `github-company` as the host, Git hands the connection off to your system's SSH client. SSH checks `~/.ssh/config`, finds the `Host github-company` block, and silently substitutes in the real address (`github.com`) and the correct private key (`id_ed25519_company`) before connecting. Git itself never needs to know this translation happened — it just works.

---

## Chapter 13 – Creating a New Company Project

Complete step-by-step workflow for starting a brand-new company project from scratch:

```bash
mkdir Project
cd Project
git init
git config user.name "Deepak Kumar Mohanty"
git config user.email "deepak.mohanty@upgradsot.com"
git remote add origin git@github-company:CompanyName/Project.git
git add .
git commit -m "Initial commit"
git push -u origin main
```

### Explanation of every command

| Command | What it does |
|---|---|
| `mkdir Project` | Creates a new, empty folder named `Project`. |
| `cd Project` | Moves your terminal into that folder, so all following commands apply here. |
| `git init` | Turns this plain folder into a Git repository by creating a hidden `.git` subfolder that tracks history. |
| `git config user.name ...` | Sets the local (company) name for commits made in this repository only. |
| `git config user.email ...` | Sets the local (company) email for commits made in this repository only. |
| `git remote add origin ...` | Tells Git "the remote copy of this project lives at this address," using the company SSH alias. `origin` is just a conventional nickname for this remote address. |
| `git add .` | Stages every file in the folder, marking them as "ready to be committed." |
| `git commit -m "Initial commit"` | Creates the first permanent snapshot of your project, labeled with the message in quotes. |
| `git push -u origin main` | Uploads your commit to GitHub, onto the `origin` remote, on a branch named `main`. The `-u` flag remembers this pairing, so future pushes only need `git push`. |

---

## Chapter 14 – Working Daily

Once a project is fully set up, your everyday workflow is short:

```bash
git add .
git commit -m "message"
git push
```

| Command | What it does |
|---|---|
| `git add .` | Stages all changed files. |
| `git commit -m "message"` | Saves a snapshot with a description of what changed. |
| `git push` | Uploads the new snapshot(s) to GitHub. |

### Why SSH automatically chooses the correct key

The remote address stored inside this repository (from `git remote add origin ...`) already contains the correct alias (`github-personal` or `github-company`). Every time you push or pull, Git reads that stored address, hands it to SSH, and SSH looks up the matching config block automatically. You never choose a key manually — it was decided once, permanently, back when the remote was configured.

---

## Chapter 15 – Switching Between Personal and Company

```
Personal Project
  ↓
Uses Personal SSH
Uses Personal Email

Company Project
  ↓
Uses Company SSH
Uses Company Email
```

**No manual switching required.** Each folder independently remembers its own SSH alias (through its remote URL) and its own commit identity (through its local Git config). Simply `cd`-ing between folders is enough — Git and SSH handle the rest silently, every single time.

---

## Chapter 16 – Common Mistakes

| Mistake | Why it happens |
|---|---|
| Wrong email in commits | Global config was set to the wrong account, or local override was skipped |
| Wrong username shown on GitHub | Confusing the GitHub display name with the SSH alias |
| Using HTTPS instead of SSH | Copy-pasting the default clone URL from GitHub without switching to SSH |
| "Repository not found" | Using the wrong SSH alias for a private repository you don't have access to under that account |
| "Permission denied (publickey)" | The public key was never added to GitHub, or the wrong alias/key is being used |
| Wrong SSH alias in remote URL | Typing `github.com` instead of `github-personal` / `github-company` when cloning or adding a remote |
| Using global config accidentally for a company repo | Forgetting to run the **local** `git config` command inside the company folder |
| Incorrect remote URL | Typos in owner name or repository name |
| Commit author appears wrong after the fact | Local config was set *after* commits were already made |
| GitHub account mismatch | Adding the personal key to the company account, or vice versa |
| SSH test succeeds but commits show wrong account | SSH authentication and Git commit identity are two separate systems — fixing one does not fix the other |

---

## Chapter 17 – Troubleshooting

### `Permission denied (publickey)`

**Cause:** GitHub cannot match any of your keys to the account you're trying to reach.
**Fix:** Confirm the public key is uploaded to the correct GitHub account (Chapter 5), and confirm your `~/.ssh/config` alias points to the correct `IdentityFile` (Chapter 6). Re-test with `ssh -T git@github-personal` or `ssh -T git@github-company`.

### `Repository not found`

**Cause:** Either the repository name/owner is misspelled, or you are authenticating with an account that has no access to it.
**Fix:** Double-check the URL, and confirm you used the correct alias (personal vs. company) matching who actually owns or has access to that repository.

### `index.lock exists`

**Cause:** A previous Git command was interrupted (e.g., terminal closed mid-operation), leaving a leftover lock file.
**Fix:** Run:
```bash
rm -f .git/index.lock
```
Then retry your command.

### `src refspec main does not match any`

**Cause:** You tried to push a branch named `main`, but no commits exist yet on that branch (often because `git commit` was skipped or failed).
**Fix:** Make sure you have run `git add .` and `git commit -m "..."` successfully before pushing.

### `fatal: no upstream branch`

**Cause:** Git doesn't know which remote branch your local branch should push to.
**Fix:** Run:
```bash
git push -u origin main
```
The `-u` flag links your local branch to the remote one permanently, so plain `git push` works afterward.

### Author shows wrong GitHub account

**Cause:** Local `user.email` was never set (or was set after committing), so Git fell back to the global (personal) email inside a company repository.
**Fix:** Set the correct local config (Chapter 10), then fix already-made commits with:
```bash
git commit --amend --reset-author --no-edit
```

---

## Chapter 18 – Best Practices

- ✔ Always use SSH instead of HTTPS for multi-account setups.
- ✔ Keep your **global** Git config set to your personal identity.
- ✔ Set the **local** Git config to your company identity inside every company repository.
- ✔ Never share, email, upload, or commit your private key files.
- ✔ Always verify which email address is verified and visible on each GitHub account.
- ✔ Use your real name in Git config, not a GitHub username, for clarity in commit history.
- ✔ Always clone using the correct SSH alias, never the raw `github.com` address.
- ✔ Keep `~/.ssh/config` well-organized and commented as you add more accounts.
- ✔ Back up your `~/.ssh` folder securely (for example, in a password manager or encrypted drive) in case your laptop is lost or reset.

---

## Chapter 19 – Summary (Cheat Sheet)

### Setup

```bash
ssh-keygen -t ed25519 -C "personal_email@example.com"
ssh-keygen -t ed25519 -C "company_email@example.com"
```

### Testing

```bash
ssh -T git@github-personal
ssh -T git@github-company
```

### Configuration

```bash
git config --global user.name "Your Name"
git config --global user.email "personal_email@example.com"

git config user.name "Your Name"
git config user.email "company_email@example.com"
```

### Clone

```bash
git clone git@github-personal:Owner/Repo.git
git clone git@github-company:Owner/Repo.git
```

### Commit

```bash
git add .
git commit -m "message"
```

### Push

```bash
git push -u origin main
git push
```

### Troubleshooting

```bash
rm -f .git/index.lock
git commit --amend --reset-author --no-edit
```

---

## FAQ

**Q: Do I need two computers or two Windows user accounts?**
No. Both GitHub accounts run from the same Windows login, the same terminal, and the same `.ssh` folder.

**Q: Do I ever need to log out of GitHub in the browser?**
No, and after this setup, you rarely need the browser at all for daily Git work — SSH replaces the login step entirely.

**Q: Can I add a third account later (e.g., a freelance client)?**
Yes. Repeat Chapters 3, 5, and 6: generate a new key pair, add its public key to that account, and add a new `Host` block in `~/.ssh/config` with a new alias.

**Q: What if I forget to set the local email in a company repository?**
Your commits will silently use the global (personal) email instead. Always double check with `git config user.email` while inside the repository before your first commit.

**Q: Is a passphrase required on the SSH key?**
No, but it is recommended for company keys as an extra layer of protection in case your laptop is ever lost or stolen.

---

*End of document.*
