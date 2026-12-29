# Builder skills

Skills for people who build apps with an AI agent such as Claude Code. Each is a short set of instructions the agent
reads when the work calls for it.

| Skill | What it does | Try saying |
|---|---|---|
| [polished-ui](plugins/polished-ui/skills/polished-ui/SKILL.md) | Makes a page or screen look designed on purpose, not generated | "This page looks AI-made, fix it" |
| [app-security-check](plugins/app-security-check/skills/app-security-check/SKILL.md) | Reads your app's code for common security holes and reports each with evidence and a fix | "Check my app before I launch" |
| [agent-work-habits](plugins/agent-work-habits/skills/agent-work-habits/SKILL.md) | Finds real causes, proves changes work, and turns corrections into automatic checks | "It broke again, find out why" |

## Install

In a terminal with Claude Code:

```
claude plugin marketplace add connorangmd-commits/builder-skills
claude plugin install polished-ui@builder-skills
claude plugin install app-security-check@builder-skills
claude plugin install agent-work-habits@builder-skills
```

Install only the ones you want. To copy one by hand, put the folder that holds its `SKILL.md` into `.claude/skills/` in
your project, or into `~/.claude/skills/` for every project.

The skills hold text only: no scripts, no downloads and nothing that runs by itself.

## Before you rely on them

- `app-security-check` is for code you own or have permission to test. It finds common problems. It does not replace a
  professional security test.
- An agent can be wrong. Read what it reports before acting on it.

## Credits and licence

[MIT](LICENSE). The ideas were collected from many people's public posts and written up in our own words:
see [CREDITS](CREDITS.md). Tools mentioned are linked, not included, and keep their own licences.
