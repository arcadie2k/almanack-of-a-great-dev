# Git Setup for Secondary Identity (Per-Project)

Use this guide when you need to use a specific personal identity (SSH key and Git author) for a project, different from your global Git configuration.

## 1. SSH Setup (Terminal Session)

Before cloning or interacting with the remote, ensure your SSH agent is active and the correct key is added.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/your_personal_key
```

## 2. Clone Repository

Clone the repository using the default git command.

```bash
git clone git@github.com:username/repo-name.git
cd repo-name
```

## 3. Configure Local Git Settings

Run these commands **inside the repository folder** to override global settings.

### Lock-in SSH Key

Force Git to use the specific SSH key for this repository.

```bash
git config core.sshCommand "ssh -i ~/.ssh/your_personal_key"
```

### Set Author Identity

Ensure commits use your personal identity.

```bash
git config user.name "Your Personal Name"
git config user.email "your.personal@email.com"
```

---

## Quick Reference

Run these 3 lines inside any new repo folder to isolate it:

```bash
git config core.sshCommand "ssh -i ~/.ssh/KEY_NAME"
git config user.name "NAME"
git config user.email "EMAIL"
```
