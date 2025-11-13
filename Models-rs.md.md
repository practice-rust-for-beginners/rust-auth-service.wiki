
# 🧬 src/models.rs — Data Structures & JSON Schemas

The **`models.rs`** file defines all the data types used by the `rust-auth-service` backend.  
These models describe the shape of JSON request bodies and internal User records manipulated by the handlers.

---

## 🧱 File Purpose

- Hold the **core structural definitions** for users and request payloads.  
- Provide types that are serializable/deserializable between **Rust structs** and **JSON objects** using Serde.  
- Maintain clear boundaries between what the server receives (requests) and stores (users).

---

## 🧩 File Path

```
src/models.rs
```

Used by handlers (for data parsing) and state.rs (for in‑memory data storage).

---

## 🧩 High‑Level Structure

```rust
use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct User {
    pub id: Uuid,
    pub username: String,
    pub password_hash: String,
}

#[derive(Deserialize)]
pub struct LoginRequest {
    pub username: String,
    pub password: String,
}

#[derive(Deserialize)]
pub struct SignupRequest {
    pub username: String,
    pub password: String,
}

#[derive(Deserialize)]
pub struct PasswordResetRequest {
    pub username: String,
    pub new_password: String,
}
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Imports

| Import | Purpose |
|--------|----------|
| `serde::{Deserialize, Serialize}` | Provides macros used by Serde to automatically serialize / deserialize Rust structs. |
| `uuid::Uuid` | Generates universally unique identifiers for users. |

---

### 2️⃣ `#[derive(...)]` Macros

| Macro | Purpose |
|--------|----------|
| `Clone` | Allows copying (via clone()) of user records for shared state. |
| `Debug` | Enables developer debugging output using `println!("{:?}", user)`. |
| `Serialize` | Converts the struct to JSON for outgoing responses. |
| `Deserialize` | Parses JSON input into Rust structs for request payloads. |

---

### 3️⃣ Structs Defined

#### 🧍‍♂️ `User`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `Uuid` | Unique identifier automatically assigned on signup. |
| `username` | `String` | Distinguishing login name. |
| `password_hash` | `String` | Bcrypt‑hashed password (not plain text). |

**Used by:** `AppState.users` in `state.rs`  
**Created by:** `signup_handler` in `handlers.rs`

---

#### 🔑 `LoginRequest`

| Field | Type | Description |
|-------|------|-------------|
| `username` | `String` | Username to authenticate. |
| `password` | `String` | Plain‑text password provided by login form. |

**Used by:** `login_handler` and `delete_user_handler`  

---

#### 🆕 `SignupRequest`

| Field | Type | Description |
|-------|------|-------------|
| `username` | `String` | Desired username. |
| `password` | `String` | Chosen plain‑text password (then hashed by bcrypt). |

**Used by:** `signup_handler` — to create new `User` records.  

---

#### 🔁 `PasswordResetRequest`

| Field | Type | Description |
|-------|------|-------------|
| `username` | `String` | User to reset. |
| `new_password` | `String` | New plain‑text password to replace existing hash. |

**Used by:** `password_reset_handler`  

---

## 🧠 Key Design Decisions

1. **UUIDs over integer IDs** — avoids collisions, easy to generate client‑side.  
2. **Hashed Passwords Only** — ensures no sensitive data appears in memory dumps or logs.  
3. **Serde Integration** — simplifies JSON handling by letting Axum auto‑derive payload parsers.  
4. **Separation of Models** — incoming payloads are intentionally minimal (no ID nor hash fields).

---

## 🧩 Relationships with Other Files

| File | Usage |
|------|-------|
| `handlers.rs` | Uses `SignupRequest`, `LoginRequest`, `PasswordResetRequest` in JSON extraction. |
| `state.rs` | Stores `User` objects in the global HashMap. |
| `routes.rs` | Indirectly connects models through handler function signatures. |

---

## 🧰 Extension Ideas

| Feature | Implementation |
|----------|----------------|
| Add `email` field | Include in User and SignupRequest; validate with regex. |
| Add serialization to CSV or DB formats | Derive/implement conversions using `serde_json` or ORM. |
| Add user roles | Extend `User` struct with enum e.g. `UserRole { Admin, Regular }`. |

---

## 🧾 Summary

`models.rs` provides the **data backbone** of the application.  
All other modules (handlers, router, state) communicate through these types,  
ensuring consistent data structure and validated JSON payloads.

---
