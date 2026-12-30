---
name: study-a-feature
description: Work out how one feature really works, in your own code, an open source project or an app you may use, with evidence for every step, then write your own version from what was learned. Use it whenever someone says "how does this work?", "how do they do that?", "I want something like this", "build it like X", "trace this", "explain this code" or "I inherited this app", or before changing a part nobody understands.
license: MIT
---

# Study how a feature works

The aim is to understand one feature well enough to explain it, change it or build your own. The common failure is a confident description that nobody checked. So each step carries its evidence, and guesses are marked as guesses.

## What may be studied

| Whose is it? | Do |
|---|---|
| Yours, or you work on it | Read and run anything |
| Open source | Read it, and follow the licence if any code is reused |
| Someone else's app or site that you may use | Watch it as an ordinary user would, and read its public help pages and documentation |

For someone else's product:

- Learn the idea, then write your own. Do not copy code, art, wording, names or the overall look.
- Do not get round a sign-in, payment, licence check, copy protection or limit, collect other people's data, or test for weaknesses.
- Taking apart a closed program may break its terms or the law, and that differs by country. Stop and tell the person to get advice first.
- Ideas can be protected too, by patents for example. If the business depends on it, ask a lawyer.

## Step 1: One feature, one question

"How does the whole app work?" never ends. Agree one action with a start and a finish: "What happens between pressing Save and seeing the green tick?" Say what the answer is for: to explain, fix, change or build.

## Step 2: Watch it from outside

Do it once and write down exactly what happens. Then change one thing at a time: empty, very long, twice quickly, offline, as another kind of user, after a refresh. What stays and what goes shows where things are kept. Use test accounts and made-up data.

## Step 3: Follow it inside

Where you have the code, start from something seen on the screen, such as a label or an address, and search for it. Follow the calls: screen, request, checks, rules, storage, and back. Use a code map or "find references" if there is one.

- **Run it rather than trust it.** A breakpoint, a log line or an existing test shows which path is really taken. Take out what you added afterwards.
- Look for what is easy to miss: background jobs, stored copies, settings that switch it off, database rules, and the path when it fails.
- History answers "why": look at the commit or ticket that added an odd line.
- Comments and documents say what was meant. Where they differ from the code, the code is what happens.

Where you have no code, stop at what can be seen from outside and mark the rest as likely.

## Step 4: Write the trace

| Step | What happens | Evidence | Sure? |
|---|---|---|---|
| 1 | Button is disabled at once | Seen; `save-button.tsx:41` | Yes |
| 2 | Server checks the role before the price | `orders.ts:118`, test run | Yes |
| 3 | An email goes out later | Arrived 40 s afterwards | Likely: a queue, not seen |

Then, in plain words: the idea in two sentences, the clever part, what it depends on, what breaks it, and what is still unknown.

**Test the explanation.** Predict what will happen in a case you have not tried, then try it. If the prediction is wrong, the trace is wrong.

## Step 5: Build your own, if that is the aim

1. Write what yours must do, from the trace, in your own words and for your own users. Leave out what they do not need.
2. Close the original. Build from that description, using your project's own parts and style.
3. Write tests from the behaviour, including the failures found in step 2.
4. Compare the results, not the code.

Often one part of the idea is enough. Say so when a smaller version would do.

## Last resort: programs without readable code

Tracing by use (step 2) answers most questions. Only if it cannot, and the answer is worth the risk: [rea](https://github.com/morluto/rea) (MIT) helps agents trace features in compiled programs. It can run and attach to programs with full access to the computer. Use it only on software you own or may inspect, on a machine you can afford to lose, and ask before installing.

## Report

The question, the answer in two sentences, the trace, what is unproven, and the next step.
