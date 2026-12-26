---
name: spring-boot-feature
description: Implement or extend a feature in this Spring Boot service when work crosses its HTTP, service, persistence, validation, or security layers.
---

# Spring Boot feature workflow

1. Trace the requested behavior through the existing controller, DTO, service, repository, security, and configuration code. Identify the narrowest affected layers and preserve existing API behavior unless a contract change is required.
2. Define the HTTP contract before implementation: route and method, request/response DTOs, validation, status codes, and existing error response conventions. Keep persistence entities out of API responses.
3. Put orchestration and business rules in services; keep controllers focused on HTTP mapping and repositories focused on persistence. Use constructor injection and existing exception types.
4. Check authorization and sensitive-data handling for every new or changed endpoint. Avoid logging passwords, JWTs, refresh tokens, or other secrets.
5. Add focused tests at the appropriate level: service tests for business rules and failure paths; controller tests for request validation, response shape, and security behavior; integration tests when persistence or Spring wiring matters.
6. Run relevant tests, then `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`) when practical. Report actual results and inspect the diff for unrelated changes.
