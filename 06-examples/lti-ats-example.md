# Example: LTI Applicant Tracking System (ATS)

> Real SDD example from the AI4Devs bootcamp — a complete walkthrough of Spec-Driven Development for an enterprise ATS.

## Context

**LTI (Lidr Talent Intelligence)** is an Applicant Tracking System built during the AI4Devs 2026 bootcamp. Students applied SDD across 10 modules to build a complete ATS with AI-assisted development.

## Phase 1: Specify — ATS Feature Spec

### Spec.md (excerpt)

```markdown
# Feature Specification: LTI Applicant Tracking System

**Feature Branch**: `001-lti-ats-core`

### User Story 1 - Submit Job Application (Priority: P1) MVP

As a job seeker, I want to submit my application for a position so that
I can be considered for the role.

**Acceptance Scenarios**:
1. Given I'm on the position detail page, When I fill the application form
   and submit, Then my application is saved and I see a confirmation
2. Given I submit with invalid email, When I click submit, Then I see
   validation errors
3. Given I submit without a resume, When I click submit, Then I see
   "Resume is required"

### User Story 2 - Review Applications (Priority: P1) MVP

As a hiring manager, I want to review submitted applications so that
I can evaluate candidates.

**Acceptance Scenarios**:
1. Given applications exist for my position, When I open the position
   dashboard, Then I see a list of candidates with status
2. Given I click on a candidate, When the detail loads, Then I see
   their resume, contact info, and application answers

### User Story 3 - Manage Positions (Priority: P2)

As an HR admin, I want to create and manage open positions so that
candidates can apply.

### Key Entities
- **Position**: title, description, requirements, status, deadline
- **Candidate**: name, email, phone, resume, skills
- **Application**: candidate_id, position_id, status, answers, submitted_at
- **Interview**: application_id, interviewer, scheduled_at, notes, outcome

### Functional Requirements
- FR-001: System MUST allow candidates to submit applications with resume
- FR-002: System MUST validate required fields before submission
- FR-003: System MUST support file upload for resumes (PDF, DOCX)
- FR-004: System MUST allow managers to filter candidates by position
- FR-005: System MUST track application status (new, reviewed, interviewed, rejected, hired)
```

## Phase 2: Plan — Architecture Decisions

### plan.md (excerpt)

```markdown
# Implementation Plan: LTI ATS Core

## Technical Context
- **Language/Version**: TypeScript 5.5, Node.js 22
- **Primary Dependencies**: Express, Prisma, Zod, Multer
- **Storage**: PostgreSQL (applications), S3 (resumes)
- **Testing**: vitest, supertest
- **Scale/Scope**: 1000 positions, 50k candidates

## Constitution Check
- [x] Library-First: Core domain logic in `lti-core` package
- [x] CLI Interface: Admin operations via CLI
- [x] Simplicity Gate: 2 projects (api + frontend)
- [x] Anti-Abstraction: Using Prisma directly, no repository pattern

## Data Model

erDiagram
    Position ||--o{ Application : receives
    Candidate ||--o{ Application : submits
    Application ||--o{ Interview : schedules

    Position {
        uuid id PK
        string title
        text description
        string[] requirements
        string status
        date deadline
        uuid manager_id FK
    }

    Candidate {
        uuid id PK
        string email UK
        string name
        string phone
        string resume_url
        jsonb skills
    }

    Application {
        uuid id PK
        uuid candidate_id FK
        uuid position_id FK
        string status
        jsonb answers
        timestamp submitted_at
    }
```

## Phase 3: Tasks — Executable Breakdown

```markdown
# Tasks: LTI ATS Core

## Phase 2: Foundational
- [ ] T004 Create Prisma schema with Position, Candidate, Application models
- [ ] T005 [P] Setup Multer for resume upload
- [ ] T006 [P] Create Zod validation schemas
- [ ] T007 Setup Express router structure

## Phase 3: User Story 1 - Submit Application (P1) MVP
### Tests
- [ ] T008 [P] [US1] Contract: POST /positions/:id/apply
- [ ] T009 [P] [US1] Integration: full application submission flow

### Implementation
- [ ] T010 [P] [US1] Create Candidate model in src/models/candidate.ts
- [ ] T011 [P] [US1] Create Application model in src/models/application.ts
- [ ] T012 [US1] Implement application submission service
- [ ] T013 [US1] POST /positions/:id/apply endpoint
- [ ] T014 [US1] File upload validation and storage

## Phase 4: User Story 2 - Review Applications (P1)
### Tests
- [ ] T015 [P] [US2] Contract: GET /positions/:id/applications
- [ ] T016 [P] [US2] Contract: GET /applications/:id

### Implementation
- [ ] T017 [US2] Implement application query service with filters
- [ ] T018 [US2] GET /positions/:id/applications endpoint
- [ ] T019 [US2] GET /applications/:id endpoint
```

## Phase 4: Implement — Code Generation

Example task execution for T012 (Application Submission Service):

```typescript
// 1. Test first (RED)
// tests/unit/services/applicationService.test.ts
describe('ApplicationService.submit()', () => {
  it('should create application with valid data', async () => {
    // Test fails — no implementation yet
    const result = await ApplicationService.submit({
      candidateId: 'c1',
      positionId: 'p1',
      answers: { why: 'I am qualified' }
    });
    expect(result.status).toBe('new');
  });

  it('should reject duplicate application', async () => {
    // Test fails — no implementation yet
    await expect(
      ApplicationService.submit({ candidateId: 'c1', positionId: 'p1' })
    ).rejects.toThrow('Already applied');
  });
});

// 2. Implement (GREEN)
// src/services/applicationService.ts
export class ApplicationService {
  static async submit(input: ApplicationInput): Promise<Application> {
    const existing = await db.application.findFirst({
      where: { candidateId: input.candidateId, positionId: input.positionId }
    });
    if (existing) throw new Error('Already applied');

    return db.application.create({
      data: {
        ...input,
        status: 'new',
        submittedAt: new Date()
      }
    });
  }
}

// 3. Refactor (CLEAN)
// Extract duplicate check, add logging, improve error messages
```

## Key SDD Insights from LTI Project

1. **Iterative refinement**: The data model evolved across modules (positions → candidates → interviews → feedback)
2. **Spec as living document**: Requirements changed 3 times; specs updated, plans regenerated
3. **AI pair programming**: Students used Claude Code + Cursor to implement from specs
4. **Constitution evolved**: Started simple, added security gates after Module 6 (Ethics)
5. **15-min spec → 2-day build**: Full ATS core built in a weekend from properly structured specs

## How SDD Saved the LTI Project

| Challenge | Traditional Approach | SDD Approach |
|-----------|-------------------|--------------|
| "What should the API return?" | Debate in Slack for hours | Contract in `contracts/` defines it |
| "The data model changed" | Search/replace across codebase | Update `data-model.md`, regen tasks |
| "New team member joins" | Read spaghetti code for context | Read `spec.md` + `plan.md` (15 min) |
| "Pivot: add interview scheduling" | Manual refactor, 2 days | New spec + plan, 2 hours |
| "Is this feature done?" | Subjective | Acceptance criteria in spec are objective |