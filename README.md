# Hybrid Secure File Transfer System (HybridTransfer)

A full-stack secure file transfer platform built with **Spring Boot 3 (Java)** and **Angular 16**. It combines **client-side digital signatures**, **server-side malware scanning (ClamAV)**, **hybrid cryptography (AES-256-CBC + RSA-2048-OAEP)**, **JWT authentication**, **brute-force & upload rate limiting**, and **automatic file expiration**.

> **Branding:** The application UI is titled **HybridTransfer** (`HybridFileTransfer`), and the backend Spring Boot service is named **SecureFileShare**.

---

## Table of Contents

- [Screenshots](#screenshots)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [End-to-End Processes & Flows](#end-to-end-processes--flows)
  - [1. User Registration & Key Generation](#1-user-registration--key-generation)
  - [2. Login, JWT & Brute-Force Protection](#2-login-jwt--brute-force-protection)
  - [3. File Upload, Signing, Scanning & Encryption](#3-file-upload-signing-scanning--encryption)
  - [4. File Download, Decryption & Signature Verification](#4-file-download-decryption--signature-verification)
  - [5. Automated File Expiration & Cleanup](#5-automated-file-expiration--cleanup)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [REST API Reference](#rest-api-reference)
- [Frontend Routes & Pages](#frontend-routes--pages)
- [Configuration Reference](#configuration-reference)
- [Prerequisites](#prerequisites)
- [How to Run the Project](#how-to-run-the-project)
  - [1. Run the Backend (Spring Boot)](#1-run-the-backend-spring-boot)
  - [2. Run the Backend with Docker](#2-run-the-backend-with-docker)
  - [3. Run the Frontend (Angular)](#3-run-the-frontend-angular)
  - [4. (Optional) Enable ClamAV Malware Scanning](#4-optional-enable-clamav-malware-scanning)
- [Security Layers & Implementation Notes](#security-layers--implementation-notes)
- [Troubleshooting](#troubleshooting)

---

## Screenshots

### Home — Upload & Transfer
Click or drag-and-drop a file to sign, scan, and send securely.

![Home Upload Page](docs/screenshots/home-upload.jpg)

### Sent Files
View files you have securely encrypted and shared with others.

![Sent Files Page](docs/screenshots/sent-files.jpg)

### Received Files (Inbox)
Inspect, decrypt (automatically or via 2-step manual key unlock), and download files sent to you.

![Received Files Inbox Page](docs/screenshots/received-files.jpg)

### Profile — RSA-2048 Encryption Keys
Copy your public key or re-verify your password to show, copy, or download your private key.

![Profile Encryption Keys Page](docs/screenshots/profile-keys.jpg)

---

## Key Features

- **Hybrid Encryption (AES-256 + RSA-2048):** Files are encrypted with a unique random 256-bit AES session key (CBC mode with a random 16-byte IV prepended). That AES key is encrypted with the recipient's RSA-2048 public key (`RSA/ECB/OAEPWithSHA-1AndMGF1Padding`).
- **Digital Signatures (SHA-256 with RSA):** Before upload, the sender's browser hashes the file with SHA-256 and signs the digest using the sender's RSA private key via `node-forge`. Recipients can verify integrity and authenticity during manual decryption.
- **ClamAV Malware Scanning (Optional, Fail-Closed):** Uploaded files are staged in `uploads/temp/` and streamed over TCP to `clamd` using the `zINSTREAM` protocol. Detected threats are immediately deleted, blocked, and recorded in the `malware_logs` table. If enabled and ClamAV is unreachable, uploads fail closed.
- **File Type & MIME Filtering:** Blocks executable and script extensions (`.exe`, `.bat`, `.sh`, `.cmd`, `.msi`, `.jar`, `.js`, `.vbs`, `.php`, `.py`, `.pl`, `.rb`) and dangerous MIME types (`application/x-msdownload`, `application/x-sh`, `application/javascript`).
- **JWT Stateless Authentication:** Spring Security issues HS256-signed JWTs valid for 24 hours (`86400000` ms) and hashes passwords with BCrypt.
- **Brute-Force Protection:** In-memory per-IP tracking blocks IPs for **2 minutes** after **5 failed attempts** on `/api/auth/login` or `/api/auth/verify-password` (HTTP `429`).
- **Upload Rate Limiting:** In-memory sliding window limits each IP to **5 uploads per 5 minutes** (HTTP `429`).
- **Encrypted Key Management:** Each user receives an RSA-2048 key pair at registration. Viewing, copying, or downloading the private key on the Profile page requires password re-verification.
- **Automatic File Expiration:** A scheduled cron job runs every minute (and once at startup) to permanently delete expired files from both disk and MySQL.
- **Two Decryption Modes:** Recipients can decrypt automatically using their cached/entered private key or use the guided **2-step manual decryption** workflow (unlock 64-char hex AES key, then decrypt and verify the signature).
- **Ciphertext Preview:** Both Sent and Inbox pages include a modal to inspect the first 5,000 characters of the raw encrypted file stored on the server.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | Angular 16, TypeScript 5.0, RxJS 7.8, SCSS, Hash-based Routing (`useHash: true`) |
| **Client Cryptography** | `node-forge` 1.3.3 (RSA-OAEP, RSAES-PKCS1-V1_5 fallback, AES-CBC / AES-ECB fallback, SHA-256 RSA signatures) |
| **Backend** | Java 17 (compatible with JDK 21), Spring Boot 3.2.3, Spring Web, Spring Scheduling, Lombok |
| **Security** | Spring Security 6, BCrypt, `jjwt` 0.11.5 (HS256 JWT) |
| **Database** | MySQL (`mysql-connector-j`), Spring Data JPA / Hibernate (`ddl-auto=update`) |
| **Antivirus** | ClamAV daemon (`clamd`) via TCP `zINSTREAM` |
| **Build & Container** | Maven 3.9+, Docker (`maven:3.9.6-eclipse-temurin-21` → `eclipse-temurin:21-jre-alpine`) |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Client["Angular 16 Frontend (Browser)"]
        UI["Pages: Home, Sent, Inbox,<br/>Receive, Profile, Auth"]
        CryptoFE["CryptoService (node-forge)<br/>• SHA-256 + RSA Sign/Verify<br/>• RSA-OAEP Key Decrypt<br/>• AES-256-CBC File Decrypt"]
        AuthFE["AuthService & AuthInterceptor<br/>JWT & Key Cache (localStorage)"]
        UI --> CryptoFE
        UI --> AuthFE
    end

    subgraph Server["Spring Boot 3 Backend (:8080)"]
        Filter["JwtAuthenticationFilter<br/>& SecurityConfig (CORS, Stateless)"]
        Controllers["REST Controllers<br/>Auth | File | User | Debug"]
        Guards["Security Guards<br/>• BruteForceProtectionService<br/>• UploadRateLimiterService<br/>• Extension & MIME Validation"]
        FileSvc["FileService<br/>+ Scheduled Cleanup Job"]
        CryptoBE["CryptoService (JCA)<br/>• RSA-2048 KeyGen & OAEP<br/>• AES-256-CBC File Encrypt<br/>• AES DB Field Encrypt"]
        ClamSvc["ClamAVService<br/>TCP zINSTREAM"]

        Filter --> Controllers
        Controllers --> Guards
        Controllers --> FileSvc
        FileSvc --> ClamSvc
        FileSvc --> CryptoBE
    end

    subgraph Storage["Persistence & External Services"]
        MySQL[("MySQL Database<br/>• users<br/>• files<br/>• malware_logs")]
        Disk[("Local Disk<br/>• uploads/temp/ (staging)<br/>• uploads/ (AES ciphertext)")]
        ClamD["ClamAV Daemon<br/>(:3310, optional)"]
    end

    Client -- "HTTPS/HTTP + Bearer JWT" --> Filter
    FileSvc --> MySQL
    FileSvc --> Disk
    Controllers --> MySQL
    ClamSvc -. "TCP zINSTREAM<br/>(when clamav.enabled=true)" .-> ClamD
```

---

## End-to-End Processes & Flows

### 1. User Registration & Key Generation

1. The user submits `username`, `email`, and `password` (minimum 6 characters) to `POST /api/auth/register`.
2. `AuthController` validates non-empty fields and password length.
3. `UserService.registerUser()`:
   - Generates a **2048-bit RSA key pair**.
   - Base64-encodes the X.509 public key and PKCS#8 private key.
   - Encrypts the private key using `CryptoService.encryptDatabaseField()` (AES with the backend master key) before persistence.
   - Hashes the password using `BCryptPasswordEncoder`.
   - Saves the new record to the `users` table.

### 2. Login, JWT & Brute-Force Protection

1. The user submits `username` and `password` to `POST /api/auth/login`.
2. Client IP is resolved via `X-Forwarded-For` (first entry) or `request.getRemoteAddr()`.
3. `BruteForceProtectionService` checks whether the IP is blocked (5 failed attempts → 2-minute lock, returns HTTP `429` with remaining time).
4. Spring Security's `AuthenticationManager` verifies credentials against the BCrypt hash.
   - On failure: failed attempt count increments; returns `400`.
   - On success: IP attempt counter resets; `JwtUtil` signs an HS256 JWT (`exp` = 24h) and returns `{ token, username }`.
5. The frontend `AuthService` stores `token` and `username` in `localStorage`, then immediately calls `GET /api/auth/profile` to fetch and cache the decrypted private key in `localStorage`.
6. `AuthInterceptor` catches `401`/`403` responses on protected calls, displays a session-expired toast, logs out, and redirects to `/#/login`.

### 3. File Upload, Signing, Scanning & Encryption

```mermaid
sequenceDiagram
    actor Sender
    participant FE as Angular Frontend
    participant BE as Spring Boot Backend
    participant AV as ClamAV (:3310)
    participant FS as Disk (uploads/)
    participant DB as MySQL

    Sender->>FE: Select file & enter receiverUsername
    FE->>BE: GET /api/users/{receiver}/public-key
    BE-->>FE: Receiver RSA Public Key
    FE->>FE: Compute SHA-256 hash & sign with<br/>Sender RSA Private Key (node-forge)
    FE->>BE: POST /api/files/upload (multipart:<br/>file, receiverUsername, signature)
    BE->>BE: Check IP block & upload rate limit (5 / 5 min)
    BE->>BE: Validate file extension & MIME type
    BE->>FS: Stage plaintext in uploads/temp/
    BE->>AV: Scan via zINSTREAM (if clamav.enabled=true)
    alt Malware detected
        AV-->>BE: "... FOUND"
        BE->>DB: Save MalwareLog record
        BE->>FS: Delete temp file immediately
        BE-->>FE: HTTP 400 Security Alert
    else Clean (or ClamAV disabled)
        AV-->>BE: "stream: OK"
        BE->>BE: Generate random AES-256 key
        BE->>BE: Encrypt file with AES-256-CBC (random 16B IV + ciphertext)
        BE->>BE: Encrypt Base64 AES key with Receiver RSA Public Key (OAEP)
        BE->>FS: Write ciphertext to uploads/{timestamp}_{name}
        BE->>FS: Delete temporary plaintext file
        BE->>DB: Save FileMetadata (path, encryptedAesKey, signature)
        BE-->>FE: HTTP 200 FileMetadata
    end
```

### 4. File Download, Decryption & Signature Verification

1. The recipient opens **Inbox** (`/#/inbox`), which calls `GET /api/files/inbox`.
2. **Download Authorization:** `GET /api/files/download/{fileId}` verifies that the authenticated user is either the `senderUsername` or `receiverUsername`, then streams the raw encrypted file bytes (`application/octet-stream`).
3. **Option A — Quick Download / Automatic Decrypt:**
   - Uses the private key from `localStorage` (or prompts via `PrivateKeyModalComponent`).
   - Decrypts `encryptedAesKey` with RSA-OAEP (with PKCS#1 v1.5 fallback) and Base64-decodes the 44-char string to the raw 32-byte AES key.
   - Decrypts the file content using AES-256-CBC (with AES-ECB legacy fallback).
   - Triggers a browser download of the decrypted file.
4. **Option B — Manual 2-Step Decryption (`openDecryptModal`):**
   - **Step 1:** User pastes their RSA private key to unlock the AES session key, displayed as a **64-character hex string**.
   - **Step 2:** User pastes the 64-character hex key; the frontend downloads the encrypted blob, decrypts it client-side, fetches the sender's public key via `GET /api/users/{sender}/public-key`, verifies the `SHA-256` RSA signature (warning on mismatch), and triggers the download.
5. **View Encrypted Modal:** Available on both **Sent** and **Inbox** pages to inspect the raw encrypted bytes (first 5,000 characters) directly.
6. **Receive by File ID (`/#/receive`):** Allows entering a numeric `fileId` to download the raw encrypted blob directly (decryption is performed via the **Inbox** page).

### 5. Automated File Expiration & Cleanup

- `SecureFileShareApplication` enables scheduling with `@EnableScheduling`.
- `FileService.deleteExpiredFiles()` runs:
  - Once at startup (`@PostConstruct`).
  - Periodically according to `file.cleanup.cron` (default `0 * * * * *` — every minute).
- Any `FileMetadata` row older than `file.expiration.minutes` (configured to `60` minutes in `application.properties`, code fallback `2` minutes) has its ciphertext file deleted from disk and its database row removed.
- Authenticated debug endpoints (`/api/debug/info` and `/api/debug/trigger-cleanup`) allow inspecting server time/cutoff/expired counts and triggering cleanup manually.

---

## Project Structure

```text
File Secure Transfer/
├── docs/
│   └── screenshots/                        # README UI screenshots
│       ├── home-upload.jpg
│       ├── sent-files.jpg
│       ├── received-files.jpg
│       └── profile-keys.jpg
├── Backend/
│   ├── Dockerfile
│   ├── pom.xml
│   ├── uploads/                            # Encrypted file storage (runtime)
│   └── src/main/
│       ├── resources/
│       │   └── application.properties      # App, DB, JWT, expiration & ClamAV config
│       └── java/com/hackathon/securefileshare/
│           ├── SecureFileShareApplication.java
│           ├── config/
│           │   └── SecurityConfig.java     # Stateless security, CORS, BCrypt
│           ├── controller/
│           │   ├── AuthController.java     # /api/auth/*
│           │   ├── FileController.java     # /api/files/*
│           │   ├── UserController.java     # /api/users/*
│           │   └── DebugController.java    # /api/debug/*
│           ├── dto/
│           │   ├── AuthRequest.java
│           │   ├── AuthResponse.java
│           │   ├── PrivateKeyRequest.java
│           │   └── UserProfile.java
│           ├── model/
│           │   ├── User.java               # users table
│           │   ├── FileMetadata.java       # files table
│           │   └── MalwareLog.java         # malware_logs table
│           ├── repository/
│           │   ├── UserRepository.java
│           │   ├── FileMetadataRepository.java
│           │   └── MalwareLogRepository.java
│           ├── security/
│           │   ├── JwtUtil.java
│           │   └── JwtAuthenticationFilter.java
│           └── service/
│               ├── BruteForceProtectionService.java
│               ├── ClamAVService.java
│               ├── CryptoService.java
│               ├── CustomUserDetailsService.java
│               ├── FileService.java
│               ├── UploadRateLimiterService.java
│               └── UserService.java
└── Frontend/
    ├── angular.json
    ├── package.json
    └── src/
        ├── environments/
        │   ├── environment.ts              # Dev API URL
        │   └── environment.prod.ts         # Prod API URL
        └── app/
            ├── app-routing.module.ts       # Hash routes
            ├── app.module.ts
            ├── auth.interceptor.ts         # Handles 401/403 redirect
            ├── layout/navbar/
            ├── components/
            │   ├── private-key-modal/
            │   ├── security-status/
            │   ├── toast/
            │   ├── upload-circle/
            │   └── upload-modal/
            ├── pages/
            │   ├── auth/login/
            │   ├── auth/register/
            │   ├── home/                   # Upload & signing workflow
            │   ├── profile/                # Key viewing/copying/downloading
            │   ├── receive/                # Raw download by file ID
            │   ├── received-files/         # Inbox, auto & manual decryption
            │   └── sent-files/             # Outbox & encrypted preview
            └── services/
                ├── api.service.ts
                ├── auth.service.ts
                ├── crypto.service.ts
                └── toast.service.ts
```

---

## Database Schema

Hibernate (`spring.jpa.hibernate.ddl-auto=update`) automatically manages these three MySQL tables:

| Table | Key Columns | Purpose |
| --- | --- | --- |
| `users` | `id`, `username` (unique), `email` (unique), `password` (BCrypt), `public_key` (TEXT), `encrypted_private_key` (TEXT) | Registered accounts and RSA-2048 key pairs |
| `files` | `id`, `file_name`, `sender_username`, `receiver_username`, `file_path`, `encrypted_aes_key` (TEXT), `signature` (TEXT), `created_at` | Metadata, encrypted session key, and sender signature for each stored file |
| `malware_logs` | `id`, `file_name`, `uploader_username`, `client_ip`, `virus_name`, `file_type`, `file_size`, `detected_at` | Audit log of ClamAV-detected malware upload attempts |

---

## REST API Reference

All endpoints except `/api/auth/**` and `/error` require the header:

```text
Authorization: Bearer <JWT_TOKEN>
```

> **Note:** Because `SecurityConfig` permits `/api/auth/**`, `/api/auth/profile` and `/api/auth/verify-password` are not blocked by the filter chain matcher itself, but both require a valid `Authentication` (JWT) to succeed.

### Authentication (`/api/auth`)

| Method | Endpoint | Auth | Request Body | Response |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | `{ username, email, password }` | `200` `{ message }` |
| `POST` | `/api/auth/login` | Public | `{ username, password }` | `200` `{ token, username }` · `429` if IP blocked |
| `GET` | `/api/auth/profile` | JWT | — | `200` `{ username, email, publicKey, encryptedPrivateKey }` *(contains decrypted private key)* |
| `POST` | `/api/auth/verify-password` | JWT | `{ password }` | `200` `{ message }` · `400` invalid · `429` if IP blocked |

### Users (`/api/users`)

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/users/{username}/public-key` | JWT | Returns `{ username, publicKey }` for encrypting or verifying signatures |

### Files (`/api/files`)

| Method | Endpoint | Auth | Parameters / Body | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/api/files/upload` | JWT | `multipart/form-data`: `file`, `receiverUsername`, `signature` | Validates, scans, encrypts, stores file, returns `FileMetadata` |
| `GET` | `/api/files/download/{fileId}` | JWT | Path `fileId` | Returns raw encrypted bytes (sender or receiver only) |
| `GET` | `/api/files/inbox` | JWT | — | List of `FileMetadata` received by current user |
| `GET` | `/api/files/sent` | JWT | — | List of `FileMetadata` sent by current user |

### Debug (`/api/debug`)

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/debug/info` | JWT | Returns server time, expiration window, cutoff time, total files, and expired count |
| `GET` | `/api/debug/trigger-cleanup` | JWT | Manually runs `FileService.deleteExpiredFiles()` |

---

## Frontend Routes & Pages

Routing uses hash strategy (`useHash: true`):

| Route | Component | Description |
| --- | --- | --- |
| `/#/` | `HomeComponent` | Upload circle, recipient modal, client-side signing & upload progress |
| `/#/sent` | `SentFilesComponent` | Outbox listing sent files with raw ciphertext preview modal |
| `/#/inbox` | `ReceivedFilesComponent` | Inbox with ciphertext preview, quick decrypt, and 2-step manual decrypt + signature verification |
| `/#/receive` | `ReceiveComponent` | Download raw encrypted file blob by numeric File ID |
| `/#/profile` | `ProfileComponent` | Account info, public key copy, password-gated private key view/copy/download |
| `/#/login` | `LoginComponent` | Sign in (displays brute-force lockout messages on HTTP `429`) |
| `/#/register` | `RegisterComponent` | Account registration with email and password confirmation validation |

---

## Configuration Reference

Key properties in `Backend/src/main/resources/application.properties`:

| Property | Current Value / Default | Description |
| --- | --- | --- |
| `spring.datasource.url` | `jdbc:mysql://<HOST>:<PORT>/<DB>` | MySQL JDBC connection string |
| `spring.datasource.username` | `<DB_USER>` | MySQL username |
| `spring.datasource.password` | `<DB_PASSWORD>` | MySQL password |
| `spring.jpa.hibernate.ddl-auto` | `update` | Hibernate schema auto-update |
| `spring.servlet.multipart.max-file-size` | `2GB` | Max single uploaded file size |
| `spring.servlet.multipart.max-request-size` | `2GB` | Max multipart HTTP request size |
| `file.upload-dir` | `uploads` | Directory for encrypted files (and `temp/` staging) |
| `server.port` | `${PORT:8080}` | Backend HTTP port (overridable via `PORT` env var) |
| `jwt.secret` | `<STRONG_SECRET>` | HS256 signing secret (at least 256 bits / 32+ chars) |
| `jwt.expiration` | `86400000` | JWT lifetime in ms (24 hours) |
| `file.expiration.minutes` | `60` | File retention period before deletion (fallback: `2`) |
| `file.cleanup.cron` | `0 * * * * *` | Cron schedule for expired file cleanup (every minute) |
| `clamav.enabled` | `false` | Enables ClamAV scanning (`true` = fail-closed) |
| `clamav.host` | `localhost` | ClamAV daemon host |
| `clamav.port` | `3310` | ClamAV daemon TCP port |
| `clamav.timeout` | `5000` | Socket connect/read timeout in ms |

> **Frontend API URL:** Both `Frontend/src/environments/environment.ts` and `environment.prod.ts` currently point to a deployed Railway URL (`https://secure-production.up.railway.app/api`). For local full-stack testing, update `Frontend/src/environments/environment.ts`:
>
> ```ts
> export const environment = {
>   production: false,
>   apiUrl: 'http://localhost:8080/api'
> };
> ```

---

## Prerequisites

- **Java JDK 17+** (JDK 21 is also supported and matches the Dockerfile)
- **Apache Maven 3.9+**
- **MySQL 8+** (remote or local instance)
- **Node.js** (LTS 18 or 20 recommended for Angular 16) & **npm**
- *(Optional)* **Docker** for containerized backend execution
- *(Optional)* **ClamAV (`clamd`)** listening on TCP port `3310`

---

## How to Run the Project

### 1. Run the Backend (Spring Boot)

Open a terminal in the `Backend` folder:

```powershell
cd "d:\File Secure Transfer\Backend"
```

*(Optional — recommended)* Override sensitive configuration with environment variables instead of relying on hardcoded values in `application.properties`:

```powershell
$env:SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/secure_file_share"
$env:SPRING_DATASOURCE_USERNAME="root"
$env:SPRING_DATASOURCE_PASSWORD="your_mysql_password"
$env:JWT_SECRET="replace-with-a-strong-32-plus-char-secret"
$env:PORT="8080"
```

Run directly with Maven:

```powershell
mvn spring-boot:run
```

Or build the executable JAR and run it:

```powershell
mvn clean package -DskipTests
java -jar target/secure-file-share-0.0.1-SNAPSHOT.jar
```

The backend API will be available at **`http://localhost:8080`**.

### 2. Run the Backend with Docker

```powershell
cd "d:\File Secure Transfer\Backend"
docker build -t secure-file-share-backend .
docker run -p 8080:8080 `
  -e PORT=8080 `
  -e SPRING_DATASOURCE_URL="jdbc:mysql://<HOST>:<PORT>/<DB>" `
  -e SPRING_DATASOURCE_USERNAME="<DB_USER>" `
  -e SPRING_DATASOURCE_PASSWORD="<DB_PASSWORD>" `
  -e JWT_SECRET="<STRONG_SECRET>" `
  secure-file-share-backend
```

> **Note:** `Backend/Dockerfile` exposes port `8088`, while `application.properties` defaults to `server.port=${PORT:8080}`. Pass `-e PORT=8080 -p 8080:8080` (or `-e PORT=8088 -p 8088:8088`) so the container port and exposed port match.

### 3. Run the Frontend (Angular)

Before starting locally against your local backend, set `apiUrl` in `Frontend/src/environments/environment.ts` to `http://localhost:8080/api`.

Open a second terminal in the `Frontend` folder:

```powershell
cd "d:\File Secure Transfer\Frontend"
npm install
npm start
```

*(Alternative using Angular CLI directly: `npx ng serve`)*

Open **`http://localhost:4200`** in your browser.

To create a production build:

```powershell
npm run build
```

Output is written to `Frontend/dist/hybrid-file-transfer/`.

### 4. (Optional) Enable ClamAV Malware Scanning

1. Start a ClamAV daemon (`clamd`) accessible on port `3310`, for example with Docker:
   ```powershell
   docker run -d --name clamav -p 3310:3310 clamav/clamav:latest
   ```
2. Enable scanning in `Backend/src/main/resources/application.properties` (or pass `-Dclamav.enabled=true` / `$env:CLAMAV_ENABLED="true"`):
   ```properties
   clamav.enabled=true
   clamav.host=localhost
   clamav.port=3310
   ```
3. You can test malware detection safely using the standard [EICAR test file](https://www.eicar.org/) — it should be rejected, deleted, and logged to `malware_logs`.

---

## Security Layers & Implementation Notes

When moving this project beyond a hackathon/demo environment, review the following items already visible in the codebase:

1. **Externalize Hardcoded Secrets:** `Backend/src/main/resources/application.properties` currently contains committed database credentials and a JWT secret, and `CryptoService.java` defines a hardcoded `DB_SECRET_KEY` used to encrypt private keys in MySQL. Rotate those credentials and load all secrets from environment variables or a secret manager.
2. **Database Field Encryption Mode:** `CryptoService.encryptDatabaseField()` currently uses `AES` (which defaults to ECB mode in JCA). Switching to `AES/GCM/NoPadding` with a random IV is recommended for production.
3. **Key Storage & Zero-Knowledge Trade-off:** Because ClamAV scans the uploaded file server-side before AES-256-CBC encryption, the server briefly sees plaintext in `uploads/temp/` during upload. Also, `AuthService.logout()` clears `token` and `username` from `localStorage` but does not remove `privateKey`; consider clearing `privateKey` on logout and migrating away from `localStorage` if stricter XSS protection is needed.
4. **CORS Configuration:** `SecurityConfig.java` allows `allowedOriginPatterns("*")` with `allowCredentials(true)` for convenient development. Restrict origins to your frontend domain in production.
5. **In-Memory Rate Limiting:** `BruteForceProtectionService` and `UploadRateLimiterService` store counters in `ConcurrentHashMap`, so limits reset on restart and are not shared across multiple backend instances.
6. **File Cleanup Path Safety:** Sanitize `originalFileName` (strip directory components) before building `Paths.get(uploadDir, ...)` to prevent path-traversal filenames.

---

## Troubleshooting

| Issue | Solution |
| --- | --- |
| `ng serve` / `npm start` fails on a very new Node.js version (e.g., Node 22/25) | Angular 16 targets Node 16/18/20 LTS. Switch using `nvm` / Volta to Node 20 LTS and re-run `npm install`. |
| Frontend hits the Railway backend instead of localhost | Update `apiUrl` in `Frontend/src/environments/environment.ts` to `http://localhost:8080/api`. |
| `ClamAV service unavailable. Upload blocked.` | Either start `clamd` on `localhost:3310` or set `clamav.enabled=false` for local dev. |
| HTTP `429 Too many failed attempts` | Wait 2 minutes for the automatic unblock or restart the backend (cache is in-memory). |
| HTTP `429 Upload limit exceeded` | Limit is 5 uploads per 5 minutes per IP. Wait for older timestamps to expire. |
| Backend fails to connect to MySQL | Verify MySQL is running, firewall allows the port, and `SPRING_DATASOURCE_URL` / credentials are valid. |
| Downloaded file won't decrypt | Ensure you paste the **64-character Hex AES session key** (not Base64 and not the RSA private key) in Step 2 of the manual decryption modal. |
