# 🚀 Git Commands Cheat Sheet (Beginner → Advanced)

This file contains all important Git commands for quick revision.

---

# ✅ 1. Setup (First Time Only)

## Check Git Version
git --version

## Configure Username
git config --global user.name "Your Name"

## Configure Email
git config --global user.email "your@email.com"

## View Config
git config --list

---

# ✅ 2. Create Repository

## Initialize Git
git init

## Clone Existing Repository
git clone <repo-url>

Example:
git clone https://github.com/user/repo.git

---

# ✅ 3. Basic Workflow (MOST IMPORTANT ⭐)

## Check Status
git status

## Add Files
git add filename
git add .        (adds all files)

## Commit Changes
git commit -m "your message"

## See Commit History
git log

👉 Shortcut:
git log --oneline

---

# ✅ 4. Connect to GitHub

## Add Remote Repository
git remote add origin <repo-url>

## Verify Remote
git remote -v

---

# ✅ 5. Push Code to GitHub

## First Push
git push -u origin main

## Normal Push
git push

---

# ✅ 6. Pull Latest Code

git pull origin main

(Always pull before starting work)

---

# ✅ 7. Branching (VERY IMPORTANT 🔥)

## Create Branch
git branch branch-name

## See Branches
git branch

## Switch Branch
git checkout branch-name

👉 Modern command:
git switch branch-name

## Create + Switch Together
git checkout -b branch-name

---

# ✅ 8. Merge Branch

## Go to main branch
git checkout main

## Merge branch
git merge branch-name

---

# ✅ 9. Undo Mistakes 😄

## Remove file from staging
git reset filename

## Undo last commit (keep changes)
git reset --soft HEAD~1

## Undo last commit (delete changes)
git reset --hard HEAD~1

⚠️ Hard reset deletes work permanently!

---

# ✅ 10. Stash (Save Work Temporarily)

git stash
git stash pop

Use when switching branches without committing.

---

# ✅ 11. Delete Branch

## Local Delete
git branch -d branch-name

## Force Delete
git branch -D branch-name

---

# ✅ 12. View Differences

git diff

Shows what changed in files.

---

# ✅ 13. Rename Branch

git branch -M main

---

# ⭐ Golden Workflow (REMEMBER THIS)

git add .
git commit -m "message"
git pull
git push

Repeat 😄

---

# 🔥 Pro Commands (Most Students Don't Know)

## Rebase
git rebase main

## Cherry Pick
git cherry-pick <commit-id>

## View Graph
git log --graph --oneline --all

---

# 🚨 Rules to Never Forget

✅ Commit frequently  
✅ Pull before push  
✅ Use meaningful commit messages  
✅ Create branches for features  
❌ Never push broken code  

---

# 🎯 Goal
Master Git so it becomes muscle memory.
