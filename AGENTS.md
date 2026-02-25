# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This is **ms-security**, a Spring Boot 3.2.3 security/authentication microservice (Java 17 target). It provides JWT-based authentication with 2FA, RBAC (roles/permissions), and user management. Data is stored in MongoDB.

### Required Services
| Service | How to start |
|---------|-------------|
| **MongoDB** | `sudo mongod --dbpath /data/db --fork --logpath /var/log/mongod.log` |
| **Spring Boot app** | `mvn spring-boot:run` (from repo root, port 8080) |

### Configuration
`src/main/resources/application.properties` is **gitignored**. You must create it before building/running. Required properties:
- `spring.data.mongodb.uri` — MongoDB connection string (default: `mongodb://localhost:27017/ms-security`)
- `jwt.secret`, `jwt.expiration` — JWT signing secret and token TTL in ms
- `mfa.url.send.code`, `mfa.url.verify.code` — MFA notification service URLs
- `user.url.send.password`, `user.url.reset.password` — Password reset notification URLs

The MFA/notification URLs point to an external notifications microservice. For local dev, these can be placeholder URLs; the app starts fine without them, but login flow will return HTTP 500 after credential validation if the notification service is unreachable.

### Build & Test
- **Build:** `mvn compile`
- **Test:** `mvn test`
- **Package:** `mvn package -DskipTests`
- **Run dev:** `mvn spring-boot:run`

### Key Gotchas
- The `.mvn/wrapper/` directory is missing from the repo, so `./mvnw` will not work out of the box. Use system `mvn` instead (installed via `sudo apt-get install -y maven`).
- The `contextLoads` test (`MsSecurityApplicationTests`) requires a running MongoDB instance — it boots the full Spring context.
- Endpoints `/roles` and `/permissions` are at root level (not under `/api/`), so they bypass the `SecurityInterceptor` — useful for quick API testing without a JWT.
- Protected endpoints under `/api/**` require a valid JWT in the `Authorization` header (Bearer token).
