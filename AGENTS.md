# Project Index

Spec-driven project using [OpenSpec](https://github.com/Fission-AI/OpenSpec)
with a custom schema, `ddd-spec-driven`. Backend code follows Domain-Driven
Design with strict Single Responsibility.

## Workflow

One change per intent, in `openspec/changes/<change-name>/`. A change should
modify one capability in one bounded context; if it needs more, split it.

1. `/openspec-explore` (optional) - think the idea through first.
2. `/openspec-new-change <change-name>` - scaffold the change.
3. `/openspec-continue-change` - write ONE artifact, then stop. Run it once
   each for proposal, specs, design and tasks. The user reviews each artifact
   before running it again; never write the next artifact unasked.
   - `/review-specs <change-name>` (optional) - read-only review of proposal
     and specs before design.
4. `/openspec-apply-change <change-name>` - implement all remaining task groups
   in order, running ruff, mypy and pytest after each. Stop early only if checks
   keep failing, a task can't be built as written, or the user asked for one
   group. Start it in a fresh session.
5. `/review <change-name>` - read-only review of code against the change.
6. `/openspec-archive-change <change-name>` - merge the change's specs into
   `openspec/specs/` and archive it, once review has no blocking findings.

Never modify `src/` or `frontend/src/` before the change's tasks.md exists
and the user has asked for implementation.

## Where things live

- `openspec/specs/<context>/<capability>/spec.md` - current behaviour (source of truth)
- `openspec/changes/<change-name>/` - proposal, delta specs, design.md, tasks.md
- `openspec/schemas/ddd-spec-driven/` - the workflow: instructions and templates
- `openspec/config.yaml` - project context injected into every artifact
- `docs/domain/` - glossary and bounded-context map
- `.claude/skills/review*/` - the review instructions, shared by every tool
- `opencode.json`, `.opencode/` - OpenCode wiring (rules, workflow and review commands, reviewer agent)

## Rules

Read these before working in this repo:

- `.claude/rules/product.md` - what this product is and why (fill in per project)
- `.claude/rules/tech.md` - approved stack; ask before adding anything not listed
- `.claude/rules/structure.md` - repo layout and DDD directory conventions
- `.claude/rules/domain-driven-design.md` - when to use which DDD pattern; layering
- `.claude/rules/solid-principles.md` - SRP rules
- `.claude/rules/backend.md` - code conventions for `src/**/*.py`
- `.claude/rules/frontend.md` - code conventions for `frontend/src/**/*`
- `.claude/rules/testing.md` - testing strategy, including Playwright for UI

## Principles

- **Domain-Driven Design**: business logic lives in `domain/`, free of
  framework and infrastructure concerns; `application/` orchestrates it;
  `infrastructure/` and `api/` are the outer, framework-facing layers.
- **Single Responsibility**: every module/class has exactly one reason to
  change. design.md states each one's responsibility; implementation and
  `/review` check code against it.
