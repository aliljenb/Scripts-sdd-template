@AGENTS.md

## Claude Code notes

- Rules load from `.claude/rules/`. `backend` and `frontend` are path-scoped
  through their `paths` frontmatter; the rest load every session.
- OpenSpec's skills are generated into `.agents/skills/` and linked into
  `.claude/skills/` by `openspec init`/`openspec update`. Don't edit them;
  change the workflow in `openspec/schemas/ddd-spec-driven/` instead.
- `/review` runs in a forked subagent (`context: fork`) on Opus, so it
  starts without the implementer's context.
- Planning steps benefit from Opus: use `/model opus` while writing proposal,
  specs and design, and switch to Sonnet for implementation if you like.
