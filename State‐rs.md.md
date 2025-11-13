
# 🧠 src/state.rs — Shared Application State (In‑Memory Database)

The **`state.rs`** module defines and manages the global application state shared among all HTTP handlers.  
It provides a lightweight **in‑memory user store** based on Rust’s `HashMap`, safely shared using synchronization primitives.

---

## 🧱 File Purpose

- Create a single data structure (`AppState`) accessible to all routes.  
- Store user records (username → User struct) using thread‑safe locks.  
- Provide simple methods (like `new()`) for initialization.  
- Ensure concurrency safety across async handlers.

---

## 📂 File Path

```
src/state.rs
```

---

## 🧩 Source Layout

```rust
use std::collections::HashMap;
use std::sync::{Arc, Mutex};

use crate::models::User;

#[derive(Clone)]
pub struct AppState {
    pub users: Arc<Mutex<HashMap<String, User>>>,
}

impl AppState {
    pub fn new() -> Self {
        AppState {
            users: Arc::new(Mutex::new(HashMap::new())),
        }
    }
}
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Imports

| Module | Purpose |
|---------|----------|
| `std::collections::HashMap` | Holds the key‑value map: `username → User` object. |
| `std::sync::{Arc, Mutex}` | Allow safe multi‑threaded access: Arc (shared ownership) + Mutex (mutual exclusion). |
| `crate::models::User` | Type stored as HashMap values (imported from models.rs). |

---

### 2️⃣ `AppState` Struct

```rust
#[derive(Clone)]
pub struct AppState {
    pub users: Arc<Mutex<HashMap<String, User>>>,
}
```

**Details:**

| Component | Description |
|------------|--------------|
| `#[derive(Clone)]` | Allows `AppState` to be cloned safely; needed because Axum clones state for each request handler. |
| `users` | Field containing an Arc (pointer for shared ownership) and a Mutex (for data integrity) wrapping the user HashMap. |

---

### 3️⃣ `impl AppState::new()`

```rust
impl AppState {
    pub fn new() -> Self {
        AppState {
            users: Arc::new(Mutex::new(HashMap::new())),
        }
    }
}
```

| Step | Explanation |
|------|--------------|
| 1️⃣ | Creates an empty `HashMap<String, User>`. |
| 2️⃣ | Wraps it inside a `Mutex` allowing safe locking/unlocking around read/write operations. |
| 3️⃣ | Wraps that inside an `Arc` that tracks reference counted ownership so clones can share the same map. |
| 4️⃣ | Returns a fully constructed `AppState` instance. |

---

## 🧠 Thread‑Safety Concepts

| Term | Meaning |
|------|----------|
| **Arc** (Atomic Reference Counted) | Enables multi‑threaded access by counting references; once all clones are dropped, memory frees. |
| **Mutex** (Mutual Exclusion Lock) | Ensures that only one thread can mutate the data at a time. |
| **Send + Sync** | Axum’s state and handlers require types implementing these traits – `Arc<Mutex<...>>` makes that possible. |

---

## 🧩 Relationships with Other Files

| File | Relationship |
|------|--------------|
| `handlers.rs` | Locks `state.users` whenever data is read or changed. |
| `main.rs` | Calls `AppState::new()` and passes `state.clone()` to the router. |
| `routes.rs` | Injects state into the Axum `Router` via `.with_state(state)`. |
| `models.rs` | Defines the `User` struct used as the HashMap value type. |

---

## 🧩 How It Works at Runtime

1. **Startup:** `main.rs` creates one `AppState`.  
2. **Routing:** State is cloned (`Arc`‑style) into different handler contexts.  
3. **Request:** When a POST request arrives at `/signup`, the matching handler locks `state.users`, mutates the map, and drops the lock afterwards.  
4. **Concurrent Access:** Multiple requests run in parallel without race conditions; each lock scope protects data integrity.

---

## 🧰 Maintenance Tips

| Situation | Action |
|------------|--------|
| Want persistent DB | Replace `HashMap` with a database client (e.g., sqlx or sled). |
| Performance bottleneck due to locking | Switch to `RwLock` (readers–writer lock) or sharded maps (e.g., `dashmap`). |
| Need more global data (shared configs, logs) | Add fields (e.g., `config`, `log_store`) to `AppState`. |

---

## 🧾 Summary

`state.rs` provides the foundation for in‑memory, concurrent user data handling.  
Its combination of `Arc` and `Mutex` ensures safe sharing of state between async handlers in the Axum runtime.

---
