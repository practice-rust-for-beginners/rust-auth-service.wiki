
# 🔁 static/reset_password.html — Password Reset Page

The **`static/reset_password.html`** file enables existing users to reset their password without creating a new account.  
It connects directly to the backend **`/reset_password`** endpoint implemented in `handlers.rs`.

---

## 🧱 File Purpose

- Capture the username and new password from the user.  
- Send this information to the server’s password reset API.  
- Inform the user whether the operation was successful.  
- Provide a “Back to Login” link for navigation.

---

## 📂 File Path
```
static/reset_password.html
```

---

## 🧩 File Contents (Simplified)

```html
<!DOCTYPE html>
<html>
<head><title>Reset Password</title></head>
<body>
  <h1>Reset Password</h1>

  <form id="resetForm">
    <input type="text" id="username" placeholder="Username" required /><br>
    <input type="password" id="new_password" placeholder="New Password" required /><br>
    <button type="submit">Reset</button>
  </form>

  <p><a href="/">Back to Login</a></p>

  <script>
    document.getElementById('resetForm').addEventListener('submit', async (e)=>{
      e.preventDefault();
      const res = await fetch('/reset_password', {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({
          username: document.getElementById('username').value,
          new_password: document.getElementById('new_password').value
        })
      });
      alert(await res.text());
    });
  </script>
</body>
</html>
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Form Elements

| Element ID | Type | Purpose |
|-------------|------|----------|
| `username` | text | Identify the existing user. |
| `new_password` | password | Provide the new password value that will replace the old hash. |
| `resetForm` | form | Container for both inputs and the Reset button. |

The `required` attribute prevents empty form submission.

---

### 2️⃣ Navigation Link

```html
<p><a href="/">Back to Login</a></p>
```
Quickly returns users to the login page (`index.html`).

---

### 3️⃣ JavaScript Reset Logic

| Step | Behavior |
|------|-----------|
| Prevent default submit | Stops page reload. |
| Send POST to `/reset_password` | Calls the backend endpoint via Fetch API. |
| JSON.stringify() | Serializes form values to JSON. |
| Await response text | Displays server message alert (e.g., *“Password reset successful”* or *“User not found”*). |

---

### 4️⃣ Backend Interaction

| Frontend Action | Backend Handler | File / Module |
|------------------|----------------|----------------|
| Submit username + new password | `password_reset_handler` | `src/handlers.rs` |
| Data processing | Locks `AppState.users` → replaces hash with bcrypt `hash(new_password)` | `state.rs` |
| Returns message | JSON string “Password reset successful” or error | Handlers response |

---

### 5️⃣ Workflow Diagram

```
User → reset_password.html
 ↓
fill form → POST /reset_password
 ↓
handlers.rs/password_reset_handler()
  ↳ finds user in state.users
  ↳ bcrypt-hashes new password
  ↳ stores updated hash
 ↓
Server → "Password reset successful"
 ↓
Browser → alert("Password reset successful")
 ↓
User → return to Login
```

---

### 6️⃣ Technology Stack Used

| Layer | Role |
|-------|------|
| HTML 5 | Form layout. |
| JavaScript (fetch API) | Async HTTP request to Axum backend. |
| Axum ServeDir | Serves HTML file from `/static/_`. |
| Rust Handlers / State | Verify & modify user credentials. |

---

### 7️⃣ Relationships with Other Files

| Related File | Function |
|---------------|-----------|
| `handlers.rs` | Contains `password_reset_handler`. |
| `routes.rs` | Routes `/reset_password` requests to the handler. |
| `state.rs` | Provides in‑memory user store mutated during reset. |
| `models.rs` | Defines `PasswordResetRequest` used in this form. |
| `index.html` | Linked for Navigation back to Login. |

---

### 8️⃣ Developer Notes & Enhancements

| Goal | Suggestion |
|------|-------------|
| Auto‑redirect after success | Replace `alert()` with `if (message.includes("successful")) window.location.href = "/";`. |
| Add confirmation field | Add `Confirm Password` input and check both values match in JS. |
| Strength validation | Use regex or JS library to enforce minimum password rules. |
| Server rate limiting | Prevent brute‑force reset attempts using Axum middleware. |

---

## 🧾 Summary

`reset_password.html` is a small but crucial UI for password management.  
It bridges the frontend and backend to let users securely update credentials within the in‑memory authentication system.

---
