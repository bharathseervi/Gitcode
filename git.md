# 🔹 PART 1 — Single User 2-Way Merge (Fast-Forward)

## 📌 Scenario
- Only `feature` branch changes
- `main` remains unchanged
- Result → Fast-forward merge

---

## 👤 Commands

```bash
mkdir git-2way-demo
cd git-2way-demo

git init

echo First > file.txt
git add .
git commit -m "Initial commit"

git branch feature
git switch feature

echo Second > file.txt
git add .
git commit -m "Feature commit"

git switch main
git merge feature
```

---

## 📊 UML After Merge

```
* B (HEAD -> main, feature)
* A
```

Linear history — no merge commit.

---

# 🔹 PART 2 — Single User 3-Way Merge

## 📌 Scenario
- Both branches change
- Histories diverge
- Merge commit created

---

## 👤 Commands

```bash
cd ..
mkdir git-3way-demo
cd git-3way-demo

git init

echo First > file.txt
git add .
git commit -m "Initial commit"

git branch feature
git switch feature

echo Feature change > file.txt
git add .
git commit -m "Feature commit"

git switch main

echo Main change > file.txt
git add .
git commit -m "Main commit"

git merge feature
```

---

## 📊 UML After Merge

```
*   M (HEAD -> main)
|\  
| * B (feature)
* | C
|/  
* A
```

Non-linear history — merge commit `M` created.

---

# 🔹 PART 3 — Single User Rebase

## 📌 Scenario
- Branches diverge
- Rebase instead of merge
- Linear history maintained

---

## 👤 Commands

```bash
cd ..
mkdir git-rebase-demo
cd git-rebase-demo

git init

echo First > file.txt
git add .
git commit -m "Initial commit"

git branch feature
git switch feature

echo Feature change > file.txt
git add .
git commit -m "Feature commit"

git switch main

echo Main change > file.txt
git add .
git commit -m "Main commit"

git switch feature
git rebase main

git switch main
git merge feature
```

---

## 📊 UML After Rebase

```
* B' (HEAD -> main, feature)
* C
* A
```

Linear history — no merge commit.

---

# 🔹 PART 4 — 3 Users 2-Way Merge (GitHub)

## 👤 Alice

```bash
mkdir git-collab-demo
cd git-collab-demo

git init
echo First > file.txt
git add .
git commit -m "Initial commit"

git branch -M main
git remote add origin https://github.com/<your-username>/git-collab-demo.git
git push -u origin main
```

---

## 👤 Bob

```bash
git clone https://github.com/<your-username>/git-collab-demo.git
cd git-collab-demo

git switch -c feature
echo Second > file.txt
git add .
git commit -m "Feature commit"

git push -u origin feature
```

---

## 👤 Alice Merge

```bash
git pull origin main
git merge origin/feature
git push
```

---

## 📊 UML After Merge (Remote)

```
* B (HEAD -> main, origin/main, feature)
* A
```

Fast-forward merge — linear history.

---

# 🔹 PART 5 — 3 Users 3-Way Merge (With GitHub Conflict)

## 👤 Alice Setup

```bash
mkdir git-3way-collab
cd git-3way-collab

git init
echo First > file.txt
git add .
git commit -m "Initial commit"

git branch -M main
git remote add origin https://github.com/<your-username>/git-3way-collab.git
git push -u origin main
```

---

## 👤 Bob Feature

```bash
git clone https://github.com/<your-username>/git-3way-collab.git
cd git-3way-collab

git switch -c feature
echo Feature change > file.txt
git add .
git commit -m "Feature commit"

git push -u origin feature
```

---

## 👤 Alice Main Change

```bash
echo Main change > file.txt
git add .
git commit -m "Main commit"
git push
```

---

## 👤 Charlie Merge

```bash
git clone https://github.com/<your-username>/git-3way-collab.git
cd git-3way-collab

git switch main
git pull origin main
git merge origin/feature
```

Resolve conflict, then:

```bash
git add file.txt
git commit -m "Resolved merge conflict"
git push
```

---

## 📊 UML After Merge (Remote Conflict Case)

```
*   M (HEAD -> main, origin/main)
|\  
| * B (origin/feature, feature)
* | C
|/  
* A
```

Non-linear history — merge commit created.

---

# 🔹 PART 6 — 3 Users Rebase (Linear History on GitHub)

## 📌 Scenario
- Bob creates `feature`
- Alice updates `main`
- Instead of merging with a merge commit,
- Bob rebases `feature` on top of updated `main`
- Result → Clean linear history

⚠ Note:
Rebasing rewrites commit history.
If branch was already pushed, force push is required.

---

## 👤 Alice — Setup Repository

```bash
mkdir git-rebase-collab
cd git-rebase-collab

git init
echo First > file.txt
git add .
git commit -m "Initial commit"

git branch -M main
git remote add origin https://github.com/<your-username>/git-rebase-collab.git
git push -u origin main
```

---

## 👤 Bob — Create Feature Branch

```bash
git clone https://github.com/<your-username>/git-rebase-collab.git
cd git-rebase-collab

git switch -c feature
echo Feature change > file.txt
git add .
git commit -m "Feature commit"

git push -u origin feature
```

---

## 👤 Alice — Modify Main Branch

```bash
echo Main change > file.txt
git add .
git commit -m "Main commit"
git push
```

Now:
- `main` has Alice’s commit (C)
- `feature` has Bob’s commit (B)
- History diverged

---

## 👤 Bob — Rebase Feature onto Updated Main

```bash
git switch feature
git pull origin main --rebase
```

If conflict appears:

```bash
# Fix file.txt manually

git add file.txt
git rebase --continue
```

After successful rebase:

```bash
git push --force
```

(Force push required because history changed.)

---

## 👤 Alice — Fast-Forward Merge

```bash
git switch main
git pull origin main
git merge feature
git push
```

Since feature was rebased, this will be fast-forward.

---

## 📊 UML After Rebase (Remote)

```
* B' (HEAD -> main, origin/main, feature)
* C
* A
```

Explanation:
- A = Initial commit
- C = Alice's main commit
- B' = Rebasing rewrote Bob’s commit
- No merge commit created
- Linear history maintained