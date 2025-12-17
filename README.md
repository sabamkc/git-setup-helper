# Fix: Git Asking for SSH Passphrase on Every `git pull` (macOS)

This document provides a complete, end-to-end solution for resolving repeated SSH passphrase prompts when running Git commands such as `git pull`, `git fetch`, or `git push` on macOS.

---

## Problem Description

When Git is configured to use an SSH key protected by a passphrase and the SSH agent is not caching that key, Git will prompt for the passphrase on every operation.

This occurs when:
- The SSH agent is not running
- The correct SSH key is not loaded
- macOS Keychain is not configured
- Git is correctly using SSH but authentication is not persisted

---

## Prerequisites

- macOS
- Git installed
- GitHub repository accessed via SSH
- SSH key type: `ed25519` (recommended)

---

## Step 1: Start the SSH Agent

```bash
eval "$(ssh-agent -s)"
```

Expected output:
```text
Agent pid 1426
```

---

## Step 2: Verify Existing SSH Keys

```bash
ls -la ~/.ssh
```

Ensure the following files exist:
```text
id_ed25519
id_ed25519.pub
```

If `id_rsa` does not exist, do not use it.

---

## Step 3: Add SSH Key to the Agent

```bash
ssh-add ~/.ssh/id_ed25519
```

Enter the passphrase once.

Successful output:
```text
Identity added: /Users/<username>/.ssh/id_ed25519 (email@example.com)
```

Verify the key is loaded:
```bash
ssh-add -l
```

---

## Step 4: Persist SSH Key Using macOS Keychain

Without this step, the passphrase prompt may reappear after restarting the system or opening a new terminal.

### Step 4.1: Configure SSH

```bash
nano ~/.ssh/config
```

Add the following:

```text
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

Save and exit.

---

### Step 4.2: Store SSH Key in Keychain

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

Enter the passphrase one final time.

---

## Step 5: Verify GitHub SSH Authentication

```bash
ssh -T git@github.com
```

Expected output:
```text
Hi <github-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## Step 6: Ensure Git Remote Uses SSH

```bash
git remote -v
```

Expected format:
```text
git@github.com:<username>/<repository>.git
```

If the remote is using HTTPS, switch to SSH:

```bash
git remote set-url origin git@github.com:<username>/<repository>.git
```

---

## Final Result

After completing all steps:

- Git will no longer prompt for an SSH passphrase
- SSH authentication is cached securely
- Configuration persists across reboots
- GitHub SSH access works reliably

---

## Troubleshooting

### Check Loaded SSH Keys

```bash
ssh-add -l
```

If you see:
```text
The agent has no identities.
```
The key is not loaded into the agent.

---

## Security Notes

- Do not remove the SSH key passphrase unless absolutely necessary
- Use `ed25519` keys for better security
- macOS Keychain provides secure credential storage

---

## End of Document
