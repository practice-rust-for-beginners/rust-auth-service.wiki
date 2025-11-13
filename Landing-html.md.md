
# 🎯 static/landing.html — Post‑Login Landing Page

The **`static/landing.html`** file serves as the post‑login destination page for authenticated users.  
It’s a simple confirmation that login was successful and provides a logout link (or button) to return to the login page.

---

## 🧱 File Purpose

- Acts as a **confirmation page** after successful authentication.  
- Displays a short welcome message for the logged‑in user.  
- Offers an option to **log out** (navigate back to `/`).  
- Demonstrates successful end‑to‑end flow of login → redirect → landing.

---

## 📂 File Path
```
static/landing.html
```

---

## 🧩 File Contents (Simplified)

```html
<!DOCTYPE html>
<html>
<head><title>Welcome</title></head>
<body>
  <h1>Welcome, you are logged in 🎉</h1>
  <p>This page confirms that your credentials were verified successfully.</p>

  <button id="logout">Logout</button>

  <script>
    document.getElementById("logout").addEventListener("click", () => {
      // Simulate logout by navigating back to the login page
      window.location.href = "/";
    });
  </script>
</body>
</html>
```

---

## 🧩 Section‑by‑Section Explanation

### 1️⃣ Static HTML Structure

| Element | Purpose |
|----------|----------|
| `<h1>` | Displays a friendly “Welcome” message after login success. |
| `<p>` | Briefly explains why the user is seeing this page. |
| `<button id="logout">` | Allows users to return to the login page, simulating logout. |

This page requires **no backend logic** — it is served statically via Axum’s `ServeDir`.

---

### 2️⃣ JavaScript Logout Logic

```js
document.getElementById("logout").addEventListener("click", () => {
  window.location.href = "/";
});
```

- When clicked, the browser navigates to the root (`/index.html`).  
- There is no separate authentication token to invalidate, because the app currently uses in‑memory user management without sessions.  

---

## 🧠 User Flow Recap

```
Login Page (index.html)
  ↓
POST /login → login_handler()
  ↓
Response "Login successful"
  ↓
JS redirect → /landing.html
  ↓
Axum ServeDir serves landing.html statically
  ↓
User clicks “Logout”
  ↓
Redirect → Login Page
```

---

## 🧩 Relationships with Other Files

| File | Role / Connection |
|------|--------------------|
| `index.html` | Redirects here upon successful login. |
| `routes.rs` | Serves this page under Axum’s `ServeDir`. |
| `handlers.rs` | Returns `"Login successful"` message that triggers JavaScript redirect to this page. |

---

## 🧩 Extension Ideas

| Enhancement | Description |
|--------------|--------------|
| **Display logged‑in username** | Modify login response to include username and inject into page via JS or DOM. |
| **Session State** | Add backend session token / cookie; check auth status before serving page. |
| **Styling** | Include a CSS file (`/static/style.css`) to style the landing experience. |
| **Logout API** | Create a real `/logout` endpoint that clears session data if added later. |

---

## 🧩 Technology Used

| Layer | Purpose |
|--------|----------|
| HTML 5 | UI markup for display. |
| JavaScript | Client‑side navigation (logout redirect). |
| Axum ServeDir | Serves page at `/landing.html`. |

---

## 🧾 Summary

`landing.html` marks the completion of the successful authentication flow.  
It’s pure frontend and acts as a user‑friendly confirmation page while maintaining project simplicity.  
Future iterations could introduce real sessions and logout logic, but for demonstration purposes this page validates a working login loop.

---

## 🔚 End of Frontend Section

This concludes the **static frontend wiki** portion.  
You now have documentation for:
- `index.html` (Login)
- `signup.html` (Sign Up)
- `reset_password.html` (Reset Password)
- `landing.html` (Landing after login)

All served by Axum’s `ServeDir` and communicating with `handlers.rs` logic.

---
