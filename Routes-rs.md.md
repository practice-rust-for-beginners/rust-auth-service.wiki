
# 🛣️ src/routes.rs — URL Routing Configuration

The **`routes.rs`** module defines how HTTP endpoints map to handler functions.  
It uses **Axum’s Router** API to connect each path (`/signup`, `/login`, etc.) to its respective async function in `handlers.rs`.  
It also serves static HTML files for the frontend UI.

---

## 🧱 File Purpose

- Register all REST routes and their matching handlers.  
- Combine backend API and frontend static‑file serving under one router.  
- Share a single AppState across all routes.  
- Provide modular route construction for the Axum server.

---

## 📂 File Path
```
src/routes.rs
```

---

## 🧩 Source Layout

```rust
use axum::routing::post;
use axum::Router;
use tower_http::services::fs::ServeDir;

use crate::{handlers::*, state::AppState};

pub fn create_router(state: AppState) -> Router {
    Router::new()
        .route("/login", post(login_handler))
        .route("/signup", post(signup_handler))
        .route("/reset_password", post(password_reset_handler))
        .route("/delete_user", post(delete_user_handler))
        .nest_service("/", ServeDir::new("static"))
        .with_state(state)
}
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Imports

| Import | Purpose |
|--------|----------|
| `axum::routing::post` | Provides method builder for POST routes (e.g. `.route("/login", post(...))`). |
| `axum::Router` | The core Axum type used to build and compose all routes. |
| `tower_http::services::fs::ServeDir` | Middleware service that serves static files from a directory. |
| `crate::{handlers::*, state::AppState}` | Brings handler functions and shared state into scope. |

---

### 2️⃣ `create_router()` Function

```rust
pub fn create_router(state: AppState) -> Router { ... }
```

| Parameter | Meaning |
|------------|----------|
| `state: AppState` | The global state containing the in‑memory user store cloned from main.rs. |

This function returns an **Axum Router** instance that main.rs sends to `axum::serve()`.

---

### 3️⃣ REST Endpoints Setup

Each call to `.route()` registers an HTTP path, method, and handler:

| Path | Method | Handler Function | Defined In |
|------|---------|-----------------|-------------|
| `/login` | POST | `login_handler` | `handlers.rs` |
| `/signup` | POST | `signup_handler` | `handlers.rs` |
| `/reset_password` | POST | `password_reset_handler` | `handlers.rs` |
| `/delete_user` | POST | `delete_user_handler` | `handlers.rs` |

All endpoints share the same JSON interface style:  
they receive `Content-Type: application/json` requests and return JSON responses.

---

### 4️⃣ Serving Static Files

```rust
.nest_service("/", ServeDir::new("static"))
```

This line mounts Axum’s `ServeDir` service so any GET request (e.g. `/`, `/signup.html`, `/reset_password.html`, `/landing.html`) serves content from the `static` directory on disk.

Essentially:
- `/index.html` → Login page  
- `/signup.html` → Signup page  
- `/reset_password.html` → Reset Password page  
- `/landing.html` → Landing (Welcome) page  

This allows your REST API and HTML UI to coexist in one binary.

---

### 5️⃣ Sharing State with `.with_state()`

```rust
.with_state(state)
```

This ties the provided `AppState` to the entire router tree.  
Every handler that declares `State<AppState>` can now directly access the same in‑memory HashMap of users.

---

### 6️⃣ How This Module Connects Everything

```
+-------------+        +----------------+        +-------------------+
|  main.rs    | ----→  |  routes.rs     | ----→  |  handlers.rs      |
| (creates     )       | (defines paths )       | (implements logic )|
|   state &    |        +----------------+        +-------------------+
|   serve()    |
+-------------+
```

---

## 🧠 Key Concepts Demonstrated

| Concept | Description |
|----------|--------------|
| **Router Composition** | Routes are chained with a builder pattern for clarity and type safety. |
| **Dependency Injection** | Shared state (AppState) is passed into handlers without using global variables. |
| **Static File Mounting** | `ServeDir` seamlessly integrates UI delivery alongside API calls. |
| **Route Method Specificity** | Only POST requests are accepted for modifying data to separate them from static GET routes. |

---

## 🧩 Relationships with Other Files

| File | Role |
|------|------|
| `handlers.rs` | Implements logic for each registered route. |
| `state.rs` | Provides AppState passed via `.with_state()`. |
| `main.rs` | Calls `create_router(state.clone())` before serving. |
| `static/` | Directory served by `ServeDir` when GET requests arrive. |

---

## 🧩 Developer Notes

| Topic | Tip |
|--------|-----|
| Adding new endpoint | Write a new handler function, then add `.route("/path", post(new_handler))`. |
| Serving other methods (GET/PUT/DELETE) | Use `.route("/path", get(...))` or similar. |
| Handling CORS or middleware | Wrap returned Router with `tower_http::cors::CorsLayer` in main.rs or add layers here. |
| Versioning API | Use nested routers (e.g. `/api/v1/*`). |

---

## 🧾 Summary

`routes.rs` acts as the **traffic controller** of the service:  
it ties HTTP paths to business logic, exposes the required REST API, and serves the frontend UI.  
Together with `AppState`, it ensures that all routes share the same data context and infrastructure.

---
