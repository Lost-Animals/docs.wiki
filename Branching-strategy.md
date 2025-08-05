# 🌿 Branching Strategy for **Lost Animal**

## 🏗️ 1. `development` – **Development Instance**
- All feature branches are branched from `development`
- All **pull requests** target `development`
- This branch reflects your **dev environment**
- CI/CD: deploys automatically to **development server**

```
main <---- development <---- feature/*
```

---

## 🚧 2. `main` – **Staging Environment**
- Merges from `development` only via PR (e.g., after QA or sprint)
- Represents your **staging instance** (pre-prod)
- CI/CD: deploys to **staging server**
- Should always be **stable**

```
development ───▶ main
```

---

## 🚀 3. `release-*` – **Production Releases**
- Created from `main` when a release is ready
- Follows naming pattern: `release-2025-08`, `release-v1.2.0`, etc.
- CI/CD: deploys to **production environment**
- Hotfixes (if needed) go directly to this branch and are merged back to `main` and `development`

```
main ───▶ release-2025-08
```

---

## 🔁 Summary Flow

```
feature/*  →  development  →  main  →  release-*
                    ↑             ↑          ↑
                PR only       PR only    Tagged + Deployed
```

---

## 🧩 Additional Tips

| Type         | Branch name example        | Notes                                  |
|--------------|-----------------------------|----------------------------------------|
| Feature      | `feature/map-integration`   | Short-lived, from `development`        |
| Bugfix       | `bugfix/api-500-error`      | From `development`                     |
| Hotfix       | `hotfix/fix-prod-crash`     | From `release-*`                       |
| Release      | `release-2025-08`           | From `main`, tagged for production     |