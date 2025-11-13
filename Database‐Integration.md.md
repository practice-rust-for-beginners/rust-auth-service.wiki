
# 🗄️ Database Integration — Persisting User Data

This document describes how to evolve `rust-auth-service` from its current **in‑memory HashMap** model to a production‑ready **persistent database layer** using modern Rust database libraries like **SQLx** or **Diesel**.

---

## 🧱 Purpose

- Replace volatile in‑memory storage with persistent storage.  
- Keep user accounts and hashed passwords safe between server restarts.  
- Enable advanced queries (e.g., search, statistics, session tracking).  

---

## 🧩 1️⃣ Choosing a Database Library

| Library | Advantages | Example Use |
|----------|-------------|-------------|
| **SQLx** | Async, pure Rust, zero ORM magic, works with PostgreSQL/MySQL/SQLite | Recommended for async Axum apps |
| **Diesel** | Compile‑time query validation and schema macros | Useful for larger projects needing strong type checks |
| **Sled** | Embedded key‑value store (no external server) | Easier for small apps or demos |
| **SeaORM** | Async ORM with code generation | Fast‑growing modern alternative |

For simplicity, we’ll use **SQLite + SQLx** example here.

---

## 🧩 2️⃣ Add Dependencies in `Cargo.toml`

```toml
[dependencies]
sqlx = { version = "0.7", features = ["runtime-tokio", "macros", "sqlite", "uuid", "chrono"] }
uuid = { version = "1", features = ["v4", "serde"] }
bcrypt = "0.15"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

---

## 🧩 3️⃣ Database Setup (Schema Migration)

Create a `users` table with these fields:

```sql
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Save this as `migrations/0001_create_users.sql`.

Run:
```bash
sqlx database create
sqlx migrate run
```

*(ensure `DATABASE_URL` is set to sqlite file, e.g. `sqlite://auth.db`)*  

---

## 🧩 4️⃣ Define User Model (in `models.rs`)

```rust
use serde::{Serialize, Deserialize};
use sqlx::FromRow;
use uuid::Uuid;

#[derive(Clone, Debug, Serialize, Deserialize, FromRow)]
pub struct User {
    pub id: Uuid,
    pub username: String,
    pub password_hash: String,
}
```

The `FromRow` trait allows SQLx to map query rows → struct instances automatically.

---

## 🧩 5️⃣ Update AppState (in `state.rs`)

```rust
use sqlx::SqlitePool;

#[derive(Clone)]
pub struct AppState {
    pub db: SqlitePool,
}

impl AppState {
    pub async fn new(db_url: &str) -> Self {
        let pool = SqlitePool::connect(db_url)
            .await
            .expect("Failed to connect to database");
        AppState { db: pool }
    }
}
```

This replaces the old in‑memory `HashMap`.

---

## 🧩 6️⃣ Refactor Handlers to Use Database

### Example `signup_handler`

```rust
use sqlx::query;
use bcrypt::{hash, DEFAULT_COST};
use uuid::Uuid;

pub async fn signup_handler(
    State(state): State<AppState>,
    Json(payload): Json<SignupRequest>,
) -> Json<String> {
    let hashed = hash(&payload.password, DEFAULT_COST).unwrap();
    let id = Uuid::new_v4();

    let result = query!(
        "INSERT INTO users (id, username, password_hash) VALUES (?, ?, ?)",
        id.to_string(),
        payload.username,
        hashed
    )
    .execute(&state.db)
    .await;

    match result {
        Ok(_) => Json("User created successfully".into()),
        Err(e) if e.to_string().contains("UNIQUE constraint") => Json("User already exists".into()),
        Err(_) => Json("Database error".into()),
    }
}
```

### Example `login_handler`

```rust
use sqlx::query_as;
use bcrypt::verify;

pub async fn login_handler(
    State(state): State<AppState>,
    Json(payload): Json<LoginRequest>,
) -> Json<String> {
    let result = query_as!(
        User,
        "SELECT id, username, password_hash FROM users WHERE username = ?",
        payload.username
    )
    .fetch_one(&state.db)
    .await;

    match result {
        Ok(user) => {
            if verify(&payload.password, &user.password_hash).unwrap() {
                Json("Login successful".into())
            } else {
                Json("Incorrect password".into())
            }
        }
        Err(_) => Json("User not found".into()),
    }
}
```

---

## 🧩 7️⃣ Environment Variable Configuration

In project root, create `.env` file:

```
DATABASE_URL=sqlite://auth.db
RUST_LOG=info
```

Then load it in `main.rs` using `dotenvy`:

```rust
dotenvy::dotenv().ok();
let db_url = std::env::var("DATABASE_URL").expect("DATABASE_URL must be set");
let state = AppState::new(&db_url).await;
```

Add to `Cargo.toml`:
```toml
dotenvy = "0.15"
```

---

## 🧩 8️⃣ Benefits of Database Integration

| Benefit | Explanation |
|----------|-------------|
| **Persistence** | Data persists after server restart. |
| **Scalability** | Multiple app instances can connect to same DB. |
| **Search & Analytics** | Query users or metrics using SQL/LINQ‑style syntax. |
| **Maintainability** | Easier user management than manual HashMap updates. |

---

## 🧩 9️⃣ Testing Updated Code

Use SQLx’s in‑memory SQLite for unit tests:

```rust
#[tokio::test]
async fn test_signup_in_db() {
    let state = AppState::new("sqlite::memory:").await;
    sqlx::query("CREATE TABLE users (id TEXT, username TEXT, password_hash TEXT)").execute(&state.db).await.unwrap();
    
    let payload = SignupRequest { username: "carol".into(), password: "pwd".into() };
    let res = signup_handler(State(state.clone()), Json(payload)).await;
    assert!(res.0.contains("success"));
}
```

---

## 🧠 Performance & Scaling Considerations

| Area | Recommendation |
|------|----------------|
| Connection pool size | Default SQLx pool = 10; tune with `max_connections`. |
| DB indexing | Index `username` for fast lookup. |
| Concurrency | Use async DB driver (Tokio runtime handles I/O). |
| Migrations | Use `sqlx migrate` command for versioned schema updates. |

---

## 🧾 Summary

Replacing the in‑memory store with a database turns `rust-auth-service`
into a durable, production‑ready auth system.  
Key points:

- Add `SQLx` and connect to SQLite / PostgreSQL.  
- Migrate `AppState` to store a DB connection pool.  
- Replace HashMap locks with SQL queries.  
- Enjoy persistent users across restarts and horizontal scaling.

---
