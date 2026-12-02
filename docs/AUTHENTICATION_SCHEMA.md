
# WoodNest Home – Authentication Database Schema

## 1. RefreshTokens Table

Stores refresh tokens for authenticated sessions.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| userId | UUID | Required, Foreign Key → Users.id |
| tokenHash | VARCHAR(255) | Required, Unique |
| expiresAt | TIMESTAMP | Required |
| revokedAt | TIMESTAMP | Optional |
| createdAt | TIMESTAMP | Default current time |

## 2. OtpChallenges Table

Stores email OTP verification challenges.

| Column | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| email | VARCHAR(255) | Required |
| otpHash | VARCHAR(255) | Required |
| purpose | VARCHAR(50) | Required |
| expiresAt | TIMESTAMP | Required |
| verifiedAt | TIMESTAMP | Optional |
| attempts | INTEGER | Default 0 |
| createdAt | TIMESTAMP | Default current time |

## 3. OTP Purposes

- EMAIL_VERIFICATION
- PASSWORD_RESET
- LOGIN_VERIFICATION

## 4. Relationships

1. One user can have multiple refresh token records.
2. One email can have multiple OTP challenge records over time.
3. A refresh token belongs to one user.
4. An OTP challenge is associated with an email and a specific purpose.

## 5. Design Rules

- Passwords must be stored as bcrypt hashes in Users.
- OTP values must be hashed before database storage.
- OTPs must expire after a short configured duration.
- Limit OTP verification attempts.
- Apply rate limits to OTP generation and verification.
- Refresh tokens must be rotated securely.
- Store only refresh token hashes in the database.
- Logout must revoke the relevant refresh token.
- Expired and revoked tokens must not be accepted.
- Access tokens should have a short lifetime.
- Never expose JWT secrets or OTP values in API responses or logs.
- Use secure, HttpOnly cookies for refresh tokens where appropriate.
