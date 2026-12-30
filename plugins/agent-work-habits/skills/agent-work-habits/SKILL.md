---
name: agent-work-habits
description: Working habits that keep a project healthy when an AI agent writes much of the code - find the real cause before fixing, prove a change works, turn each correction into an automatic check, save working versions, check new tools before installing them, and keep sessions and rules files small. Use it when setting up a project for agent work, when the same mistake keeps coming back, when a fix did not hold, when the person says "you keep doing this", "it broke again" or "stop doing that", when starting a large or ambitious change, before installing a plugin, skill, connector or package ("is this safe?", "should I install this?", "which tools save tokens?"), or when a CLAUDE.md or AGENTS.md has grown long.
license: MIT
---

# Agent work habits

An agent copies what it finds. A workaround left in the code today is the example it follows tomorrow, so
small bad habits spread faster than they do in a team of people. These habits stop that. Use the ones the
moment calls for; they are not a ceremony to perform on every task.

## Something broke

1. **Go back to seeing it.** Reproduce the fault, or get a screenshot or the exact error. Guessing from a
   description often fixes a different problem.
2. **Say why it broke before changing anything.** One or two sentences naming the cause and the evidence for
   it. If you cannot, keep looking: a fix without a cause usually moves the fault somewhere else.
3. **Write the check that fails because of it**, then fix it and watch that check pass.
4. **Look for the same mistake elsewhere** in the project.

After two failed attempts at the same fix, stop and question the diagnosis, not the patch. Going back to the last
working version and starting again is often quicker.

## Stay inside the request

- Change only what the request needs. Every changed line should trace back to it.
- Something else looks wrong? Say so in a line and leave it. Do not tidy, rename, reformat, upgrade a package or remove a comment on the way past.
- Before finishing, look at the size of the change. A spelling fix that touches ten files is a fault, however good the other nine edits are.
- If the request truly cannot be done without a wider change, stop and say why first.

## The person corrected you

Fix the case in front of you, then ask whether it can happen again. If it can, turn the correction into the
strongest check that fits:

| Strength | Use it for |
|---|---|
| 1. Make it impossible: a type, a database constraint, removing the bad option | Wrong states and wrong data |
| 2. A block in the agent's own settings: a deny rule or a hook | Actions the agent must never take, such as reading a secrets file |
| 3. Lint rule or automated check in the build | Patterns to ban, such as a function that is always misused |
| 4. Test | Behaviour that must hold |
| 5. A line in the rules file | Judgement a machine cannot check |

Start at the top. A line in a rules file is the easiest to write and the weakest, since it can be missed or
contradicted by the code beside it. Writing it in capitals does not make it stronger: if a rule can have no exceptions, it belongs higher up. Suggest the check and say what it covers; adding tooling or changing the
rules file is the person's decision unless they have already given it. `references/checks.md` has examples.

## Showing that it works

Nobody can read hundreds of changes closely, so give evidence that can be judged quickly:
- Use the thing as a person would. Open the page, click the button, run the command. Show the screenshot or output.
- State what was checked and what was not. "Tests pass" and "I used it" are different claims.
- Never weaken a test, raise a timeout or silence a warning to get to green. If a check is wrong, say so and why.
- For anything with many outcomes (a game, a calculator, a schedule), run it many times automatically with varied
  input. Rare faults show up in the hundreds of runs nobody would do by hand.

## Leaving code behind

- **Fix the cause, not the symptom**, and do not write a paragraph defending a workaround. Long comments that justify
  a shortcut teach the next reader that the shortcut is right. If one is unavoidable, use a short comment that says
  what would let it be removed.
- Comment only what the code cannot say itself, usually why.
- Delete code nothing uses. Dead code gets read, copied and "fixed".
- Save a version each time something works, in small commits with a clear message. It makes going back cheap.

## A large or ambitious target

A bold target such as "make it ten times faster" can work well if conditions come with it. Agree these first:
- **How it is measured**, with today's figure taken before any change.
- **What must not change:** the tests, the results, the public behaviour.
- **What counts as an honest stop.** If the target cannot be reached, show the limit and the evidence. Without this,
  the pressure is to cheat the measurement.

For a large design, plan with full knowledge of the project, then have the plan questioned by a reader that knows
nothing about the conversation (a new session or a subagent). It will notice what was assumed and never written down.
Agree the cost first if that uses a paid allowance.

## Keeping sessions useful

- One session for one piece of work. Start fresh for the next, with a short written brief: the goal, the files,
  what done looks like, what has been ruled out.
- Keep the rules file short: what a newcomer would get wrong. Move detail into files read only when needed. When a
  rule becomes an automatic check, delete the line.
- Save prompts that work, as a skill or a file in the project.
- Add tools one at a time and remove those that do not earn their place. Every one takes room and attention. Before
  installing a plugin, skill or connector, read `references/new-tools.md`: fake copies of popular ones are used to steal
  passwords.

## Backups

A backup counts only once a restore has been tried. Restore into a separate, empty place and check the result. Never
test a restore over the live data.
