
# 🧾 static/signup.html — User Signup Page

The **`static/signup.html`** file implements the **user registration interface** for the `rust-auth-service`.  
It allows new users to create accounts that are persisted within the application’s in‑memory store.

---

## 🧱 File Purpose

- Provides a **form** for creating new users.  
- Sends the user’s credentials to the backend `/signup` API endpoint.  
- Displays success or error messages.  
- Gives users an easy link back to the Login page.  

---

## 📂 File Path
```
static/signup.html
```

---

## 🧩 File Contents (Simplified)

```html
<!DOCTYPE html>
<html>
<head><title>Sign Up</title></head>
<body>
  <h1>Sign Up</h1>

  <form id="signupForm">
    <input type="text" id="username" placeholder="Username" required /><br>
    <input type="password" id="password" placeholder="Password" required /><br>
    <button type="submit">Sign Up</button>
  </form>

  <p><a href="/">Back to Login</a></p>

  <script>
    document.getElementById('signupForm').addEventListener('submit', async (e)=>{
      e.preventDefault();
      const res = await fetch('/signup', {
        method:'POST',
        headers:{'Content-Type':'application/json'},
        body: JSON.stringify({
          username: document.getElementById('username').value,
          password: document.getElementById('password').value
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

### 1️⃣ User Form

| Element ID | Purpose |
|-------------|----------|
| `username` | Captures the desired login identifier. |
| `password` | Captures the chosen password (plaintext client‑side, hashed server‑side). |
| `signupForm` | Main form element whose submit event is handled by JavaScript. |

Input fields use the `required` attribute for basic HTML5 validation.

---

### 2️⃣ Navigation Link

```html
<p><a href="/">Back to Login</a></p>
```

This link lets the user return to the login page (`index.html`) if they already have an account.

---

### 3️⃣ JavaScript Fetch Logic

| Step | Description |
|------|--------------|
| `preventDefault()` | Prevents browser reload on form submission. |
| `fetch('/signup', {…})` | Sends a POST request to the signup endpoint. |
| `headers` | Marks content as JSON. |
| `body` | Contains the entered username and password encoded as JSON. |
| `alert(await res.text())` | Displays the server’s response message (e.g. “User created successfully”). |

If backend returns `"User already exists"`, the alert shows that.  

---

### 4️⃣ Backend Workflow

| Frontend Action | Backend Process | File |
|-----------------|-----------------|------|
| POST to `/signup` | Calls `signup_handler()` | `src/handlers.rs` |
| Server locks `AppState.users` | Checks whether username already exists | `state.rs` |
| If new | Hashes password and inserts `User` | |
| Responds with JSON string | Browser shows alert message  | |

---

### 5️⃣ Visual Flow

```
User → signup.html → POST /signup → handlers.rs/signup_handler()
               → User stored in memory → Alert “User created successfully”
               → User clicks “Back to Login” → index.html
```

---

### 6️⃣ Technologies Used

| Technology | Purpose |
|-------------|----------|
| HTML5 | Page structure and basic validation. |
| Vanilla JS Fetch API | Asynchronously send requests to backend. |
| Axum `ServeDir` | Serves this HTML file directly at `/signup.html`. |

---

### 7️⃣ Relationships with Other Files

| File / Module | Connection |
|----------------|-------------|
| `routes.rs` | Serves `signup.html` as a static file via `ServeDir`. |
| `handlers.rs` | Implements logic for `/signup` POST endpoint. |
| `state.rs` | Stores new user information in `HashMap`. |
| `models.rs` | Defines the `SignupRequest` struct used for this form. |
| `index.html` | Linked as “Back to Login”. |

---

### 8️⃣ Developer Tips

| Goal | Suggestion |
|------|-------------|
| Redirect after signup | Replace `alert(...);` with `window.location.href = "/landing.html";`. |
| Form validation | Add password length and strength checks in JS. |
| Prevent duplicate signups | Use server response checks and clear fields after failure. |
| Add CSS enhancement | Inline or external styling for better visuals. |

---

## 🧾 Summary

`signup.html` provides an intuitive user interface for new user registration.  
It sends data as JSON to the Axum backend, where it’s hashed and stored in memory for future authentication.

---
