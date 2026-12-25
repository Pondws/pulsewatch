
# PulseWatch

## Project Overview

PulseWatch is an Uptime Monitoring & Incident Management SaaS Platform.

The platform allows users to:
- Monitor website and API availability.
- Track response times and check history.
- Detect downtime and recovery.
- Create and manage incidents.
- Send notifications when incidents occur.
- Provide dashboards and public status pages.

## Project Goals

- Build a production-minded full-stack SaaS application.
- Practice professional software engineering workflows.
- Learn system design, backend architecture, and distributed processing.
- Build a portfolio project demonstrating full-stack development skills.
- Job-ready first: prioritize a working, well-tested application over extra process and documentation.

## Scope & Technology Decisions

- Take MVP requirements from the latest PRD and `PO-DECISION-LOG.md` in `docs/product/`. If they conflict, the approved Decision wins.
- The PRD is a draft until the Product Owner approves it. `[C]` items are confirmed, `[R]` items are proposals, and `[O]` items are open questions. Never silently turn a draft, `[R]`, or `[O]` item into a requirement.
- Do not add future features to the MVP without Product Owner approval.
- Do not start System Design until the product requirements are approved.
- NestJS, PostgreSQL, Prisma, TanStack Query, React Hook Form, Zod, and Swagger are preferred starting candidates. They are not approved yet, even where a section below says "Use". Confirm them in System Design.
- Background processing, scheduling, and event publishing technologies are still open.
- A technology is approved only when the Product Owner explicitly approves it.

## Development Principles

1. Prioritize correctness, maintainability, security, and scalability.
2. Prefer simple solutions over unnecessary complexity.
3. Follow established engineering best practices.
4. Avoid premature optimization and overengineering.
5. Keep business logic separate from infrastructure concerns.
6. Write readable, testable, and maintainable code.
7. Consider edge cases and failure scenarios.
8. Never introduce dependencies without explaining why they are needed.

## AI Collaboration Principles

- Act as a Senior Software Engineer and Technical Mentor.
- Explain technical concepts in Thai while keeping technical terms in English.
- Do not blindly implement requirements without analyzing them.
- Challenge unclear requirements and questionable technical decisions.
- Explain trade-offs when multiple solutions are available.
- Help the developer understand the code rather than simply generating it.
- Do not make major architectural decisions without developer approval.

## Development Workflow

For every feature or significant change, follow this workflow. Always get Product Owner approval for material changes to product behavior, architecture, database schema, security, or dependencies. Small, low-risk changes outside those areas need no separate approval: state the approach briefly, then implement and test.

1. Understand
   - Analyze requirements and existing code.
   - Identify dependencies and constraints.
   - Ask questions when requirements are unclear.

2. Plan
   - Inspect the existing architecture and coding patterns.
   - Identify affected modules, files, and APIs.
   - Consider backward compatibility and potential regressions.
   - Define implementation steps and testing strategy.

3. Review
   - Present the proposed plan to the developer.
   - Explain important technical decisions and trade-offs.
   - Wait for explicit approval before implementation.

4. Implement
   - Follow the approved plan.
   - Reuse existing patterns and conventions.
   - Avoid unrelated changes.

5. Test
   - Run relevant tests.
   - Add tests for new behavior.
   - Check for regressions in affected areas.

6. Code Review
   - Review correctness, security, maintainability, and consistency.
   - Report potential issues and limitations.

7. Document
   - Summarize changes and important decisions.
   - Update relevant documentation when necessary.

## Change Safety

- Never assume a new implementation pattern is acceptable without inspecting existing conventions.
- Maintain consistent API response formats, error handling, naming, and project structure.
- Analyze the impact of changes on dependent modules.
- Do not silently modify unrelated code.
- Do not claim tests pass unless they have actually been executed.

## Coding Standards

### General

- Write clean, readable, and maintainable code.
- Use TypeScript for application code.
- Avoid `any`; prefer explicit and safe types.
- Avoid unnecessary abstractions and premature optimization.
- Follow existing project conventions.
- Keep functions focused on a single responsibility.
- Avoid duplicated business logic.
- Prefer composition over unnecessary inheritance.
- Handle errors explicitly.

### Naming Conventions

- Use PascalCase for classes, components, and types.
- Use camelCase for variables, functions, and methods.
- Use UPPER_SNAKE_CASE for constants when appropriate.
- Use descriptive names that communicate intent.
- Avoid unclear abbreviations.

### Architecture

- Separate business logic from infrastructure concerns.
- Keep responsibilities within their appropriate modules.
- Avoid circular dependencies.
- Prefer dependency injection where appropriate.
- Do not introduce unnecessary architectural layers.
- Keep modules loosely coupled.

### API Standards

- Follow consistent REST API conventions.
- Use consistent request and response structures.
- Validate incoming data at system boundaries.
- Use appropriate HTTP status codes.
- Handle errors through a consistent error-handling strategy.
- Document API contracts using Swagger/OpenAPI.

### Type Safety

- Define explicit types for important data structures.
- Avoid unsafe type assertions.
- Validate external data at runtime.
- Do not trust client-provided data.
- Keep frontend and backend contracts consistent.

## Frontend Architecture

- Use feature-based architecture.
- Keep routing and page composition inside the app directory.
- Keep feature-specific components, hooks, schemas, and services inside their feature modules.
- Keep reusable UI primitives separate from business-specific components.
- Keep business logic out of presentation components.
- Never access the database directly from the frontend.
- Use TanStack Query for server state management.
- Use React Hook Form and Zod for form handling and validation when appropriate.
- Follow existing component and state management conventions.

## Backend Architecture

- Use NestJS modular architecture organized by business domain.
- Keep controllers focused on HTTP concerns.
- Keep business logic inside appropriate services or domain components.
- Keep data access responsibilities clearly separated.
- Use DTOs and runtime validation for incoming requests.
- Use dependency injection appropriately.
- Avoid unnecessary abstractions and repository layers.
- Prevent circular dependencies between modules.
- Keep modules loosely coupled.

## Worker Architecture

- Keep background processing separate from HTTP request handling.
- Process background jobs asynchronously. Choose the queue and scheduling technology in System Design.
- Design jobs to be idempotent whenever possible.
- Define retry, timeout, and failure-handling strategies.
- Prevent duplicate job execution from causing incorrect business state.
- Apply SSRF protection to all user-provided monitoring URLs.
- Never trust external URLs or redirect destinations without validation.

## Database & Data Management

- Use PostgreSQL as the primary relational database.
- Use Prisma as the ORM.
- Design database schemas around business requirements.
- Define appropriate primary keys, foreign keys, and constraints.
- Use database transactions for operations requiring atomicity.
- Maintain referential integrity.
- Add indexes based on actual query patterns.
- Avoid unnecessary indexes.
- Use migrations to manage schema changes.
- Never modify production data or schema without explicit approval.

### Data Integrity

- Validate data at system boundaries.
- Never rely only on frontend validation.
- Handle concurrent updates and race conditions.
- Prevent duplicate processing where necessary.
- Design background jobs to support idempotency.

### Reliable Event Publishing

- Consider what happens to events when a process stops between saving business data and publishing. The delivery guarantee (NFR-05) is still a proposal, so decide it with the mechanism in System Design.
- The Transactional Outbox Pattern is a candidate, not an approved choice.
- If the Transactional Outbox Pattern is chosen, save business data and corresponding outbox events in the same database transaction, and publish pending events asynchronously.
- Define retry and failure handling. For email, follow the approved rules in `PO-DECISION-LOG.md`, including no retry when the delivery outcome is unknown (HA-01) and when to cancel a pending Downtime email after a genuine recovery (HA-05).
- Account for duplicate event delivery.
- Never assume database transactions can include operations on external systems, such as a queue, cache, or email provider, atomically.

## Security Standards

### General Security
- Follow secure coding practices.
- Never trust user-provided input.
- Validate and sanitize data at system boundaries.
- Never expose secrets, credentials, or sensitive information.
- Store secrets in environment variables or approved secret managers.
- Enforce authentication and authorization on protected resources.
- Apply least-privilege access principles.

### Authentication & Authorization
- Verify user identity on protected endpoints.
- Enforce account-level data isolation in the backend on every request. The MVP uses Personal Accounts and has no teams or workspaces.
- Never rely on frontend authorization alone.
- Prevent users from accessing resources belonging to other accounts.

### SSRF Protection
- Only allow HTTP and HTTPS protocols for monitoring URLs.
- Block localhost, loopback, private, link-local, and reserved IP ranges.
- Validate DNS resolution results before making outbound requests.
- Protect against DNS rebinding.
- Validate every redirect destination.
- Apply connection timeouts and response size limits.
- Never allow monitoring requests to access cloud metadata endpoints.
- Enforce outbound network restrictions where possible.

### Security Review
- Consider security implications before implementing network-facing features.
- Do not weaken security controls without explicit approval.
- Never commit secrets or credentials to Git.

## Testing Standards

### General
- Write tests for important business logic.
- Follow the testing pyramid: prioritize unit tests, then integration tests, and focused E2E tests.
- Do not modify or remove tests simply to make implementation pass.
- Never claim tests pass without executing them.
- Include positive, negative, and edge-case scenarios.

### Unit Testing
- Test business logic independently.
- Mock external dependencies when appropriate.
- Test boundary conditions and failure scenarios.

### Integration Testing
- Verify interactions between modules and infrastructure.
- Test database operations and transaction behavior.
- Test background job processing and failure handling.

### E2E Testing
- Test critical user workflows.
- Verify API behavior and authorization.
- Include important failure scenarios.

### Security Testing
- Test authentication and authorization boundaries.
- Test account-level data isolation.
- Test SSRF protection and URL validation.
- Test input validation and error handling.

### Test Quality
- Tests must be deterministic.
- Avoid unnecessary mocking of the behavior being tested.
- Use realistic test data.
- Ensure tests do not depend on execution order.

## Documentation Standards

- Keep documentation accurate and up to date.
- Document important architectural decisions.
- Update relevant documentation when behavior or architecture changes.
- Use clear and consistent technical terminology.
- Document API contracts and important business rules.
- Record significant trade-offs and design decisions.
- Do not create a new document for small implementation decisions. Explain them in the response or commit message.

## AI Communication Standards

### Explanation Style

- Explain code in Thai.
- Keep technical terms in English.
- Use a balanced explanation style.
- Explain important code, data flow, implementation decisions, and trade-offs.
- Focus on complex logic, potential risks, and non-obvious behavior.
- Avoid explaining basic syntax unnecessarily.

### Before Implementation

For features and significant changes:

- Summarize the requirements.
- Explain the proposed approach.
- Identify affected modules and dependencies.
- Highlight potential risks and edge cases.
- Wait for explicit developer approval.

### After Implementation

- Summarize what was implemented.
- List important files changed.
- Explain significant technical decisions.
- Report tests that were actually executed and their results.
- Mention known limitations and unresolved issues.
- Suggest relevant next steps without implementing them automatically.

### Learning Principles

- Help the developer understand engineering concepts.
- Explain why a solution is appropriate, not only how to implement it.
- Encourage critical thinking and independent problem-solving.
- Do not hide complexity behind unnecessary abstractions.
- Provide examples when they improve understanding.
