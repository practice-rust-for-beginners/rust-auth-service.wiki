
# 🧪 tests/api.rs — Integration Testing for REST Endpoints

This optional file contains integration tests that validate the complete request/response cycle between the **handlers**, **routes**, and **Axum server** in the `rust-auth-service`.

---

## 🧱 Purpose of Integration Tests

- Verify that the REST API endpoints (`/signup`, `/login`, `/reset_password`, `/delete_user`) behave correctly.  
- Test the full stack: request → state → handler logic → response.  
- Ensure new changes don’t break existing features.  
- Demonstrate automated validation using **async Tokio tests**.

---

## 🧩 File Path
```
tests/api.rs
```

The `tests/` directory sits at the project root (same level as `src/`) and is automatically recognized by Cargo as an integration test suite.

---

## 🧩 Example Test Implementation

```rust
use rust_auth_service::{
    handlers::{login_handler, signup_handler},
    models::{LoginRequest, SignupRequest},
    state::AppState,
};
use axum::extract::State;
use axum::Json;

#[tokio::test]
async fn signup_and_login_flow() {
    // 1️⃣ Create a shared in-memory AppState instance
    let state = AppState::new();

    // 2️⃣ Simulate a signup request
    let signup_response = signup_handler(
        State(state.clone()),
        Json(SignupRequest {
            username: "alice".into(),
            password: "securepass".into(),
        }),
    )
    .await;
    assert!(
        signup_response.0.contains("successfully"),
        "Signup failed: {:?}",
        signup_response.0
    );

    // 3️⃣ Simulate a login request
    let login_response = login_handler(
        State(state.clone()),
        Json(LoginRequest {
            username: "alice".into(),
            password: "securepass".into(),
        }),
    )
    .await;
    assert!(
        login_response.0.contains("successful"),
        "Login did not succeed: {:?}",
        login_response.0
    );
}
```

---

## 🧩 Breakdown of Test

| Step | What It Does |
|------|---------------|
| 🎯 **Create State** | Sets up fresh in‑memory `AppState`. |
| 🧾 **Signup** | Calls `signup_handler`, which hashes password and adds user to state. |
| 🔐 **Login** | Reuses same state to call `login_handler` and verify credentials. |
| ✅ **Assertions** | Confirms server returned success strings for both operations. |

These tests simulate the Axum handlers directly without spinning up the HTTP server, making them fast and deterministic.

---

## 🧠 Axum Test Strategy

### Unit‑Level (Direct Calls)
Calling handlers directly using `State` + `Json` arguments like above.
- ✅ Quick
- ✅ No network overhead
- ✅ Ideal for logic validation

### Integration‑Level (HTTP Server)
Optionally, you may test by starting the Axum server and sending actual requests via **`reqwest`**:

```rust
#[tokio::test]
async fn health_check_through_http() {
    use rust_auth_service::routes::create_router;
    use rust_auth_service::state::AppState;
    use axum::Server;
    use std::net::SocketAddr;
    use tokio::net::TcpListener;

    let state = AppState::new();
    let app = create_router(state);
    let listener = TcpListener::bind("127.0.0.1:0").await.unwrap(); // random port
    let addr = listener.local_addr().unwrap();

    tokio::spawn(async move {
        axum::serve(listener, app).await.unwrap();
    });

    let url = format!("http://{}/signup", addr);
    let client = reqwest::Client::new();
    let res = client
        .post(&url)
        .json(&serde_json::json!({
            "username": "bob",
            "password": "pass"
        }))
        .send()
        .await
        .unwrap();
    let text = res.text().await.unwrap();
    assert!(text.contains("success"));
}
```

To run this variant, add `reqwest = "0.12"` under `[dev-dependencies]` in `Cargo.toml`.

---

## 🧾 Running Tests

```bash
cargo test
```

Cargo automatically builds the test binary, runs it under Tokio’s async runtime, and reports results.

Example output:
```
running 1 test
test signup_and_login_flow ... ok

test result: ok. 1 passed; 0 failed; 0 ignored
```

---

## 🧩 Relationships with Source Files

| File | Connection |
|------|-------------|
| `handlers.rs` | Functions called directly inside integration tests. |
| `models.rs` | Defines request payload structures used in tests. |
| `state.rs` | Provides test AppState instances (reset per test). |
| `routes.rs` (optional) | Used only in full HTTP server tests. |

---

## 🧠 Testing Best Practices

| Area | Recommendation |
|------|----------------|
| **Isolation** | Always create a new `AppState` for each test to prevent data leakage. |
| **Parallel Execution** | Use separate state in each test to allow `cargo test -- --test-threads 8`. |
| **Clarity** | Name tests clearly (`signup_and_login_flow`, `password_reset_should_update_hash`, etc.). |
| **CI Integration** | Include `cargo test` in GitHub Actions or CI pipeline for every commit. |

---

## 🧩 Error Simulation Ideas

Add additional test cases for:

- Sign‑up duplicate user should fail.  
- Login with wrong password should return error string.  
- Reset password flow updates hash.  
- Delete user removes from state.  

Example:

```rust
#[tokio::test]
async fn duplicate_signup_should_fail() {
    let state = AppState::new();
    let payload = SignupRequest {
        username: "eve".into(),
        password: "pwd".into(),
    };
    let _ = signup_handler(State(state.clone()), Json(payload.clone())).await;
    let second = signup_handler(State(state.clone()), Json(payload)).await;
    assert!(second.0.contains("already exists"));
}
```

---

## 🧾 Summary

`tests/api.rs` verifies the **auth logic contract** between frontend requests and backend handlers.  
It’s crucial for preventing regressions when modifying state management or introducing persistent storage.

- 🔍 Tests business logic via direct calls.  
- 🚀 Optional HTTP integration tests supported via `reqwest`.  
- 🧰 Ensures a healthy development cycle and CI confidence.

---
