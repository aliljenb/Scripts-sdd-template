---
name: review
description: SDD - Review a change's implementation against its OpenSpec artifacts (proposal, specs, design.md, tasks.md) - task completion, scenario coverage, DDD layering and SRP.
model: opus
context: fork
argument-hint: "[change-name]"
disable-model-invocation: true
allowed-tools: Read Glob Grep Bash(pytest:*) Bash(ruff:*) Bash(mypy:*) Bash(git diff:*) Bash(git log:*) Bash(git status:*) Bash(openspec status:*) Bash(openspec show:*) Bash(openspec validate:*)
---

Review the implementation of change **$0** against its OpenSpec artifacts.
Before looking at any code, read in full:

- `openspec/changes/$0/proposal.md`
- every `openspec/changes/$0/specs/**/spec.md` (the requirements and scenarios)
- `openspec/changes/$0/design.md`
- `openspec/changes/$0/tasks.md`

If the change folder doesn't exist, check `openspec/changes/archive/` and say
whether it's already archived; review the archived copy only if the user asks.
Run `openspec validate $0` and report any errors.

This skill is read-only analysis. It reports findings; it does not edit code,
specs or any other file.

## Checks to run

1. **Task completion** - every checked task in tasks.md has code at the file
   it names that does what it describes. Flag checked tasks with no matching
   code, and unchecked tasks that are actually done (stale tasks.md).
2. **Scenario coverage** - every `#### Scenario` in the change's specs is
   traceable to at least one test. Flag scenarios with no test, and tests
   that contradict a scenario's THEN.
3. **DDD layering**, per `.claude/rules/domain-driven-design.md` and
   `.claude/rules/structure.md`:
   - `domain/` imports no framework or infrastructure packages.
   - `application/` reaches the database or network only through ports
     defined in `domain/`, and holds no business rules.
   - Ports live in `domain/`, adapters in `infrastructure/`.
   - `api/` depends on `application/`, never on `domain/` directly.
   - No DDD pattern was introduced without a justification in design.md.
4. **Ubiquitous language** - class, method and module names use the terms
   in `docs/domain/glossary.md`; flag synonyms for existing terms and new
   domain terms that were not added to the glossary.
5. **Single Responsibility** - each new or changed class/module matches its
   row in design.md's Single Responsibility Check. Flag anything that has
   grown a second responsibility, and rows not reflected in the code. Apply
   `.claude/rules/solid-principles.md`.
6. **Checks** - run `ruff check`, `mypy` on changed files and `pytest` for the
   affected test paths; report failures.
7. **Scope** - use `git status`, `git diff` and `git log` to confirm the
   changed files match what tasks.md scoped; flag unrelated changes.

## Reporting

Group findings as **Blocking** or **Non-blocking**. For each, cite the
file/line and the specific requirement, scenario, design.md section or task
it violates. End with one line: ready to archive, or not.

Fixes go back through `/openspec-apply-change` (code) or
`/openspec-update-change` (if the design or specs themselves are wrong).
