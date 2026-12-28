---
name: api-contract-review
description: Design or review a change to this service's REST endpoints, request/response DTOs, validation, status codes, or error responses.
---

# API contract review

1. Inspect `AuthController`, its request and response DTOs, security configuration, and `GlobalExceptionHandler` before proposing contract changes.
2. For each affected endpoint, verify method and path, authentication/authorization, request fields and validation, response shape, status codes, and error shape.
3. Keep JPA entities and internal token/password data out of public responses. Check that examples and logs do not expose secrets or personally sensitive values.
4. Assess compatibility for existing clients and service consumers. Prefer additive changes; if a breaking change is required, state the affected contract and migration needs explicitly.
5. Add or update controller tests for valid requests, validation failures, authorization outcomes, and response/error serialization. Run relevant tests and report actual verification results.
