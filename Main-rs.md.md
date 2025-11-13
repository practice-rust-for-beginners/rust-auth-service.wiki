
# ⚙️ src/main.rs — Application Entry Point

The **`main.rs`** file is the entry point of the `rust-auth-service` application.  
It initializes the web server, sets up the in‑memory shared state, builds the router, and launches the Axum service asynchronously using **Tokio**.

---

## 🧱 File Purpose

- Start the runtime and initialize the application.  
- Bind the HTTP server to a port (`127.0.0.1:8080`).  
- Link all routers and handlers together.  
- Serve static files and REST API endpoints concurrently.  
- Catch unhandled routes and respond with a friendly 404 message.

---

## 🧩 File Path

```
src/main.rs
```

This file is the **binary root** compiled by Cargo when you run:

```bash
cargo run
```

---

## 🧩 High‑Level Structure

```rust
mod handlers;
mod models;
mod routes;
mod state;

use axum::{
    http::StatusCode,
    response::IntoResponse,
    Router,
    serve,
};
use routes::create_router;
use state::AppState;
use std::net::SocketAddr;
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    // 1️⃣ Create shared state
    let state = AppState::new();

    // 2️⃣ Build the router with routes + state
    let app = create_router(state.clone()).fallback(handler_404);

    // 3️⃣ Bind a TCP listener
    let addr = SocketAddr::from(([127, 0, 0, 1], 8080));
    let listener = TcpListener::bind(&addr)
        .await
        .expect("Failed to bind TCP listener");

    println!("🚀 Server running at http://{addr}");

    // 4️⃣ Serve the app using Axum’s integrated serve()
    serve(listener, app).await.expect("Server crashed");
}

async fn handler_404() -> impl IntoResponse {
    (StatusCode::NOT_FOUND, "Not Found")
}
```

---

## 🧠 Section‑by‑Section Explanation

| Section | Description |
|----------|--------------|
| **Module Declarations** | `mod handlers; mod models; mod routes; mod state;` <br> These statements include other Rust files under the `src/` folder as part of the build. |
| **Imports (`use` statements)** | Bring core Axum types (`Router`, `serve`), the shared `AppState`, and I/O primitives into scope. |
| **`#[tokio::main]` macro** | Marks the entry point for an asynchronous main function. It sets up the Tokio runtime automatically. |
| **`let state = AppState::new();`** | Initializes a new thread‑safe in‑memory user store. |
| **`create_router(state.clone())`** | Builds the API routes and static file service, injecting the shared app state. |
| **`fallback(handler_404)`** | Ensures a 404 Not Found response for unmatched routes instead of crashing. |
| **`TcpListener::bind()`** | Opens local port 8080 and waits for incoming connections. |
| **`serve(listener, app)`** | Starts listening on the given address and serves incoming HTTP requests using Axum’s async runtime. |

---

## 🧩 Relationships with Other Modules

| Module | Relationship |
|---------|--------------|
| `handlers.rs` | Contains endpoint logic (`signup`, `login`, etc.) — called via routes. |
| `routes.rs` | Defines route mapping; imported with `create_router`. |
| `state.rs` | Provides shared, cloneable state (`Arc<Mutex<HashMap>>`). |
| `models.rs` | Defines data types used by handlers; indirectly referenced in main. |

---

## 🧠 Key Concepts Demonstrated

| Concept | Description |
|----------|--------------|
| **Asynchronous Programming** | All functions run in async context powered by Tokio; requests are handled concurrently. |
| **Shared State Management** | `AppState` uses `Arc<Mutex<HashMap<...>>>` to share user data safely between requests. |
| **Routing** | Axum uses builder pattern for routes; `Router::new()` with `.route()` calls created in `routes.rs`. |
| **Graceful Error Handling** | `expect()` and `fallback()` ensure developer‑friendly messages on network or route errors. |

---

## 🧰 Developer Notes

- You can change the port by modifying the `SocketAddr` line.  
- For production, bind to `0.0.0.0:8080` instead of `127.0.0.1:8080`.  
- To add HTTPS support later, wrap the TCP listener with `TlsAcceptor`.  
- Logging or tracing middleware can be added here (e.g., `tracing_subscriber::fmt::init()` before building the router).

---

## 🔗 Dependencies Used

| Crate | How It’s Used |
|-------|----------------|
| **axum** | `Router`, `serve()`, HTTP response utilities. |
| **tokio** | Async runtime (`#[tokio::main]`), async `TcpListener`. |
| **std::net** | `SocketAddr` for binding IP and port. |
| **handlers.rs** | Linked as internal modules; no external imports. |

---

## 🧩 Common Integration Points

- Any new **microservice endpoints** or pages must be registered through `create_router()` in `routes.rs`.  
- Global **middleware** (logging, tracing) or **CORS policies** can be applied here before serving.  
- Error page customization can replace `handler_404` with an HTML file response.

---

## 🧾 Summary

`src/main.rs` orchestrates the entire web application life cycle:
1. Configure environment  
2. Build state and routes  
3. Launch async web server  
4. Handle errors gracefully  

It’s effectively the **brainstem** connecting all other modules together.

---
