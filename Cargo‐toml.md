
# 📄 `Cargo-toml.md`

# 🧾 Cargo.toml — Project Manifest

This file defines the **Rust package metadata**, dependencies, crate features, and licensing information for the entire `rust-auth-service` project.

---

## 🧱 File Purpose

- Acts as the **manifest file** recognized by Cargo (Rust’s package manager).
- Declares **package information**: name, version, edition, author, license.
- Lists all **dependencies and optional features** required for compilation.
- Links to the README and GitHub repository for external reference.
- Ensures other developers can reproduce the same build environment by running `cargo build` or `cargo run`.

---

## 🪶 File Sections Explained

### 1️⃣ `[package]` Section

```toml
[package]
name = "rust-auth-service"
version = "0.1.0"
edition = "2021"
authors = ["Aditya Pratap Bhuyan <https://linkedin.com/in/adityabhuyan>"]
description = "A simple Rust-based REST authentication service built with Axum and in-memory database."
license = "GPL-3.0-or-later"
repository = "https://github.com/practice-rust-for-beginners/rust-auth-service"
readme = "README.md"
```

**Purpose of this section:**

| Key | Meaning |
|-----|----------|
| `name` | The crate’s name — used on crates.io or within Cargo build ecosystem. |
| `version` | Semantic version of the package (`MAJOR.MINOR.PATCH`). |
| `edition` | Rust edition to use; 2021 ensures compatibility with Axum. |
| `authors` | Attribution for project ownership (here, Aditya Pratap Bhuyan). |
| `description` | Short summary that shows in documentation and package registries. |
| `license` | States that this project follows the GNU GPL v3 (or later) license terms. |
| `repository` | URL of the source repository for traceability/public access. |
| `readme` | Points Cargo to the file used as crate-level documentation. |

---

### 2️⃣ `[dependencies]` Section

```toml
[dependencies]
axum = "0.7"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
uuid = { version = "1", features = ["v4", "serde"] }
bcrypt = "0.15"
tower = "0.4"
tower-http = { version = "0.5", features = ["cors", "trace", "fs"] }
```

**Purpose and role of each dependency:**

| Crate | Role | Key Features |
|--------|------|--------------|
| **axum** | High‑performance web framework built on Tokio & Hyper | Routing, extractors, HTTP handling |
| **serde** | Serialization/deserialization framework | Converts between Rust structs and JSON |
| **serde_json** | JSON parser for Serde | Enables the API to parse/return JSON payloads |
| **tokio** | Asynchronous runtime | Runs Axum’s async server functions |
| **uuid** | Universally unique identifiers | Generates unique IDs for Users, with `serde` enabled for serialization |
| **bcrypt** | Password hashing | Secure user password storage (one‑way hashing) |
| **tower** | Modular request/response middleware | Underpinning of Axum’s middleware structure |
| **tower‑http** | HTTP specific Tower extensions | Provides static file serving (`fs`), CORS, tracing |

Each dependency version is pinned to maintain stability but can be updated per SemVer rules.

---

### 3️⃣ Optional or Future Sections

| Section | Potential Use |
|----------|----------------|
| `[dev-dependencies]` | Could list tools like `tokio-test` or `reqwest` for integration testing. |
| `[features]` | Optional feature toggles (e.g., “persistent-db” or “jwt-auth”). |
| `[workspace]` | Used if you later convert multiple Rust packages into a monorepo. |

Currently, the project only needs `[package]` and `[dependencies]` sections.

---

## 🔄 Build Lifecycle

When running:

```bash
cargo build
```

Cargo reads `Cargo.toml`, downloads the specified crates, locks their versions in `Cargo.lock`, and builds the dependency graph.

`cargo run` or `cargo test` will reuse this manifest to execute accordingly.

---

## ⚙️ Relationships with Other Files

| Related File | Relationship |
|---------------|--------------|
| `src/main.rs` | Uses libraries declared here to build router and server. |
| `state.rs` | Relies on `uuid` and `bcrypt` functionality from dependencies. |
| `models.rs` | Uses `serde` and `serde_json` for serialization. |
| `routes.rs` | Depends on Axum’s routing capability (`axum::routing::post`). |
| `handlers.rs` | Performs hashing and user management using `bcrypt`, `uuid`, and `serde`. |

---

## 🧠 Development Notes for Maintainers

- Always increment the crate version appropriately when publishing updates.  
- Add new crates or feature flags here when new backend components are introduced.  
- Ensure dependency versions are audited periodically (e.g., via `cargo deps` or `cargo audit`) to catch security updates.  
- For GPLv3 compliance, keep the `license` field and maintain the `LICENSE` file in your repo’s root.

---

