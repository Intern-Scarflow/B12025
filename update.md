# Update by Shatadru Dhar

## 📌 Git Cheat Sheet

### 🔹 Configuration

- `git config --global user.name "Your Name"` → Set your username
- `git config --global user.email "you@example.com"` → Set your email
- `git config --list` → Check all config values

### 🔹 Repository Setup

- `git init` → Initialize a new Git repo
- `git clone <repo-url>` → Clone a repo

### 🔹 Basic Workflow

- `git status` → Show working directory changes
- `git add <file>` → Stage a specific file
- `git add .` → Stage all changes
- `git commit -m "message"` → Commit with message
- `git commit --amend` → Edit last commit

### 🔹 Branching & Merging

- `git branch` → List branches
- `git branch <name>` → Create new branch
- `git checkout <name>` → Switch branch
- `git checkout -b <name>` → Create + switch branch
- `git merge <branch>` → Merge into current branch
- `git branch -d <name>` → Delete branch

### 🔹 Remote Repositories

- `git remote -v` → Show remotes
- `git remote add origin <url>` → Add remote
- `git push origin <branch>` → Push branch
- `git pull origin <branch>` → Pull updates
- `git fetch` → Fetch latest commits (without merge)

### 🔹 Undo & Clean Up

- `git reset <file>` → Unstage a file
- `git reset --hard <commit>` → Reset to a commit (⚠ destructive)
- `git revert <commit>` → Create a new commit undoing changes
- `git stash` → Temporarily save uncommitted changes
- `git stash pop` → Reapply stashed changes

### 🔹 Logs & History

- `git log` → View commit history
- `git log --oneline --graph --all` → Pretty commit graph
- `git diff` → Show unstaged changes
- `git diff --staged` → Show staged changes

### 🔹 Collaboration

- `git pull --rebase` → Rebase instead of merge when pulling
- `git cherry-pick <commit>` → Apply a specific commit
- `git tag <tagname>` → Create a tag
- `git push origin <tagname>` → Push a tag

### 🔹 Deleting a branch

- `git branch -d <name>` → Delete branch locally if merged
- `git branch -D <name>` → Force delete branch if not merged
