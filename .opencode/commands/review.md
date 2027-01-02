---
model: claude-agent/opus
description: SDD - Review a change's implementation against its OpenSpec artifacts
agent: sdd-reviewer
subagent: true
---

Read `.claude/skills/review/SKILL.md` and follow it. Skip its frontmatter,
and wherever it says `$0`, use this change name: $1
