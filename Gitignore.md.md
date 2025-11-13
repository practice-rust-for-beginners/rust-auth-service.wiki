
# 🚫 .gitignore — Ignored Files & Purpose

The **`.gitignore`** file tells Git which files and directories should be excluded from version control.  
This helps keep the repository clean and free from build artifacts, temporary operating system files, and IDE‑specific configurations.

---

## 🧱 File Purpose

- Prevent accidental commits of large or unnecessary files.  
- Keep the repository portable and reproducible across environments.  
- Focus commits on **source code, configuration, and documentation** only.

---

## 📂 Repository Context

This `.gitignore` is located in the root of the `rust-auth-service` project and applies to every file path underneath the repository folder.

---

## 📜 Full Contents

```gitignore
# Cargo build
target/
Cargo.lock

# IDEs
.idea/
.vscode/
*.iml
*.swp

# OS files
.DS_Store
Thumbs.db
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Cargo Build Artifacts

```gitignore
target/
Cargo.lock
```

| Pattern | Reason |
|----------|--------|
| `target/` | Cargo stores all compiled output (binaries, intermediates) here. These are environment‑specific and regenerate on each build. |
| `Cargo.lock` | Lock files pin dependency versions. Ignoring it can be optional; for application projects you might commit it, but for libraries it’s often ignored to allow flexible dependency resolution. |

*(You can choose to commit `Cargo.lock` if you want deterministic builds — many application projects do.)*

---

### 2️⃣ IDE Configuration

```gitignore
.idea/
.vscode/
*.iml
*.swp
```

| Pattern | Purpose |
|----------|----------|
| `.idea/` | JetBrains IDEs (IntelliJ / CLion / RustRover) project metadata. |
| `.vscode/` | Visual Studio Code configuration and workspace settings. |
| `*.iml` | IntelliJ module‑specific metadata files. |
| `*.swp` | Vim temporary swap files created during editing. |

These files depend on developer preferences and shouldn’t be shared in Git.

---

### 3️⃣ Operating System Junk Files

```gitignore
.DS_Store
Thumbs.db
```

| Pattern | OS | Description |
|----------|----|-------------|
| `.DS_Store` | macOS | Finder generates this hidden file to remember folder view layout. |
| `Thumbs.db` | Windows | Cache for image thumbnails; unnecessary for source control. |

---

## 🧠 Maintenance Tips

| Scenario | What to Do |
|-----------|-------------|
| Adding new tooling (e.g., VSCode workspace launch settings) | Add that folder to `.gitignore` if it shouldn’t be versioned. |
| Using local `.env` secrets or API keys | Add `.env` pattern to `.gitignore` to prevent accidental commits. |
| Docker or build caches | Add `*.log`, `/docker-data/`, etc., as needed. |

---

## 🔗 Relationships

| Related Workflow | Connection |
|------------------|-------------|
| `Cargo.toml` | Defines packages that produce compiled artifacts stored in the ignored `target` folder. |
| Developer IDEs | `.gitignore` keeps their local settings from polluting team commits. |
| Continuous Integration (CI) | Build environments generate fresh artifacts, so ignoring local builds ensures reproducible CI results. |

---

## 💡 Example Workflow

1. Run `cargo build` → outputs in `target/`.  
2. Verify with `git status` → those files remain untracked due to `.gitignore`.  
3. Only source files and documentation appear as staged or changed.  

---

## 🧾 Summary

- `.gitignore` ensures cleaner commits.  
- Excludes volatile or local files (compiled binaries, logs, OS caches).  
- Keeps focus on reproducible, maintainable source code.

---
