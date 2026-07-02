# SpecKit Workflow: Specify → Plan → Tasks → Implement

> Complete walkthrough of the SDD workflow using SpecKit commands with a real example.

## Overview

The SpecKit workflow transforms a single sentence of intent into production-ready code through 4 phases, each producing version-controlled artifacts.

```
/speckit.specify → /speckit.plan → /speckit.tasks → /speckit.implement
      ↓                  ↓                 ↓                  ↓
   spec.md           plan.md           tasks.md           src/ + tests/
                   research.md
                   data-model.md
                   contracts/
```

## Phase 1: Specify — From Idea to Structured Spec

### Command

```
/speckit.specify Real-time chat system with message history, user presence, and file sharing for teams up to 100 users
```

### What Happens

1. **Auto-numbering**: Scans `specs/` directory, creates `001-real-time-chat-system/`
2. **Branch creation**: `git checkout -b 001-real-time-chat-system`
3. **Template population**: Generates `spec.md` with structured sections
4. **Ambiguity detection**: Marks unclear requirements with `[NEEDS CLARIFICATION]`

### Generated spec.md Structure

```markdown
# Feature Specification: Real-time Chat System

**Feature Branch**: `001-real-time-chat-system`
**Status**: Draft

## User Scenarios & Testing

### User Story 1 - Send and Receive Messages (Priority: P1)
**Why this priority**: Core functionality without which nothing works
**Independent Test**: Two users can exchange messages in a room

**Acceptance Scenarios**:
1. Given User A and User B are in the same room, When User A sends a message, Then User B sees it within 500ms
2. Given User A sends a message while User B is offline, When User B comes online, Then they see the missed message

### User Story 2 - Message History (Priority: P2)
...
```

### Quality Checklist (run /speckit.checklist after)

- [ ] All user stories independently testable
- [ ] No [NEEDS CLARIFICATION] markers remain
- [ ] Edge cases covered (empty state, error state, loading state)
- [ ] Success criteria are measurable
- [ ] Requirements are unambiguous

## Phase 2: Plan — From Spec to Architecture

### Command

```
/speckit.plan
```

### What Happens

1. **Reads spec.md** — extracts user stories, requirements, entities
2. **Research phase** — investigates technology options
3. **Constitutional gates** — checks against `.speckit/constitution.md`
4. **Generates artifacts**:
   - `plan.md` — technical architecture and decisions
   - `research.md` — technology comparisons with rationale
   - `data-model.md` — entities, relationships, schemas
   - `contracts/` — API specifications (OpenAPI/GraphQL)
   - `quickstart.md` — validation scenarios

### Generated plan.md Structure

```markdown
# Implementation Plan: Real-time Chat System

## Summary
Real-time messaging with WebSocket transport, PostgreSQL for persistence,
Redis for presence tracking. Horizontal scaling via pub/sub.

## Technical Context
- **Language/Version**: TypeScript 5.5, Node.js 22
- **Primary Dependencies**: ws, PostgreSQL, Redis (ioredis)
- **Storage**: PostgreSQL (messages), Redis (presence, pub/sub)
- **Testing**: vitest, supertest
- **Scale/Scope**: 100 concurrent users, 10k messages/day

## Constitution Check
- [x] Library-First: Chat engine is standalone npm package
- [x] CLI Interface: chat-engine exposes CLI for testing
- [x] Simplicity Gate: 2 projects (chat-engine, chat-api)
- [x] Anti-Abstraction Gate: Using ws directly, no Socket.IO wrapper
```

## Phase 3: Tasks — From Plan to Executable Tickets

### Command

```
/speckit.tasks
```

### What Happens

1. **Reads**: `plan.md`, `data-model.md`, `contracts/`
2. **Derives tasks**: Each contract → task batch, each entity → model task
3. **Parallelization**: Tasks on different files marked `[P]`
4. **Orders by dependency**: Foundational → User Story 1 → User Story 2 → Polish

### Generated tasks.md Structure

```markdown
# Tasks: Real-time Chat System

## Phase 1: Setup
- [ ] T001 Create project structure per plan.md
- [ ] T002 [P] Initialize TypeScript + vitest config
- [ ] T003 [P] Configure ESLint + Prettier

## Phase 2: Foundational (BLOCKS all user stories)
- [ ] T004 Setup PostgreSQL schema and migrations
- [ ] T005 [P] Setup Redis connection and pub/sub
- [ ] T006 [P] Create base Message entity in src/models/Message.ts

## Phase 3: User Story 1 - Send/Receive Messages (P1) 🎯 MVP
### Tests for US1
- [ ] T007 [P] [US1] Contract test: POST /rooms/:id/messages
- [ ] T008 [P] [US1] Integration test: WebSocket message delivery
### Implementation for US1
- [ ] T009 [US1] Implement MessageService.send()
- [ ] T010 [US1] Implement WebSocket broadcast handler
```

## Phase 4: Implement — From Tasks to Code

### Per-Task Workflow (TDD)

```
1. Write test     →  RED (test fails)
2. Implement      →  GREEN (test passes)
3. Refactor       →  Clean code
4. Commit         →  git commit -m "T009: MessageService.send()"
5. Next task
```

### Parallel Execution Strategy

```bash
# Tasks marked [P] can run simultaneously:
Terminal 1: T007 Contract test
Terminal 2: T008 Integration test

# After tests fail:
Terminal 1: T009 Implement send()
Terminal 2: T010 Implement broadcast
```

## Full Example: 15 Minutes to Production-Ready Specs

```bash
# From zero to complete feature spec in 15 minutes:

# 1. Initialize project
git init chat-app && cd chat-app
speckit init

# 2. Define constitution (one time)
/speckit.constitution

# 3. Create feature spec (5 min)
/speckit.specify Real-time chat with message history and file sharing

# 4. Generate plan + architecture (5 min)
/speckit.plan

# 5. Generate executable tasks (5 min)
/speckit.tasks

# Now you have:
# specs/001-real-time-chat/
#   ├── spec.md        # Complete feature spec
#   ├── plan.md         # Architecture decisions
#   ├── research.md     # Technology rationale
#   ├── data-model.md   # Entity definitions
#   ├── contracts/      # API specifications
#   ├── quickstart.md   # Validation guide
#   └── tasks.md        # Ready to execute

# 6. Start coding
/speckit.implement
```

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Jumping to implementation in spec.md | Templates enforce WHAT before HOW |
| Vague user stories | Each story must have Given/When/Then scenarios |
| Over-engineering | Constitution gates catch unnecessary complexity |
| Tasks too big | Each task should complete in <4 hours |
| Skipping Foundational phase | No user story can start before foundation is ready |
| Not marking [P] tasks | Miss parallel opportunities = slower delivery |

## Advanced: Evolving Specs

When requirements change mid-sprint:

1. Update `spec.md` with new/changed requirements
2. Run `/speckit.plan` to regenerate plan
3. Run `/speckit.tasks` to regenerate task list
4. Affected tasks automatically flagged for rework
5. Run `/speckit.analyze` to validate cross-artifact consistency
