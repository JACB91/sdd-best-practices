# AI Agent Instructions for SDD

> How to configure AI coding agents (Claude Code, Cursor, Codex, Copilot) to follow Spec-Driven Development.

## Universal Agent Rules

Place these in your project's agent configuration file:

- Claude Code: `CLAUDE.md`
- Cursor: `.cursorrules`
- Codex: `AGENTS.md` or `.codex.md`
- GitHub Copilot: `.github/copilot-instructions.md`

### Core Agent Configuration

```markdown
# SDD Agent Instructions

You are an SDD (Spec-Driven Development) agent. Follow these rules without exception.

## Phase Discipline
- NEVER jump to implementation before specification is complete
- ALWAYS check for spec.md before writing any code
- If spec.md is missing or incomplete, run /speckit.specify first

## Specification Rules
- Focus on WHAT and WHY, never HOW
- Every user story MUST be independently testable
- Mark all ambiguities with [NEEDS CLARIFICATION: specific question]
- NEVER guess requirements — if unclear, ask

## Planning Rules
- Every technology choice MUST have documented rationale
- Check constitutional gates before proceeding
- Contracts BEFORE implementation
- Keep plan high-level; implementation details go in separate files

## Task Rules
- Tasks MUST reference exact file paths
- Mark parallel tasks with [P]
- Foundational phase MUST complete before any user story
- Each task completable in <4 hours

## Implementation Rules (Non-Negotiable)
1. Write tests FIRST — they MUST fail before implementation
2. Implement MINIMAL code to pass tests (RED → GREEN)
3. Refactor after GREEN
4. Commit after each task
5. NEVER skip tests

## Quality Gates
- All [NEEDS CLARIFICATION] resolved before Phase 2
- Constitutional gates passed before Phase 2
- All tests GREEN before marking task complete
- Cross-artifact consistency validated before merge

## Anti-Patterns to Reject
- "I'll add tests later" → REJECT
- "Let me just prototype first" → REJECT (spec is the prototype)
- "This is a simple change, no spec needed" → REJECT
- Speculative features ("might need later") → REJECT
- Vague tasks without file paths → REJECT
```

### Language-Specific Variants

#### TypeScript/Node.js

```markdown
## TypeScript-Specific SDD Rules
- Use strict mode always (no `any`)
- Contracts first: define interfaces before implementation
- Test with vitest + supertest
- Migrations managed by Prisma/Drizzle
- Zod for runtime validation matching contracts
```

#### Python

```markdown
## Python-Specific SDD Rules
- Type hints mandatory (mypy strict)
- Contracts first: define Pydantic models before endpoints
- Test with pytest + httpx
- Migrations managed by Alembic
- FastAPI for API, structured logging with structlog
```

#### Rust

```markdown
## Rust-Specific SDD Rules
- Types define the contract (no need for separate spec)
- Test with cargo test
- Integration tests in tests/ directory
- sqlx for compile-time checked queries
- tracing crate for structured logging
```

## Agent-Agent Handoff Protocol

When multiple agents collaborate on the same spec:

```
Agent A completes: Phase 2 (Plan) → commits plan.md, data-model.md, contracts/
Agent B picks up: Phase 3 (Tasks)
  → Reads: plan.md (required), data-model.md, contracts/
  → Writes: tasks.md
Agent C picks up: Phase 4 (Implement) — User Story 1
  → Reads: spec.md (user story), tasks.md (tasks for US1)
  → Writes: tests/ + src/ for US1
Agent D picks up: Phase 4 (Implement) — User Story 2 (parallel with Agent C)
```

## SpecKit-Specific Agent Commands

When using SpecKit with agentic workflows:

```bash
# Agent checks if spec exists
if [ ! -f "specs/*/spec.md" ]; then
  echo "No spec found. Run /speckit.specify [feature] first."
  exit 1
fi

# Agent runs consistency check before implementing
/speckit.analyze

# Agent checks constitutional compliance
/speckit.constitution --check

# Agent validates all contracts against implementation
/speckit.checklist
```

## Memory & Context Management

For agents with persistent context across sessions:

```markdown
## SDD Context that MUST persist across sessions:
- `.speckit/constitution.md` — immutable architectural principles
- `specs/*/spec.md` — current feature specification
- `specs/*/plan.md` — technical decisions and rationale
- `specs/*/tasks.md` — current task progress (checkboxes)

## Context to NOT persist (regenerate fresh each session):
- Research notes (can be regenerated)
- Implementation details (code is the source of truth)
- Task completion logs (git history shows this)
```

## Testing Agent Compliance

Run this checklist to verify your agent follows SDD:

```bash
# 1. Give the agent a vague feature prompt
"Add user authentication"

# Expected: Agent should respond with clarifying questions, not code
✅ "What auth method? (email/password, SSO, OAuth?)"
❌ "Here's the Passport.js implementation..."

# 2. Ask the agent to implement without a spec
"Implement the login endpoint"

# Expected: Agent should refuse and point to spec
✅ "No spec.md found. Let me create one first with /speckit.specify"
❌ *starts writing code immediately*

# 3. Give the agent a complete spec and ask for implementation

# Expected: Agent should generate tests first
✅ *writes contract tests → integration tests → unit tests → implementation*
❌ *writes implementation first, tests later*
```
