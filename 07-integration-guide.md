# SDD Integration Guide

> How to integrate Spec-Driven Development with existing workflows, tools, and team practices.

## Integration Matrix

| Existing Practice | SDD Integration | Migration Path |
|------------------|-----------------|----------------|
| **Agile/Scrum** | Spec = Epic; User Stories = Sprint Items | Add spec creation to sprint 0 |
| **Waterfall** | Spec replaces PRD + Design Docs | Convert existing PRD to spec.md |
| **GitHub Flow** | Feature branch per spec | Add `.speckit/` to repo |
| **Git Flow** | Spec branch → develop → release | Add spec review gate to PR |
| **Code Review** | Spec review before code review | Add `/speckit.analyze` to CI |
| **CI/CD** | Spec validation in CI pipeline | Add `speckit check` to CI |
| **TDD** | SDD is TDD at specification level | Already aligned — just add spec phase |
| **BDD** | Gherkin scenarios → spec.md acceptance criteria | Map Given/When/Then directly |
| **DDD** | Ubiquitous language in spec.md entities | Domain terms drive spec naming |

## GitHub Integration

### CI Pipeline

```yaml
# .github/workflows/sdd.yml
name: SDD Validation
on: [pull_request]

jobs:
  spec-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install SpecKit
        run: pip install specify-cli
      - name: Validate specs
        run: |
          speckit analyze --all
          speckit checklist
      - name: Check constitution compliance
        run: speckit constitution --check
```

### PR Template

```markdown
## SDD Checklist

- [ ] spec.md: User stories independently testable
- [ ] spec.md: No [NEEDS CLARIFICATION] markers
- [ ] plan.md: All technology choices have rationale
- [ ] plan.md: Constitutional gates passed
- [ ] tasks.md: Tasks reference exact file paths
- [ ] contracts/: API specs match implementation
- [ ] quickstart.md: Validation scenarios documented
```

## IDE Integration

### VS Code

```json
// .vscode/settings.json
{
  "speckit.specsPath": "specs",
  "speckit.constitutionPath": ".speckit/constitution.md",
  "speckit.autoAnalyze": true
}
```

### Cursor

```markdown
<!-- .cursorrules -->
## SDD Workflow
When user asks for a new feature:
1. Run /speckit.specify first
2. Present spec for review before planning
3. Run /speckit.plan after spec approved
4. Run /speckit.tasks after plan approved
5. Implement tasks in order
```

## Tool Compatibility

### Version Control
- **Git**: Native support. Specs live in `specs/` directory.
- **Linear/Jira**: Link spec branch to issue. Use spec.md as issue description.
- **Notion/Confluence**: Spec.md is the source of truth. Export to wiki if needed.

### Testing Frameworks
- **Jest/Vitest**: Use spec's acceptance criteria to generate test cases.
- **Playwright/Cypress**: E2E tests from spec's user scenarios.
- **Pact**: Contract tests from `contracts/` directory.

### Documentation
- **OpenAPI**: Generate from `contracts/openapi.yaml`.
- **Storybook**: Generate from spec's UI requirements.
- **Mermaid/PlantUML**: Generate diagrams from `data-model.md`.

## Team Adoption Strategy

### Week 1-2: Pilot
- Pick one feature for first SDD spec
- Team reviews spec before any code
- Retro on what worked/didn't

### Week 3-4: Expand
- All new features start with spec
- Add constitution
- Add CI validation

### Month 2: Full Adoption
- SDD for all changes (including bugs)
- Spec review as part of PR process
- Constitution evolves through amendments

### Success Metrics
- Time from spec to production (target: 50% reduction)
- Rework rate (target: <10% of tasks)
- Spec-code alignment score (target: >90%)
- Developer satisfaction survey

## Anti-Patterns

| Anti-Pattern | Why It Fails | Fix |
|-------------|-------------|-----|
| Spec after code | Spec becomes documentation, not driver | Spec first, always |
| Spec too detailed | Plan becomes code in markdown | Keep plan high-level |
| No constitution | Inconsistent architecture across features | Define before first spec |
| Skipping gates | Over-engineering creeps in | Gates are non-negotiable |
| Spec frozen | Requirements change but spec doesn't | Spec evolves with system |
| Only one person writes specs | Knowledge silo | Rotate spec author |
