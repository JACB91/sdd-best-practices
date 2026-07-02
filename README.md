# SDD Best Practices — Spec-Driven Development with SpecKit

> A comprehensive guide to Spec-Driven Development (SDD) using GitHub SpecKit, OpenSpec, and AI agentic workflows. Written for AI agentic engineers and SDD practitioners.

## What You'll Find Here

| File | Content |
|------|---------|
| [01-sdd-methodology.md](./01-sdd-methodology.md) | Core SDD concepts, philosophy, principles |
| [02-speckit-workflow.md](./02-speckit-workflow.md) | Full SpecKit workflow: specify → plan → tasks → implement |
| [04-agent-instructions.md](./04-agent-instructions.md) | AI agent configuration for Claude Code, Cursor, Codex, Copilot |
| [05-constitution-guide.md](./05-constitution-guide.md) | How to define and enforce architectural principles |
| [07-integration-guide.md](./07-integration-guide.md) | Integrating SDD with existing workflows, CI/CD, teams |
| [03-templates/](./03-templates/) | Ready-to-use templates (spec, plan, tasks, constitution, checklist) |
| [06-examples/lti-ats-example.md](./06-examples/lti-ats-example.md) | Complete ATS build from spec to production |

## Quick Start

```bash
# 1. Install SpecKit
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# 2. Initialize your project
mkdir my-project && cd my-project
speckit init

# 3. Copy our templates
cp 03-templates/constitution-template.md .speckit/constitution.md

# 4. Create your first spec
/speckit.specify Your feature description here

# 5. Follow the workflow
/speckit.plan
/speckit.tasks
/speckit.implement
```

## The 4-Phase SDD Workflow

```
/speckit.specify  →  /speckit.plan  →  /speckit.tasks  →  /speckit.implement
       ↓                    ↓                  ↓                   ↓
    spec.md             plan.md            tasks.md           src/ + tests/
                      research.md
                      data-model.md
                      contracts/
```

## Key Principles

- **Specifications as source of truth** — code serves specs, not the other way around
- **Executable specifications** — precise enough to generate working code
- **Test-first by design** — tests are part of the spec, not an afterthought
- **Constitutional discipline** — immutable architectural principles govern all code
- **Independent user stories** — each story is a standalone, testable MVP slice

## References

- [GitHub SpecKit](https://github.com/github/spec-kit)
- [Fission AI OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [Spec-Driven Development Manifesto](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- [AI4Devs Bootcamp](https://training.lidr.co) — LTI ATS example source

## License

MIT — Use freely. Contribute back.