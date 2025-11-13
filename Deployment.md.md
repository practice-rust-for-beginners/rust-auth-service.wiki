
# 🚀 Deployment — Running `rust-auth-service` in Different Environments

This page explains how to run or deploy **rust-auth-service** beyond local development.  
It covers **local builds**, **containerization**, and **lightweight cloud deployments** suitable for demos and production prototypes.

---

## 🧱 Purpose of this Guide

- Ensure consistent and reliable builds across environments.  
- Simplify packaging and distribution to servers or containers.  
- Provide guidance for configuring ports, runtime dependencies, and logging.

---

## 🧩 Prerequisites / Environment Checklist

| Requirement | Notes |
|--------------|-------|
| **Rust 1.75+** | Compile‑time dependency. Install via `rustup`. |
| **Cargo** | Comes with Rust toolchain. |
| **Tokio‑ready runtime** | Your hosting environment must allow asynchronous Rust network I/O. |
| **Port 8080** | Default HTTP port for the application. |
| **Static Files** | Keep `static/` folder alongside binary for HTML UI. |

---

## 🧩 1️⃣ Local Run (Development Mode)

```bash
cargo run
```

**Description:**
- Compiles debug binary in `target/debug/`.  
- Runs `main.rs`, which starts Axum server on `127.0.0.1:8080`.  
- Logs show:  
  ```
  🚀 Server running at http://127.0.0.1:8080
  ```

Navigate to [http://localhost:8080](http://localhost:8080) to view login page.

---

## 🧩 2️⃣ Building Release Binary

```bash
cargo build --release
```

Output: `target/release/rust-auth-service`

You can run directly:

```bash
./target/release/rust-auth-service
```

or move binary and `static/` folder together to any server:  

```
/opt/rust-auth-service/
├── rust-auth-service   # executable
└── static/             # HTML UI
```

---

## 🧩 3️⃣ Running via Docker (Containerized Deployment)

### ⚙️ Dockerfile

Create a file named **Dockerfile** in the project root:

```dockerfile
# --- Build Stage ---
FROM rust:1.75 as builder
WORKDIR /app
COPY . .
RUN cargo build --release

# --- Runtime Stage ---
FROM debian:bookworm‑slim
WORKDIR /app
COPY --from=builder /app/target/release/rust-auth-service ./
COPY static ./static
EXPOSE 8080
CMD ["./rust-auth-service"]
```

### 🧱 Build and Run Docker Image

```bash
docker build -t auth-service:latest .
docker run -p 8080:8080 auth-service:latest
```

Check output:

```
🚀 Server running at http://0.0.0.0:8080
```

Open [http://localhost:8080](http://localhost:8080) from your browser.

---

## 🧩 4️⃣ Configuring Port and Host Address

To bind the server to a public interface (e.g., in Docker or cloud):

### In `src/main.rs`
```rust
let addr = SocketAddr::from(([0, 0, 0, 0], 8080));
```
This allows connections from any host, not just localhost.

Alternatively, make port configurable via environment variable:

```rust
let port: u16 = std::env::var("PORT")
    .unwrap_or_else(|_| "8080".into())
    .parse()
    .unwrap();
let addr = SocketAddr::from(([0,0,0,0], port));
```

Then run:
```bash
PORT=9090 cargo run
```

---

## 🧩 5️⃣ Deploying to Cloud Services

| Platform | Notes / Instructions |
|-----------|----------------------|
| **Render.com** | Deploy from GitHub repo as a web service → Build Command `cargo build --release`, Start Command `./target/release/rust-auth-service`. |
| **Railway.app** | Auto‑builds Rust projects → configure PORT env variable. |
| **Fly.io** | Excellent for Rust binaries; see [fly.io/docs](https://fly.io/docs/) for Docker‑less deployments. |
| **Heroku (legacy)** | Use Dockerfile deployment route or set `PORT`. |
| **AWS EC2** | Copy binary and static/ via SCP; run as systemd service. |
| **Azure Container Apps** | Deploy Docker image directly. |

---

## 🧩 6️⃣ Logging & Monitoring

Add basic logging:

```rust
tracing_subscriber::fmt::init();
```

Then add as first line in `main()`:
```rust
#[tokio::main]
async fn main() {
    tracing_subscriber::fmt::init();
    // ...rest of code
}
```

In Docker containers, logs will stream to stdout for monitoring via `docker logs`.

---

## 🧩 7️⃣ Performance Tips

| Recommendation | Benefit |
|----------------|----------|
| `--release` build | Faster execution, smaller binary. |
| Use `RwLock` instead of `Mutex` for read‑heavy workloads. | Reduces blocking among concurrent requests. |
| Add Docker multi‑stage build | Keeps final image lean (~40‑50 MB). |
| Use reverse proxy (e.g. Caddy / Nginx) | TLS termination + gzip compression + access logs. |

---

## 🧩 8️⃣ Security Considerations

| Area | Recommendation |
|------|----------------|
| Plain HTTP | Always run behind HTTPS proxy in production. |
| Secrets | Do not store API keys in source; use .env files. |
| Passwords | Already hashed via bcrypt (default cost 12). |
| CORS | Add `tower-http cors` layer if frontend hosted separately. |
| Resource Limits | Configure ulimits / container CPU caps appropriately. |

---

## 🧾 Summary

| Deployment Mode | Command |
|-----------------|----------|
| **Local** | `cargo run` |
| **Production Build** | `cargo build --release` |
| **Docker Container** | `docker build -t auth-service . && docker run -p 8080:8080 auth-service` |
| **Cloud (Port Dyno)** | `PORT=$PORT ./rust-auth-service` |

---

## 🧭 Post‑Deployment Checklist

- ✅ Static files served correctly (`/index.html`).  
- ✅ Can sign up and log in through API.  
- ✅ Server logs and CORS policies configured if public.  
- ✅ Container or service health checks monitor port 8080.  

---

## 🧾 Conclusion

Deployment of Rust services is lightweight and straightforward.  
`rust-auth-service` can run as a single binary with no external dependencies.  
Existing cloud platforms can host it directly via Docker or bare metal execution, making it ideal for learning, demos, and small internal apps.

---
