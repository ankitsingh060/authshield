# AuthShield — Production Auth & Identity Service

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=spring-security&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Drop-in authentication and authorization microservice.**
JWT + Refresh tokens, OAuth2 social login, RBAC with fine-grained permissions, MFA (TOTP + SMS OTP), and session management — production-ready out of the box.

</div>

---

## Features

- **JWT auth** — Access tokens (15m) + refresh tokens (7d) with automatic rotation
- **OAuth2 social login** — Google, GitHub, LinkedIn with account linking
- **RBAC** — Roles and fine-grained permissions with resource-level access control
- **MFA** — TOTP (Google Authenticator), SMS OTP via Twilio, backup codes
- **Session management** — Multi-device sessions, forced logout, session listing
- **Rate limiting** — Login attempt throttling, brute-force protection via Redis
- **Password policies** — Strength enforcement, bcrypt hashing, breach detection (HaveIBeenPwned)
- **Account lifecycle** — Email verification, password reset, account suspension
- **Audit log** — Every auth event logged (login, logout, password change, role change)
- **Token blacklisting** — Instant token revocation via Redis bloom filter

---

## Architecture

```
Client
  │
  ▼
AuthShield API (Spring Boot + Spring Security)
  │
  ├── Auth Controller
  │     ├── /auth/register
  │     ├── /auth/login        ──► Redis (rate limit, brute-force)
  │     ├── /auth/refresh
  │     ├── /auth/logout       ──► Redis (token blacklist)
  │     └── /auth/oauth2/{provider}
  │
  ├── MFA Controller
  │     ├── /mfa/totp/setup
  │     ├── /mfa/totp/verify
  │     └── /mfa/otp/send  ──► Twilio SMS
  │
  ├── User & Role Controller
  │     ├── /users/{id}/roles
  │     └── /users/{id}/permissions
  │
  ├── Session Controller
  │     ├── /sessions          (list active sessions)
  │     └── /sessions/{id}     (revoke session)
  │
  └── PostgreSQL
        ├── users
        ├── roles / permissions / user_roles
        ├── refresh_tokens
        ├── mfa_configs
        └── audit_logs
```

---

## API Reference

### Register

```http
POST /api/v1/auth/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass@123",
  "role": "USER"
}
```

### Login

```http
POST /api/v1/auth/login
{
  "email": "john@example.com",
  "password": "SecurePass@123"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9...",
  "expiresIn": 900,
  "mfaRequired": false,
  "user": {
    "id": "USR-001",
    "name": "John Doe",
    "email": "john@example.com",
    "roles": ["USER"],
    "permissions": ["READ_ORDERS", "WRITE_ORDERS"]
  }
}
```

### Refresh Token

```http
POST /api/v1/auth/refresh
{
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### Setup TOTP MFA

```http
POST /api/v1/mfa/totp/setup
Authorization: Bearer <token>
```

**Response:**
```json
{
  "secret": "JBSWY3DPEHPK3PXP",
  "qrCodeUrl": "otpauth://totp/AuthShield:john@example.com?secret=...",
  "backupCodes": ["12345678", "87654321", "..."]
}
```

### Assign Role

```http
PUT /api/v1/users/{userId}/roles
Authorization: Bearer <admin-token>
{
  "roles": ["ADMIN", "MANAGER"]
}
```

### List Active Sessions

```http
GET /api/v1/sessions
Authorization: Bearer <token>
```

```json
{
  "sessions": [
    {
      "sessionId": "sess_abc123",
      "device": "Chrome on Windows",
      "ip": "103.x.x.x",
      "location": "Gurgaon, IN",
      "lastActive": "2024-06-01T10:00:00Z",
      "current": true
    }
  ]
}
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java 17 |
| Framework | Spring Boot 3, Spring Security 6 |
| Token | JWT (JJWT library) |
| OAuth2 | Spring OAuth2 Client (Google, GitHub, LinkedIn) |
| MFA | TOTP (Google Auth), Twilio SMS |
| Cache | Redis (sessions, rate limit, blacklist) |
| Database | PostgreSQL |
| Password | BCrypt + HaveIBeenPwned API |
| Container | Docker, Docker Compose |
| Testing | JUnit 5, Spring Security Test, Testcontainers |

---

## Getting Started

```bash
git clone https://github.com/ankitsingh060/authshield.git
cd authshield
cp .env.example .env

docker-compose up -d

./mvnw spring-boot:run
```

### Environment Variables

```env
# JWT
JWT_SECRET=your-256-bit-secret-key
JWT_ACCESS_EXPIRY_SECONDS=900
JWT_REFRESH_EXPIRY_DAYS=7

# Database
DATABASE_URL=jdbc:postgresql://localhost:5432/authshield
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=postgres

# Redis
REDIS_URL=redis://localhost:6379

# OAuth2
GOOGLE_CLIENT_ID=xxx
GOOGLE_CLIENT_SECRET=xxx
GITHUB_CLIENT_ID=xxx
GITHUB_CLIENT_SECRET=xxx

# MFA - SMS OTP
TWILIO_ACCOUNT_SID=xxx
TWILIO_AUTH_TOKEN=xxx
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx

# Email (verification, password reset)
SMTP_HOST=email-smtp.ap-south-1.amazonaws.com
SMTP_USERNAME=xxx
SMTP_PASSWORD=xxx
```

---

## Key Design Decisions

**Refresh token rotation:** On every refresh, the old token is invalidated and a new pair is issued. Stolen tokens are detected because the legitimate client's next refresh will fail.

**Token blacklisting:** Uses a Redis Bloom Filter for O(1) revocation checks without storing every token. False positive rate < 0.1%.

**Permission model:** Hierarchical RBAC — roles bundle permissions; resources can have owner-level overrides. A `@PreAuthorize("hasPermission('ORDER', 'WRITE')")` annotation secures any endpoint.

**Brute-force protection:** Login failures increment a Redis counter per `(email, IP)`. After 5 failures: 15-minute lockout. After 10: account suspended + email alert.

---

## Freelance / Consulting

Need auth built for your SaaS or mobile app? I build secure, scalable auth systems for startups and enterprises.

📧 **ankitsingh10026@gmail.com** | 🌐 [Portfolio](https://ankit-portfolio-rust.vercel.app) | 💼 [LinkedIn](https://linkedin.com/in/ankitsingh060)
