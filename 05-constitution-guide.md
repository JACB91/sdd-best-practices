# Constitution Guide: Enforcing Architectural Discipline

> How to define, enforce, and evolve your project's architectural constitution.

## What Is a Constitution?

The constitution is your project's immutable DNA — a set of principles that govern how every specification becomes code. It's the architectural foundation that ensures consistency across features, developers, and AI agents.

## The 9-Article Framework

SpecKit's constitution template defines 9 articles. Articles I-III and VII-IX are built-in; Articles IV-VI are project-defined.

### Article I: Library-First Principle

```
Every feature MUST begin as a standalone library.
No feature shall be implemented directly within application code
without first being abstracted into a reusable library component.
```

**Why**: Forces modular design from the start. Prevents monoliths.
**Gate**: Is this feature a standalone library with clear boundaries?

### Article II: CLI Interface Mandate

```
All libraries MUST expose functionality via CLI:
- Accept text as input (stdin, args, files)
- Produce text as output (stdout)
- Support JSON for structured data exchange
```

**Why**: Enforces observability. Everything is inspectable and testable.
**Gate**: Can this feature be tested entirely via CLI?

### Article III: Test-First Imperative (NON-NEGOTIABLE)

```
All implementation MUST follow strict TDD:
1. Unit tests written FIRST
2. Tests validated and approved
3. Tests confirmed FAILING (RED)
4. Implementation written (GREEN)
5. Refactoring (CLEAN)
```

**Why**: Tests ARE the specification. Code without tests is undocumented.
**Gate**: Are tests written and failing before any implementation code?

### Articles IV-VI: Project-Defined

Define these based on your project's needs. Examples:

```markdown
### Article IV: Security Boundaries
- All user input MUST be validated at the boundary
- Secrets NEVER in code (use environment variables or secret manager)
- Authentication required for all non-public endpoints
- Rate limiting on all public endpoints

### Article V: Observability
- Structured JSON logging for all operations
- Metrics for all external calls (DB, API, cache)
- Trace IDs propagated across service boundaries
- Health check endpoint on every service

### Article VI: API Versioning
- Breaking changes require MAJOR version bump
- Backwards compatibility for 1 MAJOR version
- Deprecation notices 2 versions before removal
- OpenAPI spec mandatory for all endpoints
```

### Article VII: Simplicity

```
- Maximum 3 projects for initial implementation
- No future-proofing (YAGNI)
- Start with monolith, split only when proven necessary
- Additional projects require documented justification
```

**Why**: Prevents over-engineering. Complexity must earn its place.
**Gate**: Using ≤3 projects? No speculative features?

### Article VIII: Anti-Abstraction

```
- Use framework features directly, don't wrap them
- Single model representation (no DTO-to-Entity mapping unless proven)
- No repository pattern unless multiple data sources exist
- No interface with single implementation
```

**Why**: Abstractions add indirection cost. Prove the need first.
**Gate**: Using framework directly? Single model representation?

### Article IX: Integration-First Testing

```
Tests MUST use realistic environments:
- Prefer real databases over mocks
- Use actual service instances over stubs
- Contract tests mandatory before implementation
```

**Why**: Code that passes mocked tests fails in production.
**Gate**: Contracts defined? Contract tests written?

## Constitutional Gates in Practice

The implementation plan template enforces gates:

```markdown
### Phase -1: Pre-Implementation Gates

#### Simplicity Gate (Article VII)
- [ ] Using ≤3 projects?
- [ ] No future-proofing?

#### Anti-Abstraction Gate (Article VIII)
- [ ] Using framework directly?
- [ ] Single model representation?

#### Integration-First Gate (Article IX)
- [ ] Contracts defined?
- [ ] Contract tests written?
```

If a gate fails, document the violation:

```markdown
## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| 4th project (worker) | Async processing at scale | Serverless too expensive at our volume |
| Repository pattern | Multiple DB sources (Postgres + Redis) | Direct access can't handle multi-source |
```

## Evolving the Constitution

Constitutions evolve through amendments, not ad-hoc changes:

```markdown
## Amendment Process
1. Document rationale for change
2. Review and approval by maintainers
3. Backwards compatibility assessment
4. Migration plan for existing code
```

Example amendment:

```markdown
**Version**: 2.1.0 | **Amended**: 2026-07-02

### Amendment 2026-07-02-A: Added GraphQL Support to Article II
- **Rationale**: Team adopted GraphQL for complex query patterns
- **Before**: CLI only (stdin/stdout)
- **After**: CLI + GraphQL (preferred for complex reads)
- **Migration**: Existing CLI endpoints unchanged; new features may use GraphQL
```

## Constitution Templates by Project Type

### AI/ML Project

```markdown
### Article IV: Reproducibility
- Every experiment MUST be reproducible from versioned code
- Model weights versioned with code
- Data pipelines idempotent
- Random seeds documented

### Article V: Evaluation Gates
- Baseline metrics established before optimization
- A/B testing mandatory for user-facing changes
- Performance regression alerts on key metrics
```

### Mobile App

```markdown
### Article IV: Offline-First
- Core features MUST work offline
- Sync conflicts resolved deterministically
- Network state visible to user at all times

### Article V: Platform Parity
- Features ship simultaneously on iOS and Android
- Platform-specific UI follows platform conventions
- Shared business logic in cross-platform core
```

### Enterprise SaaS

```markdown
### Article IV: Multi-Tenancy
- Tenant data MUST be isolated at database level
- No tenant can access another tenant's data via API
- Tenant-specific configuration stored separately

### Article V: Audit Trail
- All state changes logged with actor, timestamp, old/new values
- Audit logs immutable and append-only
- Retention policy: 7 years minimum
```
