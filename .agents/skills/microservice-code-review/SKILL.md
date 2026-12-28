---
name: microservice-code-review
description: Review a proposed or completed change in this authentication service for architecture, security, compatibility, persistence, and regression risks.
---

# Microservice code review

Review the diff against the actual implementation and report actionable findings, ordered by severity. Do not rewrite code unless implementation is requested.

- Check that controller, service, repository, DTO, and security responsibilities remain separated and consistent with this service's domain packages.
- Examine authentication and authorization changes for bypasses, overly broad access, JWT/refresh-token exposure, unsafe password handling, and sensitive logging.
- Check request validation, error mapping, HTTP status codes, and response compatibility through `GlobalExceptionHandler` and existing DTOs.
- Check JPA relationships, transaction boundaries, query behavior, and database constraints. For schema changes, ensure a new Liquibase changeset is used and existing changesets remain untouched.
- Check Config Server, Eureka, Vault, Redis, and tracing integration changes against local configuration and dependencies; do not assume external runtime availability.
- Review tests for relevant success and failure behavior, then report unverified assumptions and any checks that were not run.
