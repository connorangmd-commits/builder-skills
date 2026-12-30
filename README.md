# Builder skills

Skills for people who build apps with an AI agent such as Claude Code. Each is a short set of instructions the agent
reads when the work calls for it.

| Skill | What it does | Try saying |
|---|---|---|
| [polished-ui](plugins/polished-ui/skills/polished-ui/SKILL.md) | Makes a page or screen look designed on purpose, not generated | "This page looks AI-made, fix it" |
| [app-security-check](plugins/app-security-check/skills/app-security-check/SKILL.md) | Reads your app's code for common security holes and reports each with evidence and a fix | "Check my app before I launch" |
| [agent-work-habits](plugins/agent-work-habits/skills/agent-work-habits/SKILL.md) | Finds real causes, proves changes work, and turns corrections into automatic checks | "It broke again, find out why" |
| [realistic-3d](plugins/realistic-3d/skills/realistic-3d/SKILL.md) | Makes a 3D scene look real, one layer at a time, with before and after pictures | "This scene looks fake" |
| [faster-3d](plugins/faster-3d/skills/faster-3d/SKILL.md) | Finds what is slowing a 3D scene down, then fixes that | "Fix the lag" |
| [launch-readiness](plugins/launch-readiness/skills/launch-readiness/SKILL.md) | Finds the gaps that would hurt most once real people depend on your app | "Is this ready to launch?" |
| [legal-questions](plugins/legal-questions/skills/legal-questions/SKILL.md) | Lists the legal questions your app raises, with official sources. Not legal advice | "Do I need a cookie banner?" |
| [learn-from-video](plugins/learn-from-video/skills/learn-from-video/SKILL.md) | Turns a video or reel into notes you can trust and use | "Watch this, can we use it?" |
| [short-videos](plugins/short-videos/skills/short-videos/SKILL.md) | Plans a short video with you, then makes and checks it | "Make a demo video of my app" |
| [make-a-game](plugins/make-a-game/skills/make-a-game/SKILL.md) | Builds a game in small steps you can play, and lets automatic players find the faults | "Make me a game about boats in fog" |
| [review-panel](plugins/review-panel/skills/review-panel/SKILL.md) | Has several separate reviewers look for reasons to say no, then fixes what they prove | "Tear this proposal apart" |
| [study-a-feature](plugins/study-a-feature/skills/study-a-feature/SKILL.md) | Traces how one feature works, with evidence, so you can explain it or build your own | "How do they do that?" |
| [project-notebook](plugins/project-notebook/skills/project-notebook/SKILL.md) | Keeps short, linked notes so a new chat knows what was decided, tried and learned | "Note this down for the project" |
| [weekly-jobs-to-skills](plugins/weekly-jobs-to-skills/skills/weekly-jobs-to-skills/SKILL.md) | Finds the work you repeat and turns it into skills, tested on your real past work | "I do this every week, automate it" |

## Install

In a terminal with Claude Code:

```
claude plugin marketplace add connorangmd-commits/builder-skills
claude plugin install polished-ui@builder-skills
claude plugin install app-security-check@builder-skills
claude plugin install agent-work-habits@builder-skills
claude plugin install realistic-3d@builder-skills
claude plugin install faster-3d@builder-skills
claude plugin install launch-readiness@builder-skills
claude plugin install legal-questions@builder-skills
claude plugin install learn-from-video@builder-skills
claude plugin install short-videos@builder-skills
claude plugin install make-a-game@builder-skills
claude plugin install review-panel@builder-skills
claude plugin install study-a-feature@builder-skills
claude plugin install project-notebook@builder-skills
claude plugin install weekly-jobs-to-skills@builder-skills
```

Install only the ones you want. To copy one by hand, put the folder that holds its `SKILL.md` into `.claude/skills/` in
your project, or into `~/.claude/skills/` for every project.

The skills hold text only: no scripts, no downloads and nothing that runs by itself.

## Before you rely on them

- `app-security-check` is for code you own or have permission to test. It finds common problems. It does not replace a
  professional security test.
- `legal-questions` finds questions, not answers. Laws change and differ by country: ask a lawyer where it matters.
- An agent can be wrong. Read what it reports before acting on it.

## Credits and licence

[MIT](LICENSE). The ideas were collected from many people's public posts and written up in our own words:
see [CREDITS](CREDITS.md). Tools mentioned are linked, not included, and keep their own licences.
