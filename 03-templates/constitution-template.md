# [PROJECT_NAME] Constitution

## Core Principles

### I. Library-First
Every feature MUST begin as a standalone library. No feature shall be implemented directly within application code without first being abstracted into a reusable library component.

### II. CLI Interface
All libraries MUST expose functionality via CLI:
- Accept text as input (stdin, args, files)
- Produce text as output (stdout)
- Support JSON for structured data exchange

### III. Test-First (NON-NEGOTIABLE)
All implementation MUST follow strict TDD:
1. Unit tests written FIRST and validated
2. Tests confirmed FAILING (RED phase)
3. Implementation written to pass tests (GREEN)
4. Code refactored for clarity (CLEAN)

### IV. Security Boundaries
- All user input MUST be validated at the boundary
- Secrets NEVER in code (use environment variables or secret manager)
- Authentication required for all non-public endpoints
- Rate limiting on all public endpoints

### V. Observability
- Structured JSON logging for all operations
- Metrics for all external calls (DB, API, cache)
- Trace IDs propagated across service boundaries
- Health check endpoint on every service

### VI. API Versioning
- Breaking changes require MAJOR version bump
- Backwards compatibility for 1 MAJOR version
- Deprecation notices 2 versions before removal
- OpenAPI spec mandatory for all endpoints

### VII. Simplicity
- Maximum 3 projects for initial implementation
- No future-proofing or speculative features
- Start with monolith, split only when proven necessary
- Additional projects require documented justification

### VIII. Anti-Abstraction
- Use framework features directly, don't wrap them
- Single model representation (no DTO-to-Entity mapping)
- No repository pattern unless multiple data sources exist
- No interface with single implementation

### IX. Integration-First Testing
Tests MUST use realistic environments:
- Prefer real databases over mocks
- Use actual service instances over stubs
- Contract tests mandatory before implementation

## Amendment Process

Modifications to this constitution require:
1. Documented rationale for change
2. Review and approval by project maintainers
3. Backwards compatibility assessment
4. Migration plan for existing code

## Governance

This constitution supersedes all other development practices.
All PRs and code reviews must verify constitutional compliance.
Complexity must be justified and documented in Complexity Tracking.

**Version**: 1.0.0 | **Ratified**: [DATE] | **Last Amended**: [DATE]