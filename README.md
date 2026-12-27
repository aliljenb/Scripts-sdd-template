# sdd-openspec-template

A template for spec-driven development with
[OpenSpec](https://github.com/Fission-AI/OpenSpec), keeping the parts of
[Scripts-sdd-template](https://github.com/aliljenb/Scripts-sdd-template) that
matter most: a Domain-Driven Design, a Single Responsibility check, and a
read-only review. It scaffolds a Python (backend) / React (frontend) project.

## What it adds to OpenSpec

| | Where |
|---|---|
| DDD design template (aggregates, entities, value objects, ports, layers) | `openspec/schemas/ddd-spec-driven/templates/design.md` |
| Single Responsibility Check table, required in every design | same file + schema instruction |
| Capabilities grouped by bounded context (`<context>/<capability>`) | proposal instruction, `docs/domain/bounded-contexts.md` |
| File-by-file tasks, grouped domain → application → infrastructure → API → frontend | `templates/tasks.md` + tasks instruction |
| Implementation one task group at a time, with ruff, mypy and pytest | `apply` instruction + `openspec/config.yaml` |
| `/review` - read-only, forked context, checks code against the change | `.claude/skills/review/` |
| `/review-specs` - read-only review of proposal and specs | `.claude/skills/review-specs/` |
| DDD, SRP, structure, backend, frontend and testing rules | `.claude/rules/` |
| OpenCode support for the rules and both reviews | `opencode.json`, `.opencode/` |

## Setup

Requires Node.js 22.20+.

```bash
npm install -g @fission-ai/openspec@latest

# Step-by-step workflows instead of the all-in-one /openspec-propose
openspec config set profile custom
openspec config set workflows '["explore","new","continue","apply","update","verify","sync","archive"]'

# In the new project: generate OpenSpec's skills for your tools
openspec init --tools claude,opencode --scope project
```

Pick the tools you use (`openspec init --help` lists them). Commit the
generated `.agents/skills/` and the links in `.claude/skills/` so the repo
works for everyone; refresh them with `openspec update` after upgrading.

Then:

1. Fill in `.claude/rules/product.md` (vision, users, goals).
2. Add your bounded contexts to `docs/domain/bounded-contexts.md` and terms
   to `docs/domain/glossary.md`.
3. Update `.claude/rules/tech.md` and the `context:` in
   `openspec/config.yaml` if the stack differs.

## Claude Code and OpenCode

Both tools use the same rules, skills and workflow. `.claude/` holds the
only copy of the rules and review instructions; the OpenCode files point to it.
Tested with OpenCode 2.3; the config uses the v2 format.

| | Claude Code | OpenCode |
|---|---|---|
| Entry point | `CLAUDE.md` → `AGENTS.md` | `AGENTS.md` |
| `.claude/rules/` | Loaded automatically; backend and frontend rules only for matching files | All loaded every session, through `opencode.json` |
| `openspec-*` steps | `/openspec-new-change` | `@openspec-new-change`, or pick from `/skills` |
| `/review`, `/review-specs` | Skills in `.claude/skills/` | Commands in `.opencode/commands/`, run by the `sdd-reviewer` subagent |
| Review model | Opus | The session's model; set `model:` in `.opencode/agents/sdd-reviewer.md` to pin one |

The reviewer can't use OpenCode's edit tools, and can only run the shell
commands listed in `.opencode/agents/sdd-reviewer.md`. If you allow a new
command in a review skill's `allowed-tools`, add it there too.

## Workflow

In OpenCode, write the `openspec-*` steps with `@` instead of `/`.

| Step | Command | Produces |
|------|---------|----------|
| 0 | `/openspec-explore` (optional) | A clearer idea; nothing written unless you ask |
| 1 | `/openspec-new-change <name>` | `openspec/changes/<name>/` |
| 2 | `/openspec-continue-change` | `proposal.md` - why, and which capability |
| 3 | `/openspec-continue-change` | `specs/<context>/<capability>/spec.md` - requirements + scenarios |
|   | `/review-specs <name>` (optional) | Findings on the specs |
| 4 | `/openspec-continue-change` | `design.md` - DDD model, layers, SRP check |
| 5 | `/openspec-continue-change` | `tasks.md` - file-by-file checklist |
| 6 | `/openspec-apply-change <name>` | Code, one task group per run |
| 7 | `/review <name>` | Blocking / non-blocking findings |
| 8 | `/openspec-archive-change <name>` | Specs merged into `openspec/specs/`, change archived |

`continue` writes one artifact and stops, so running it again is your
approval of the previous one. Start implementation in a fresh session; the
plan lives in files.

Revise planning artifacts with `/openspec-update-change`.

## What changed from Scripts-sdd-template

- **Lasting specs.** Changes are deltas that merge into
  `openspec/specs/<context>/<capability>/spec.md`, so current behaviour is
  written down in one place per capability.
- **Requirements** are OpenSpec specs (requirements with WHEN/THEN
  scenarios) instead of user stories.
- **No hard phase gates.** Approval is running the next step; there's no
  `Status: Approved` check. Design always comes after specs, and tasks after
  design, because the schema requires them.
- **No per-phase model or write limits** for OpenSpec's own skills; they're
  generated and overwritten by `openspec update`. `/review` still runs on
  Opus in a forked context.
- **Kiro agents and the `spec-*` skills are gone**; OpenSpec generates
  skills for Kiro, OpenCode, Copilot and others.

## Changing the workflow

Edit `openspec/schemas/ddd-spec-driven/schema.yaml` (instructions and
dependencies) and `templates/`, then check it:

```bash
openspec schema validate ddd-spec-driven
```

Don't edit the generated skills in `.agents/skills/`.
