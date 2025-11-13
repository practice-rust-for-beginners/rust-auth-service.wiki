
# 🔒 Session Management & Authentication Enhancements  

This document explains how to extend `rust-auth-service` beyond its current in‑memory model to support persistent sessions and modern authentication mechanisms (Cookies or JWTs).  

---

## 🧱 Purpose

- Maintain **user login state** between HTTP requests.  
- Securely identify logged‑in users.  
- Protect static pages and API routes from unauthorized access.  

---

## 🧩 Current State (Without Sessions)

At present, each login request only returns message `"Login successful"` and the client redirects to `landing.html`.  
There is **no concept of a persistent session** — if the page reloads, the server has no way to know whether the user is authenticated.  

This is acceptable for demonstration purposes but insufficient for real‑world security.

---

## 🔐 Two Primary Approaches

| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| **Cookie‑based Session** | Server creates a unique session ID on login, stores it in state, sends cookie to client. | Simple stateful approach, easy to invalidate. | Requires server state (per‑user). |
| **JWT (JSON Web Token)** | Stateless token signed with secret key; client stores token locally and sends in headers. | No server side storage; easy horizontal scaling. | Requires signature verification and expiration handling. |

---

## 🧩 1️⃣ Cookie‑Based Session Implementation

### Needed Dependencies
```toml
[dependencies]
axum-extra = { version = "0.7", features = ["cookie"] }
uuid = { version = "1", features = ["v4"] }
```

### Simplified Code Changes

#### Add Session Store Field to AppState (in `state.rs`)
```rust
pub struct AppState {
    pub users: Arc<Mutex<HashMap<String, User>>>,
    pub sessions: Arc<Mutex<HashMap<String, String>>>, // session_id → username
}
```

#### Update Signup and Login Handlers (in `handlers.rs`)
```rust
use axum_extra::extract::cookie::{Cookie, CookieJar};

pub async fn login_handler(
    State(state): State<AppState>,
    jar: CookieJar,
    Json(payload): Json<LoginRequest>,
) -> (CookieJar, Json<String>) {
    let users = state.users.lock().unwrap();
    if let Some(user) = users.get(&payload.username) {
        if verify(&payload.password, &user.password_hash).unwrap() {
            // 1️⃣ Generate Session
            let session_id = Uuid::new_v4().to_string();
            state.sessions.lock().unwrap().insert(session_id.clone(), user.username.clone());

            // 2️⃣ Set Cookie
            let cookie = Cookie::build("session_id", session_id)
                .path("/")
                .http_only(true)
                .finish();

            let jar = jar.add(cookie);
            return (jar, Json("Login successful".into()));
        }
    }
    (jar, Json("Invalid credentials".into()))
}
```

#### Protect Routes with Session Check
```rust
pub async fn landing_handler(
    State(state): State<AppState>,
    jar: CookieJar,
) -> impl IntoResponse {
    if let Some(cookie) = jar.get("session_id") {
        let sessions = state.sessions.lock().unwrap();
        if sessions.contains_key(cookie.value()) {
            return Html("<h1>Welcome, logged in!</h1>");
        }
    }
    (StatusCode::UNAUTHORIZED, "Unauthorized")
}
```

---

## 🧩 2️⃣ JWT‑Based Authentication

### Add Dependencies
```toml
jsonwebtoken = "9"
serde = { version = "1.0", features = ["derive"] }
```

### Define Claims Struct
```rust
#[derive(Serialize, Deserialize)]
struct Claims {
    sub: String,        // username
    exp: usize,         // expiration timestamp
}
```

### Token Generation (in `login_handler`)
```rust
use jsonwebtoken::{encode, Header, EncodingKey};

let secret = std::env::var("JWT_SECRET").unwrap_or_else(|_| "secret123".into());
let expiration = chrono::Utc::now()
    .checked_add_signed(chrono::Duration::minutes(30))
    .unwrap()
    .timestamp() as usize;

let claims = Claims { sub: payload.username.clone(), exp: expiration };
let token = encode(&Header::default(), &claims, &EncodingKey::from_secret(secret.as_bytes())).unwrap();

Json(json!({
    "message": "Login successful",
    "token": token
}))
```

### Verify Token Middleware
Implement middleware that extracts the `Authorization: Bearer <token>` header and decodes it using `jsonwebtoken::decode()` before allowing access to protected routes.

---

## 🧩 3️⃣ Securing Static Pages (Frontend Changes)

For production, you can protect static pages in two ways:

| Approach | Description |
|-----------|-------------|
| Serve HTML through authenticated route | Instead of direct `ServeDir`, use handler that sends content only if session/token valid. |
| Client‑Side Check | Frontend JS verifies presence of cookie or JWT and redirects to login if absent. |

Example JS snippet for `landing.html` :
```js
if (!localStorage.getItem("jwt")) {
  window.location.href = "/";
}
```

---

## 🧩 4️⃣ Recommended Best Practices

| Area | Recommendation |
|------|----------------|
| Token expiry | Keep JWT expiration short (15–60 min). |
| Cookie security | Mark cookies `HttpOnly` and `Secure` (use HTTPS). |
| Refresh tokens | Issue separate refresh tokens if session must live longer. |
| Logout | Delete session entry or invalidate token on server. |
| Secret storage | Store `JWT_SECRET` in .env or environment variables. |
| Test coverage | Add integration tests to verify 401 for unauthorized access. |

---

## 🧩 5️⃣ Comparison Summary

| Feature | Cookie Sessions | JWT Tokens |
|----------|----------------|------------|
| State | Server‑side | Stateless |
| Scalability | Needs shared cache (Redis) for horizontal scaling | Simple across instances |
| Revocation | Easy (delete session record) | Complex (needs blacklist) |
| Client storage | Cookie | Local Storage / HTTP Header |
| Ideal for | Small apps / server control | APIs / mobile clients / microservices |

---

## 🧾 Summary

By adding either cookies or JWTs, you can transform `rust-auth-service`
from a demo authentication example into a stateful or stateless auth API
suitable for real applications.  

Choose the mechanism based on scale and deployment strategy:
- Cookies → simpler  
- JWT → scalable stateless auth.

---
