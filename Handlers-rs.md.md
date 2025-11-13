
# 🔧 src/handlers.rs — REST Endpoint Logic (Business Layer)

The **`handlers.rs`** module is the business‑logic layer of the application.  
It defines asynchronous functions that process incoming HTTP requests, interact with in‑memory data via `AppState`, and return appropriate JSON responses.

Each handler corresponds to one REST API endpoint:
- **Signup:** `/signup`
- **Login:** `/login`
- **Password Reset:** `/reset_password`
- **User Delete:** `/delete_user`

---

## 🧱 File Purpose

- Implement the actual functionality behind API routes.  
- Hash, verify, or update passwords.  
- Create new users or remove existing ones.  
- Return success/error responses in JSON format.  
- Access and mutate the global user map stored in `AppState`.

---

## 🧩 High‑Level Structure

```rust
use axum::{extract::State, Json};
use bcrypt::{hash, verify, DEFAULT_COST};
use uuid::Uuid;

use crate::models::*;
use crate::state::AppState;

pub async fn signup_handler(/* … */) -> Json<String> { /* … */ }

pub async fn login_handler(/* … */) -> Json<String> { /* … */ }

pub async fn password_reset_handler(/* … */) -> Json<String> { /* … */ }

pub async fn delete_user_handler(/* … */) -> Json<String> { /* … */ }
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Imports

| Module | Purpose |
|---------|----------|
| `axum::{extract::State, Json}` | Enables retrieving shared state (`AppState`) and parsing JSON payloads. |
| `bcrypt::{hash, verify, DEFAULT_COST}` | Password hashing and verification. |
| `uuid::Uuid` | Generates unique identifiers for new users. |
| `crate::models::*` | Imports structures (`User`, `SignupRequest`, `LoginRequest`, `PasswordResetRequest`). |
| `crate::state::AppState` | Provides access to the shared HashMap used as the in‑memory DB. |

---

### 2️⃣ `signup_handler`

```rust
pub async fn signup_handler(
    State(state): State<AppState>,
    Json(payload): Json<SignupRequest>,
) -> Json<String> {
    let mut users = state.users.lock().unwrap();

    if users.contains_key(&payload.username) {
        return Json("User already exists".into());
    }

    let pw_hash = hash(&payload.password, DEFAULT_COST).unwrap();
    let user = User {
        id: Uuid::new_v4(),
        username: payload.username.clone(),
        password_hash: pw_hash,
    };
    users.insert(payload.username, user);

    Json("User created successfully".into())
}
```

**Purpose:**  
Handle new user registration:
1. Lock the shared HashMap.  
2. Check for existing username.  
3. Hash password securely with bcrypt.  
4. Insert new user record.  
5. Respond with a success message.

---

### 3️⃣ `login_handler`

```rust
pub async fn login_handler(
    State(state): State<AppState>,
    Json(payload): Json<LoginRequest>,
) -> Json<String> {
    let users = state.users.lock().unwrap();

    match users.get(&payload.username) {
        Some(user) => {
            if verify(&payload.password, &user.password_hash).unwrap() {
                Json("Login successful".into())
            } else {
                Json("Incorrect password".into())
            }
        }
        None => Json("User not found, please sign up first.".into()),
    }
}
```

**Purpose:** Authenticate credentials.  
Verifies hashed password using `bcrypt::verify`.  
Returns `"Login successful"` on success, which triggers redirect to `landing.html` in frontend JS.

---

### 4️⃣ `password_reset_handler`

```rust
pub async fn password_reset_handler(
    State(state): State<AppState>,
    Json(payload): Json<PasswordResetRequest>,
) -> Json<String> {
    let mut users = state.users.lock().unwrap();

    if let Some(user) = users.get_mut(&payload.username) {
        user.password_hash = hash(&payload.new_password, DEFAULT_COST).unwrap();
        Json("Password reset successful".into())
    } else {
        Json("User not found".into())
    }
}
```

**Purpose:**  
Reset the stored password hash for a given user.  
Hashes new password before replacing the old one.

---

### 5️⃣ `delete_user_handler`

```rust
pub async fn delete_user_handler(
    State(state): State<AppState>,
    Json(payload): Json<LoginRequest>,
) -> Json<String> {
    let mut users = state.users.lock().unwrap();

    if users.remove(&payload.username).is_some() {
        Json("User deleted".into())
    } else {
        Json("User not found".into())
    }
}
```

**Purpose:**  
Remove a user from the in‑memory database based on username.  
(Optionally could require password verification in future enhancements.)

---

## 🔐 Security Behaviour

| Action | Security Mechanism |
|---------|--------------------|
| Signup | Password hashed using bcrypt with DEFAULT_COST (12 rounds by default). |
| Login | Password verified with bcrypt’s salt‑aware comparison. |
| Reset | New password re‑hashed. |
| Delete | Currently username‑based only (add password auth for production). |

---

## 🧩 Relationships with Other Files

| File | Role |
|------|------|
| `routes.rs` | Calls these functions and maps them to URL endpoints. |
| `models.rs` | Defines the structs (`SignupRequest`, `LoginRequest`, etc.) used in payloads. |
| `state.rs` | Provides the thread‑safe users HashMap shared between handlers. |
| `main.rs` | Instantiates AppState and passes it as Router state. |

---

## 🧰 Developer Notes

- Functions are all **async** to integrate seamlessly with Axum and Tokio.  
- Responses use simple `Json<String>` — you can enhance this to structured JSON (e.g. `{status:"ok"}`) later.  
- Wrap locks in concise scopes so other requests don’t get blocked longer than necessary.  
- Bcrypt hashing is CPU‑intensive; for production, consider using worker threads or asynchronous blocking futures.  
- All logic is memory‑backed; persistence can be added by replacing `HashMap` with a database or ORM layer.

---

## 🧩 Future Enhancements

| Feature | Description |
|----------|-------------|
| **Session Management** | Maintain authentication state via cookies or JWT. |
| **Input Validation** | Use `validator` crate to validate usernames/passwords. |
| **Error Types** | Replace string messages with structured error enums. |
| **Database Integration** | Swap `HashMap` for SQLite / PostgreSQL backend. |

---

## 🧾 Summary

`handlers.rs` is the **logical backbone** of the app.  
Each function performs precise, self‑contained operations:
- Create User  
- Verify Login  
- Update Password  
- Delete User  

All communication is mediated through the shared in‑memory state with automatic locking to ensure thread‑safety.

---
