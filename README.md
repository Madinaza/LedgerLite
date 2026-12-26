# LedgerLite

A small double-entry bookkeeping service in Java and Spring Boot. A learning project.

- **API:** register and sign in with JWT, record and list transactions
- **Validation:** requests are checked with Jakarta Bean Validation
- **Documentation:** Swagger UI through springdoc
- **Reports:** a scheduled job mails a daily report
- **Storage:** JPA with an in-memory H2 database for development, PostgreSQL with Docker Compose

## Run it

```bash
docker compose up --build
```

## Not there yet

Automated tests, continuous integration, database migrations and roles.
