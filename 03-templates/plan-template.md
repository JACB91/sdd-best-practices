# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

## Summary

[Primary requirement + technical approach from research]

## Technical Context

**Language/Version**: [e.g., TypeScript 5.5, Python 3.12, Rust 1.80]
**Primary Dependencies**: [e.g., FastAPI, React, tokio]
**Storage**: [e.g., PostgreSQL, SQLite, DynamoDB]
**Testing**: [e.g., vitest, pytest, cargo test]
**Target Platform**: [e.g., Linux server, iOS 16+, WASM]
**Project Type**: [library/cli/web-service/mobile-app/desktop]
**Performance Goals**: [e.g., 1000 req/s, <200ms p95, 60fps]
**Constraints**: [e.g., <100MB memory, offline-capable]
**Scale/Scope**: [e.g., 10k users, 1M records, 50 screens]

## Constitution Check

*GATE: Must pass before research. Re-check after design.*

### Simplicity Gate (Article VII)
- [ ] Using <=3 projects?
- [ ] No future-proofing?
- [ ] No speculative features?

### Anti-Abstraction Gate (Article VIII)
- [ ] Using framework directly?
- [ ] Single model representation?

### Integration-First Gate (Article IX)
- [ ] Contracts defined?
- [ ] Contract tests written?

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
└── tasks.md             # Phase 2 output
```

### Source Code (repository root)

```text
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/
```

**Structure Decision**: [Document selected structure]

## Complexity Tracking

> Fill ONLY if Constitution Check has violations

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |