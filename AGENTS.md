<<<# Ecomera Auth Service

## Project context

This repository implements Ecomera's authentication and authorization API. It is a Java 17 / Spring Boot 3.5.11 MVC service using Spring Security, JWT, PostgreSQL with Spring Data JPA, and Liquibase. Redis, Spring Cloud Config, Eureka client, Vault, Actuator, and Brave/Zipkin tracing dependencies/configuration are present; this confirms application integration points, not that external infrastructure is running or reachable.

Code is under `src/main/java/com/ecomera/auth`, organized by domain (`auth`, `user`, `token`, `security`) and shared concerns (`common`, `config`). Runtime configuration and Liquibase changelogs are under `src/main/resources`; tests and test configuration are under `src/test`. The API is exposed by `AuthController`; request/response DTOs live under `auth/dto`, and `GlobalExceptionHandler` maps API errors.

## Engineering conventions

- Preserve the existing domain-oriented package structure and Spring MVC/JPA architecture. Keep controllers focused on HTTP concerns, services on use cases, repositories on persistence, and DTOs at API boundaries.
- Prefer constructor injection, focused classes, clear names, and the smallest change that fits the existing design. Follow SOLID where it improves cohesion and testability; avoid speculative abstractions and dependencies.
- Validate request DTOs with the existing Jakarta validation approach. Use the established exception types and `GlobalExceptionHandler`; do not expose credentials, token contents, or internal exception details in responses or logs.
- Preserve API paths, JSON contracts, authentication behavior, and authorization rules unless the task explicitly requires a compatible contract change. Review `SecurityConfig`, JWT filters/services, and method security when changing access behavior.
- Use JPA entities and repositories for persistence. Add schema changes as new Liquibase changesets following `src/main/resources/db/changelog`; never edit an already-applied changeset. Include constraints and rollback where supported by the existing pattern.
- Treat Config Server, Eureka, Vault, Redis, PostgreSQL, and Zipkin as external integrations. Verify configuration and test setup in this repository; do not assume a deployed instance or reachability.

## Testing and workflow

- Tests use JUnit 5 through `spring-boot-starter-test`, Mockito, Spring Security test support, and Testcontainers for PostgreSQL, Redis, and Zipkin. Follow existing test placement and style. Cover success, validation, authorization, persistence, and failure cases relevant to a change.
- Before editing, inspect the affected implementation, configuration, tests, and API contract. Plan changes that cross layers or alter persistence/API behavior. Keep the diff focused and avoid unrelated refactoring.
- Run the relevant tests and, for a full verification, `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report commands and actual results; never claim an unrun check passed.
- Review the complete diff for compatibility, security, accidental generated files, and source changes outside scope. Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- The change meets stated acceptance criteria and follows the existing service boundaries and API/security conventions.
- Relevant tests cover expected behavior and important failure cases; required verification commands have been run and their results reported.
- Database changes use a new changeset and account for rollback where applicable; no applied changeset was edited.
- The final diff is focused, contains no secrets, and has been reviewed for compatibility and security.
