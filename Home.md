
### 📘 `Project-Structure.md`

# 🧭 Rust Auth Service — Project Structure & File Roles

This wiki documents **every file and module** in the `rust-auth-service` project, describing:
- The purpose of the file
- What each section of the file does
- How it connects to other modules

---

## 📁 Overall Layout

```
rust-auth-service/
├── Cargo.toml
├── .gitignore
├── LICENSE
├── README.md
├── src/
│   ├── main.rs
│   ├── handlers.rs
│   ├── models.rs
│   ├── routes.rs
│   └── state.rs
└── static/
    ├── index.html
    ├── signup.html
    ├── reset_password.html
    └── landing.html
```

---

## 📚 Common Architecture

This project uses **Axum (0.7)** to handle HTTP requests and **Tokio** for async runtime.  
Business logic is split into modules following a clean separation of concerns:

| Layer | Purpose |
|-------|----------|
| **`main.rs`** | Entry point — starts server, sets up app state |
| **`routes.rs`** | Defines all REST endpoints and their handlers |
| **`handlers.rs`** | Implements each API operation’s logic |
| **`models.rs`** | Defines data models for requests/responses |
| **`state.rs`** | Stores global application state (in‑memory DB) |
| **Static HTML** | Provides simple UI pages served by Axum |
| **Cargo.toml** | Project manifest (dependencies, metadata, license) |

---

## 🗂️ Individual File Documentation

Each of the following has a dedicated wiki page that describes its structure line‑by‑line:

| File | Wiki Page |
|------|------------|
| [Cargo.toml](Cargo-toml.md) | — project manifest, dependencies |
| [.gitignore](Gitignore.md) | — ignored build/IDE files |
| [README.md](Readme.md) | — project overview and usage |
| [LICENSE](License.md) | — GNU GPL v3 license |
| [src/main.rs](Main-rs.md) | — entry point (server setup) |
| [src/handlers.rs](Handlers-rs.md) | — REST logic (signup/login/reset/delete) |
| [src/models.rs](Models-rs.md) | — data structures & JSON mapping |
| [src/routes.rs](Routes-rs.md) | — URL routing configuration |
| [src/state.rs](State-rs.md) | — shared in‑memory user store |
| [static/index.html](Index-html.md) | — login form and JS redirect |
| [static/signup.html](Signup-html.md) | — signup form |
| [static/reset_password.html](Reset-password-html.md) | — password reset form |
| [static/landing.html](Landing-html.md) | — post-login landing page |

---

