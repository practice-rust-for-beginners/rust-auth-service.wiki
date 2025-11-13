
# ⚙️ Continuous Integration & Deployment (CI‑CD)

This document describes how to automate building, testing, and deploying the `rust-auth-service` project using modern CI platforms such as **GitHub Actions**.  

---

## 🧱 Purpose

- Compile and test the project automatically on every push or pull‑request.  
- Enforce linting and formatting standards.  
- Build optimized Docker images for deployment.  
- (Optional) deploy automatically to Render, Fly.io, or Docker Hub.

---

## 🧩 1️⃣ Basic CI Pipeline Overview

1️⃣ **Checkout Code**  
2️⃣ **Install Rust Toolchain**  
3️⃣ **Build and Test** (using `cargo test`)  
4️⃣ **Upload artifacts** (optional)  
5️⃣ **Build Docker image** (if applicable)  
6️⃣ **Push to Registry / Deploy**

---

## 🧩 2️⃣ Folder Structure Reference

```
rust-auth-service/
├── .github/
│   └── workflows/
│       └── ci.yml          # 👈 CI workflow defined here
├── Cargo.toml
├── src/
├── tests/
└── static/
```

---

## 🧩 3️⃣ Creating `.github/workflows/ci.yml`

```yaml
name: Rust CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v4

    - name: Install Rust toolchain
      uses: dtolnay/rust-toolchain@stable

    - name: Cache cargo
      uses: actions/cache@v4
      with:
        path: |
          ~/.cargo/registry
          ~/.cargo/git
          target
        key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.lock') }}

    - name: Build
      run: cargo build --verbose

    - name: Run tests
      run: cargo test --all --verbose
```

This workflow:
- Executes on every push to `main`.  
- Builds and runs unit + integration tests.  
- Fails PRs automatically when tests break.

---

## 🧩 4️⃣ Adding Lint, Format Checks (Optional)

Add after install step:

```yaml
    - name: Check Formatting
      run: cargo fmt -- --check

    - name: Lint Code
      run: cargo clippy -- -D warnings
```

Requires additional tools:

```bash
rustup component add rustfmt clippy
```

---

## 🧩 5️⃣ Docker Build & Publish (Optional Job)

Add a separate job to build and push the image after tests pass.

```yaml
  docker:
    runs-on: ubuntu-latest
    needs: build
    steps:
    - uses: actions/checkout@v4
    - name: Log in to Docker Hub
      uses: docker/login-action@v3
      with:
        username: ${{ secrets.DOCKERHUB_USERNAME }}
        password: ${{ secrets.DOCKERHUB_TOKEN }}

    - name: Build and push Docker image
      uses: docker/build-push-action@v6
      with:
        context: .
        push: true
        tags: adityabhuyan/rust-auth-service:latest
```

**Secrets Required:**
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN` (Generate Personal Access Token under Docker Hub Security Settings.)

---

## 🧩 6️⃣ Automated Deployment Examples

| Platform | Strategy |
|-----------|-----------|
| **Render.com** | Use its Git Auto‑Deploy; Render rebuilds on push to main after CI pass. |
| **Fly.io** | Combine CI with `flyctl deploy --remote-only` step using Fly access token. |
| **AWS ECS** | CI builds and pushes Docker image; ECS service auto‑updates. |
| **Heroku** | Add `heroku-cli-action` for `heroku container:release web`. |

---

## 🧩 7️⃣ CI Badges for README (Optional)

After first run succeeds, GitHub provides a status badge:

```markdown
![Rust CI](https://github.com/practice-rust-for-beginners/rust-auth-service/actions/workflows/ci.yml/badge.svg)
```

Add this badge to top of your `README.md` to show build status.

---

## 🧩 8️⃣ Security Best Practices

| Topic | Recommendation |
|--------|----------------|
| Secrets | Store tokens in GitHub Secrets—never commit them. |
| Branch Protection | Require CI to pass before merge to `main`. |
| Least Privilege Tokens | Use deployment‑specific API keys only. |
| Audit Logs | Periodically review GitHub action logs. |

---

## 🧠 Development Pipeline Flow

```
Developer commits code
        ↓
GitHub Actions triggers ci.yml
        ↓
Cargo build & test
        ↓
Checks: fmt + clippy
        ↓
Docker build (optional)
        ↓
Push or Deploy to registry/cloud
```

All automated — no manual intervention after merge.

---

## 🧾 Summary

- ✅ Automates builds, tests, and code quality checks.  
- 🐳 Supports Docker image build and registry push.  
- 🔒 Safe through secret management and branch protection.  
- 🚀 Prepares the ground for continuous delivery to cloud hosts.  

By setting up CI‑CD, the `rust-auth-service` project achieves **zero‑touch rebuild confidence** while keeping code quality high.

---
