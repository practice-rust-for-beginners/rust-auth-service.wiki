
# 🌐 static/index.html — User Login Page

The **`static/index.html`** file provides the **frontend login interface** for the `rust-auth-service` web application.  
It serves as the initial page users see when accessing [http://localhost:8080](http://localhost:8080).

---

## 🧱 File Purpose

- Acts as the **entry point** of the web interface.  
- Provides a login form that captures username and password.  
- Sends login details to the backend `/login` API using JavaScript `fetch()`.  
- Redirects to `/landing.html` after successful authentication.  
- Supplies links to Signup and Password Reset pages.

---

## 📂 File Path
```
static/index.html
```

---

## 🧩 File Contents (simplified)

```html
<!DOCTYPE html>
<html>
<head><title>Login</title></head>
<body>
  <h1>User Login</h1>

  <form id="loginForm">
    <input type="text" id="username" placeholder="Username" required /><br>
    <input type="password" id="password" placeholder="Password" required /><br>
    <button type="submit">Login</button>
  </form>

  <p>
    <a href="/signup.html">Create Account</a> |
    <a href="/reset_password.html">Reset Password</a>
  </p>

  <script>
    document.getElementById('loginForm').addEventListener('submit', async (e)=>{
      e.preventDefault();
      const res = await fetch('/login', {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({
          username: document.getElementById('username').value,
          password: document.getElementById('password').value
        })
      });

      const message = await res.text();
      if (message.includes("Login successful")) {
        window.location.href = "/landing.html";
      } else {
        alert(message);
      }
    });
  </script>
</body>
</html>
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Page Structure
| Element | Description |
|----------|--------------|
| `<form id="loginForm">` | Captures username and password without page reload. |
| `<input id="username">` | Username text input. |
| `<input id="password" type="password">` | Password input (hidden text). |
| `<button type="submit">` | Triggers JavaScript handler, preventing default HTML form submission. |

---

### 2️⃣ Navigation Links  

Below the form are two helpful links:
- **Create Account** → `/signup.html` – opens signup page.  
- **Reset Password** → `/reset_password.html` – opens password reset page.

These references are handled via **static file routes** in `routes.rs`.

---

### 3️⃣ Embedded JavaScript Logic

The `<script>` block defines the login workflow.

| Line | Functionality |
|------|----------------|
| `document.getElementById('loginForm').addEventListener('submit', ...)` | Listens for submit event. |
| `e.preventDefault();` | Stops browser’s default form post (reloads page). |
| `fetch('/login', {...})` | Sends POST request to backend `/login` API endpoint. |
| `headers: { 'Content-Type': 'application/json' }` | Tells server to expect JSON. |
| `body: JSON.stringify(...)` | Converts form input into JSON payload with username and password. |
| `const message = await res.text();` | Reads the response message string. |
| `if (message.includes("Login successful"))` | Detects success condition. |
| `window.location.href = "/landing.html";` | Redirects user to landing page. |
| `else { alert(message); }` | Displays error from server. |

---

### 4️⃣ Interaction with Backend

| Frontend Action | Backend Handler | File |
|------------------|-----------------|------|
| Submits login JSON | `login_handler()` | `src/handlers.rs` |
| Authentication Check | Verifies user exists + bcrypt password match | handler logic |
| Redirect on Success | Browser loads `landing.html` | Served via `ServeDir` in `routes.rs` |

---

### 5️⃣ Dependencies & Technologies

- Pure HTML5 + Vanilla JavaScript.  
- No frameworks (suited for Beginners / Lightweight Demos).  
- Served by Axum’s `ServeDir`.  

No build step is needed — simply load in browser from the running server.

---

## 🧠 Responsibilities and Flow Summary

```
User → browser loads /index.html
 ↓
Submits credentials via fetch('/login')
 ↓
Axum routes → login_handler() validates
 ↓
If success: redirect /landing.html
Else       : show alert(message)
```

---

## 🧩 Relationships with Other Files

| Related File | Role |
|---------------|------|
| `routes.rs` | Serves this page under `/` via `ServeDir`. |
| `handlers.rs` | Processes the `/login` POST request. |
| `landing.html` | Destination page upon successful login. |
| `signup.html` / `reset_password.html` | Linked via anchors for user navigation. |

---

## 🧰 Developer Tips

- Keep the response strings from `handlers.rs` consistent (e.g., `"Login successful"`) to avoid mismatched redirects.  
- Add simple input validation (client‑side JS) to check empty fields before sending requests.  
- For demo UI changes, CSS can be added inline or as `/static/style.css`.

---

## 🧾 Summary

`index.html` is the **front door** to your authentication system.  
It supplies a minimal, functional interaction layer for users to authenticate against the Rust backend.  
Together with the handlers and Axum’s routing, it completes a full‑stack loop.

---

## 🔗 Next Wiki Page

➡️ Next: [`Signup-html.md`](Signup-html.md) — explains the Signup page structure and how it registers new users.
```

---

Would you like me to continue with the **`signup.html`** wiki page next?