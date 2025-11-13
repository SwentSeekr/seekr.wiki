# 🌿 Branch Management

---

## 🪴 Strategy

| Branch | Purpose |
|--------|----------|
| `main` | Stable release branch |
| `firebase-signin` | Firebase backend setup |
| `feature/*` | New features |
| `fix/*` | Bug fixes |
| `improve/*` | Improvement task |
---

## 🔒 Protection Rules (Main Branch)

✅ **Require pull request before merging**  
✅ **Require at least 1 review**  
✅ **Require status checks to pass** (`CI - Test Runner`)  
✅ **Require branch to be up to date**  
✅ **Block force pushes**  
✅ **Restrict deletions**  
✅ *(Optional)* Require linear history (squash/rebase only)

---

## 🔁 Workflow

1. Create feature branch from `main`  
2. Implement & commit changes  
3. Push and open PR  
4. Wait for review + CI pass  
5. Merge through GitHub interface  

This ensures stable, reproducible builds and prevents broken code on `main`.

---

## ✏️ Naming conventions 

1. feature/ for the adds
2. fix/ for the bugs 
3. improve/ for the upgrades on the features