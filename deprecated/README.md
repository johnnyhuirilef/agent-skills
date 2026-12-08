# Deprecated

Skills I no longer maintain. They live outside `skills/`, so `npx skills add johnnyhuirilef/agent-skills` does not find or install them. Each one keeps its `SKILL.md` for reference, with a notice at the top.

| Skill | Deprecated | Why | Use instead |
|---|---|---|---|
| `4r-review` | 2026-12-08 | Built-in agent code review covers the same four lenses (risk, readability, reliability, resilience), and the skill had no evals or references to show it added anything | Your agent's code review (for example Claude Code's `/code-review`); `code-quality-gate` for a rule-by-rule audit |

A skill moves here instead of being deleted while it is still useful to read. When nothing points to it anymore, delete it and name the replacement in the commit.
