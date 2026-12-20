# 🔐 SecureXfer — Encrypted File Transfer Web App
### Final Year Cybersecurity Project

---

## 📌 Overview

**SecureXfer** is a browser-based encrypted file transfer application that demonstrates real-world cryptographic principles without any server or backend. Every encryption and decryption operation happens entirely inside your browser — meaning the server (or anyone in between) **never sees your plaintext file or password**.

This project covers the three core pillars of information security:

| Principle | Implementation |
|-----------|---------------|
| **Confidentiality** | AES-256-GCM Encryption |
| **Integrity** | SHA-256 Hash Verification |
| **Authentication** | PBKDF2 Password-Based Key Derivation |

---

## ✨ Features

- 🔒 **Encrypt any file** using AES-256-GCM (industry standard)
- 🔓 **Decrypt files** with password + key metadata file
- 🔍 **Verify file integrity** using SHA-256 hashing
- 📊 **Security Report** auto-generated after every encryption
- 🛡 **Password strength meter** with real-time feedback
- 📦 **Drag & drop** file upload support
- 💻 **Zero-knowledge architecture** — nothing leaves your browser
- 📥 Downloads encrypted file (`.enc`) and key metadata (`.key.json`) separately

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| **React 19** | UI framework and state management |
| **Web Crypto API** | AES-256-GCM encryption, PBKDF2 key derivation, SHA-256 hashing (built into browser) |
| **Tailwind CSS** | Utility-based styling |
| **FileReader API** | Reading uploaded files as ArrayBuffer |
| **Blob + URL API** | Generating downloadable encrypted/decrypted files |

> ⚠️ No external cryptography libraries are used. All crypto is handled natively by the browser's built-in **Web Crypto API** (W3C Standard).

---

## 🔐 Cryptographic Design

```
PASSWORD
    │
    ▼
PBKDF2 (SHA-256, 250,000 iterations, 256-bit salt)
    │
    ▼
256-bit AES Key
    │
    ├──────────────────────┐
    ▼                      ▼
AES-256-GCM Encrypt    SHA-256 Hash
(96-bit random IV)     (of plaintext)
    │                      │
    ▼                      ▼
encrypted.enc         key.json
                      (salt + iv + hash + metadata)
```

### Why these choices?

- **AES-256-GCM** — Provides both encryption (confidentiality) AND authentication tag (tamper detection). Used by TLS 1.3, Signal, WhatsApp.
- **PBKDF2 (250,000 iterations)** — Slows down brute-force attacks. Even if attacker gets the `.enc` file, cracking the password takes enormous compute time.
- **Random Salt (256-bit)** — Prevents rainbow table attacks. Even the same password produces a different key each time.
- **Random IV (96-bit)** — Ensures the same file encrypted twice produces different ciphertext (semantic security).
- **SHA-256** — Verifies the decrypted file is byte-for-byte identical to the original.

---

## 🚀 How to Run

**Requirements:** Node.js 20.19+ or 22.12+.

```bash
cd securexfer
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).
To create a production build, run `npm run build` from the `securexfer` directory.

---

## 📖 How to Use

### 🔒 Encrypting a File

1. Click the **ENCRYPT** tab
2. Drag & drop any file (image, PDF, document, video, etc.)
3. Enter a strong password
4. Click **ENCRYPT FILE**
5. Watch the encryption pipeline run in real-time
6. Download two files:
   - `yourfile.enc` — the encrypted binary (unreadable without password)
   - `yourfile.key.json` — metadata (salt, IV, hash, filename)
7. Review the auto-generated **Security Report**

> 🔑 **Important:** Share the `.enc` file with the recipient. Send the `.key.json` and password via a **separate channel** (e.g., email the file, text the password separately).

---

### 🔓 Decrypting a File

1. Click the **DECRYPT** tab
2. Upload the `.enc` file
3. Upload the `.key.json` file
4. Enter the original password
5. Click **DECRYPT FILE**
6. The SHA-256 hash is automatically verified:
   - ✅ Match → File is authentic, download unlocked
   - ⚠️ Mismatch → File may be tampered, download blocked

---

### 🔍 Verifying File Integrity

1. Click the **VERIFY** tab
2. Upload any file
3. Optionally paste a known SHA-256 hash
4. Click **VERIFY INTEGRITY**
5. Get the computed hash + match/mismatch result

---

## 📁 Project Structure

```
.
├── README.md
├── SecureTransfer.jsx
├── SecureXfer.jsx
└── securexfer/
    ├── package.json
    └── src/
        └── App.jsx
```

The runnable Vite application is in `securexfer/`; its main UI is `securexfer/src/App.jsx`.

---

## 🎓 Academic Concepts Demonstrated

| Concept | Where Used |
|---------|-----------|
| Symmetric Encryption | AES-256-GCM |
| Key Derivation Function | PBKDF2 |
| Cryptographic Hash Function | SHA-256 |
| Authenticated Encryption | GCM authentication tag |
| Salt & IV (Nonce) | Preventing replay/rainbow attacks |
| Zero-Knowledge Architecture | Client-side only, no server |
| Integrity Verification | Hash comparison on decrypt |
| Confidentiality vs Integrity | Separate concerns handled separately |

---

## 📊 Security Report Fields Explained

After encryption, a report is generated containing:

- **Cipher** — AES-256-GCM (algorithm used)
- **Key Derivation** — PBKDF2 with 250K iterations
- **Salt Size** — 256-bit random salt
- **IV Size** — 96-bit GCM nonce
- **Auth Tag** — 128-bit GCM authentication tag
- **SHA-256 Hash** — Fingerprint of original file
- **Zero-Knowledge** — Confirmed client-side only

---

## ⚠️ Limitations & Scope

- This is a **client-side demonstration** — no network transfer is implemented
- Key distribution (sharing `.key.json`) must be done securely out-of-band
- Not designed for very large files (>500MB may be slow depending on device)
- Replay attack prevention is out of scope

---

---

## 📜 License
For academic use only.