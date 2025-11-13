
# 🪪 LICENSE — GNU General Public License v3.0 (or later)

The **`LICENSE`** file defines the legal terms under which this software can be used, modified, and distributed.  
For `rust-auth-service`, it contains the full official text of the **GNU General Public License version 3** from the Free Software Foundation.

---

## 🧱 Purpose of the File

- Ensures that anyone who receives a copy of the code knows the rights and obligations under the **GNU GPL v3**.  
- Protects the **author’s freedom** and enforces the same freedom downstream.  
- Is a **legal requirement** when you declare `license = "GPL-3.0-or-later"` inside `Cargo.toml`.  
- Serves as a reference in project documentation (README, repository listing, or crates.io).

---

## 🧩 File Structure

The file contains the *verbatim* GNU GPL v3 text; key sections inside it:

| Section | Summary |
|----------|----------|
| **Preamble** | Explains the philosophy of free software and user freedom. |
| **Terms and Conditions (0–17)** | Defines copyleft permissions, obligations, and definitions. |
| **Disclaimer of Warranty** | States the code is provided “as is,” without warranty. |
| **Limitation of Liability** | Limits author responsibility for damages. |
| **End of Terms and Conditions** | Closing of the license body. |
| **How to Apply These Terms to Your New Programs** | Guide for developers to reuse GPL for their own code bases. |

---

## ⚙️ How It Works in This Project

### License Declaration in Cargo.toml
```toml
license = "GPL-3.0-or-later"
```

This declaration tells Cargo (and anyone inspecting the package) that the `LICENSE` file contains the GPL v3 legal terms, and newer versions (e.g., GPL v4 if released) are also permitted — users may choose “v3 or later”.

### SPDX Header in Source Files
Each Rust module (e.g., `main.rs`, `handlers.rs`) includes:

```rust
// SPDX-License-Identifier: GPL-3.0-or-later
// Copyright (C) 2025  Aditya Pratap Bhuyan
```

This is a compact way to embed license information directly in source code, helping automated scanners (like GitHub’s license detection) confirm compliance.

---

## 🧠 Key Rights Granted by GPL v3

| Right | Description |
|-------|--------------|
| **Freedom to run** | Anyone can run the program for any purpose. |
| **Freedom to study and modify** | Access to source code is granted. |
| **Freedom to redistribute** | Copies can be freely shared. |
| **Freedom to distribute modified versions** | Modified versions must also remain licensed under GPL v3 (or later). |

These four freedoms ensure the project stays open and that derivative works can’t be re‑licensed under restrictive terms.

---

## ⚠️ Obligations for Contributors and Redistributors

- Must include the same `LICENSE` file and preserve headers in derived works.  
- Must release the modified source code if distributing binaries.  
- Must state changes made compared to the original.  

Failure to comply invalidates the right to redistribute under GPL terms.

---

## ⚙️ Relationships

| File | Relationship |
|------|--------------|
| `Cargo.toml` | Points at this file using `license = "GPL-3.0-or-later"`. |
| `README.md` | References it in the “License” section. |
| Source Files | Include short SPDX headers referencing this license. |

---

## 🧩 Maintenance Guidance

| Task | Recommendation |
|------|----------------|
| **Updating License Version** | Only if a newer GPL major version (v4) is officially published — then update SPDX identifiers and Cargo metadata. |
| **Contributors** | Include your name in source comments or a `CONTRIBUTORS.md` file; the license automatically protects your contributions under GPL v3. |
| **Adding Third‑Party Code** | Ensure any external snippet or dependency is compatible with GPL v3 (or more permissive like MIT/BSD). |

---

## 🧾 File Location and Reference

- File name: `LICENSE`
- Placement: Root of the project, adjacent to `Cargo.toml`.  
  Example path:  
  ```
  rust-auth-service/LICENSE
  ```
- Must be **verbatim**; no partial excerpts or wording changes should be made.

---

## 🧩 Common Questions

| Question | Answer |
|-----------|---------|
| *Can commercial products use this code?* | Yes, as long as they also distribute source code under GPL v3 when including your code. |
| *Can I modify and keep it closed source?* | No — GPL requires derivative code to remain open under the same license. |
| *Do I need to host the LICENSE file separately on documentation sites?* | Not mandatory, but recommended for clarity. |

---

## 🧭 Summary

- The LICENSE file ensures **legal clarity** and maintains project integrity as **Free Software**.  
- All users share equal rights to use, modify, and redistribute, provided they preserve the same license.  
- It works hand‑in‑hand with `Cargo.toml` license declaration and SPDX headers in your Rust source files.

---
