# Spec-Driven Development (SDD): Methodology Guide

> A production-grade methodology for AI-assisted software development using SpecKit, OpenSpec, and agentic workflows.

## What Is SDD?

Spec-Driven Development inverts the traditional power structure. For decades, code was king — specifications were scaffolding discarded once "real work" began.

**SDD changes this: specifications become executable, generating working implementations.**

```
Traditional:  PRD → Design → Code → Tests → Deploy
                      ↑_____________|  (specs discarded)

SDD:          PRD → Spec → Plan → Tasks → Code+Tests → Deploy
                ↑___________________________________________|
                    (specs evolve WITH the system)
```

## Why SDD Now?

1. **AI Code Generation** — LLMs reliably generate code from NL specs, but raw generation produces chaos. SDD provides structure.

2. **Software Complexity** — Modern systems integrate dozens of services. Manual alignment with intent becomes impossible.

3. **Velocity Demands** — Requirements change faster than ever. SDD transforms pivots from rewrites into regenerations.

## Core Principles

1. **Specs as Lingua Franca** — Specs are the primary artifact. Code is their expression.

2. **Executable Specifications** — Precise enough to generate working systems.

3. **Continuous Refinement** — Validation happens continuously, not as a gate.

4. **Research-Driven Context** — Agents gather technical context throughout.

5. **Bidirectional Feedback** — Production reality updates specs for next regeneration.

6. **Branching for Exploration** — Multiple implementations from same spec.

## The 4-Phase SDD Workflow

### Phase 1: Specify (WHAT)

Transform vague ideas into structured specifications.

**Output**: `spec.md` — user stories, requirements, acceptance criteria, edge cases

**Rules**:
- Focus on WHAT users need, not HOW to implement
- Mark ambiguities with `[NEEDS CLARIFICATION]`
- Each user story independently testable
- Assign priorities (P1 = MVP)

### Phase 2: Plan (HOW)

Convert business requirements into technical architecture.

**Output**: `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`

**Rules**:
- Every tech choice has documented rationale
- Constitution gates must pass
- Contracts before implementation
- Keep plan high-level; details in separate files

### Phase 3: Tasks (EXECUTE)

Break plan into ordered, parallelizable tasks.

**Output**: `tasks.md`

**Rules**:
- Tasks grouped by user story
- Parallel tasks marked `[P]`
- Exact file paths in every task
- Foundational phase blocks all user stories

### Phase 4: Implement (CODE)

Execute tasks following TDD: RED → GREEN → REFACTOR.

**Rules**:
- Tests FIRST, confirmed FAILING
- One user story at a time
- Each story independently testable
- Commit after each task

## Directory Convention

```
project/
├── .speckit/
│   └── constitution.md
├── specs/
│   └── 001-feature-name/
│       ├── spec.md
│       ├── plan.md
│       ├── research.md
│       ├── data-model.md
│       ├── contracts/
│       ├── quickstart.md
│       └── tasks.md
├── src/
└── tests/
```

## Templates vs. Raw Prompts

| Aspect | Raw Prompt | SDD Template |
|--------|-----------|--------------|
| Abstraction | LLM jumps to code | Template enforces WHAT first |
| Ambiguity | LLM guesses silently | [NEEDS CLARIFICATION] required |
| Completeness | Prompt quality dependent | Checklists force coverage |
| Consistency | Varies per prompt | Constitutional gates enforce |
| Testability | Often forgotten | Test-first baked into every phase |

## The SpecKit Toolchain

| Command | Purpose |
|---------|---------|
| `/speckit.specify` | Create feature spec from prompt |
| `/speckit.plan` | Generate implementation plan |
| `/speckit.tasks` | Break plan into executable tasks |
| `/speckit.constitution` | Define architectural principles |
| `/speckit.checklist` | Quality gates |
| `/speckit.analyze` | Cross-artifact consistency |
| `/speckit.clarify` | Identify and resolve ambiguities |
| `/speckit.implement` | Execute tasks following TDD |

## References

- [GitHub SpecKit](https://github.com/github/spec-kit)
- [OpenSpec by Fission AI](https://github.com/Fission-AI/OpenSpec)
- [SDD Manifesto](https://github.com/github/spec-kit/blob/main/spec-driven.md)