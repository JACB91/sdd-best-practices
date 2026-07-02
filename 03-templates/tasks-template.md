# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/

**Format**: `[ID] [P?] [Story] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story (US1, US2, US3)

## Phase 1: Setup (Shared Infrastructure)

- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize [language] project with [framework] dependencies
- [ ] T003 [P] Configure linting and formatting tools

## Phase 2: Foundational (Blocking Prerequisites)

**CRITICAL**: No user story work until this phase is complete

- [ ] T004 Setup database schema and migrations framework
- [ ] T005 [P] Implement authentication/authorization framework
- [ ] T006 [P] Setup API routing and middleware structure
- [ ] T007 Create base models/entities that all stories depend on
- [ ] T008 Configure error handling and logging infrastructure

**Checkpoint**: Foundation ready — user stories can now begin

---

## Phase 3: User Story 1 - [Title] (Priority: P1) MVP

**Goal**: [Brief description]
**Independent Test**: [How to verify this story works on its own]

### Tests (write FIRST, ensure they FAIL)

- [ ] T009 [P] [US1] Contract test in tests/contract/test_[name].ts
- [ ] T010 [P] [US1] Integration test in tests/integration/test_[name].ts

### Implementation

- [ ] T011 [P] [US1] Create [Entity1] model in src/models/[entity1].ts
- [ ] T012 [P] [US1] Create [Entity2] model in src/models/[entity2].ts
- [ ] T013 [US1] Implement [Service] in src/services/[service].ts
- [ ] T014 [US1] Implement [endpoint] in src/routes/[route].ts
- [ ] T015 [US1] Add validation and error handling

**Checkpoint**: User Story 1 fully functional independently

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description]
**Independent Test**: [How to verify this story works on its own]

### Tests

- [ ] T016 [P] [US2] Contract test in tests/contract/test_[name].ts
- [ ] T017 [P] [US2] Integration test in tests/integration/test_[name].ts

### Implementation

- [ ] T018 [P] [US2] Create [Entity] model in src/models/[entity].ts
- [ ] T019 [US2] Implement [Service] in src/services/[service].ts
- [ ] T020 [US2] Implement [endpoint] in src/routes/[route].ts

**Checkpoint**: User Stories 1 AND 2 both work independently

---

## Phase N: Polish & Cross-Cutting Concerns

- [ ] TXXX [P] Documentation updates in docs/
- [ ] TXXX Code cleanup and refactoring
- [ ] TXXX Performance optimization
- [ ] TXXX Security hardening
- [ ] TXXX Run quickstart.md validation

## Dependencies & Execution Order

- **Setup (Phase 1)**: No deps — start immediately
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS all stories
- **User Stories (Phase 3+)**: All depend on Foundational — can run parallel
- **Polish (Final)**: Depends on all stories complete

### Parallel Opportunities
- All [P] tasks within same phase can run simultaneously
- Once Foundational done, all user stories can proceed in parallel
- Different stories by different team members