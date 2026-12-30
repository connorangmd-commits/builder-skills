---
name: weekly-jobs-to-skills
description: Find the work a person repeats, choose what is worth automating, and turn each job into a skill tested on real past examples, then improve it from their corrections. Use it when someone says "I do this every week", "I keep explaining the same task", "turn this into a skill", "automate my routine", "what could you take off my plate?" or "build me a personal assistant", when the same instructions have been typed for the third time, or when a skill they made keeps needing the same correction.
license: MIT
---

# Weekly jobs to skills

Most people can name one task to automate and forget the five that cost more. And most home-made skills fail for a dull reason: they were written from memory
and never tried on last week's real work. This skill finds the right jobs first, then proves each one.

## Step 1: Find the repeated work

Ask the person to describe a normal week in their own words, spoken or typed, without tidying it. Then ask what they put off, what they copy from last time, and
what they explain again and again. If they agree, look in the project for traces: files with dates in the name, templates, repeated messages.

| Job | How often | Minutes each time | What starts it | What "done" looks like | If it goes wrong |
|---|---|---|---|---|---|

Ask for the numbers; do not guess them.

## Step 2: Choose one

Start with a job that is frequent, follows nearly the same steps, has a result the person can judge at a glance, and does little harm when wrong.

Leave alone, or only prepare a draft for, jobs that:
- send, pay, delete, publish or sign
- decide something about a person, such as hiring, marking or refusing them
- are different every time. A short checklist serves those better

Say what you would **not** automate and why. If a template, a saved search or a setting would do, suggest that instead: it is less to look after.

## Step 3: Gather two or three real examples

Ask for past inputs with the results the person was happy with, and one that was awkward. Remove personal details first. From these, work out the steps and
the unwritten rules, then read the rules back: "You always round to the nearest ten and leave out cancelled orders. Is that right?" Unwritten rules are what
a skill made from memory misses.

## Step 4: Write it short

One job to a skill. For Claude Code that is a folder with a `SKILL.md` ([format](https://code.claude.com/docs/en/skills)). Anthropic's
[skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) helps with the writing. Include:
- **When to use it**, in the words the person really uses. This decides whether it is ever picked up.
- **What it needs**, and what to do when something is missing: ask, never invent.
- **The steps**, with the unwritten rules and one short example of a good result.
- **Where it must stop** and wait for a yes.
- **What it may read and change.** Give it no more than the job needs.

Leave out what any capable agent knows already. No passwords or keys in the file.

## Step 5: Test it on work already done

Run it on the past inputs, in a new session that has not seen this conversation, and put its result beside the real one. Then try the awkward case, and one with
something missing. List the differences and let the person say which matter. It is ready when they would have sent the result as it is, or nearly.

## Step 6: Use it by hand first

Have the person start it themselves for the first few times. Only then offer a schedule, and only for a job that reads and reports. Before turning one on, agree:
- when it runs, what it may use, and what each run costs
- where the result goes, and how they will know if it **failed**, since silence looks the same as nothing to report
- that it keeps the last good result when a source is down
- how to switch it off

## When the person corrects it

1. Fix the result in front of you.
2. Ask whether it was a one-off or a rule. "Use first names for this client" may be either.
3. If it is a rule, show the exact line you would add or change, and wait for a yes. A skill that rewrites itself drifts, and nobody notices.
4. Run the old examples again. A new rule can break an old case.

If one part is corrected again and again, that part needs the person's judgement. Have the skill stop there and ask.

## Report

The jobs found, the one chosen and why, how it did against the real examples, what it will not do, and the next job worth trying. Offer one at a time: five
half-trusted skills are worse than one that works.
