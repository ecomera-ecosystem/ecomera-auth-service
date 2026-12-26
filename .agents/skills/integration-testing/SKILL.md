---
name: integration-testing
description: Design or troubleshoot tests that exercise Spring wiring, HTTP behavior, persistence, or external integration boundaries in this service.
---

# Integration testing workflow

1. Inspect existing tests and `TestcontainersConfiguration` before choosing a test boundary. The repository uses JUnit 5, Mockito, Spring Boot tests, Spring Security test support, and Testcontainers for PostgreSQL, Redis, and Zipkin.
2. Use a unit test with Mockito when validating isolated business behavior. Use Spring Boot/controller tests when framework wiring, validation, serialization, or security filters affect the result.
3. Use Testcontainers for behavior that depends on real database or integration semantics. Prefer the repository's existing container configuration and service connections; do not assume containers can start unless Docker is available.
4. Cover successful flows and meaningful failures: invalid input, missing records, uniqueness/constraint violations, authorization denial, and dependency failure where relevant.
5. Keep tests deterministic: avoid external shared environments, time-sensitive assertions, and reliance on network services outside the test setup.
6. Run the narrow test first, then `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`) when practical. Report environment limitations separately from test failures.
