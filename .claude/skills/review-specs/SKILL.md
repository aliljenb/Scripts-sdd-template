---
name: review-specs
description: SDD - Review a change's proposal and specs for ambiguities, missing cases, conflicts and untestable requirements before design.
model: opus
argument-hint: "[change-name]"
disable-model-invocation: true
allowed-tools: Read Glob Grep Bash(openspec show:*) Bash(openspec list:*)
---

Review the proposal and specs of change **$0** before design starts.
Read `openspec/changes/$0/proposal.md` and every
`openspec/changes/$0/specs/**/spec.md` in full. For each MODIFIED capability,
also read the current spec with `openspec show <capability> --type spec`.

This skill is read-only analysis. It reports findings; it does not edit files.

## Checks to run

1. **AMBIGUITIES** - vague words, undefined terms, unstated units, terms not
   in `docs/domain/glossary.md`.
2. **MISSING CASES** - error, boundary, security, timing, lifecycle; a
   requirement with only a happy-path scenario.
3. **CONFLICTS** - requirements that contradict each other or the current
   spec of a modified capability.
4. **UNTESTABLE** - a scenario with no objective THEN.
5. **SCOPE** - the change touches more than one bounded context or
   capability and should be split.

## Reporting

Output a table: ID | Type | Finding | Why it matters | Question for the author.
Cite the exact requirement or scenario text. If unsure, ask; don't guess.
Limit: the top 3 High findings, ranked by risk.

Fixes go back through `/openspec-update-change $0`.
